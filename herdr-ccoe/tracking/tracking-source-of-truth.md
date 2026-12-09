---
title: 单一事实源路由表(source-of-truth routing)
project: herdr-ccoe
type: tracking
tags: [tracking, index, routing, single-source]
created_at: 2026-12-09
maintainer: librarian
---

# 单一事实源路由表

用途:登记"某主题的定义/权威数据在哪儿",供各面派单、回执与复核引用。**只登记真源位置,不复述内容**;发现内容漂移时以真源为准,并回改引用方(= 漂移对拍口径)。

| 主题 | 真源 | 状态 | 路由纪律 | 权属 |
|---|---|---|---|---|
| 术语定义(术语表 / 十六位名 / 旧名映射 / 命名纪律) | [[glossary-terminology]] | 已归位 2026-12-09(hc doc `glossary-terminology` v3→v4,原位留 superseded 指针) | **术语定义一律取该笔记,不在此复述**;机读镜像待 `gen-glossary` 落仓内 yaml(生成方=surgeon) | 定义权 owner(改表须批)/ 日常维护 librarian |

> 待登记(**不得预登记为已归位**):`rsi-system-definition`(归位批 2)、`case-ledger`(归位批 3)—— 各自待 owner 批落地后,由 librarian 加行。
