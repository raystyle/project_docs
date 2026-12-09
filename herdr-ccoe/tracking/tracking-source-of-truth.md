---
title: 单一事实源路由表(source-of-truth routing)
project: herdr-ccoe
type: tracking
tags: [tracking, index, routing, single-source]
created_at: 2026-12-09
updated_at: 2026-12-09
maintainer: librarian
---

# 单一事实源路由表

用途:登记"某主题的定义/权威数据在哪儿",供各面派单、回执与复核引用。**只登记真源位置,不复述内容**;发现内容漂移时以真源为准,并回改引用方(= 漂移对拍口径)。

| 主题 | 真源 | 状态 | 路由纪律 | 权属 |
|---|---|---|---|---|
| 术语定义(术语表 / 十六位名 / 旧名映射 / 命名纪律) | [[glossary-terminology]] | 已归位 2026-12-09(hc doc `glossary-terminology` v3→v4,原位留 superseded 指针) | **术语定义一律取该笔记,不在此复述**;机读镜像待 `gen-glossary` 落仓内 yaml(生成方=surgeon) | 定义权 owner(改表须批)/ 日常维护 librarian |
| RSI 体系定义(LOOP / GRAPH / 递归自进化 / CCoE 四职责 / 已作废引用) | [[rsi-system-definition]] | 已归位 2026-12-09(hc doc `rsi-system-definition` v3→v4,原位留 superseded 指针;status 仍 ratified) | **RSI 体系定义一律取该笔记,不在此复述**;机读镜像归 surgeon(同 `gen-glossary` 路线) | 定义权 owner / 日常维护 librarian |
| 本面治理台账(librarian 动作流水 / 待办 / backlog) | [[tracking-librarian-ledger]] | 在用,2026-12-09 建(owner 批) | 凡 librarian 治理动作只记该笔记一行,**不在任何 hc doc 复制**;外部引用一律该笔记 | 维护 librarian;判据变更或删行须 owner 批 |

> 待登记(**不得预登记为已归位**):`case-ledger`(归位批 3)—— 待 owner 批落地后,由 librarian 加行。

## 附录:归位判据口径(owner 2026-12-09 准)

1. **三同数**:字符数双侧一致(渲染侧 vs 复核方实测)+ **无截断迹象**(代码围栏配平、末字符为完整句、章节不中断)+ **各节条目计数齐**。
2. **hc doc 指针三字段回读**:`superseded_by` / `superseded_at` / `superseded_note` 在位,且 `superseded_by` 指向的 brainmd 路径**可解析**(复核方实读该路径存在且内容合规)。
3. **yaml 机读镜像零 diff**:brainmd 为真源、仓内 yaml 为镜像;生成方 = **surgeon**(`gen-glossary` / `gen-case-families` 扩面),librarian 只做对拍,不写脚本。
4. **旧引用清点**:`get_backlinks` + 全库字面扫,迁移时点须 0 悬挂引用;此后新增入链属设计内(如本表)。
5. **口径纪律**:①**行数一律以复核方实测为准**,派单侧中间量(渲染数组元素数等)不作数;②**尾换行差异 = 已知一字节差,不作不通过理由**——逐件登记,不设统一期望值(实测:glossary 笔记无尾换行 / rsi 笔记有尾换行);③整篇 sha 仅在两侧都能算时使用,否则以三同数归档。
