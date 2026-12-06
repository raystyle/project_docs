---
project: harness-plugins
tags: [pitfalls, herdr-mcp, run-57, mcp-bridge]
---
# herdr-mcp 工具桥坑清单(run #57 pitfalls)

来源:t79 vault 研究笔记(research-hc-as-mcp)+ rmcp 预研 + 本会话 hc connect 实勘(OpenRPC 36 方法全清单)+ ext-skills spec。

## 契约实勘(2026-12-06)

- hc connect = **无帧行 JSON-RPC**(直接发一行 JSON 得一行结果——rpc.discover 73KB 单行返回实证;"framed" 是 attach 专属:terminal.attach 返回 channel 后的**二进制帧流**,与 MCP stdio 行协议不同层)
- 36 方法全清单:hello/server.*/terminal.{run,templates.list,list,get,kill,rm,keep,label,read,attach,send,wait,keys,interrupt,put,put_begin,put_chunk,put_finish,put_abort}/machine.{exec,add,list,connect,rename,rm}/file.{read,write,edit}/doc.{get,set}/events.subscribe/rpc.discover
- 关键参数形:terminal.run{argv,caller,cwd,name,parent,labels,keep,timeout,...}/terminal.read{terminal,lines}/terminal.wait{terminal,children,output,timeout}/machine.exec{argv,on,timeout}
- t79 终案:道 B(Rust 完整薄层)/~12 工具默认只读+写面 per-project/tools/list 走 rpc.discover 动态生成/归属 herdr 插件自持 .mcp.json

## 坑清单

1. **attach 是帧协议不是行协议**:terminal.attach 后 channel 是二进制帧流(首 paint 帧+RESIZE/FOCUS 控制)——MCP 侧映射 = 不做 attach 活流工具进 12 面(差异化能力做资源/通知面,v2);12 工具全部走**请求-响应方法**(run/ls/read/send/wait/kill/exec/file_*/machine_list/events)
2. **rpc.discover 动态生成 tools/list**:启动时 hc connect 子进程拉 discover → OpenRPC methods → MCP tools schema(参数直映射,免疫 schema 漂移,t79 判例)——**但白名单过滤先行**(12 面而非 36 方法全暴露;写面 send/run/kill 按 per-project enable 门)
3. **子进程生命周期**:hc connect 是**长驻子进程**(每请求复用同一连接)——MCP server 生命周期 = hc connect 生命周期;断线重连(子进程死了重建,请求失败透传 MCP error 不 panic);stdin/stdout 独占(MCP stdio 与 hc connect stdio 两对管道,别混)
4. **行缓冲坑(Windows)**:hc connect 子进程 stdout 逐行读(BufRead::lines 已对);73KB 单行响应实测 OK
5. **caller 参数语义**:hc 多方法带 caller(身份链)——桥透传固定 caller="herdr-mcp" 或透传 MCP client 信息;默认固定值,不猜
6. **只读面白名单(v1)**:hc_ls(terminal.list)/hc_get(terminal.get)/hc_read(terminal.read)/hc_wait(terminal.wait)/hc_machine_list(machine.list)/hc_file_read(file.read)/hc_events(events.subscribe 推→轮询形)/hc_schema(rpc.discover 透传)≈8 只读;写面(hc_send/hc_run/hc_kill/machine.exec)per-project env 门(HERDR_MCP_WRITE=1)
7. **MCP 版本协商**:initialize 回协议版本——rmcp 预研判定的最小手写栈(serde_json + 行循环,无 tokio):协议版本字符串直透 client 请求值;notifications/initialized 静默吃
8. **ext-skills 面(第 13 项)**:ops/chat 以 skill:// 资源暴露——skills/list 从插件 skills/ 目录枚举(SKILL.md frontmatter 解析);digest 按 SEP-2640(sha256);directoryRead 遍历 references/
9. **工具名前缀**:MCP 工具名 = hc_* 直名(不叫 herdr_mcp_run 长前缀;server 名已是 herdr-mcp,工具名内不重复域)
10. **超时语义**:hc wait timeout(秒)→ MCP 调用超时透传;桥层不加自己的超时(透传原则)

## 验收形态

- `claude mcp list` ✔ + tools/list 出 ~12 工具(动态生成自 rpc.discover)
- hc_ls/hc_read 实弹:列出本机 terminals + 读 t79 屏
- 写面未 enable 时 send/run 返回 MCP error(per-project 门)
- ext-skills:skills/list 出 ops/chat;resources/read skill://chat/SKILL.md 返回正文
- hc connect 子进程死亡后下一请求自动重连成功



## run #59 增补:Tasks 最小面设计(方向 2 手写)

**架构约束**:`HcConn.call()` 是 `&mut self`(独占 stdin+id 计数器)——task 线程与主循环不能共享一个 conn。方案:**task 线程 spawn 自己的 HcConn**(per-task 连接;hc connect 是廉价子进程,每任务一连接比共享 Mutex<conn> 稳:锁会让主循环被慢任务阻塞,又回到阻塞问题)。

1. 任务表:`Arc<Mutex<HashMap<String, TaskEntry>>>`;TaskEntry {status: working/completed/failed/cancelled, result, created: Instant, ttl}
2. tools/call 拦截:hc_wait/hc_run(或参数 task=true 显式)→ spawn 线程(自建 HcConn,跑完回写表)→ 即回 CreateTaskResult {taskId, status: working, pollInterval}
3. 三个新方法:tasks/get(查表,TTL 过期标 failed)/tasks/update(inputResponses:v1 存 pending 回表,wait 型任务用不上,接口在)/tasks/cancel(标记 cancelled;hc_kill 对应 terminal 侧真停——v1 只标表不杀 hc 任务,文档披露)
4. 协议版本协商:initialize 回 capabilities 加 tasks 声明;`_meta.progressToken` 的请求才升级 task 形(SEP 判例:非 task 客户端不受影响)
5. 长任务 span 遥测:spawn 时一个,终态回写时补 ok/err(两段 span)
6. 线程池:不自建(每任务一线程是 hc 的天然形;量小——herdr 交互频率是人级)
