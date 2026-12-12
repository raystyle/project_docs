# ccoe-agent 开发记录(需求+过程,持续更新)

> 本笔记=ccoe-agent 项目在 vault `ccoe-agent/` 目录下的开发日志;代码面日志走 git 提交链,需求裁定走本页。仓:/Users/ray/repos/ai-ccoe/ccoe-agent。
> 迁移注:初版误落 ai-ccoe/reference/,2026-12-09 迁至本目录(项目一目录,与 eve-agent/ 同形)。

## 00. 项目定位(2026-12-09 owner 定)

- **形态**:从零重写的全新 agent 仓,吃透 eve-ccoe 119 条判例,day one 干净
- **开发方式**:底座起步,owner **逐个加工具和子 agent**(增量长出,不预设全貌)
- **工具层**:原生 defineTool 薄壳,纯 Node,零 MCP(decision-0022 反转直接继承)
- **领域**:通用执行底座起步,方向由后续工具/子 agent 长出来定

## 01. Day-one 需求裁定记录

| # | 需求(owner 原话/裁定) | 落地 |
| --- | --- | --- |
| 1 | 「起一个新目录 /Users/ray/repos/ai-ccoe/ccoe-agent 按 eve agent 标准项目开始开发」 | 仓已建,骨架 7 文件 |
| 2 | 「bash 读文件 写文件 工具」 | 内置六件自带(见 3),无需显式文件 |
| 3 | 「初始都开 bash/read/write/edit/glob/grep」 | defaultTools 默认全开,**tools/ 零声明**;想定制哪枚再建同名壳文件覆盖,按需逐枚升级 |
| 4 | 「我要真 bash 啊」 | agent/sandbox.ts=HostSandbox(真机直跑,非 just-bash 虚拟 FS);凭据自剥名单(OVERCAST/ANTHROPIC 系) |
| 5 | 「不要开子窗口」 | herdr 工作区=主窗格直跑 eve TUI(eve-ccoe 同形),配方已固化 [[ai-ccoe/reference/herdr-workspace-ops]] |

## 02. 骨架终态(day-one)

```
ccoe-agent/
├── package.json    # eve ^1.9.0 / ai ^7.0.172 / zod 4.6.7 / openai-compatible ^3.0.100 / tsc 7.0.2;engines node 26.x
├── tsconfig.json   # 对齐 eve-ccoe 形(ES2022/bundler/noEmit)
├── AGENTS.md       # 仓红线十条(继承 119 判例)+内置 bash 边界+结构约定
└── agent/
    ├── instructions.md   # 根指令:定位/边界/纪律(验证只认运行值/零值投影/回报格式)
    ├── agent.ts          # overcast 网关形(ds-cx-flash, 1M ctx)
    ├── sandbox.ts        # HostSandbox(真 bash),cwd=仓根,凭据自剥
    └── subagents/worker/ # 样例子 agent(description+instructions 两件)
```

## 03. 实施过程实录(2026-12-09 晚)

1. 探索代理读 eve 框架文档(node_modules/eve/docs)实证最小骨架:唯一必须文件=instructions.md;agent.ts 可选;工具 defineTool 文件名即名;子 agent=目录+agent.ts(description 必填);裸启动 eve dev 默认 2000 口
2. 版本对齐从 eve-ccoe 实取(不猜):eve ^1.9.0 系(node_modules 实装 v1.10.0)/zod 4.6.7 精确版
3. **踩坑三枚(已修)**:①@types/node 缺失→补 devDependencies;②HostSandbox 形状——`new HostSandbox({...})` 不对,正形=`HostSandbox.environment({...})` + `defineSandbox(() => environment.open())`(从 eve-ccoe 实仓抄);③消息端点不是 /eve/v1/messages,正形=POST /eve/v1/session 建会话带首消息+GET stream 收 NDJSON
4. typecheck 绿;npm run dev 起服(`ready at http://127.0.0.1:2000`);首条会话已建(uname 验证消息投递 ok:true+sessionId 返回)
5. herdr 工作区窗口就位:lan-win GUI 侧栏「ccoe-agent」空间(绑 lan-mac+folder),主窗格 t5b 直跑 eve TUI(`☰eve v1.10.0 · ccoe-agent`)

## 04. 内置 bash 边界(实测,写入 AGENTS.md)

默认 120s 超时(到点自动晋升后台任务,/tmp/.eve/jobs/,上限 30 分钟);输出每流末 2000 行/50KB;单行 2000 字符截断。长任务靠内置晋升,不自己包 timeout。

## 05. 待办(下一窗口)

- [ ] 活体验收全链:窗口里发消息→bash 真机执行→回应
- [ ] git init + 首提交
- [ ] owner 逐个加工具/子 agent(增量路线,每加一枚配单测)
- [ ] 横切面按需后置:黑板/判例账/遥测/env 门——owner 要时逐个加



---

## 06. 需求 R1:内置工具全集成 + 真 bash(2026-12-09 记,当日已落地+完成限制研究)

**owner 原话**:「eve的初始工具都要集成,然后需要真bash,研究真bash工具的限制和坑」。

### R1.1 初始工具全集成

- 落地:**defaultTools 不动**(框架默认全开),`agent/tools/` 零声明。集成面=eve v1.10.0 内置组:bash / read_file / write_file / edit_file / glob / grep。
- 升级路径:想定制哪枚,再建 `agent/tools/<同名>.ts` 壳文件(存在即覆盖);模板:
  `import { bash } from "eve/tools/bash"; export default defineTool({ ...bash, description: "...", async execute(i, ctx){ return bash.execute(i, ctx); } })`
- 事实核对:六枚都是框架 subpath exports 实证在位(`./tools/bash|read_file|write_file|edit_file|glob|grep`)。

### R1.2 真 bash(已落地)

- **默认 sandbox 是 just-bash:JavaScript 假 shell + 内存虚拟 FS**——`ls` 真目录/`cat` 真文件/`npm install` 全落空,工具看似响应实为假结果;文档定位=演示/教学。
- 真机形= `agent/sandbox.ts` 显式 HostSandbox:正形(实测,与 `new HostSandbox({...})` 的错误写法不同):
  ```ts
  export const environment = HostSandbox.environment({
    cwd: <仓根绝对路径>,      // dev 进程 cwd 不定,显式钉死
    inheritEnv: true,          // 剥离=精确名单匹配,非正则
    loginShell: false,         // 防 /etc/profile 重置 PATH、banner 混入 stdout
    env: { 凭据键: undefined }, // 自有凭据自剥(名单外凭据原样继承!)
  });
  export default defineSandbox(() => environment.open());
  ```
- 装载面=**启动期定型**:sandbox.ts 改动需重启 eve(热重载不生效)。

### R1.3 真 bash 限制与坑(研究结论,框架文档+实测)

**限制(边界)**:
| 维度 | 值 | 细节 |
| --- | --- | --- |
| 超时 | **120s 默认=上限**(显式传更高也被钳到 120) | 到期 exit 124 带部分输出;**不传或超 120 的命令 120s 后自动晋升后台任务**(自有进程组,`/tmp/.eve/jobs/`,上限 30 分钟,可 cancel),完成后以 `<task_result>` 回投本轮 |
| 输出 | 每流末 **2000 行 / 50KB**(stdout/stderr 各自) | 单行 >2000 字符:保头截尾加 `[truncated]`;被截流首行给 jobs 文件指引 |
| 退出码 | 非零=error result,尾行 `[exit code: N]` | — |
| 等待语义 | bash 等待期到达的消息在返回后才进模型 | — |
| 后台任务文件 | 存活至 sandbox 停止 | just-bash 无后台(直接掐) |

**坑(实测/文档判读)**:
1. **不写 sandbox.ts 就是假 bash**——最大坑;症状=命令"成功"但结果全空/文件不存在,不是报错,静默假绿。
2. **inheritEnv 剥离是精确名单**(框架 `DEFAULT_STRIPPED_ENV_KEYS` Set + `EVE_DEV_` 前缀),**名单外凭据形变量原样传子进程**——自有凭据必须 env 自剥,且 `undefined=delete` 语义。
3. **cwd 不钉死就漂**:dev 进程 cwd 实测在仓内子层,不显式 `pwd` 落点会骗人;目录必须已存在(open 时校验)。
4. **loginShell:true 会双重坑**:`/etc/profile` 重置 PATH + 启动 banner 混进 stdout 污染输出解析。
5. **超时意识**:长任务(构建/测试)不自己包 timeout——内置晋升就是 `run_in_background` 的 agent 版;显式包 120+ 会被钳制并同样晋升。
6. **wrapper 展开序**:`...bash` 展开保留 timeout/toModelOutput;自带 execute 时要么转发 `bash.execute`、要么从 schema 里去掉 timeout,混用会破后台晋升(turn 内可能返回内部 task handoff 而非普通对象)。
7. **消息端点坑**(外围,配套记录):POST `/eve/v1/session`(建会话带首消息)→ GET `/eve/v1/session/:id/stream` NDJSON;`/eve/v1/messages` 不存在。

**引用**:framework docs `concepts/built-in-tools.md`(bash 节)+ `concepts/security-model.md`(just-bash/host 边界)+ `sandbox/host`;实仓对拍 eve-ccoe `agent/sandbox.ts`。



### R1.4 活体验收证据(2026-12-09 夜,eve 自测自报)

**测试方式**:lan-win 主窗格 t5b(eve TUI)发消息,agent 用真 bash 逐条执行回报。

**① 凭据自剥(核心目标)——生效**:

| 项 | 实测 | 判定 |
| --- | --- | --- |
| ANTHROPIC_API_KEY / ANTHROPIC_AUTH_TOKEN | **0** | ✅ sandbox.ts 自剥名单起作用 |
| OVERCAST_API_KEY | 0 | ✅ |
| AWS 凭据 | 0 | ✅ |
| ANTHROPIC_MODEL/BASE_URL/DEFAULT_*_MODEL | 4(配置面非凭据) | ⚪ 无害,来自启动 shell 继承 |
| SOPS_AGE_KEY_FILE | 1(路径变量) | ⚪ |

**② 能力面 5/5**:node(npm homebrew)/git/curl/sqlite3 全真机;SHELL=/bin/zsh,Darwin arm64。

**③ 行为面**:回报遵守 instructions.md 三段形(做了什么/证据/下一步建议)。

**实测新发现两条**(补进坑账):
1. **grep 口径陷阱**:测「凭据自剥」用 `grep -c ANTHROPIC` 期望 0 是口径错(ANTHROPIC_MODEL 等配置面会误报);正判据=`grep -cE 'API_KEY|TOKEN|SECRET'`——**eave 自己发现并纠正了发单口径**。
2. **继承面真相活体例**:ANTHROPIC_MODEL 等来自启动 shell(t5b 主窗格的 zsh env 注入 dev 进程)——研究坑 #2(「inheritEnv 继承=dev 进程 env,非白名单」)的实证;后续若要纯白名单环境,须在 dev 启动链收窄,属敏感改动。



---

## 2026-12-10 R7:金库架构三支柱(owner 裁定+ADR-0004)

owner 裁定「金库是 age sops 和 Vault 结合」,附通用参考方案两段(SOPS+Age/Docker Vault/Tailscale 主方案+age 私钥场景化建议)。处理:

