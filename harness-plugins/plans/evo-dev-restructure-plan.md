---
project: harness-plugins
tags: [plan, archive, plugin-restructure, superseded]
supersedes: memory:evo-dev-restructure-plan
---
# evo/dev 重组方案(归档自仓内 memory,2026-12-05)

> 原档:.claude/memory/evo-dev-restructure-plan.md(工作态研究稿)。
> 归档原因:方案已大部分落地(lint/ship 面与 flow 门禁实质一体、四层模型进 evo-governance 规则),
> 剩余未裁定点收口为下方"待裁定"。方向性方案属项目管理内容,正位归宿 vault。

## 用户裁定方向(原话要点)

evo 应该是一整套流程和工具;ship/lint 应该是 evo 流程的;evo 流程应该确定项目什么可以读/什么可以写的边界;用工具确定流程和是否合规;流程是关键;门禁必须是程序手段(主要是 lint 扫描和测试);另外动态约束 claude rules 和 hook。

## 四层模型

1. **读写边界层**:md_governance 白名单(已落地);扩展方向=代码面写入边界(如 crates/ 只许特定流程改)。读边界(新概念):evo.json 声明 read_policy,SessionStart 注入边界声明
2. **流程层**:adr/spec/refine/gov 四流 + flow DAG;产物进 vault;合规=flow 状态可查
3. **门禁层**:harness-call lint 六面 + 测试 + ship 五门聚合;绿灯=程序判定非 agent 自评
4. **动态约束层**:claude rules(paths 域)+ hook(md-guard/comment-hint/tool-hint)——规则程序化的执行臂

## 已落地对照(2026-12-05 收口)

| 方案面 | 状态 |
|---|---|
| lint 六面 relations 门 | ✅ 长期在役 |
| ship 五门聚合(flow DAG) | ✅ run #53 复验 |
| flow DAG 读写边界(flow-guard) | ✅ 0.3.38 引擎 |
| md-guard 写边界双门 | ✅ 2026-12-04 落地 |
| 动态约束(hook 四类) | ✅ hints.json 配置驱动 |
| lint/ship skill 目录迁 evo | ⏸ 未迁(dev 插件仍宿主,但 skill 内已声明流程一体语义;迁移=结构性破坏 marketplace 连续性,暂缓) |
| 读边界 read_policy | ⏸ 未落(新面,待裁定声明形) |

## 待用户裁定(残留两点)

- lint/ship skill 是否物理迁移到 evo 插件目录(现在逻辑一体、物理在 dev)
- read_policy 声明形(json 数组 vs glob)

关联:[[subagent-dynamic-workflow-precedents]](四层模型与子 agent 分派表互补)
