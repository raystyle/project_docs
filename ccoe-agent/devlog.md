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
