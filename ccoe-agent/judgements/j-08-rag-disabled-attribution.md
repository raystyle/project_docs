---
name: j-08-rag-disabled-attribution
title: 判例 J-08 RAG_DISABLED 归因 —— 「RAG 开关从未打开」的部署默认值,不是故障也不是回归
status: accepted
date: 2026-12-12
tags: [judgement, ccoe-agent, brain.md, rag, embedding, deployment, context-gateway, owner-decision]
---

# 判例 J-08 RAG_DISABLED 归因

> **一句话判据**:见到 `{"error":"RAG disabled","code":"RAG_DISABLED"}` 先判**「开关有没有开」**,别判**「RAG 坏了」**——fork README 明载 **RAG 默认关**,`GET /api/rag/status` 的 `enabled` 字段是第一手证据。
> **事实来源**:commander 派单转述(eve 屏面报错实测 + brain 服务 REST 面读数)。curator 本面无仓访问、未复跑 ⇒ 命令形与读数串均为转述,引用前回原文/真机。
> **零值纪律**:本条只落判据、键名与读数,不落任何 token/key 值;`provider: local` + WASM 本地模型本身就是「零 API 键」形态。

## 一、症状

- eve 屏面 **context-gateway 的检索类工具**统一报 `{"error":"RAG disabled","code":"RAG_DISABLED"}`:
  `similar_notes` / `find_related` / `context_for_query` / `compare_notes` / `find_orphans` / `find_similar_tasks`;
- 自 **2026-12-11T07:47Z** 起持续,**跨两个 dev 实例**复现 ⇒ 不是单实例偶发;
- **非 RAG 工具全绿**:`search_notes` / `read_note` / `write_note` / `list_notes` 等照常工作。

## 二、归因(裁定)

**裁定:非故障、非回归,是部署时未翻开 RAG 开关。**

- brain 容器本体**运行正常**:`lan-linux2:3000`,Pier 栈 `ccoe-brain`,镜像 `ccoe-brain:v0.9.0-ray.2`,fork 自 `raystyle/brain.md`;
- 服务 REST 面 `GET /api/rag/status` 实测回:
  `{"enabled":false,"provider":"local","model":"Xenova/bge-small-en-v1.5","dim":384,"chunks":0,"lastIndexedAt":null}`
  ⇒ **`enabled:false` + `chunks:0` + `lastIndexedAt:null`**:开关从未打开,也从未索引过一块;
- `vault/.brain/` 落盘面只有 `index.json`(关键词/图谱索引),**无 `vectors.json`、无 `settings.json`** ⇒ 向量面与配置面都没被创建过,与「从未开启」一致,与「开启后损坏」不一致;
- 上游 fork README 判例明载:**RAG 默认关**,须在 **Web Settings → AI/RAG** 手动翻开 `Enable RAG`。

**排除项**:与 lan-win / lan-ubuntu 断电硬件告警**无关**(云端另案;两台恢复前跳过所有连接尝试)。两支症状时间不重叠、面不同,不得互相当证据。

## 三、处置与落地

- **本轮不改配置**:`RAG 开启与否是 owner 决策件`,**挂账 W21.1**,非本轮修;
- 现状**可接受**:检索降级为**关键词全文搜索**(`search_notes` 面),**不影响正常归档作业**;
- owner 若批准开启,落地顺序(上游 README 口径):
  1. Web Settings → AI/RAG 打开 `Enable RAG`;
  2. **Reindex vault**(`chunks` 从 0 起算,`lastIndexedAt` 由 null 变时间戳才算过);
  3. 模型侧:`bge-small-en-v1.5` 走 **WASM 本地**,零 API 键,~34MB 模型**一次性下载后全离线**。

## 四、验收

判「已开启」不靠界面勾选,靠 REST 面读数:

- `GET /api/rag/status` ⇒ `enabled:true`;
- `chunks` **> 0**,`lastIndexedAt` **非 null**(负控:只看 `enabled:true` 而 `chunks:0` 等于「开了没索引」,不算过);
- 检索类工具原先报 `RAG_DISABLED` 的那几个能回结果;
- 非 RAG 工具(`search_notes`/`read_note`)结果**不回归**。

## 五、边界

- **不落值**:只写键名/读数,不写任何 token、key、`*_BEARER` 的值;
- **未复跑**:REST 读数与镜像标签均转述,复现/执行面在真机(执行面 = sysops / operator);
- **不得把降级当通过**:关键词搜索顶住作业 ≠ 检索面验收过;W21.1 未决期间,凡引用语义检索能力的结论都要标「降级面」;
- **不把本条扩成「brain 有 bug」**:凡再次见到 `RAG_DISABLED`,先查 `enabled`,再谈故障。

## 六、注意:中文 vault 的模型选型

`bge-small-en-v1.5` 是**英文模型**(`dim:384`);本 vault **中文为主**,开启前应评估 `embeddinggemma-300m` 或 `bge-m3`。上游 eval 参考:

| 模型面 | nDCG@10 | 跨语言 nDCG@10 |
|---|---|---|
| bge-small (en) | 0.61 | 0.42 |
| EmbeddingGemma | 0.89 | 1.00 |

⇒ **默认模型能跑 ≠ 检索质量够**;W21.1 决策时应把「换模型」与「开开关」一并裁。

## 关联

- 索引:[[ccoe-agent/judgements/README]]
- 挂账:**W21.1**(RAG 开启与模型选型,owner 决策件)
- 同源记录:[[ccoe-agent/devlog]] 2026-12-12 条
- 面归属:检索/读写面走 context 网关(brainmd_*);执行面(容器、REST 探活、reindex)归 sysops / operator
- 上游真源:`raystyle/brain.md` fork README(AI/RAG 默认关 + Reindex 步骤 + 模型 eval)
