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



## 双 bug 破案记录(2026-12-06 晚,余账清偿轮)

herdr-mcp 在三台 LAN 机**从未真正可用**——入口在,但物化库从未落位。链路是两笔连锁 bug,同轮修对(config 0.7.3/0.7.4):

### Bug 1:入口 glob 字母序(config 0.7.3 修)

- **症状**:本机 pin 已 0.8.2,握手 stderr 旧 unused 警告复现——入口派发的是 0.8.0 旧脚本
- **根因**:入口 glob `"$HOME/.claude/plugins/cache/harness-plugins/herdr"/*/` 按字母序展开,`0.8.0/` 永先于 `0.8.2/` 命中——升版后入口永远派旧版
- **修法**:三序:①`HERDR_MCP_PLUGIN_ROOT` env(开发态)②`installed_plugins.json` 的 `installPath`(CC pin = 真相源;Windows 反斜杠形,统一正斜杠)③cache 目录版本倒序兜底(`sort -rV`,pin 缺失/jq 缺席时)
- **判例**:多版本 cache 目录的入口寻址,**pin 才是真相源,glob 序不可信**

### Bug 2:纯缓存机 setup 死于物化段(config 0.7.4 修)

- **症状**:三 LAN 机 `setup exit=1`,herdr-mcp 入口行从未输出;入口文件存在但手动物化的(0.7.1 时代)
- **根因**:`set -e` 下 `cur_ver` 从缺失的 `crates/harness-call/Cargo.toml` 抽取,`awk` 空匹配退出码非零直接杀脚本——0.7.2 的二进制降级修只盖了二进制面,没盖源码面;入口物化段在 §7 之后,全被带崩
- **第二层**:LAN 是插件缓存形(无 crates/),即使 §7 活着也走"物化段跳过"——**marketplace 克隆 `~/.claude/plugins/marketplaces/harness-plugins/` 自带 crates/ 全量源**,寻址三序:仓内 > marketplace 克隆 > 跳过
- **修法**:①源码缺位守卫(crate_dir 无 Cargo.toml 时 cur_ver 置空,不杀脚本)②marketplace 克隆兜底(缓存机零网络就地物化)
- **判例**:**降级修必须覆盖所有缺位形态**(二进制缺位修了,源码缺位没修=半修);**marketplace 克隆就是完整仓**——缓存机物化不要手拷源码,从克隆就地取

### 终态验证(三机+本机全通)

| 机器 | herdr | config | 入口握手 | stderr |
|---|---|---|---|---|
| 本机 win | 0.8.2 | 0.7.4 | ✓ | 0 警告 |
| lan-linux | 0.8.2 | 0.7.4 | ✓ | 0 警告 |
| lan-pve(ray) | 0.8.2 | 0.7.4 | ✓ | 0 警告 |
| lan-mac | 0.8.2 | 0.7.4 | ✓(装完 rust-script 后) | 0 警告 |

lan-mac 首验失败暴露第三笔:rust-script 未装(cargo install rust-script --locked,22s 装完即通)——setup 检测段早有点名,属装机账不是 bug。

同轮顺手清偿:herdr_mcp.rs 末尾 868-853 死代码块(return_resp 宏重复定义,herdr 0.8.2 删,编译警告清零)。



## 追记:events 直译裁定(2026-12-07,CC 消费面研究)

- **CC 对 server notification 零 events 支持**:`tools/list_changed` 是唯一有实证消费的 spec 内建通知(直连收到重拉 tools/list,#108596),但只刷内部工具表不进模型上下文,且大面积不稳(deferred 索引不刷 #66084、hosted connector 忽略 #108596、懒重连忽略 #108287)。进模型上下文的唯一通道是 Anthropic 私有 channels(research preview,破损 #97173/#44380/#99658)。events 扩展(SEP-3415)CC 零支持:#112602 是 open feature request,client-matrix 无 CC 条目。
- **裁定:events 直译保持 queued,勿动手**——协议面不成立(push 要求 client 先发 events/stream 请求+capabilities 声明,CC 都没有;server 主动推既无消费面又违 spec,还可能触发 CC 脆弱的乱序通知解析 #102831)。v1 hc_events 窗口收集形保持。
- **重评估触发**:#112602 completed / channels 转正且支持 2026-07-28 revision / client-matrix 宣告——任一出现才有真实推送消费面。



## 追记:ext-skills 消费面 gated 判定(2026-12-07,CC 2.1.337 实勘)

- CC 337 已支持 MCP skills 扩展(server:skill 形式,SEP-2640),但 **gateway 认证模式(ANTHROPIC_BASE_URL+AUTH_TOKEN)下不加载**——bug #113782(2.1.335 报告 open);全舰队走 overcast 网关全命中,`/skills` 无 herdr-mcp 条目实证
- 相关坑 #112932:插件 native skills + 自家 MCP server 同 skills 会**重复列出**(cloudflare 同构案例)
- **裁定**:herdr 插件 native 注册(chat/ops/dev)继续是唯一工作面不裁(gateway bug 下 MCP 面加载不了,裁 = 技能全消失);ext-skills 面保留 gated——**触发条件 = CC 修 #113782 且 #112932 净**,升级 CC 时查 changelog 这两条



## 追记:gateway skills 限制官方定性(t79 回执,2026-12-07)

- **归属定案**:CC 客户端侧限制,网关无关——官方文档(code.claude.com/docs/en/mcp "MCP skill availability")定性:MCP server skills 需 **claude.ai 直连**(拉组织 policy/feature-flag);ANTHROPIC_BASE_URL+AUTH_TOKEN / apiKeyHelper / `claude -p` 明确列为不支持形;网关透传什么都救不了
- **过渡道**(网关会话可用的 skills 投递形):本地 skill(`~/.claude/skills` 或 `.claude/skills` 的 SKILL.md)不走 skills/list,网关会话照常可用——要给网关舰队投递技能时走本地注册,不走 MCP ext-skills
- herdr 插件维持:native 注册(插件 skills/ = 本地注册形)是唯一工作面;ext-skills 面保留 gated(触发 = CC 官方支持 gateway 模式,查 changelog/#113782)
