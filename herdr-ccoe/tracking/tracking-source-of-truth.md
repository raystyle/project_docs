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
| 判例账(判例 ID 本体 / 每条 status 与背书 / 适用与落地形 / 修正段 / 版本沿革) | [[case-ledger]] | 已归位 2026-12-09;2026-12-09 重灌至 v49 快照 **66 条** + 追加 67–70,其后同账续追加至 **共 105 条**(以 brainmd 判例账实体条数为基;#1–#105 连号无缺;hc doc `case-ledger` v38→v49,**v50 终版已冻结**,原位留 superseded 指针:superseded_by/at/note) | **判例定义一律取该笔记,他处只引用不复述**(引用形 `判例取 case-ledger:<id>`);机读镜像 = 仓内 yaml(生成方 surgeon,`gen-case-families`),漂移对拍单向 本笔记 → yaml | 判例定义权 owner(改判例须批)/ 日常维护 librarian |
| 本面治理台账(librarian 动作流水 / 待办 / backlog) | [[tracking-librarian-ledger]] | 在用,2026-12-09 建(owner 批) | 凡 librarian 治理动作只记该笔记一行,**不在任何 hc doc 复制**;外部引用一律该笔记 | 维护 librarian;判据变更或删行须 owner 批 |

> 待登记(**不得预登记为已归位**):(空)—— 归位三批(glossary / rsi / case-ledger)已全部落地(2026-12-09),hc doc 常驻知识面清零。新增待归位对象由 librarian 先登记于此,批落地后才得进表。

## 附录:归位判据口径(owner 2026-12-09 准)

1. **三同数**:字符数双侧一致(渲染侧 vs 复核方实测)+ **无截断迹象**(代码围栏配平、末字符为完整句、章节不中断)+ **各节条目计数齐**。
2. **hc doc 指针三字段回读**:`superseded_by` / `superseded_at` / `superseded_note` 在位,且 `superseded_by` 指向的 brainmd 路径**可解析**(复核方实读该路径存在且内容合规)。
3. **yaml 机读镜像零 diff**:brainmd 为真源、仓内 yaml 为镜像;生成方 = **surgeon**(`gen-glossary` / `gen-case-families` 扩面),librarian 只做对拍,不写脚本。
4. **旧引用清点**:`get_backlinks` + 全库字面扫,迁移时点须 0 悬挂引用;此后新增入链属设计内(如本表)。
5. **口径纪律**:①**行数一律以复核方实测为准**,派单侧中间量(渲染数组元素数等)不作数;②**尾换行差异 = 已知一字节差,不作不通过理由**——逐件登记,不设统一期望值(实测:glossary 笔记无尾换行 / rsi 笔记有尾换行);③整篇 sha 仅在两侧都能算时使用,否则以三同数归档。

## 附录二:术语漂移对拍口径(owner 2026-12-09 准)

1. **语义限定匹配**:只在「反引号形 `名`」或「`名` + `面` / `层`」这类**面语义位**上判漂移;**禁按词形全局匹配**——通用英文词(`services` / `assets` / `vault` / `exec` / `self`)裸词形匹配会造假阳性(首轮实测 20+ 假阳性:Windows `mod exec`、`vault` 桶名、`self__modify` 等)。
2. **真源排除**:真源笔记自身不计漂移(`herdr-ccoe/reference/glossary-terminology.md` 与其映射表是判定依据,不是被判定对象)。
3. **豁免清单(不得计漂移、不得改)**:①`CCOE_*` 大写前缀 = 环境变量**接口约定**;②外部专名按原义保留(`HashiCorp Vault`、桶名 `vault`、mod 名 `exec`);③**跨仓引述/外部题名**(含业界引述语境、外部指南题名)保留原题,必要时加括注而非改写。
4. **判定分级**:索引/标题面漂移 = 必改(索引面归 librarian;卡标题面归 architect);历史文本旧名/旧面名 = 按命名纪律 §五-5 **不回改**,可加 1 行对照注(H1 之后、`>` 引用块形,不动 frontmatter),**注行模板定死为全角形 `> 旧面名对照：<旧名> 面 = 现 <新名> 面`**(owner 2026-12-09 准;已在 0029/0030 落地并验,不得另立变体);现行语义叙述里的半称 = 应改(如「编排器」→「编排者」)。
