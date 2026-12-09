---
title: 参考库索引(reference index)
project: herdr-ccoe
type: tracking
tags: [tracking, index, reference]
created_at: 2026-12-09
maintainer: librarian
---

# 参考库索引(reference index)

用途:`herdr-ccoe/reference/` 的篇目清单。**只登记「取哪篇」,不复述内容** —— 真源位置与取用纪律见 [[tracking-source-of-truth]];本索引不承载任何定义、判例正文或证据。

| # | 笔记 | 主题 | 真源沿革 | 取用纪律 |
|---|---|---|---|---|
| 1 | [[glossary-terminology]] | 术语定义(术语表 / 十六位名 / 旧名映射 / 命名纪律) | hc doc `glossary-terminology` v3→v4 → brainmd 镜像（生效,frontmatter 原无 status 字段） | 术语定义只取该篇,不在此复述;机读镜像待 `gen-glossary` 落仓内 yaml(生成方=surgeon) |
| 2 | [[rsi-system-definition]] | RSI 体系定义(LOOP / GRAPH / 递归自进化 / CCoE 四职责 / 已作废引用) | hc doc `rsi-system-definition` v3→v4 → brainmd 镜像（ratified） | RSI 体系定义只取该篇,不在此复述;机读镜像归 surgeon |
| 3 | [[case-ledger]] | 判例账(119 条判例 ID / status 与背书 / 适用与落地形 / 修正段 / 版本沿革) | hc doc `case-ledger` v50 终版（已冻结） | 判例定义只取该篇,引用形 `判例取 case-ledger:<id>`;119 条正文一律不复述 |

## 维护口径

1. 新增 `reference/` 笔记由 librarian **同批**加行(索引不得说谎:加篇不加行 = 索引失真)。
2. 本索引不复制任何定义 / 判例正文 / 证据;发现内容漂移以各篇真源为准,本索引只改「取哪篇」这一层。
3. 篇目删除、改题或改真源指向须 **owner 批**(librarian 不得自行删行)。
