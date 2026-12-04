---
project: herdr-ccoe
type: research
status: concluded
title: ccoe 三面消费体系先例研究
created: 2026-11-30
updated: 2026-12-04
---

# ccoe 三面消费体系先例研究

三面消费 = ccoe CLI(--json 契约真源)→ ccoe mcp serve(薄封装,全只读)→ herdr mods(exec CLI)。本笔记收编该体系历次先例对照结论(来源:[[herdr-ccoe/decisions/decision-0011]] 后的 gh-mcp 检索轮)。

## 结论(可直接引用)

### MCP 工具 = CLI 核函数,不重实现

三源印证:tessctl(薄封装)、canopy(agent 面只读)、gh-mcp 自建仓实践。已固化进 PRD R4 与 [[herdr-ccoe/decisions/decision-0017]] grant 面的 ccoe grant 单指令设计——MCP 永不重写内核逻辑。写操作永不入 MCP(全只读铁律)。

### CH 面向 agent 的只读形:readonly=2

先例:官方 mcp-clickhouse + ClickStack 双源印证。ops-ch 的 plain_user 过渡道即此形,已在 [[herdr-ccoe/decisions/decision-0012]] 落地。

### 面板形态:卡片网格定格,不重写

两次同型返工(2026-11-19 Notion 化、2026-12-01 整仓重写)均被用户撤回——详见 [[herdr-ccoe/decisions/decision-0002]]。业界对照 dbx(31.8k★,CLI+MCP+桌面同核)支持"一核多面"但**不支持**重写 UI 层:形态定格是用户裁定,不是技术保守。

### 遥测栈选型

OpenObserve 接管前对照:ohmymcp 舰队 compose 拆栈 → ccoe-oo(pin v1.2.0,[[herdr-ccoe/decisions/decision-0015]]);查询道第三方案 AngelMsger/openobserve-cli 裁定不集成(违 chq.py 判例:第三查询道不收)。CH 单湖(logchef 先例,CH 日志面板形)+ OO(遥测入口,retention 30d)双层定形。

### 先例候选(未归档,用户点名制)

dbx(31.8k★)/ logchef / headscale-admin——历次检索轮列入候选,依"用户点名才进库"纪律保持未归档状态。

## 信号与纪律

- 检索降噪:gh-mcp code search 查询噪声大时降级 web 检索(2026-11-30 判例)
- 三源印证的候选直接进 PRD,无需先归档再吸收(需求发现型,非返工)
- 无上游先例的独家坑必须落 vault 判例(例:CH IP_ADDRESS_NOT_ALLOWED 客户端侧伪装 516,全 GitHub 无独立 issue)
