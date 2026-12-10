---
name: vuln-db-server-adr-index
title: vuln-db-server ADR 索引(vault 实存:001..013 快照 / 024 / 025 / 027)
status: active
date: 2026-12-11
tags: [adr, index, vuln-db-server]
---

# vuln-db-server ADR 索引

> **域归属**:本页只索引 **vuln-db-server 域**(`harness-plugins/vuln-db-server/`)的 ADR 笔记,与 [[ccoe-agent/adr/README]](ccoe-agent 域)、[[herdr-ccoe/decisions/README]](herdr-ccoe 域)**互不混档**。
> **真源**:ADR 真源是仓内 `data/adr.db`(ADR-014 库化);本页**只收 vault 内实存笔记**,不是库内全量镜像 —— 库内有编号而无 vault 笔记者,本页不收,也不建空页。
> **列序照抄**[[ccoe-agent/adr/README]]:`# | 文件 | 标题 | 状态 | 日期 | 结论(一句)`,不自创列。
> **取值口径**:状态/日期**只从该页 YAML frontmatter 取**;frontmatter 缺失即记「未记」,正文自述值只落注、不回填表格(防猜)。
> **链接形**:文件列用裸 wikilink(不带别名)—— 表格内的 `|` 别名形不会被图谱解析。
> **写入**:2026-12-11 04:02 CST(2026-12-10T20:02Z),curator 依 commander 工单落;只写笔记仓,未动 vuln-db-server 仓代码/配置。

| # | 文件 | 标题 | 状态 | 日期 | 结论(一句) |
| --- | --- | --- | --- | --- | --- |
| 001–013 | [[harness-plugins/vuln-db-server/journal/adr-legacy-snapshot]] | 架构决策记录(ADR)— 已归档(只读)· 库化前快照 | 未记 ① | 未记 ① | —(见原文;13 条原文存档,不逐条建页) |
| 024 | [[harness-plugins/vuln-db-server/decisions/decision-funnel-model]] | 漏斗式运营模型定稿 | 未记 ② | 未记 ② | 源克制 + 唯一 key(cve>cnvd>name)+ 漏斗四层(进口/内容/情报/验证) |
| 025 | [[harness-plugins/vuln-db-server/research/http-s3-transfer-stability]] · [[harness-plugins/vuln-db-server/plans/s3-direct-fetch-design]] · [[harness-plugins/vuln-db-server/journal/pi-server-airflow-migration]] | S3 中转采集落形 + pi-server airflow 迁移(无单一主档,三页分载) | 未记 ③ | 未记 ③ | 采集经 S3 中转用 SpooledTemporaryFile 阈值缓冲(不裸流);直采设计稿仍 draft(本地 mirror 退役);pi-server 一栈部署验收全绿 |
| 027 | [[harness-plugins/vuln-db-server/decisions/decision-adr-027-airflow-orchestration-retirement]] | airflow 编排面废弃 —— 真源裁 2 服务(vuln-db + postgres) | accepted | 2026-12-11 | 裁 2 服务 + 回滚形原文存档 + system-lint 防回潮门;verification=verified-with-deviations |

### 表注(为何「未记」)

① **ADR-001..013**:vault 只有单页只读快照(`journal/adr-legacy-snapshot`),该页无 YAML frontmatter(`properties: null`),故状态/日期记「未记」。逐条日期与状态在原页正文(2026-11-27..2026-12-04;多数「已采纳」,ADR-009 为「部分修订」)—— 属正文自述,按取值口径不回填表格。

② **ADR-024**:`decision-funnel-model` 无 frontmatter(`properties: null`);正文自述 `status: accepted`、题注日期 2026-12-08 —— 属正文,不入表格。

③ **ADR-025**:vault **无独立决策页**,内容散在三页,三页皆无 frontmatter;正文自述状态分别为 research 页 `accepted`、plans 页 `draft`(设计稿待过目)、journal 页 `accepted`,题注日期均 2026-12-08 —— 一个 ADR 三种状态,故表格不取值(不挑一个当 ADR 级状态)。

### 缺档与空档

- **ADR-026:全库零命中**(`ADR-026` 与 `decision-adr-026` 两组关键词检索在 vault 内均无结果,2026-12-10T20:02Z 检索)= **ADR-026 无对应笔记(空档,非本页漏收)**;按纪律**不建空页**。
- **ADR-025 无主档**:见注③;若需补主档属**新建笔记**,待 commander/owner 批。
- **ADR-001..013 未逐条建页**:vault 仅存库化前单页快照(只读),逐条真源在仓内 `data/adr.db`。
- **有编号、无 vault 笔记的编号**(仅见他页引用,不在本页收录范围):ADR-014(库化)、ADR-015、ADR-019、ADR-023 —— 本页不收,不臆造页。

## 关联

- ccoe-agent 域 ADR 索引(域外,互不混档):[[ccoe-agent/adr/README]]
- herdr-ccoe 域决策索引(域外):[[herdr-ccoe/decisions/README]]
- 本域承载页:[[harness-plugins/vuln-db-server/decisions/decision-adr-027-airflow-orchestration-retirement]] · [[harness-plugins/vuln-db-server/decisions/decision-funnel-model]] · [[harness-plugins/vuln-db-server/journal/adr-legacy-snapshot]]
- 治理基线(本域 system-lint 13 项逐项裁定):[[harness-plugins/audit/gov-vuln-db-server-round3-verdict-2026-12-06]]