1. **sops-age 先例研究**(research/sops-age-precedent):库源码级验证,粘贴内容基本准确;发现 MAC 不校验(issue #1)/SSH 私钥自动转换/9 星小库三坑。**修正错判**:早前写「暂不引入」——实际 ccoe_cli 四文件(vault/lan/device/grant)import decryptSops 已在生产热路径(decision-0006 读取形),研究笔记已修
2. **ADR-0004 落盘**(adr/adr-0004-vault-three-pillars):三支柱=age(身份)/SOPS(真源)/Vault(分发副本);与 decision-0032 宪法层逐字同构,正式接收。**依赖链单向铁律**:Vault unseal 分片入金库,age 私钥永不入 Vault(反向=自举循环)。对参考方案六处偏离(主从反转/不用 dev-mode/不引 Transit/私钥不入 KV/不备份进 Vault/本地 keys.txt 唯一照抄)
3. **ccoe-agent 落点四条**:金库门走分发链消费端(不自解 SOPS)/sandbox 剥离面维持/进程内解密复用 sops-age(显式 secretKey,防 SSH 自动发现卷私钥面)/MAC 缺口只认官方 CLI 完整性

余:无。ADR-0004 是接收性裁定,零代码动;未来金库门实现时按 ADR 落点执行。

## 2026-12-10 巡检归档指针(遥测自省窗 `06:52:55Z`→`07:07:55Z`)

本轮 watchman 巡检结论已单独成页:[[ccoe-agent/patrol-2026-12-10T0652Z-telemetry-introspect]](org定案`cc_telemetry` / P1 停写挂账 / P2 主 agent 面结构性不可见 / P3 窗外历史错误面不派单 / P4 工具面已进修复)。

- **口径定调(后续每轮沿用)**:复验只认「新样本到账/锚推进」,不认「窗口 0 行」;「空 ≠ 干净」。
- **待办(不属于本页)**:①`patrol_window.logs[]` 补 `lastTs`/`staleMin`(根本人改代码);②连接描述 `ccoe_agent`→`cc_telemetry` 收尾;③`agent/subagents/watchman/instructions.md` 与根指令里的 `ccoe_agent org` 口径待落盘(本岗沙箱无仓访问,见巡检页 §四-3)。
- **台账记数**:轮次级逐腿锚仍以 [[herdr-ccoe/tracking/telemetry-inventory]] §2.1.1 为真源,本页不另建数。

## 2026-12-10 R8:Pier token 跨机金库同步战役(结构性缺口 + 三条判例)

**问题**:token 落在 **lan-win**(`ccoe secrets set`,local scope),而 eve 运行面在 **mac**;mac 侧金库缺该键 ⇒ **跨机取一个键,存量工具里无解**。

**缺口(结构,非本次 bug)**:金库是**每机一份 local scope**,彼此不同步。`vault_sync` 只有**单向「本机 SOPS 金库 → Vault KV 副本」**(`apply=false` 实测 `source=43 / drift: 4 create, 39 unchanged`,报的是本机键往 KV 补),**没有「远端机 → 本机 SOPS」的拉取面**。
> 该 43 / 4 create 与 [[ccoe-agent/adr/adr-0005-keeper-subagent]] 「vault_sync 活体:43 键 diff 对拍(4 create:ssh_fleet/ssh_lan 四件)」**吻合** ⇒ 既有已知漂移,不是本次新增;同一现象不记两件事。

**落库件(可复用)**:`scripts/vault-import-stdin.ts` —— stdin 单行 → `saveVaultEntries` 写**本机 SOPS**;零临时文件、零 argv 传值、只回 `OK <key> <- NN chars`;`--dry-run` 只报长度不写盘;短于 4 字符或含空白拒收。

```bash
<远端读取命令> | npx tsx scripts/vault-import-stdin.ts --key <keyname>
```

**三条判例已入账**([[herdr-ccoe/reference/case-ledger]]):

- **#126** `tool/hc_run_has_no_env_flag_argv_eats_it` —— `hc run 0.1.23` 无 `--env`,写了就 `spawn_failed: cannot start "--env"`;正解 `/usr/bin/env` 在**程序位之后**传(`hc exec` 有 `--env`,是另一条命令)。
- **#127** `cred/vault_entry_station_needs_env_tty_and_tsx` —— 录入台三件套:env + TTY + `npx tsx`(不能用 `node --experimental-strip-types`)。
- **补记(#95)** `.ts` 冷载 / `.md` 热载 —— 同仓两种生效面;改 `.ts` 必须重启 dev。

**在役未生效修复(派单时必看)**：`vault_set` 的 `/usr/bin/env` 形态**已入库但需 dev 重启才活**;重启前**勿派 `vault_set` 浮层**(owner 面前不会有窗口)。证据链:dev 进程 12:44:52 启动、commit b9f049a 12:46:37 落地、此后三轮仍发旧 argv、仓内无含旧形态的构建产物。

**backlog(待 owner 批)**：①agent 工具面补 `vault_import`(输入=远端机+键名,远端解密→本机进程内 sops 重加密,agent 只收 chars 回执),让 custodian 可自主调用;②`saveVaultEntries` 多收件人折叠风险待验(#118);③dev 重启后复验 `vault_set` 浮层与 `vault_import` 真链路。

**档案面**:[[ccoe-agent/adr/adr-0011-cross-machine-vault-import]](结构裁定 + backlog / status=**proposed**）· [[ccoe-agent/research/pier-vault-index]](Pier API 环境事实 + vault/pier 索引交叉引用)。

## 2026-12-10 R8 补记:纠错 + 三件事实(commander 亲核)

### 一、纠错:mac 金库不是「单收件人」,是 **3 枚收件人 + 写冻结**

- 实测形：`grep -o 'age1[a-z0-9]*' ~/.ccoe/vault.yaml | sort -u | wc -l` → **3**(`age1ezhu3…` / `age1kxhhr…` / `age1wsgck…`,只记前缀);`grep -c 'ENC\['` → **92**。
- 上一版 R8 / ADR-0011 §5.1 的「单收件人=现役事实」**作废**:那一读数来自 `vault_status` 的**单行回显**(只报一枚),不是库的真集合。
- 写面:`agent/lib/vault-core.ts:287` 硬编码单 `--age`;`saveVaultEntries` 见 `countSopsAgeRecipients>1` 抛 `VaultMultiRecipientWriteBlocked` ⇒ **mac 金库当前整体写冻结**(任何键都写不进去;fail-closed,盘面零改动)。**不是本次引入**,是既有结构态。
- 活体:`vault-import-stdin.ts` `--dry-run` → `DRY pier_api_token <- 48 chars`;真写被闸拒,原文「拒写:…sops 元数据含 3 枚 age recipients…会把 3 枚塌回 1 枚且不报错(盘面未改)」。
- 档案落点:ADR-0011 §5.1 事实 / §5.2 后果 / §八 修订沿革已改;判例 **#128**(单行回显≠收件人集合)、**#129**(fail-closed 闸是承重件)已入账。

### 二、`pier_api_token` 判死

五条证据(api_tokens count=0 / 面板 TOTP+session / 家族前缀 `pier_npm_` / 带与不带 token 同 401 / 备份里无此键)已归档于 [[ccoe-agent/research/pier-vault-index]] §3.3。**处置:先定用途再重发;重发同批轮换。**

### 三、lan-win `ccoe` CLI 残缺

`get` = `Unknown command get`;`list` / `decrypt` = `NOT_IMPLEMENTED`;npm shim `ccoe.cmd` 指向已不存在的 `D:\repos\herdr-ccoe\cli\dist\cli.js`(仓已改名 `ccoe_cli`),能跑的是 `ccoe_cli\dist\ccoe.exe` ⇒ **该机金库读取面只剩 `sops -d --extract` 直读**。待修两项已入索引页 §六。

### 四、纪律事故(如实记,不美化)

- **事实**:operator 试鉴权头名矩阵时,调试标签把 `pier_api_token` 的**前 11 字符**带进了工具输出记录。范围:仅本会话 transcript;**未落任何文件、未进远端日志**;值本体未出。
- **定性**:属 #72「值不进输出面」族 —— **调试标签 / 矩阵行标签也是输出面**;按事故记,不按「无影响」消掉。
- **处置**:该 token 已判死,暴露面有限,但**重发新 token 时一并轮换**;不拿「已死」当免轮换理由。
- **结构性缺口(须记)**:调试标签是「随手拼出来的诊断串」,当前没有机械闸罩住它 ⇒ 属于可进注入面的候选(接 #93:账里有、注入面没有 = 对下一次行动零作用)。

## 2026-12-10 R8 二次勘误:令牌判死结论撤回(owner 亲定)

- **撤回**:上一节「二、`pier_api_token` 判死」**整段作废**。该令牌是**联邦对等令牌,有效**。
- **头形**:`X-Pier-Peer-Token: <token>`;同一枚值带 `Authorization: Bearer` **永远 401**,带对头则 `GET stacks / projects / servers / domains` 全 **200**。⇒ 早先「13 种头名 × 2 端点全 401」是**假全覆盖**:漏了**产品自定义头族**。
- **台账**:`api_tokens` count=0 只说明 **npm / CI / 外部集成**那条通道(`pier_npm_` 前缀)无记录;联邦对等令牌走 **`peer_grants` 一线**,两表互不代表。
- **权限档**:`pier_api_token` = **管理员等效**(泄漏面最高档)⇒ 只从金库取、只经 env / 内存传、不进 argv / 日志 / 输出面。
- **位置**:值在 **lan-win 金库**;**mac 侧缺位**,且 mac 金库写冻结(3 枚 recipients)⇒ **跨机搬运仍阻塞**,前置 = 多 recipient 写入器。
- **判例**:#130(自定义头族)· #131(一次性显示窗口:落点先于生成)· #132(台账不等于另一条通道)。
- **纪律**:今天同一个东西错了两次,同源 —— **都是「取错面」**:第一次取回显面当集合,第二次取错表当通道。行动面口径:**判「没有 / 无效」之前,先答「我查的是哪张表、哪个面,它管的是哪条通道」**。

- **战役收官报告已落档**:[[ccoe-agent/day-2026-12-10-r8-pier-api-closeout]](七节 + 待验清单);快照 `agent/memory/pier-api/pier-map-metadata-2026-12-10.json`(**3010 B** / sha256 `8a1d7538…92dad` / 权限 600),报告只引路径 + sha256 + 字段摘要,不抄内容。
- **新资产**:`pier_api` 工具(`agent/lib/pier-core.ts` + `agent/lib/pier-core.test.ts` + `agent/subagents/operator/tools/pier_api.ts`)**已建,待 dev 重启生效**;同批待重启:`vault_set` 的 `/usr/bin/env` 修复。

## 2026-12-10 O5:OpenWrt 网关主机接入归档收尾(ADR-0012)

**本单性质**:纯归档面(curator)。仓内件按 commander 派单口径为源,本面**无仓访问、未复跑**;凡未取一律标「本面未取」。

**落了什么**

| 面 | 件 | 备注 |
| --- | --- | --- |
| ADR 主档(仓内) | `ccoe-agent/docs/adr/openwrt-host-onboarding.md` | untracked,~6.2KB,`accepted`,3+1 混合形 |
| ADR vault 镜像 | [[ccoe-agent/adr/adr-0012-openwrt-host-onboarding]] | 同内容 + §十 O5 补记(两条派单口径) |
| ADR 索引(新建) | [[ccoe-agent/adr/README]] | 12 行(0001..0012),0012 行含一句结论 |
| 方案全文(仓内) | `docs/research/openwrt-host-onboarding.md` | vault **不镜像**;互链行待仓内补(本面不可达) |

**O 线闭环时间线**(段级口径来自派单;细节真源 = 仓内 roadmap 第十节 + `docs/judgements.md`、本面未取)

| 段 | 内容(一句) | 依据 |
| --- | --- | --- |
| O1 | 预检:锚点(OS/包管/硬件/存储/容器/网络模式/易失位/升级保面) | 研究稿 §2.6(转述) |
| O2 | 写操作批文:九写面清单 + “未认证先 401、认证后进只读判定 403” | 研究稿 §6.5(转述) |
| O3 | 落地 + 验收 13 项/12 过;唯一挂 = A16-3(500 + 泄宿主绝对路径) | roadmap 第十节(转述) |
| O4 | 收尾闭环(派单称已闭环;**明细本面未取**,不复述) | 派单 |
| O5 | 归档收尾(本单) | — |

**三条判例溯源**(只留「哪条坑 → 落在哪」的指针;不复述细节,引用请回仓内)

1. **`procd` env 单参数 → judgements J-03**:`procd_set_param env` 分行写 ⇒ **只有最后一个生效**(前面的静默丢);正形 = **单次调用多参数**(`env A=1 B=2 C=3`)。落点:ADR-0012 §四坑 1。
2. **`/var -> tmp` 临时目录 ⇒ 需 `/opt` 持久化**:`/var -> tmp` 重启即空 + `sysupgrade` **默认只保 `/etc`** ⇒ 要活过重启的(docker data-root / 日志 / 运行态 / agent 状态文件)禁落 `/var` 默认位。收口面:本批已把 **`/opt` 显式加入 `sysupgrade` 保留清单**(派单口径;ADR-0012 §十 已记,主档 §六 待回填)。
3. **容器 state 两路都 RUNNING 的归一化 bug**:两路状态来源对同一容器都报 RUNNING 时暴露的**归一化**缺陷(口径 = 单一状态出口,不在读数面拼语义)。**本面无该 bug 的原始记录**(真源=R8 交付/验收单),此处仅留溯源指针,**不猜现象形**。

**纪律与待办**

- 三条均**未在本面复跑** ⇒ 引用前回仓内 `docs/judgements.md` / 验收单取原文。
- 仓内回填两件(派单外、需 commander/owner 落):①主档 §六 补「`/opt` 入保留清单」;②`docs/research/openwrt-host-onboarding.md` 顶部补一行「结论见 ADR-0012」。
- 本单**不动** roadmap、**不动** DAG 状态、**不改** judgements 原文。

## 2026-12-11 巡检归档指针(threatman 15min 轮,窗 `08:51Z`→`09:07Z` / 16:51–17:07 CST)

本轮 threatman 3 条 **P2 新面孔**已归档:[ccoe-agent/patrol-2026-12-11T1651Z-threatman-p2-newfaces](ccoe-agent/patrol-2026-12-11T1651Z-threatman-p2-newfaces.md)(轮次证据 + 流转)、[ccoe-agent/threat-fingerprints](ccoe-agent/threat-fingerprints.md)(**指纹判据卡**,知识层真源;后续轮次只加行/改状态)。

- **三条指纹**:`coverage:telemetry-host-gap:glkvm`(指标 10/11,旁证存活 ⇒ 采集面缺口,不升 P1)· `coverage:cloud-audit-tail-stale`(`tail` 落后 2h56m / 74m ⇒ 窗口零记录=采集沉寂)· `ssh:cred-materialized-in-cmdline:registry-basic-auth`(`$(cat …)` 拼串 ⇒ 凭据落审计日志,无外联 ⇒ P2)。
- **判例检索结论**:vault 可见 **J 码无同指纹**(J-06/J-07/J-16 均不符;J-01..J-05、J-08..J-15 真源在仓内本面未核)⇒ **不臆造 J 号**,只关联同族口径/裁定(本页前段「空≠干净」口径 + ADR-0004 第 5 条 env 注入终裁 + R8 argv 红线 + case-ledger #72/#126)。
- **新沉淀规则**:**命令行禁拼凭据** —— 禁 `$(cat <secret-file>)` 内联,凭据只走 env / 文件通道(`ps` / shell 历史 / 审计日志三面同时留痕,三面都不受产物清理逻辑管辖)。
- **待 owner 批(本轮未执行)**:custodian 轮换 `registry_auth_password` + 端侧同步 + 审计记录脱敏(**先脱敏后轮换**);sysops glkvm 只读核查;审计落地链健康核查。

### 补录(2026-12-11 晚:同轮追查定案)

- **指纹卡已同批更新**:[ccoe-agent/threat-fingerprints](ccoe-agent/threat-fingerprints.md) —— `glkvm` 行改判「**先证期望集再比差**」(定案 = 期望集错配 / `EXPECTED_HOSTS` 硬编码计数;根因已定、修复待批)· `cloud-audit-tail-stale` 行 **closed(误报撤回)**(事件驱动落盘,无定时写入者 ⇒ 空档是合法安静)· 新增 `audit:sandbox-fs-write-not-merged`(P1 观察项:**条目级差集**才算盲区)· 新增 `tool:hunt-analysis-telemetry-schema-mismatch`(P2:`count` 字段缺失 ⇒ 构造性恒盲)。
- **轮次页补录**:[ccoe-agent/patrol-2026-12-11T1651Z-threatman-p2-newfaces](ccoe-agent/patrol-2026-12-11T1651Z-threatman-p2-newfaces.md) §六(首轮判断保持原样不动,流转走补记)。
- **新判据卡**:[ccoe-agent/ts-writing-utc-z-card](ccoe-agent/ts-writing-utc-z-card.md) —— **+8h 标 Z 书写缺陷**三实例合并(telemetry-inventory §2.1.1 订正 / 本域 patrol 文件名 `T1651Z` / pierops 沙箱副本 `ssh-audit` 整表 +8h);判据 = 整 8h 差 + 毫秒位一致 ⇒ 标 2 错不是数据错。
- **待 owner 批(本轮新增)**:期望集名单化修码 · 审计写入宿主锚定(子会话声明 HostSandbox) · `landTelemetryStep` 字段对齐 · `registry_auth_password` 轮换 + 审计记录脉敏(先脉敏后轮换);均**未执行**。

- **勘误(同段)**:上行「标 2 错」应为「**标注错**」(逐字录入失误,不改判断)。

## 2026-12-11 巡检修复沉淀:cloud-audit 写动作误判只读(closed)· registry basic auth 正形与两处待核

> 性质:归档(curator)。**事实来源 = commander 派单原文**(代码 / 测试 / typecheck / 活体读数本面无仓权限,**未复跑**);本面能跑的只有 mdlint 全树闸。零值纪律:全段只出键名与路径。

### 一、缺陷指纹 `defect:cloud-audit-write-actions-classified-as-read` —— **closed / fixed(2026-12-11)**

| 项 | 内容 |
| --- | --- |
| 缺陷面 | cloud-audit **动作分类器把写语义动作判成 `read`** ⇒ `writes` 桶总是失真;错的不只是数字,是**分类本身**(「写了但没说」) |
| 修法(commander 自修改落地) | ①读/写分类改为**只读动作正向枚举**(`pier:servers` 等 **11** 个 + `cf`/`tc` **4** 个 + PascalCase **17** 个);②**不在枚举内一律按写计**(未知从严);③**去掉动词前缀白名单兜底** —— 前缀式「`get`/`list` 开头即读」的兜底正是漏判入口 |
| 活体证据(派单原文) | 24h 面 `writes` 由 **0 → 29**;8 个写语义动作**全数落写桶**:`pier:create-stack` / `create-server` / `deploy-server` / `redeploy` / `update-stack` / `bind-stack` / `unbind-stack`、`cf:dns.records.delete` |
| 闸(派单原文) | `node --test agent/lib/*.test.ts` **77 绿**(新增 `agent/lib/cloud-audit-classify.test.ts` 三用例)· typecheck 绿 · threatman **活实例热载**验证与仓内一致 |
| 知识层落点 | [[ccoe-agent/threat-fingerprints]] 新行(closed/fixed)+ §二 规则 6(**枚举给白名单,不给黑名单**) |

**判例依据(三条,缺一条依据就不完整)**:

1. **#71 `config/static_lists_rot_against_reality`(静态名单债)** —— 名单的语义是「对当时的世界成立」,不是「对将来的世界成立」;新增/改名实体后必须回扫名单面。本次的**反向用法**才是要害:把判据从「黑名单/前缀兜底」翻成**只读白名单**,让新动作默认落「写」—— 同样一份静态名单,错误的朝向是「漏判」,正确的朝向是「多计」。
2. **#78 `codeact/interrupt_is_not_failure`(口径失真)** —— 度量口径错比数据错更难发现,因为数据本身是对的,还能持续产出「看起来在好转/在恶化」的假趋势并驱动错误动作。本次实例:24h 面 `writes=0` 不是「没写」,是**口径没分对**;差一点被读成「审计面没有写动作」。
3. **#107 `test/false_green_hides_semantic_drift`(正面枚举 / 断言极性)** —— 负控式断言(「某几个禁名不在场」)的绿灯同时兼容「旧状态」「新状态」「任何没被点名的漂移」。故**修法与用例都取正面枚举形态**:枚举集合明确、集合外按最严归类,而不是「不在禁名表里就算读」。

**一句话可复用结论**:分类器 / 闸门类判据写成**「正面列举合法集 + 集外按最严归类」**,不写「前缀 / 禁名 + 兜底」—— 前者错在**多计**(审计面可发现),后者错在**漏判**(静默)。

### 二、`ssh:cred-materialized-in-cmdline:registry-basic-auth` —— 维持 **open**(不重复归档)

- 同指纹已在 [[ccoe-agent/threat-fingerprints]] 开档(**P2 / open / 处置待 owner 批**),本段**不另立条、不改判据列**,只补「部署流程面该有的那一笔」。
- **registry basic auth 的正形(待回填仓内部署流程文档)**
  - **取数面**:凭据只从 **env 通道 / file 通道** 读入(金库 → profile / env)。
  - **投递面**:走 **stdin**(如 `docker login --password-stdin`)或**进程内变量**扩参 —— **不进 argv 字面、不拼远端 shell 命令串**、不把 `$(cat …)` 内联进 curl / shell 串。
  - **反例形(本次命中的那条)**:`$(cat <secret-file>)` 拼进 shell 串后 `curl` ⇒ 命令串本身成了**凭据 materialize 面**,`ps` / shell 历史 / 审计日志三面同时留痕,且三面都不受产物清理逻辑管辖。
  - **依据**:判例 **#76 `cred/temp_file_is_also_a_value_sink`** —— 值可达面是**两个**:①stdout/stderr/日志(#72)②**临时文件 / 命令行参数 / 远端命令串**;后者必须 stdin 喂。同族:#126(`hc run` 无 `--env`,argv 吃旗标)· #85(stdin 不转发会静默写 0 字节 ⇒ 改 stdin 必须同时验字节数)。
- **口径纪律**:命中该指纹**不自动等于事故** —— 判级看**有无外联/异常目标**,凭据敏感度只定**处置优先级**;本条的处置建议仍以 owner 批复为前置(先脱敏后轮换)。

### 三、两处待核(记账,不判事故)

| # | 待核项 | 现状事实 | 判据与处置 |
| --- | --- | --- | --- |
| ① | [[herdr-ccoe/decisions/decision-0032]] **§P 批 1 第 ③ 行**写 `registry` · `core` = 「**无凭据对照行**」(设计意图是「故意放一条无凭据的行,验排期流程本身」)vs **现场存在 `registry_auth_*` 分发文件** | 两处表述冲突:卡面说「该 svc·face 无需凭据」,现场说「该面在分发凭据」。本面**只读,未核现场文件内容与消费方** | 按 **#71** 记账待核:**不判事故、也不判「无凭据」**。待核三件:①该行是「对照行(留空判据)」还是「真无凭据结论」②`registry_auth_*` 的消费方是谁③两者是否同一个 face(`registry·core` vs 镜像拉取 face)。结论回填卡 0007 正文 + 矩阵第 4 列(两处均**不在本面写权内**) |
| ② | **pierops 沙箱 `ssh-audit` 副本的时标 +8h 偏移卡引用规则** | `ssh-audit` 会话沙箱副本**整表时间戳比真值晚整 8h**(CST 墙钟被加了 `Z`),已并入 [[ccoe-agent/ts-writing-utc-z-card]] 作第三实例 | **引用规则(写死)**:引用该副本时间戳**先减 8h 再与主链/UTC 对时**,并在同句标注「沙箱副本,已按 +8h 校正」;判据 = **整 8h 差 + 毫秒位一致** ⇒ 是**标注错**,不是数据错、不是时钟漂移。**禁据此副本判链路滞后**(与 `coverage:cloud-audit-tail-stale` 误报同型) |

### 四、仓内待回填(本面**无仓写权**,如实记账)

| 面 | 内容 | 现状 |
| --- | --- | --- |
| **部署流程文档面**(指向仓内 Pier 部署运维流程面 `agent/subagents/pierops/instructions.md`;若指的是 `docs/` 下另一份同主题文档,**结论相同**) | §二 那条「registry basic auth 正形」全文 | **未落**(本面只能 lint/format `agent/**.md`,不能改写正文)⇒ 待 commander / 有仓写权的面回填 |
| 卡 0007(decision-0032)§P ③ 行 + 凭据矩阵第 4 列 | §三 待核 ① 的结论 | **未改**(他人卡正文,且结论未定) |
| `agent/lib/cloud-audit-classify.test.ts` 三用例 | 已在仓内落地(派单原文) | 本面**未复跑**(无仓) |

### 五、本面闸结果

| 闸 | 命令 | 结果 |
| --- | --- | --- |
| mdlint 全树 | `doc_forge lint`(`agent/` 树 32 份 .md) | **0 error / 0 违规**(写前写后各跑一次,均绿) |
| 单测 | `node --test agent/lib/*.test.ts` | **本面无法执行**(沙箱无仓、无 `agent/` 树)⇒ 77 绿按派单原文记,标「未复跑」 |

## 2026-12-11 夜值守轮:三条值守发现(来源 = commander 夜值守轮;归档 curator)

> 口径:事实按作战派单原文记,本面**无仓权限、未复跑**。三条各一条,短小面向检索。

### 1. 【发现】dev 态无调度时钟 —— `schedules` cron 在 dev 形不自火

- **事实**:ccoe-agent 的 `schedules` cron **在 dev 形从不自火** —— `dev-entry.js` 无 schedule 接线;调度器只在 `create-host-nitro.js` / deploy 形存在。
- **dev 态正点火路由**:`POST http://127.0.0.1:2000/eve/v1/dev/schedules/<scheduleId>`;未知 id 回 **404 且零副作用**(可当在册 id 枚举面)。
- **实证**:该路由实火 `threat-patrol` **两次成功**(**17:06 / 17:33** CST),session 落 `runs.jsonl`。
- **判例面**:已建议归 **J-17**(owner 已采纳意向)。**归号以 commander / 仓内 `docs/judgements.md` 为准**,本页不立号、不动 judgements(ADR-0013 §〇.5 已有 J-17 号预留,口径合流前不另写)。

### 2. 【运维法】tick 链自治脚本 —— 后台 sleep 会话任务不可靠,nohup 分离可跨会话

- **事实**:**后台 sleep 会话任务会被会话回收带走** ⇒ tick 链不可靠。
- **正形**:`nohup` 分离脚本 **`/tmp/tick-patrol.sh`** —— `while` 循环:`POST threat-patrol` → `sleep 55` → `tail runs.jsonl` 验落账 → `sleep 1645`;**01:50 / 02 点段自动停**让位夜窗。
- **现状**:2026-12-11 **17:44** 起挂,**pid 36658**(跨会话存活)。

### 3. 【工具面观察】`mission_dag list` 参数形态缺陷(待 debugman)

- `mission_dag(action=list)` **全空参数** → `status` 枚举校验错;`status=pending` → `TypeError: Cannot read properties of undefined (reading 'length')`。
- `action=topo` / `action=view`(带 `nodeId`)**正常** ⇒ 疑似 `list` 面**缺省参数处理**缺陷。
- **处置**:待 **debugman** 诊断(**窗后队列**);本面无修复动作、未改任何运行件。

### 3 补记【修复收口】(2026-12-11T09:51Z / 17:51 CST;事实 = commander 派单原文,本面**无仓权限、未复跑**)

> 上节 §3 原观察(三条现象)保持原样不动,此处只补根因 + 修复 + 遗留。**状态:closed**(数据纠偏一处即痊愈;代码加固两行进 debugman 队列,非紧急)。

**①【根因实锤】病灶不在工具层**

- `mission_dag.ts` **本身无恙**;病灶在 **`dag-store` 的 `listGraphs()`**。
- `DAG_DIR`(`agent/memory/dag/`)**混入非 DAG 形 json**:`w1-b0-baseline.json`(B0 基线快照,keys = `node` / `ts` / `what` / `source` / `stacks`,**无 `nodes` 数组**)。
- 传导链:`loadGraph()` **零校验**直接 `as DagGraph` → `listGraphs` **L100** `g.nodes.length` 炸 `TypeError` → `topo` **L54** 也调 `listGraphs()` ⇒ **连坐**。
- 对照:`create` / `add` / `view` / `status` **四面不碰坏档** ⇒ 全健。⇒ 表面像「`list` 缺省参数缺陷」,实为**数据混入面**问题(判据面取错,同族口径:先问「我查的是哪个面」)。

**②【修复】数据纠偏一处即痊愈**

- 动作:把 `w1-b0-baseline.json` **移出 `DAG_DIR`** —— `agent/memory/dag/` → `agent/memory/`。
- 口径:**内容零改动 / 零代码改动 / 零 git 历史**(纯位置纠偏,非修码)。
- 验收:`list` / `topo` **双面复活**;**15 图**全景可列;`w17-window` **四节点链完整**。

**③【窗后遗留】代码加固两行 → debugman 队列(非紧急,防再发)**

1. `loadGraph()` 加**形校验**:`Array.isArray(j.nodes)` 否则 `return null`(坏档自动跳过)。
2. `listGraphs()` 加 `try/catch` 兜底。

- 定性:**这是防线,不是根因修复** —— 根因已在 ② 于数据面闭合;③ 只降再发面。

**④【运维法】同类预防(写入方前置自检)**

- 任何要写 **`agent/memory/dag/`** 目录的作业,先自检 json 形:**DagGraph 形 = `{ id, title, createdAt, nodes: [] }`**。
- **非此形档**(基线快照 / 台账 / 观测记录)**一律放 `agent/memory/` 其他子目录,勿进 `dag/`**。
- 依据类比:判例 **#71**(静态名单对现实失效)—— 目录约定也是一种静态假设:没有机械闸罩住时,只能靠**写入方自检 + 读取方形校验**双层兜。

**⑤【残留风险】记账(不判事故)**

- ② 只清了**当下这一枚**坏档;`dag/` 目录**仍无写入前闸** ⇒ 同形坏档可再入。
- ③ 两行**未落码**前,再混入一枚非 DAG 形档,**仍会同时打掉 `list` 与 `topo`**。

## 2026-12-11 巡检归档指针(threatman 威胁基线扫轮,窗 `11:51:51Z`→`12:06:51Z` / 19:51:51–20:06:51 CST)

本轮结论已单独成页:[[ccoe-agent/patrol-2026-12-11T1206Z-threatman-threat-sweep]];指纹判据已同批更新:[[ccoe-agent/threat-fingerprints]]。

- **轮次结论**:窗内**无攻击 / 泄露 / 越权迹象(P0 无)**;1 条 **P1**(`telem-host-stale:lan-ubuntu`:指标停报 >26h + 22/9100 双口不可达 + pve 无该实例 ⇒ 判停机或脱网、非入侵指纹,待 owner 核实停机原因/是否退役)+ 3 项 **P2 覆盖缺口**(`cov-flows-empty:window` / `cov-cloud-local-only` / `cov-ssh-quiet:window`)。
- **指纹卡动作**:`host:lan-ubuntu:telemetry-stop-1d` **P2 → P1**(加派单键形 alias;双口不可达入形)· `nsm-flows` / `cloud-native-audit` 两行加 alias(只改末见,不新开行)· 新增 1 行 `cov:ssh-audit-quiet:window`(**窗内 0 条 ≠ 覆盖缺口**:先分「合法安静 / 采集停写 / 面未接」)· 新增可复用规则 9(时长量一律现算)/ 10(窗内 0 条先分安静与缺面)。
- **先例检索(派单附带)**:有**同机运维先例** —— [[herdr-ccoe/prds/prd-unified-infra-center]] §主机注记「lan-ubuntu 2026-12-01 用户主动关机升级(非故障)」+ [[ccoe-agent/adr/adr-0006-remote-subagent]]「SSH 当时不可达」⇒ 停机假设先验高于入侵假设,但**均不能继承结论**;**无同指纹判例**(J-06 / J-07 / J-16 不符;J-01..05、J-08..15 真源仓内本面未核)⇒ **不立 J 号**。
- **台账面记账**:threatman **本轮起建** `agent/data/threatman/findings.jsonl`,下轮起按 **24h 同指纹去重**;知识层不搬其数、不另写去重规则。
- **待 owner 批(本轮零执行)**:lan-ubuntu **核销或 key 吊销二选一**(先定性后选动作)· `nsm.flows` 取数面补全 · 三云原生审计接线。

## 2026-12-11 巡检归档指针(threatman 轮,窗 `12:48Z`→`13:03:38Z` / 20:48–21:03:38 CST)

本轮结论已单独成页:[[ccoe-agent/patrol-2026-12-11T1303Z-threatman-p2-observation]];指纹判据同批更新:[[ccoe-agent/threat-fingerprints]]。

- **轮次结论**:P0 / P1 = 0,云审计 / 本地审计两路零事件;3 条 P2 观察项中 **2 条有先例、1 条真新面孔**。
- **先例对照(本次核心产出)**:① `host-metric-stale:lan-ubuntu` → **有先例**(卡行 `host:lan-ubuntu:telemetry-stop-1d`,非 J 号);② `dns-egress:192.168.88.10:mcp-saas` → **无先例,新面孔**(本轮立行);③ `dns-egress:192.168.88.12-13:api.deepseek.com` → **有先例**(卡行 `dns:192.168.88.12-13:unattributed-src`,只改末见)。
- **判例面**:三条均**无 J 号判例** ⇒ 不立号、不补号;J-01..05 / J-08..15 真源在仓内本面未核。
- **两条勘误(已写入轮次页)**:① 派单称「三条均新面孔首报」与 vault 不符 —— #1 是第 4 轮复现且上轮已升 P1,#3 是同指纹复现;**仅 #2 首次**;② #1 本轮按 P2 记是**缺 liveness 面(threatman 不在该机 ssh 白名单)的缺面记账,不是降级裁定**,卡内 P1 **不撤**。
- **新增可复用规则(卡 §二 规则 11 / 12)**:分级看「面凑齐了没」(缺面既不升也不降,禁用缺证据当反证)· 外部域出站两题分答(属主钉没钉 / 域在不在册;“不在册”只证未登记)。
- **归因线索(新,低风险档)**:`192.168.88.10` 候选属主 = lan-mac([[herdr-ccoe/reference/asset-inventory]] §7 #12:册记 `.169` / 实测 `.10`);四目标域全库检索**均无登记**(`honeycomb` 零命中),在册可观测栈为自建 openobserve。
- **待 owner 批(本轮零执行)**:① lan-ubuntu 采集面 liveness 核实(派 sysops)+ 报废二选一;② 四域( honecomb / datadog / notion 的 MCP 面)归属认领;③ `192.168.88.12-13` 补 DHCP lease / 交换机 FDB。

- **勘误(本段)**:上行「honecomb」应为 `honeycomb`;「报废二选一」应为「资产核销 / tailnet key 吊销二选一」(上一轮既定口径,先定性后选动作)。

### 补记(2026-12-11T13:10Z:sysops 核实 + glkvm 带外核实双回写)

- **窗口**:`2026-12-11T12:48Z` → `13:03:38Z` / 20:48–21:03:38 CST(threatman 15min 巡检轮)。
- **三路结论**:云审计 **零事件** / 本地审计 **零事件** / 主机遥测 **11/12 台在报**(缺 `lan-ubuntu`)⇒ **P0 = 0**;两路「零」只在**已接线面 × 本窗**成立(空 ≠ 干净)。
- **P2 三条**:①`host-metric-stale:lan-ubuntu`(有先例,卡内 P1)②`dns-egress:192.168.88.10:mcp-saas`(**真新面孔**,四目标域不在册,属主候选 lan-mac)③`dns-egress:192.168.88.12-13:api.deepseek.com`(同指纹复现,只改末见)。
- **lan-ubuntu P1 核实(轮次页 §3.5)**:sysops 五面同向 —— SSH 22 `EHOSTDOWN` ×2 / 同 L2 `ping` 100% 丢 + `nc` 22·9100 全 exit=1 + `neigh` FAILED / 网关 ARP `Flags 0x0` / tailscale `100.64.0.6` offline 1d / `qm list` 8 台无同名 ⇒ **P1 确认成立:主机不可达(整机不在网络上)**,非采集器单点故障。闭合仍**二选一**(资产核销 / tailnet key 吊销),待 owner。
- **带外无法判(轮次页 §3.6,本轮新增)**:glkvm(`192.168.88.99`,PiKVM / kvmd)在线(443 / 80,nginx 301,`/api/auth/check` UnauthorizedError),但状态面**全在认证后** —— `/api/atx` · `/api/info` **401**、`/api/health` **404**(该厂牌无此口)、**无 SSH profile**(`ssh-profiles.json` 无该机)⇒ **带外无记录无法判**,「已关机」与「宕机冻结」两形相容;`.7` 的 `neigh` 双面复核 FAILED + 网关 `dhcp.leases` 无 `.7` 残留(静态 IP 或租约已清,**与 §3.5 同向,非新事实**)。
- **待 owner 裁(取证面三选一;curator 未选、零处置、不派单)**:①custodian 发 **kvmd 只读凭据** → sysops 读 `/api/atx` + `/api/streamer`(有信号 = 在跑网络断 / 无信号 = 关机或冻住);②custodian 增 **glkvm 只读 SSH profile**;③都不批 → 转**物理面**(电源灯 / 风扇)或人工看 piKVM 面板。
- **文件落点**:轮次页 [[ccoe-agent/patrol-2026-12-11T1303Z-threatman-p2-observation]](§一 #1 二次回写 / **§3.6 带外补记** / §二.6 / §3.4.7 认法 / §四.8 执行面边界)· 指纹卡 [[ccoe-agent/threat-fingerprints]](`host:lan-ubuntu:telemetry-stop-1d` **状态列**补「glkvm 带外核实:无法判(状态面 401),待 owner 裁定凭据面」,**判据列未动**;证据页列加 §三.6)· 本段。
- **口径提示**:**带外在线 ≠ 目标机状态可知** —— 401 只证「要认证」、`404` 先查该厂牌有没有这个口;已作待批口径附于卡 §二 规则 4 扩展(不新开规则号),**待 commander / owner 批**。

- **勘误(本段)**:上段「文件落点」里的 `§3.4.7 认法` 读法有误 —— 轮次页该处是 **`§3.4` 第 7 条**(带外核实回执的认法),不是第 7 级小节。指向不变,仅层次写错。

## 2026-12-11 巡检归档指针(threatman 轮,窗 `14:41Z`→`14:56:53Z` / 22:41–22:56:53 CST;run `hunt-2026-12-11T14-56-53-740Z`)

本轮结论已单独成页:[[ccoe-agent/patrol-2026-12-11T1456Z-threatman-clean-window]];指纹判据同批更新:[[ccoe-agent/threat-fingerprints]]。

- **轮次结论**:窗内 **P0 / P1 = 0(窗口干净)**;3 条 P2 新增 + 两个未覆盖子面(`nsm.flows` / 云厂商原生 API 审计);台账去重 **3 增 / 0 抑**(`findings.jsonl` 口径,threatman 自持)。
- **先例对照(本次核心产出,逐条一行)**:① `hoststop:lan-ubuntu:2026-12-11` → **同指纹命中**(卡行 `host:lan-ubuntu:telemetry-stop-1d`,**别名第三形**,非 J 号;卡内 P1 不撤,本轮 P2 = 缺面记账)· ② `credread:vuln-db-env-compose:2026-12-11T1412Z` → **新指纹无先例**(全库字面检索 `credread` 0 命中;同族判据可继承 #72 / #76 / #86)· ③ `dataplane:hunt-analysis-telemetry-zero:2026-12-11` → **同指纹命中**(卡行 `tool:hunt-analysis-telemetry-schema-mismatch`,**别名第二形**,非 J 号;构造性恒盲、无既往污染)。
- **判例面**:三条均**无 J 号判例** ⇒ 不立号、不补号;J-01..05 / J-08..15 真源在仓内本面未核。
- **新增可复用规则(卡 §二 规则 14)**:**读凭据先分「读取面 / 外传面」** —— 读得到 ≠ 外传,无外传证据也不构成清白;严重级按**暴露域**定,敏感度只定**处置优先级**;处置顺序固定「**先脱敏后轮换**」。
- **待核项(不判)**:`credread:…:2026-12-11T1412Z` 内嵌 `14:12Z` **早于本轮窗起 `14:41Z`** ⇒ 两解(窗外带入 / CST 加 `Z`)均相容,请 threatman 对一次时点;不据此改判级(接 [[ccoe-agent/ts-writing-utc-z-card]])。
- **待 owner 批(本轮零执行)**:① lan-ubuntu 沿用**核销 / key 吊销二选一** + **取证三选一**(kvmd 只读凭据 / glkvm 只读 SSH profile / 物理面);② `vuln-db` env·compose 凭据读取:先**审计记录脱敏**(custodian)+ 读取方归属只读取证(sysops),轮换按 #110 暴露域再定;③ `hunt-analysis` 字段对齐;④ `nsm.flows` 补面 / 云原生审计接线。
- **归档面观察(非覆盖结论)**:`12:48Z`→`13:03:38Z` 之后至本轮窗起 **本域无 patrol 页**,可能是未派单 / 未归档 / 已派未落,**不以缺页推「漏巡」**。
- **凭据红线**:全段只出**键名与路径**,零值。

### 补录(2026-12-11 T1456Z 闭合批:三项定论 + 一项覆盖缺口查证)

> 性质:归档(curator)。事实 = commander 派单转述的**本地定论** + curator 可达面检索;**本面未复跑**。零值纪律:只出键名 / 路径 / 命令名。

- **① `credread:vuln-db-env-compose:2026-12-11T1412Z` → 降 P3 观察项,处置零动作**。定论:ts **真 UTC**(ssh-audit 本机尾条 `15:00:42Z` 与墙钟 `15:02` UTC 吻合)、事件 `14:12:46Z` = **窗外近因带入**;`14:13:07` 条 = `sha256sum` 哈希比对(pipe: `sha256sum`/`cut`,无网络标记)· `14:12:46` 条 = `awk` 匹配 `.env` 的 `${VAR}` 占位 + `docker-compose.yml` 路径(无 `键=值` 形态);**审计账无 output 捕获字段 ⇒ 值从未落盘**。降级是**新增证据驱动**,不是「缺面推降」(规则 11 反向不适用)。
- **② `hoststop:lan-ubuntu` → sysops 只读核验五面回写 + 新线索**。五面同向复核一致(SSH `EHOSTDOWN` / 双侧 ARP FAILED / 网关 MAC 残留 / 非 pve VM / 末样本 `09:15Z`);**新线索** = 同 MAC `20:1e:88:3c:d9:c6` 在 `10.10.10.13` 有 `STALE` ⇒ **疑似网段漂移(待核,不判)** —— 按规则 13,`STALE` 不证可达、同 MAC 不构成备路。**P1 保持不降**;处置三选一(资产核销 / tailnet 吊销 / **IP 漂移核查**)+ 连通性确认均待 **owner 人面**。
- **③ 台账「12 vs 11」缺口归属 = lan-ubuntu 一台**(`KNOWN_HOSTS` 12 含它 / 上报 11 不含它,无其他缺口机),已录卡行。
- **④ `dataplane:hunt-analysis-telemetry-zero` 维持 P2**(修复待 owner 批,判级走直采真源),无新动作。
- **⑤ 巡检覆盖缺口(新)— 查证结果**:本域 patrol 页在 `13:03:38Z`–`14:41Z` 之间**零页**(brain.md 全库 43 篇清单 + 三组关键词检索 = 0;gist mine 9 篇全扫 = 0;GitHub 只读面不适用 = 私有仓);`runs.jsonl` / `findings.jsonl` **不在 curator 可达面** ⇒ 只能报「**归档面 + 片段库无留痕**」,**不等于「未跑巡」**(未派单 / 已派未落 / 未归档三形在本面不可区分)。判级 = **巡检派单缺口(观察项)**,已入卡 `cov:patrol-round-gap:13:03Z-14:41Z`(**P3**);**是否补巡归调度面 / owner,curator 不自补、不代跑**。
- **⑥ 新增可复用规则 15(卡 §二)**:**归档 0 页先分三形** —— 无页只证「无页」,不证「未跑」;区分面在调度面 + 运行台账,不在归档面。与规则 10(窗内 0 条先分三形)同构。
- **文件落点**:轮次页 [[ccoe-agent/patrol-2026-12-11T1456Z-threatman-clean-window]] **§六(闭合批全文)**· 指纹卡 [[ccoe-agent/threat-fingerprints]](credread 降 P3 / host 行回写 + 误判边界 ⑥ / glkvm 行缺口归属 / 新增 `cov:patrol-round-gap` 行 / 规则 15 / §三.6 不代查运行台账)· 本段。

### 补录(2026-12-11 T1456Z 第二批闭合:闭卡 + 别名对齐 + 六面同向)

> 事实 = commander 取**运行台账**后转述;**本面未取台账、未复跑**。零值纪律:只出键名 / 路径。

- **① 覆盖缺口闭卡**:`cov:patrol-round-gap:13:03Z-14:41Z` 定论 = **已派已跑、未归档**。证据:`tick-chain.log` `09:44Z` armed / **13 次 FIRE 全 `http=200`** / 节拍 ~28min;`runs.jsonl` **61 条**,缺口段 **`13:31:37Z` / `14:00:13Z` / `14:28:52Z` 三轮落地**(chdb ok、`hostsReporting 11`);`state.json` 去重台账持续刷新(`host-stale:lan-ubuntu 14:00:13Z` / `ssh:secret-parse:vuln-db-env 14:29:20Z`)⇒ **巡检未停摆**。**结构性事实**:归档页只在该轮次被会话处理时产出(~1–2h),**天然滞后**于运行节奏(~28min);**无人值守轮次不产页 = 设计,非缺陷**;要「每轮留页」= **归档自动化需求**(待 owner 批)。
- **② 别名对齐**:`credread:vuln-db-env-compose` ↔ 台账 `ssh:secret-parse:vuln-db-env`(`lastSeen 14:29:20Z`,**早于本轮首报**)**同实质、互为别名** ⇒ 卡行只入一行、不双记;上批「新指纹无先例」收窄为「**卡面首立 / 台账面非首次观察**」。
- **③ 六面同向**:sysops 五面 + 台账先验 `net:10.10.10.13:same-mac-20-1e-88-3c-d9-c6`(`observe` 级,`lastSeen 10:18:26Z`)= **六面同向**,指向**网段漂移 / 离线两形**;先验 `observe` 级不证可达 ⇒ **形态仍未判、P1 不降**,处置三选一 + 连通性确认待 **owner 人面**。
- **文件落点**:轮次页 [[ccoe-agent/patrol-2026-12-11T1456Z-threatman-clean-window]] **§七(闭卡批)** · 指纹卡 [[ccoe-agent/threat-fingerprints]](覆盖缺口行 **closed** + credread 行加别名与误判边界 ⑥ + host 行六面同向与边界 ⑦ + 规则 13/14/15 各补一句)· 本段。

## 2026-12-11 巡检归档指针(threatman 轮,窗 `16:06Z`→`16:22Z` / CST **2026-12-12** 00:06–00:22;run `hunt-2026-12-11T16-21-48-466Z`)

本轮结论已单独成页:[[ccoe-agent/patrol-2026-12-11T1622Z-threatman-hold-and-newfaces]];指纹判据同批更新:[[ccoe-agent/threat-fingerprints]] §五(增量挂载点)。

- **轮次结论**:台账新增 **5 条**(派单口径);三路覆盖 = 遥测 **11/12** 主机在报(缺 `lan-ubuntu`)/ `nsm.flows` **单面未覆盖**(窗内无行)/ 云审计 **0 条** / 本地审计 **0 条**(两处「0」只在已接线面 × 本窗成立,空 ≠ 干净)。
- **P1 两条 → 均维持,零处置**:
  - `credread:vuln-db-env-compose` **维持 P3** —— commander 自查补证:审计行只输出 `len` / `sha8` / 形态分类(`LITERAL` / `ENVREF`),**无明文值** ⇒ 读取面不命中、值从未落盘 ⇒ **泄露面不存在、轮换不需要**;同窗前后有 `ls` / `grep` 键名级 / `docker ps` 组成的**系统性点位盘点形态**,`cloud-audit` 同窗有 `sysops:inventory:scanNodeListen` 但无工单锚定 ⇒ 属主仍「未归因,形似部署位点检」;读取方归属 sysops 待办**继续挂起**。
  - `host:lan-ubuntu:telemetry-stop-1d` **维持 P1** —— `L2` + `tailnet` **双面静默** / `qm list` 无对应 ⇒ **物理机** / MAC `20:1e:88:3c:d9:c6` / 末样本 `2026-12-10T09:16Z` 突发消失**无优雅停机** ⇒ **掉电·硬挂概率最高**;恢复 = 带外 glkvm KVM 或现场查 PSU,**待 owner 人工决策,agent 不自治重启**。
- **新增 2 条 P2 卡行**①`ssh:setfacl:home-traversal`(`05:22:44Z`,**dry-run 未执行** ⇒ 零变更;授权面改写先分执行面 / 语义面 / 后续面三题,缺面只记未判)②`dns:high-entropy-label:baseline-pending`(`a5a0de4e3add4334.vercel-dns-013.com` 由 `lan-mac` 发起、同源并发 `ai-gateway.vercel.sh`;当前判 **vercel 托管委派、非 C2**,**7 天基线待建不结案**)。
- **本轮新知识:审计账测试污染 → 已升为缺陷行**`defect:ssh-audit-test-writes-real-ledger`(**P2 / closed-fixed**)
  - 事实:`ssh-audit` JSONL 混入 `profile=test-host` / `t2` 测试行(当日 **492 条**,往日累计未清);根因 = `agent/lib/ssh-audit.test.ts` 直写真实审计账(`process.cwd()` 路径)。
  - 修复:测试改 `mkdtemp` 临时目录隔离(`chdir` + `realpathSync`);**3/3 · 全量 90/90 · typecheck 绿**;基线 `HEAD 5f1adca` → 工作区**未提交**。**存量 492 条假档案删除待 owner 批**(数据红线,未动一行)。
  - **误导链**:该污染曾误导 threatman 的「audit writer 滞后」判断 —— 基线被灌水 + 事件驱动静默被误读为卡死。**判别法**:writer 实际健康 = **尾条持续推进**;事件驱动文件在低流量窗口不涨属正常。
  - 已同批写入判例卡:[[ccoe-agent/case-ssh-audit-face-stall-probe-unwired-2026-12-11]] **§六**(列为本族误报的**第二个独立源**,与「探针错位」并列、不合并)。
- **新增可复用规则**:**规则 17**(同窗同形命令簇先认作业形态:多点位盘点 ≠ 孤立读取事件)·**规则 18**(基线被污染时先验基线再判链路:行数与增量在账脏时既不能证活也不能证死,只认尾条对时)。
- **观察项(未实施,改动需批)**:writer 加 **60s 心跳行**(让「静默 vs 卡死」可判别)· ssh-audit **14 日轮转容量告警** · sysops profile **缺 `lan-mac`(`192.168.88.10`)条目** ⇒ 本机文件面只能走 operator / herdr 本机窗口。
- **归档面记账(防丢)**:指纹卡本批走**增量挂载**(§五),`§一` 两行的**末见单元格回写** + `§四` 行并入 `§一` 表 + `§二` 规则表并入 16/17/18 + 页首「末次更新」行 —— 合计四项已写进卡 **§5.4 下批 TODO**(本批不做整页重写,避开长表搬运出错)。
- **凭据红线**:全段只出键名 / 路径 / 资产标识,零值。

## 2026-12-11 巡检归档指针(threatman 15min 例行轮,窗 `17:03Z`→`17:18Z` / CST **2026-12-12** 01:03–01:18;台账 `findingsRecorded=2`,首轮建账)

本轮结论已单独成页:[[ccoe-agent/patrol-2026-12-11T1718Z-threatman-routine-clean]];指纹判据同批更新:[[ccoe-agent/threat-fingerprints]] **§六**(增量挂载点)。

- **轮次结论**:窗内 **P0 / P1 = 0(窗口干净)**;2 条 P2 已入台账(首轮建账,**无 24h 去重项**)。三路 = chdb 遥测 `ops.metrics_host` 77 行 / **11 台** + `nsm.dns` 100 行(常规面无异常)/ 云审计 15min 窗 **0 读 0 写** / 本地审计窗内零 `ssh_exec` + 日级新面孔 25 条已比对 + `destructive 708` · `privileged 76` **主体为 allowlist 拒绝 = 防线生效**。
- **P2-① 主机停报**(`lan-ubuntu` 末样本 `2026-12-10T09:15:55Z`,现算 **32h02m**):**卡内 P1 维持不降**(派单记 P2 = 缺面记账,规则 11 **第三实例**);派单「疑似 exporter / ingest 断」属**采集面单面假设** ⇒ **三面分离**(采集 / 可达 22·9100 / 虚拟化 `qm`)未凑齐 ⇒ 形态未判。派单归属 = **sysops 核查、勿派安全侧**;恢复仍归 owner 人面。
- **P2-② 凭据读取簇(双轴拆记)**:①**读取 / 外传面** = 同实质既有行 `credread:vuln-db-env-compose` **维持 P3**(零回显切片形、未见明文外泄;事件 CST 22:12–22:13 ≡ `14:12`–`14:13Z`,与 T1456Z / T1622Z **同窗同分钟** ⇒ 按别名纪律**只入原行、不双记**);②**审批档位面 = 新轴 P2**:新增卡行 `policy:destructive-auto-approval` —— `destructive` × `approval=auto` × `exitCode` 未落盘 = **策略缺口(非入侵形)**;`executed=true` **不证成功**(无 `exitCode` 即不可判)。
- **新增可复用规则(卡 §6.3 规则 19)**:**「零条」先问「这个面会不会写」** —— 结构性恒零的通道(典型 `ssh_exec` 不写审计账)的「窗内 0 条」是**无效读数**,不能当「窗内无执行」的证据;要证无执行,得取**接了 `appendAudit` 的通道**(`ssh_read_command` / `ssh_change_with_confirm`)。与规则 16 / 18 同一条根(**先问这一行是谁写的、会不会写,再谈它说了什么**)。
- **判例校验(派单附带)**:两类均**无 J 号判例** —— 「主机遥测停报」已被指纹卡行 + 规则 8 / 9 / 13 **完整承载**,建议**不另立号**;「destructive-auto 审批」是真新轴,若 commander 决定走号**仅建议 J-18**(一句话:审批档位必须与动作破坏性挂钩,destructive 禁 `auto`,执行面必落 `exitCode`)。**号位前置**:J-17 在 ADR-0013 §〇.5 记「占号预留」、§〇.6 一处作「**J-17 取消**」⇒ 两处**不一致**,需 commander 先钉 J-17 归属。本面 **judgements 零写**(未立号、未补档、未改正文)。
- **跟踪点(下轮必查,已入轮次页 §五)**:①同指纹 **24h 去重** —— 若同一 `14:12`–`14:13Z` 事件再以「今日新面孔」记一次 = **重数信号**;②`lan-ubuntu` **恢复情况**(末样本推进 / 22·9100 双口 / tailnet `online`,三面同向才改形态);③`exitCode` **补齐进展**。
- **待 owner 批(本轮零执行)**:①审批档位收紧(`destructive` 禁 `auto`)+ `exitCode` 落盘(工具面策略,归 operator / 根自修改流程);②`lan-ubuntu` 恢复/核销三选一(资产核销 / tailnet key 吊销 / IP 漂移核查);③读取方归属继续挂起(sysops 只读取证);④本地审计面补「接了 `appendAudit` 的通道」读数(本轮未给面)。
- **归档面记账(防丢)**:本批走**增量挂载**(卡 §六);`§一` 两行末见回写 + §四 / §5.2 / §6.2 五行并表 + 规则 16–19 并表 + 页首「末次更新」行 —— 已写进卡 **§6.4 下批 TODO**(不做整页重写,避开长表搬运出错)。
- **凭据红线**:全段只出**键名 / 路径 / 资产标识**,零值。

## 2026-12-12 夜窗执行记录指针(opengist 迁 `/opt` 窗,CST 02:00–02:35 / `18:00Z`–`18:35Z`)

全量记录已单独成页:[[ccoe-agent/day-2026-12-12-opengist-opt-night-window]](抬头六块 + 挂账八条 + 边界);本段只留一句一结,细节与验收读数回专页。

- **① 迁移 = 绿**:`/home/ray/build/opengist` → `/opt/opengist`(lan-linux),`cp -a` 零 chown、**246 文件 sha256 对拍 0 差**、停机 **11s / 18s**、`opengist_default` 与 Image ID(`sha256:a6f90c5ce5f6…`)不变、`:6157` 与 `gist.ts.d3fend.cn` **302 → `/-/all`**、gist-mcp **9202 → 401**、日志 `panic` / `permission denied` **0**。回滚位 `/home/ray/build/opengist.pre-move-20261211T181133Z`(**48h 后清理**)。坑:**该 app 不注册 `HEAD` 路由 ⇒ `curl -I` 假红 404,验收须用 `GET`**。
- **② 域名层 3 = 绿**:五处 `.env` 主机部改 `host.docker.internal:5080`、三栈 compose 加 `extra_hosts host-gateway`(gh-mcp `/opt/gh-mcp/compose.yml` / pve-mcp `/home/ray/srv/pve-mcp/docker-compose.yml` / vuln-db **在役实为 `/home/ray/repos/vuln-db-server/docker-compose.yml`** —— `/home/ray/srv/vuln-db` 只有 `.env`)、8 份 `.bak-domain3-20261211T181500Z`、recreate 后 openobserve 三端点 POST 200 齐。遗留:`/home/ray/srv/gh-mcp/compose.yml` 候选副本无 `extra_hosts`,误用 ⇒ **OTLP 静默失败**,建议标废弃。
- **③ 凭据轮换 = 红(零改动中止)**:rustfs 无「零 argv / 零落盘」新键生成通道(`rc admin service-account create` 强制 secret 进 argv;admin HTTP API 无 alias 无端点轨迹)⇒ compose L32/L33 明文 AWS 键、`vault.yaml`、`.env` **均未动**。基线勘误:restic **6 张**(`d9627301` 已不在册;`acaebce6` = 18:11:18 UTC **落在停机窗内,非计划 backup,机制待查**);`vault.yaml` 真源 = `lan-linux:/home/ray/.ccoe/vault.yaml`(sha256 `a733f786…`),sops 双端就位。续跑 (a) custodian 走 rustfs 管理 IAM(值盲交回)/ (b) owner 供端点 + SigV4 形 → sysops `-K -` stdin。已挂 roadmap **W2.2**(deps **W13.2**)。
- **④ Pier 收编 = 未启动**:前置 = 轮换绿(明文键未清不宜收编);栈 `c4813fed` **status `created`** 仍在,镜像未 push 本地 registry。
- **⑤ vector→ClickHouse「持续超时」= 不成立(自愈)**:实为 **12-10 19:12:53–19:18:25 CST** 单次 **5.5 分钟 / 12 条 WARN** 爆发,近 24h **0 条**;误读源 = `systemctl status` 尾部固定历史 WARN。端点 `http://100.64.0.4:8123`(明文面)`ping` 0% 丢包 / `/ping` 200;同实例 **8443** 同期 **30s `SOCKET_TIMEOUT`**(peer `172.26.0.3`)侧证;倾向 CH 写路径瞬时阻塞但事件窗服务端日志已轮转入 `.gz` ⇒ **未定案**;定因需 CH 认证面或解压 `log.0.gz`。vector 建议未动(`timeout_secs` 30 + gzip + 显式 `batch.max_bytes`;长期 sink → ch-gateway `9443`)。
- **⑥ 收尾**:`agent/schedules/opengist-window.md` 已删(一次性窗,owner 令);custodian 金库基线采集任务超时未归已停,轮换续窗时重采;审计落 `agent/memory/ssh-audit/2026-12-12.jsonl`。

- **凭据红线**:本段只出键名 / 路径 / 行号 / sha256 前缀,零值。

### 2026-12-11 威胁巡检制第 2 轮归档批(压针)

- 轮次页:[[ccoe-agent/patrol-2026-12-11T2028Z-threatman-r2-clean-window]](窗 `20:28:56Z`→`20:43:56Z`;三路无 P0/P1;P2×4)
- 指纹卡:[[ccoe-agent/threat-fingerprints]] **§八** —— 7 行末见回写(判据列未动)+ 1 新行 `defect:chdb-host-stale:lan-win`(数据质量轴)+ **规则 23** + 判级口径裁定入档
- 判例面:**零新增 J 号 / 零新增 TC 号**(4 条 P2 全命中既有卡行/TC;TC-06 待批);J-15 无 vault 档(仅引用「判级只取 chdb」)、J-16 有索引行
- 待批 4 项:TC-06 立号 / `env` 全量导出是否拆指纹 / 审批档位整改(owner 批)/ J-18 号位前置(J-17 记载不一致)
- 盲区跟踪:`nsm.flows` 无行数回传 · 本地审计无尾条时点(TC-02 未闭合)· DNS 7 天基线未建

### 2026-12-11 威胁巡检 R1 P2 判例归档批(`23:06:07Z` 收口 / 归档 `23:07Z`–`23:10Z` / curator)

- **来源**:commander 派单的 threatman R1 分级短报(P2 八条,标题写七条);threatman 岗无 context 网关权限 ⇒ 由 curator 归档、commander 检索转述。
- **结果**:**新立判例正文 3 条** —— `TC-10`(`dns-egress:192.168.88.10:mcp-saas`,补正文)/ `TC-11`(`ssh:dryrun:nmap-top20`)/ `TC-12`(`coverage:dns-aggregation-cap:100rows-5sample`);**同指纹命中 5 条** —— `TC-01`(lan-ubuntu P1 维持)/ `TC-03`(云原生审计未接)/ `TC-04`(护栏拒结类失败不升 P1)/ `TC-08`(lan-win 半活形)/ `TC-09`(flows 出口未交付)。
- **落档**:判例库索引 `ccoe-agent/judgements/threat-cases/README` §五;指纹卡 `ccoe-agent/threat-fingerprints` §十二(6 行回写 + 2 新行 + **规则 25 执行面三态**);归档批页 `ccoe-agent/patrol-2026-12-11T2306Z-threatman-r1-p2-archive`。下一空号 **TC-13**。
- **口径差异入档**:(a) 派单称「均为新面孔」⇒ 实况 5/8 命中先例;(b) 「四云」vs 卡面三云 ⇒ API 名单待钉;(c) lan-ubuntu「38h」现算 `37h50m12s`、「2 天 TTL」归属面未标;(d) nmap 项「窗前 ~9min」无绝对时点;(e) DNS 主体 IP↔MAC↔主机名三绑定未闭环。
- **待钉/待批 6 项**:四云 API 名单 · lan-ubuntu TTL 面 · `.10` 三绑定 · DNS 聚合输出面(截断标志/总数/样本规则)· `exitCode` 是否结构性缺失 · 两张 sysops 只读巡检单回执(`lan-win`/`lan-ubuntu`)。
- **零值纪律**:全批只出键名 / 路径 / 资产标识 / 计数 / 时点;未取台账、未复跑采集、未上机。

### 2026-12-11 威胁巡检轮 P2 归档批(窗 `23:18Z`–`23:33Z` / 07:18–07:33 CST;压针)

- **轮次页(新建)**：[[ccoe-agent/patrol-2026-12-11T2333Z-threatman-p2-archive]]（P0 无 / P1 一项已派 sysops / P2×2 + 窗外背景 1 条 + 附注 1 条）。
- **卡面(追加 §十三)**：[[ccoe-agent/threat-fingerprints]] —— `tooling:nsm-flows:no-output` 第 6 现 + 新别名 `nsm.flows:no-rows`（回执面**不返回行数** ⇒「出站连接激增」判**部分覆盖**）；`tool:hunt-analysis-telemetry-schema-mismatch` 计数口径（`telemetryCount=0` vs patrol **76 行**；与 `T1904Z` 的 77 行**分窗并记、不合成趋势**）。**无新行、无新判例、不占号**。
- **判例面**：TC-06 追加 §九 对照（同事件**第 8 现**、窗外背景；只归位不重开）。
- **新挂账**：①`nsm.flows` 行数分母（operator / debugman）②计数口径日对拍（**debugman 每日 09:07 日巡检**）③「会话面零回显持久化核验」（debugman）。
- **纪律沉淀**：台账 `state.json` 沙箱不可达（**J-16 同族、不等价**）⇒ 去重判定只认回执 `Recorded` / `Suppressed`，且**先验键形再读计数**（嵌时间窗的键会让 `Suppressed` 结构性恒 0）。零值：凭据只出键名。

### 2026-12-11 双 P1 补刷批(lan-win / lan-ubuntu 核实回执;压针)

- **卡面(追加 §十四)**:[[ccoe-agent/threat-fingerprints]] —— `defect:chdb-host-stale:lan-win` **P2 ➜ P1**(台名已钉 `100.64.0.3` / `192.168.88.8`;三面同向:LAN `No route to host` + 网关 ARP `.8` FAILED + 仅 IPv6 link-local STALE;根因 = 电源/链路睡眠或断电;数据质量轴降)· `host:lan-ubuntu:telemetry-stop-1d` **P1 维持**(四面同向;漂移面**二次排除** = 残留 MAC→`10.10.10.13` 跳探 22 也超时 ⇒ 历史残留非存活;根因 = 断电 或 `eth1` carrier down)。两行**均维持 P1 · 观察 8h · OOB 证实后降 P2**,禁计时器到期关单。
- **关键撤回**:§12.1 ③「`scanNodeListen` ok ⇒ 半活形第①面转正」**作废** —— 该 ok = **超时假 ok**(恒定 `8013`/`8011ms` + ok,sysops ARP/ICMP/TCP 三面证伪)。**不刷级、不立指纹行**,归**指挥官自修改流程**;判别法入 §14.3(恒定耗时 + 多面交叉)。
- **判例面**:TC-08 追加「补记」(慢响应旁证须先证非工具面假 ok;**边界补条待 commander 钉**,本面未改判据列)。
- **轮次页补写**:[[ccoe-agent/patrol-2026-12-11T2333Z-threatman-p2-archive]] §十(台名已钉,§八 #2 不点名解除;两机禁合并计数)。零值:只出键名 / 资产标识 / 时点。

### 2026-12-11 裁定落定(压针一行)

- **级差裁定**:`defect:chdb-host-stale:lan-win` **P2 ➜ P1 维持、不回写**(原 P2 所挂的数据质量轴假设已被三面同向实测排除;与 `lan-ubuntu` 同根因同处置以避台账噪音)⇒ 卡面 §15.1 结掉 §14.4 #3;§14.5 合表 TODO 不变。
- **TC-08 边界补条已钉**:「慢响应旁支的存活结论,须先证非工具面假 ok(恒定耗时 + ≥2 独立面交叉)方可转正」⇒ 入 [[ccoe-agent/judgements/threat-cases/tc-08-host-silent-short-window-slow-response]] 边界补条节(卡面 §15.2 引用);**未改他档判据列**;§14.4 #2(修前不得以其 ok 作恢复证据)仍有效。

### 2026-12-12 威胁巡检轮 P2 归档批(窗 `23:49Z`–`00:04Z` / CST 07:49–08:04;压针)

- **轮次页(新建)**:[[ccoe-agent/patrol-2026-12-11T2349Z-threatman-p2-archive]](四件事:①遥测步计数缺陷定案 A 分支 ②两条 P2 命令链属主闭环 ③审计面缺 agent 身份字段 ④整改三单)。
- **卡面(追加 §十六)**:[[ccoe-agent/threat-fingerprints]] —— 5 行回写 + **2 新行**(`audit:ssh-audit-no-agent-identity` 归因能力轴 · `policy:readonly-face-rejects-netdiag` 只读闸门过窄) + **规则 26 / 27 / 28**。
- **① 遥测计数**:`runs.jsonl` 末行 `chdb.ok=true` / `chdb.rows=76` / `hostsReporting=10` 而 `telemetryCount=0` ⇒ **取数面健康、计数键恒 0**(落盘 schema 无 `count`)⇒ **A 分支定案**。措词写死:**只写「聚合读数 0,取数面未证(不可用字段)」,禁写「取数 0 行」**。修复三件(字段契约 / fail-loud `unknown` / 同轮交叉断言)待 owner 批。
- **② 两链属主闭环**:源端 = 宿主 Mac `192.168.88.10`(Apple OUI)+ 密钥指纹 `o4LOUqN…` + `ssh_*` 通道 ⇒ **维持 P2 不升 P1、无非授权证据**。链一**时序反转**(`lan-ubuntu` 停报早于命令窗 ~32h + `wrt` uptime 72 天未重启 ⇒ 主机先掉线、后排障网关)· 链二**部署调试链**(`docker ps`/`logs` → 键名提取,`<REDACTED>` 脱敏在场,两键已轮换)。
- **③ 结构性缺口**:`ssh-audit` JSONL 字段集**无 agent 身份 / 会话字段** ⇒ 属主只到「宿主 + 通道」,**定不到具体 agent**;建议工具面补 `agent` 字段(commander 自修改 + owner 批)。
- **④ 整改挂账(待 owner 批,零执行)**:`wrt` 只读端拒诊断 ⇒ 排障走写面 · `.env` 明文改 custodian/vault 分发 · 两机带外检查需批。两机 **P1 维持**(`23:33Z` 起 8h 窗,**最早不早于 `07:33Z`**;`lan-win` 追加**会话面影响**:herdr-app / 十项目)。
- **判例面**:零新增号(全部命中既有卡行 / TC-05 / TC-06),下一空号仍 `TC-13`;新增**待钉 2 项**(遥测计数行「第 4 现 vs 第 5 现」口径 · `.10` 在资产账记作 `lan-mac` 与「宿主 Mac」名实待钉)+ **合表债 1 项**(§四~§十五 六批未并入 §一 表,建议 owner 批一次合表批)。
- **零值纪律**:全段只出键名 / 路径 / 资产标识 / 计数 / 时点 / **指纹前缀**,零值。

## 2026-12-12 巡检归档指针(threatman 轮,窗 `01:12Z`→`01:27Z` / CST 2026-12-12 09:12–09:27)

- **归档页**:[[ccoe-agent/patrol-2026-12-12T0112Z-threatman-sweep]](5 条指纹 **5/5 命中既有卡行** ⇒ **0 新指纹行 / 0 新判例号**,下一空号仍 `TC-15`)
- **卡面**:[[ccoe-agent/threat-fingerprints]] **§二十**(5 行末见 / 状态回写:P1×2 维持 open + P2×3;新增待钉 = `nsm.flows` 库表行数口径冲突 · `00:06Z` 单条落地记录 ↔ TC-14 · 云原生审计 API 家数三/四云)
- **一句话**:P1 停报两机 = 同一实例锚 (`lan-win` 尾样本 `2026-12-11T19:29:01Z` = CST 12-12 03:29 · 停 `5h57m59s` / `lan-ubuntu` 末样本 `2026-12-10T09:15:55Z` = CST 12-10 17:15 · 停 `40h11m05s`),**未恢复、不关单**;结构性缺口两条仍待 owner 批(出口接线 / 原生审计接线)
- **口径提醒**:**台账「首次入档」≠ 知识层首次**(入卡前去重必跑);**深夜定性先对时区**(`19:29Z` +8 = CST 03:29,TC-13)
- **零值纪律**:本节只出键名 / 路径 / 资产标识 / 计数 / 时点

- **2026-12-12** RAG_DISABLED 归因收口:brain(lan-linux2:3000)服务正常,RAG 开关从未开(`enabled:false` 实测,`/api/rag/status`),非故障非回归;开启与否 = owner 决策件(挂账 W21.1);归档判例见 [[ccoe-agent/judgements/j-08-rag-disabled-attribution]]。


### 2026-12-12 根裁定回执压针(TC-16 立判 · #34 降 P3 · fail-loud 上调待办)

- **fail-loud 修复(假 `ok` 误判源)优先级已由根上调为待办,待 owner 排期** —— `scanNodeListen` 恒定 ~8s 耗时回 `ok`(常量带现 `8011`–`8019` ms;误用第 5-6 例),修前**一律不采**作在线 / 恢复 / 「主机在跑」证据;修复归 commander 自修改流程 + owner 批,**本面零执行**。
- **TC-16 已立判**:`attrib:hoststop-attribution:require-live-reachability`(停报归因必须实测可达性,不得用历史 inventory 回执作旁证)⇒ 正文 `ccoe-agent/judgements/threat-cases/tc-16-hoststop-attribution-require-live-reachability`;索引 `judgements/threat-cases/README` **§11.7**;指纹卡 **§24.8**。下一空号 = `TC-17`。
- **#34 并档**:`credread:env-keyname-enum:lan-linux` **P2 ➜ P3**,并入 `credread:vuln-db-env-compose` 同族;**保留为别名行不删**、不双计(升格闸不变:值读取 / 外传 ⇒ P1)。
- **跨通道语义分歧维持待钉**:`read-channel` 放行 vs `allowlist` 拒 的归因未定(通道 vs 分类器)⇒ 不立判、不结案,待根派专项核查;禁写口径维持(禁「闸门坏了」、禁「放行 = 已授权」)。
- **零值纪律**:本节只出键名 / 路径 / 判例号 / 时点,零值。

- **2026-12-12** W21.1 收口:brain RAG 方案 B 落地(lan-linux `:8091` `embeddinggemma-300m` Q8,2902 chunks,四件全绿,中文语义命中);J-08 闭环;判例两条(断点续传 SIGBUS / `lastError` 粘性);DHCP 漂移挂账。

- **2026-12-12** SKILL.md 坏件硬闸落地 `skill-shape-guard`(hooks):turn 收口全树扫描 + `continue` 逼修,不依赖写入通道;当日两次同型坏件(`receipt-face-auditability` / `nsm-flows-face-probe`)暴露 mdlint 只拦 `write_file` / `edit_file` 面的盲区;经端到端布雷实测:guard 在坏件在场时 turn 收口即抓回修复,排雷后 reload 恢复零失败;配套 `skill-frontmatter-check` lib(4 测)+ schedules `telemetry-introspect` 固定查项。



## 2026-12-12 活火验收 w23-live-fire(黑板写面·一句话)

- **一句话归档**:mission `w23-live-fire` 的 `n1-archive`(curator)走通「先查后写」全链 —— 全库清单 `ccoe-agent/` **82 篇** + 关键词 `w23` **零命中** ⇒ 不建新页,追加本行一句;同 node 黑板回执由 curator 写回。凭据零涉及(仅路径/计数/时点)。

### 2026-12-12 威胁巡检 23:22–23:37 轮终局收口(销项 / 归位 + 资产冲突台账首建)

- **收口页(新建)**:[[ccoe-agent/patrol-2026-12-12T1522Z-threatman-closeout]] —— 4 件待钉中 **3 件闭合**:①`21116` → `tc-bj` rustdesk hbbs 销项(tcops 实例 `lhins-a4h9r36u` + DNSPod `raystyle.cn` `recordId 2353913293`/`2353913294` 双证)②`43.161.248.154:2053` 源层 = `wrt` ⇒ 沿用卡 §31.1 销项 ③`62.234.186.128:3478` 归位 `tc-bj` 内嵌 DERP STUN;第 4 件 `47.112.201.254:3478` **归因到 `glkvm`**(MAC `94:83:c4:e4:80:37` 双向吻合)但**不整体销项** ⇒ **P2 + owner 确认项**。
- **指纹卡(§三十四)**:2 销项 + 2 归位 + `#8`/`#24` 两行 **L2 实证补记**(三视角 `ping` 100% 丢 + ARP `FAILED`/`INCOMPLETE` 无 `lladdr` + PVE 无对应客机 + 换 IP 假设证伪;P1 维持、末见不刷)+ **4 新行**:`#37` glkvm 云 P2P keepalive / `#38` glkvm 未归因 TCP 长连(`120.76.178.211:28883`)/ `#39` headscale DERP 占位符 `198.51.100.1`(配置 bug)/ `#40` tcops Lighthouse·SWAS 工具面缺口。**0 新判例号(下一空号 TC-19)**。
- **新台账**:[[ccoe-agent/asset-conflict-register]] —— 资产地址冲突首立(C-01 `lan-mac` `.169`/`.10`/`.170` · C-02 `lan-linux2` `.4` vs `.13` · C-04 `glkvm` 备用 `.172`)+ 易混三条(R-01 `.10` 两段 · R-02 `88.4` vs `100.64.0.4` · R-03 两集);**只登记不覆写**,并账须资产账面裁定。
- **盲窗台账 §十一**:核验回写 BW-01~04 状态不变、家数第 6 次**继续挂账但不重计(防同一不一致每轮各计一次)**、tcops 工具面缺口**只挂指针不取号**。
- **owner 决策 4 项挂单**:glkvm 云远程属主确认(否 → P1)· 云原生审计接面立项 · `tc-bj` RustDesk 限源评估 · 可选(headscale 占位符修复 / `tc_lighthouse` 补缺)。
- **口径沉淀**:①「资产在册」不覆盖「云服务是否本人启用」(归因三层与授权面分开);②「同主机」≠「同案」(同形多目标并入、异形另立行);③`TEST-NET-2` 占位地址流量 = **配置面噪声**,不得计入 flows 基线且不得写作外联;④「查不到实例」先判工具面 API 缺位,不判资产不存在。
- **零值纪律**:全段只出键名 / 路径 / 资产标识 / 实例 ID / recordId / 计数 / 时点。

**`2026-12-12T17:06Z` / CST `2026-12-13 01:06` · `#11` 卡行推进批(档案侧,只写知识面)** —— 本批三面落档 + 一处口径新增:①**C-02 定案**:`192.168.88.13` 与 `lan-linux2` **无关**(册记 `.4` 正确),依据三条独立证据(本机 `eno1` 实测 / MAC 无重合 + 三源 ARP 一致 / 同 MAC 双地址 `10.10.10.12`);剩面 = **MikroTik `192.168.88.1` 服务端 lease(凭据缺口,非巡检可自闭环)**。②**卡行 `#11` 半闭环**:`.12` = `lan-linux`(`overcast` LLM 网关宿主)+ `39.106.105.100` 经 `dig` 双次解析实证 = `open.bigmodel.cn` 解析 IP ⇒ `attributed-benign` 闭环;**TC-10 §五「形态面升 P1」候选被正向归因消解**;`.13` 侧 **P2 观察维持 + 24h 去重标注**。③**新口径 `R-04`**:同 MAC 双地址必带段名(禁与 `tailnet 100.64.0.13` = `ali-bj` 串名)。

正文真源(本页不复制):[[ccoe-agent/asset-conflict-register]] **§七 + C-02 + R-04** · [[ccoe-agent/threat-fingerprints]] **§三十五** · [[ccoe-agent/judgements/threat-cases/tc-10-dns-egress-external-mcp-saas]] **§九**。

证据面 = sysops 只读取证回执,**本批无独立 patrol 页**(读数均转记,curator 未上机)。**本轮不动**:`TC-04`(ssh 日级聚合 → 窗口切片)维持原待批状态(索引 §四 / TC-04 §五)。
