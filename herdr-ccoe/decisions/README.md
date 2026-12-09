---
title: 决策索引(ADR-0001..0031)
tags: [decision, index]
---

# 决策索引

编号连续真源:decision-0001..0031(0014 除外——adr.db 时代 --help 模板占位符误入库,已撤,编号不回收)。

| # | 日期 | 标题 | 关联 |
|---|------|------|------|
| [0001](decision-0001.md) | 2026-11-09 | 目标运行时 = hc 编排 + herdr-app mod | |
| [0002](decision-0002.md) | 2026-11-13 | ai-ccoe 迁移策略 = 子域先行 | |
| [0003](decision-0003.md) | 2026-11-13 | prim 原语层放开重构 | [[decision-0004]] |
| [0004](decision-0004.md) | 2026-11-25 | 插件市场双子仓格局 | [[decision-0001]] [[decision-0003]] |
| [0005](decision-0005.md) | 2026-11-27 | 仓内 Claude 开发体系(会话反哺闭环) | |
| [0006](decision-0006.md) | 2026-12-03 | 金库形态维持 SOPS+age | [[decision-0027]] |
| [0007](decision-0007.md) | 2026-12-03 | 首役补完:system-lint 八查消融 + hooks 治理 | |
| [0008](decision-0008.md) | 2026-12-03 | 文档与规则清理 | [[decision-0003]] [[decision-0009]] |
| [0009](decision-0009.md) | 2026-12-03 | docs 三分离退役:ADR 入 SQLite | [[decision-0008]] |
| [0010](decision-0010.md) | 2026-12-03 | rules 30 行纪律与 re-inject 成本 | |
| [0011](decision-0011.md) | 2026-12-03 | 死代码清理:knip 三死文件 | [[decision-0008]] |
| [0012](decision-0012.md) | 2026-12-03 | ch deploy 原生化:真源渲染部署 | |
| [0013](decision-0013.md) | 2026-12-03 | chdb 应用接入面:每应用一库 | [[decision-0012]] |
| [0015](decision-0015.md) | 2026-12-03 | OpenObserve 运维接管进 ccoe | [[decision-0012]] |
| [0016](decision-0016.md) | 2026-12-04 | 三服务凭据分发统一标准 | [[decision-0006]] [[decision-0009]] [[decision-0013]] |
| [0017](decision-0017.md) | 2026-12-04 | grant 命令与 request-access skill | [[decision-0016]] |
| [0018](decision-0018.md) | 2026-12-04 | brain.md fork 二开:delete_note/move_note MCP 工具 | |
| [0019](decision-0019.md) | 2026-12-05 | ccoe fleet:Docker 舰队部署运维管理(compose-farm 形) | |
| [0020](decision-0020.md) | 2026-12-07 | herdr-app-lan-win-remote-lan-mac-space | |
| [0021](decision-0021.md) | 2026-12-07 | ccoe-cli-node-migration-first-step | [[decision-0006]] [[decision-0026]] |
| [0022](decision-0022.md) | 2026-12-07 | eve-ccoe-mcp-federation-architecture | |
| [0023](decision-0023.md) | 2026-12-08 | ai-ccoe-monorepo-core-library-architecture | |
| [0024](decision-0024.md) | 2026-12-08 | eve-ccoe-rsi-self-evolution-architecture | |
| [0025](decision-0025.md) | 2026-12-08 | eve-herdr-core-state-integration-label-route | |
| [0026](decision-0026.md) | 2026-12-08 | eve-ccoe-independent-repo-self-managed | [[decision-0021]] |
| [0027](decision-0027.md) | 2026-12-08 | infisical-experiment-stage1(试验非替换) | [[decision-0006]] |
| [0028](decision-0028.md) | 2026-12-09 | 轮换的消费方配置面清单 + producer 侧静默降级的机读发现 | |
| [0029](decision-0029.md) | 2026-12-09 | 预算双轴：判读粒度（段 / 任务）与阈值承载面 | |
| [0030](decision-0030.md) | 2026-12-09 | evals 接入 RSI verdict：一次复现场景的绑定位、机器落点与四层定序 | |
| [0031](decision-0031.md) | 2026-12-09 | tigerfs-no-production-and-experiment-face-ban | |

> 注:`0028` 状态 = `proposed`(卡 frontmatter);与 hc `arch-card-0003` 同源。

## 主题线

- **运行时与迁移**:0001 → 0002 → 0003 → 0004 → 0021 → 0026
- **开发体系治理**:0005 → 0007 → 0008 → 0009 → 0010 → 0011
- **金库与凭据**:0006 → 0016 → 0017 → 0027(试验立项,现役不动)
- **服务运维**:0012 → 0013 → 0015 → 0019
- **存储与接缝**:0031(首条,owner 2026-12-09 立类)
- **知识库与二开**:0018
- **agent 体系**:0022 → 0023 → 0024 → 0025 → 0026
