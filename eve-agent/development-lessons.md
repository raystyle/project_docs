# eve agent 开发心得(eve-ccoe 实战 × eve.dev 官方体系对齐)

> 基线:eve-ccoe 仓 172 提交(自 herdr-ccoe ccoe_cli import 起)· 判例账 112 条 · 十五面子 agent 班底 · RSI 六相环。
> 结构对照 eve.dev/llms.txt 官方文档分类(Introduction/Core/Build/Integrate/Operate/Patterns),每域 = 官方面是什 × 我们踩出什。前置研究:[[eve-agent/research-eve-dev-workflow]] · [[eve-agent/research-eve-agent-live-run]]。

## 0. 文档使用纪律(llms.txt 自述即判例)
- **优先 `node_modules/eve/docs/`**(版本匹配);eve.dev 是 main 分支,可含未发布变更——两者不一致时以仓内为准。
- llms.txt 是选集索引入口(选最小相关集);`/llms-full.txt` 只在离线索引/大上下文用。

## 1. 项目结构(Project Structure)
- **目录即应用,`subagents/` 纯目录自动发现**:新增面 = 建目录,无注册表文件;每面五件套照抄样板面(keysmith)。这套约定比注册表模式少一个可漂移的同步点。
- 演进史:herdr-ccoe ccoe_cli import → 去 Bun 化(node>=22 纯标准项目)→ MCP SDK 1.x→2.x。迁移型提交要一次性收口(行尾归一单独一提交)。

## 2. 执行模型(Execution Model / Durability)
- **boot 期消息会掉**:eve dev 重启后立即派单,send 静默丢失——派单验收 = turn 计数>0 + 屏面回应,不信 working 状态面(working 是假面)。
- **argv 重放不带 env**:hc 常驻台复活按记录 argv 重放,env 不跟随发起会话 ⇒ env 注入必须钉在启动脚本岔口(eve-dev-env.mjs),不能依赖外层注入。

## 3. Default Harness(上下文/压缩)
- **指令面会腐烂**:三病灶 = 过拟合(日期/批次/计数写死)、历史轨迹(案叙事)、冗余(三处重复)。解法:单一真源文档(DOC-FORMAT.md)+ lint 门 + 定期瘦身(实测 −29.2% 行,骨架 17 项全保)。
- **指令约束→机械约束**:凡是能变成 lint/hook/工具闸的指令,都该变——指令会被压缩/漂移,闸不会。

## 4. 工具(Tools / Built-in Tools)
- **纯原生工具薄壳,零 MCP**(架构大裁定:decision-0022 的 MCP 联邦后来被反转)——hc_*/ccoe_* 全是 execFile 薄壳,不接 MCP 连接。教训:联邦的灵活不值得连接面的脆弱(版本摇摆/认证漂移都发生在 MCP 面,原生工具面零事故)。
- **只读内置工具是自进化的抓手**:lint_docs(markdownlint fail-closed)+ semantic_graph(依赖图)——agent 自检不依赖外部服务。
- **验证门判例**:①`npx tsc` 可落同名占位包打 not-the-tsc 仍 exit 0 ⇒ 验证必须仓内 bin + 必错样本自证;②测试计数只认运行值(`node --test` 的 ℹ tests 行),转述旧报数=假绿。

## 5. Subagents(十五面)
- **根 = orchestrator(DAG 构建+循环驱动),只持通信/决策/验证面工具;子面干活**。不要往根上加业务工具——根的上下文是稀缺资源。
- **黑板是跨面状态真源**(arch-card-0009):五动作工具 + turn 开始 pull 的 hook + 面指令,三件套缺一不可;写入门 G1-G6 闸(前缀/状态词/凭据形态/单写者/双闸 clear/保留)。十五面全挂全量工具(非只读变体)。
- **子面通道纪律**:子 agent 用框架 bash+ssh,禁 hc 工具——hc 是会话编排面,子面用了会撞解析/树形问题。
- 命名人格化(verifier/observer/researcher…)+ git mv 改名要 93 处引用同步、四向差集验收。

## 6. Connections 与凭据(Connections / Security Model)
- **连接用代码声明**(`connections/*.ts` 的 defineMcpClientConnection),不用插件/配置面——配置面会版本摇摆(实测 pin 0.3.x↔0.4.x 摇摆),代码面吃版本钉死。
- **凭据单点取数**:gateway-bearer.ts 一个函数,bearer 缺位即抛错不发空头(静默发空 = 最难排查的 401)。
- **启动链硬门**:render --check(缺键硬失败非零退出拦在启动前)→ render --write(0600 原子)→ exec。绝不静默空跑。
- **派生键要声明 derived_from**:Basic b64(email:password) 形在 root 轮换后必须重派生,不声明 = 静默漂移(401 而「文件看着对」)。
- **遥测认证降序**:root 派生优先、弃用整头形只兜底——弃用态占首选位=倒挂,轮换后旧头压住新 root,遥测一路 401 而 root 面其实健康。

## 7. Instrumentation(遥测)
- **零依赖手搓 OTLP JSON**(不引 @opentelemetry 保 bundle 小);instrumentation 在依赖图上,import 重库会拖原生链进 bundle(实测构建红)。
- **分流判例**:OTLP logs 缺 `stream-name` header 恒落 default 流;query param 与 resource attr 均无效,唯 header 有效(oo v1.2.0 实测)。
- **外泄面实测**:eve 1.9 对声明不收 inputs/outputs 的 OTel 目的地仍导出 `ai.prompt.messages` ⇒ `recordInputs/Outputs:false` **不构成参数外泄防护**,防护必须做在导出侧;`{emit:false}` = 整文件 drop(handler 也不跑),不是只关内容。
- 判读:status_ms 是切换戳不是心跳;导出链自身抖动(ECONNRESET/drain)要与被观测面故障分开判。

## 8. RSI 自进化(官方无此层,我们独有)
- **六相环**:故障 → 判例 → 工具 → 结构修正 → 自省消化历史 → 下一圈;每圈产物(判例/卡/度量)是下圈输入。
- **自修改纪律**:单根因才动手(复现≥2,单目击是噪声);改前 git 基线;改后三重验证门(typecheck+测试基线+活体验证);敏感写(清卷/删数据/金库级)先报 owner。
- **热重载有代价**:hook 改动打掉在飞 turn——挑收口窗口动。
- **判例账是最高价值资产**:112 条,每条 = 症状/根因/判据/反例;配台账(轻量工作记录)分层——判例进账要「反例也如实记」。

## 9. Evals
- 判定层序:evals 绑定与 verdict 层序(decision-0030);验收计数与实际不符按实际值收、不为凑数补第三处(#111);执行面停手上报属正确处置。

## 10. 运维工作流(Operate)
- dev 形:`npm run dev`(经 eve-dev-env.mjs 门);TUI 与 herdr 窗口树集成(状态 label 路线,decision-0025)。
- 遥测面(openobserve)+ otel_query 工具 = agent 看自己的运行数据,RSI 量化(loop AB)的取数面。
- 部署差异注意:Windows 机器路径 D:\ 形(/d/... 会拼错);`hc run` 位置参数是程序名,复合命令走 `bash -lc`。

## 一句话总纲
**把 agent 当生产系统养:文档有单一真源、变更有判例账、验证有机械门、凭据有管道、上下文定期瘦身——eve 框架给的是骨架,耐久性来自这些纪律层。**

关联:[[herdr-ccoe/reference/case-ledger]] · [[herdr-ccoe/decisions/decision-0022]] · [[rsi-loop-first-principles 相关记忆]] · [[ai-ccoe/reference/standard-alignment]]。
