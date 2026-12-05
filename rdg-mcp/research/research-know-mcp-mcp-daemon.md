---
name: research-know-mcp-mcp-daemon
description: know-mcp 的 MCP 工具面与 daemon 生命周期：rmcp 工具定义、admin 管理面协议、WMI 拉起、know-cli 动词注册（第 2/4 篇）
project: rdg-mcp
status: done
tags: [research, know-mcp, mcp, daemon, rmcp, cli]
---

# know-mcp MCP 工具面与 daemon（第 2/4 篇）

> 源：crates/know-server/src/mcp.rs、daemon.rs、client.rs、main.rs。
> 上级：[[research-know-mcp-overview]]。

## MCP 工具面（rmcp 3.11 宏风格，5 工具）

写法要点（rdg-mcp 可直接套用）：

- 参数结构体 derive schemars::JsonSchema + serde::Deserialize，
  字段 doc comment 自动进 JSON Schema 的 description（LLM 可见）
- #[tool_router] + #[tool(description = ...)] + #[tool_handler]：
  每工具一个 async fn，返回 CallToolResult
- 工具描述写给 LLM 看：何时用哪个 mode、path_filter 怎么传、
  上限值都写进 description
- get_info 的 instructions 字段给 agent 使用指引
  （「Start with search (mode auto). Use read_file for exact context.」）
- 日志走 stderr（stdout 是 MCP 信道，绝不能污染）；EnvFilter 缺省 warn

| 工具 | 参数 | 转发 |
| --- | --- | --- |
| search_content | query / mode / top_k / path_filter | admin "search" |
| read_file | path / start_line / end_line | **本地执行**（不转发） |
| get_status | 无 | admin "status" |
| build_index | force | admin "reindex" |
| manage_index | action / path / confirm | admin "manage_index" |

read_file 特殊：桥进程本地执行（配置加载 + canonical 白名单校验 +
文档格式走 reader 管线 + 行号渲染 %6d\t + 2000 行/256KB 截断），
不经过 daemon——读文件是无状态纯操作，转发反而多一跳。

## daemon 生命周期（daemon.rs）

- **port file**：daemon 绑 127.0.0.1 临时端口 → 写 admin.port.tmp →
  rename 原子化。客户端 connect_admin 读文件连接（10s 超时）
- **ensure_daemon**（三步，herdr 模式）：is_daemon_listening（2s 探测）
  → spawn_daemon_detached → wait_for_ready（READY_TIMEOUT 300s，
  50ms 轮询）
- **Windows 拉起走 WMI Win32_Process.Create**：Git Bash / 终端 job
  会在关闭时杀子进程，DETACHED_PROCESS + CREATE_BREAKAWAY 在 job
  禁 breakaway 时也死（实测：daemon 活得和 launcher 一样长）；
  WMI 服务宿主创建进程天然脱离任何 caller job。Unix 走
  setsid pre_exec
- **WMI spawn 不继承环境**：KNOW_PORT_DIR / RUST_LOG 必须显式
  作为 --port-dir/--log-level 参数回传（否则测试拉起的 daemon 写
  默认目录，caller 看测试目录——两个互相不可见的 daemon，smoke 实测）
- **单实例锁**：daemon.lock create_new 原子互斥，**在端口舞蹈与模型
  加载之前**取（老 probe-then-bind 在双模型加载 ~90s 窗口内竞态，
  出现过 60340/60505 双 daemon 互覆 port file）。锁目录 = port dir
  （不同 KNOW_PORT_DIR 即不同 daemon，测试隔离用）
- **陈旧锁接管**：读锁内 PID → is_pid_alive。Windows 用
  WaitForSingleObject(0)（OpenProcess 对僵尸进程也能开句柄，
  WAIT_OBJECT_0 = 已退出）；Unix kill(pid, 0)
- **懒启动**：daemon 不在启动时索引（绑定端口毫秒级完成）；
  embedder 在首个显式任务时加载

## 管理面协议（自研 JSON-per-line）

一行一个 JSON 请求 {"id","method","params"}，一行一个响应
{"id","result"} 或 {"id","error"}。方法面：status / stop / reindex /
manage_index / search。线程模型：sync socket + thread-per-connection
（低流量面，不上 tokio）。

判例：handle_admin 的 params 有 legacy 回退（顶层字段兜底）——
没有它时 params.get 静默 None，客户端等回复挂死。
这是自研协议不学 JSON-RPC 库的代价。

## stop 语义

flush store → 删 port file → 删 lock → 150ms 延迟自杀（让响应先写回）。
客户端 run_stop 轮询拒连确认（15s deadline）。

## know-cli 动词注册（main.rs + client.rs）

- know-mcp register：fs::copy 自身为 know-cli.exe（默认 exe 同目录；
  --install-dir 指定；--force 覆盖）
- **argv[0] 路由**：know_cli_invoked() 检查 exe stem == "know-cli"
  → 切换 KnowCliArgs 解析（动词与 MCP 工具一对一：get-status /
  search-content / read-file / build-index / manage-index），
  --json 信封 {"app":"know-cli","verb":...,"data":...}
- **DLL 随行**：跨目录注册时把 exe 旁的 zvec/CUDA DLL 一起复制
  （WMI 拉起 cwd=System32 的 daemon 死在 store open、caller 轮询
  300s 的实测坑）
- 注册后自检 know-cli --help，失败即回滚删除
- know-cli 的 read-file 无 roots 校验（operator 面 vs MCP 面的
  边界差异，有意为之）

## rdg-mcp 视角

- reader 是纯无状态 CLI，rdg-mcp 可能不需要 daemon——但 know-mcp
  证明了「桥薄 + daemon 持资源」与「桥直连做无状态操作」的混合模式
- rmcp 宏 + schemars doc comment 的工具定义风格是 Rust MCP 的
  最短路径；instructions 字段别浪费
- 若 rdg-mcp 未来做常驻（模型缓存/索引），daemon.lock 三件套
  （create_new + PID 判活 + WMI 拉起）有完整可抄实现
- admin.port 文件 + TCP loopback 比 named pipes 可靠（实测判例）
