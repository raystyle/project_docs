---
adr: ADR-0004 → [[decision-0004]]
title: 插件市场双子仓格局(harness-plugins + agent-primitives)
status: accepted
date: 2026-11-25
tags: [decision, adr]
---

# 插件市场双子仓格局(harness-plugins + agent-primitives)

(原 harness-call adr.db;2026-12-04 迁入 vault,内容零改动)

状态: accepted
日期: 2026-11-25
关联: relates ADR-0003 → [[decision-0003]]

## 背景

project-evo 插件市场(v0.15,dev+evo 两插件十四 skill)是 herdr 生态的 Claude 配置面,但 evo 原语 skill 与 prim CLI 已漂移(ADR-0003 → [[decision-0003]] 重构后入口 11→6→5,evo skill 未跟上;shares 更名 files 后 evo 的命令引用直接失效)。同时 Claude Code 插件机制已成熟(本仓 `.reference/claude-doc` 镜像有全量文档),需要决定配置面的统一分发形态。

## 决策

1. **双子仓格局**:原语 CLI 与插件市场分仓——`raystyle/agent-primitives`(uv 包,命令真源)与 `raystyle/harness-plugins`(插件市场,skill 薄壳 + hook + LSP),均以 submodule 挂进本仓(`agent_primitives/`、`harness_plugins/`)。改动词面先改 agent-primitives 再同步市场 skill;改环境面(hook/LSP)直接在市场仓。
2. **四插件全仓内 source**:share(files/streams/pipes/ports)、context(ctxs)、herdr(官方 SKILL 逐字收录 + views-dev)、config(dev-fix hook + statusline + typescript-lsp + ty 四合一,2026-11-20 归并;dev-fix/statusline 自主实现,设计蓝本 = 同作者前作 raystyle/claude-plugins)。不引外部 source——用户明确否决了 git-subdir 直引 raystyle/claude-plugins 的方案。
3. **五原语分两插件**:搬运四域(files/streams/pipes/ports)归 `share`,对话历史(ctxs)归 `context`——检索域与搬运域的使用场景不同,分插件装。
4. **`shares` 更名 `files`**(连同包更名 prim→agent-primitives):信封 domain、命令、skill、金样全链改名;share key 键形 `share/<机>/<hash>/<名>` 不变。
5. **herdr 插件收官方 SKILL 原文**:herdr-core(15 行路由形,运行时 `hc --skill` 拉手册)与 herdr-app(186 行全文,补 frontmatter);不自己改写——官方文档漂移快,逐字收录 + 运行时拉最新是最省维护的形态。
6. **views-dev 归 herdr 插件**(2026-11-25 用户裁定,经 hvperv-harness 会话转达):views mod 开发与安装规范(四条铁律 + 环境检测/部署脚本)不单设 `views` 插件,与 herdr-app/herdr-core 同插件——都是"驱动 herdr-app"这一件事的三个面。曾短暂单设 `views` 插件(2026-11-24),已撤。
7. **context 插件自带只读 GitHub 检索 MCP**(2026-11-25 用户裁定):自建开源 [`raystyle/gh-mcp`](https://github.com/raystyle/gh-mcp)(uv 工具包,stdio,官方 `mcp` SDK 2.x + httpx 异步),只服务公开仓库。这是 ADR-0001 → [[decision-0001]]「MCP 边缘化」的窄口径例外——不是通用 MCP 客户端面,而是一个只读、可审计的检索源。工具面随版本扩张:0.1.0 三工具(`search_repositories`、`search_code`、`get_file_contents`);0.2.0(2026-11-26,经 t4c 会话发布)增 issue/PR 四工具(`search_issues`、`search_pull_requests`、`get_issue`、`get_pull_request`),共七个,全只读。否决的方案:GitHub 官方远程 server(46 个工具含建仓/推文件/合并 PR,超出"只搜公开代码和仓库"的需要)。token 走环境变量 `GITHUB_PAT`(`.mcp.json` 里 `${GITHUB_PAT:-}` 占位),市场仓公开,PAT 不进仓。

## 备选方案

- **herdr-ccoe 整仓当市场宿主**:否决——市场是纯分发面,不该背参考仓与文档治理的体量;独立仓 submodule 既隔离又钉版。
- **marketplace source 直引外部仓**(raystyle/claude-plugins git-subdir、官方仓钉 sha):用户否决,要求全部仓内实现——统一维护面,升级节奏自控。
- **project-evo 原地演进**:否决——evo 插件背了 agents/desks/machines 等已退役域的 skill 面,ADR-0003 → [[decision-0003]] 后这些归 hc/herdr-app 原生面,继续养是双轨;新市场按现役五入口 + 环境面重立更干净。

## 后果

- project-evo 生态位由 harness-plugins 接替;本机已卸载 evo/dev 插件与 project-evo 市场。dev 插件(dev-doc/dev-cli)不接替——用户裁定删除(2026-11-20),project-evo 侧能力就此终止,不留后继。
- 本仓目录重组落地:`cli/`→`ccoe_cli/`、`mods/`+`layouts/`→`herdr_mods/`;CI ts-gates 改双目录 + submodule recursive。
- 升级链:改 agent-primitives → bump 版本 → uv tool upgrade → 市场 skill 同步 → 市场 plugin version bump → `/plugin update`。两个版本号(manifest 与 CLI)需人工保持叙述一致(skill 文案引用命令,不引版本号,实际耦合只在动词面)。
- 本机 Claude 配置从此两源:仓内 `.claude/`(项目面:herdr-mod/grill/net-ops + rules + agents)+ harness-plugins 市场(生态面:四插件)。

## 修订

- 2026-11-25 晚:gh-mcp 自建仓由 `gh-search-mcp` 改名而来(仓/包/命令/server 名同步改;GitHub rename 后旧 URL 自动重定向)。
- 2026-11-26:gh-mcp 0.2.0 发布(新增 issue/PR 四工具,共七只读工具);context 插件描述面同步(0.2.3,db15c9f)。
