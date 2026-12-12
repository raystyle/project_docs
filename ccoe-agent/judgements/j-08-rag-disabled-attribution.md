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

## 七、闭环注记(2026-12-12 已修,方案 B)

> **一句话**:J-08 的「开关从未开」已于 2026-12-12 由 **方案 B(自建多语嵌入端点)** 闭合;`enabled:true` + `chunks:2902`,中文语义命中实测成立。本节只记落地形、破局与判例,**不改前六节正文**(归因与排除项仍按当时证据成立)。

### 7.1 owner 裁定:走方案 B(多语嵌入),不走 Wasm 默认模型

- **裁定 B**:嵌入走**多语模型**(`embeddinggemma-300m`),由 §六 的选型评估直接落地 —— `bge-small-en-v1.5`(en,384 维)不满足中文 vault 面。
- **最终形**:
  - 宿主 = **lan-linux(NUC11PAHi7)**;**裸 `llama-server`**(`llama.cpp` build **b13171**)直绑 **`192.168.88.12:8091`**;
  - 模型 = **`embeddinggemma-300m` Q8**(sha256 `b5ce9d77…490d63`);
  - 协议 = **OpenAI 兼容 `/v1/embeddings`**;维度 **768**;
  - 资源闸 = systemd **`MemoryMax=1G`**。
- **不是最初设想的 Ollama**:两次改道都由实测挡回 —— ①**出网带宽阻断**(模型拉取面不可行);②**CPU 段位不足**(原宿主跑不动 reindex)。owner **两批**:先批 **B**,后批**迁 lan-linux**。

### 7.2 中途两处破局

**a) 宿主换位:lan-linux2(i7-10710U)扛不住 reindex**

- 现象:reindex 期 **load 4.91**,索引跑不完 ⇒ 不是配置问题,是算力不够;
- 处置:嵌入服务**整体迁 lan-linux**(owner 裁),原机降为冷备。

**b) `vectors.json` 索引库活锁(含一条真相修正)**

- **旧读法(作废)**:「头部 `dim:384` + `incompatible:true` = 索引库与 768 维端点不兼容」。
- **真相**:该 384 头是**索引跑动中的中间态** —— `brainmd` **只在收口那一刻**改写头部;
- **死结成因**:嵌入端点被 **SIGBUS** 打死后,**上一轮索引永远收不了口** ⇒ 头部**永留 384**;
- **破法**:清库(**`vectors.json` 改名备份**)+ **空载重启** + **干净全量重建**(先证端点活着,再让索引跑,顺序不可倒)。

### 7.3 验收(A4 全绿 + 语义实测)

| 面 | 读数 | 判定 |
| --- | --- | --- |
| 开关 | `enabled:true` | ✅ |
| 索引量 | `chunks:2902` | ✅ |
| 收口时点 | `lastIndexedAt:1797064269351` | ✅ |
| 待重建 | `needsReindex:false` | ✅ |
| 末次错误 | `lastError:null` | ✅ |

- **语义命中(中文实测,非关键词)**:`similar_notes` 以「威胁巡检发现遥测停报」为查询,命中 **`threat-fingerprints`** 等**三条**,score **0.74–0.77**;
- **全量重建读数**:**270 notes / 0 skipped**,耗时 **33 分 10 秒**;
- **口径**:验收按本页 §四 原判据(不靠界面勾选,靠 REST 读数)+ 上述语义命中项;「关键词能搜到」不作过线证据。

### 7.4 残件与回滚位

| 件 | 位置/状态 | 处置 |
| --- | --- | --- |
| 三份 `.bak`(共 **67MB**) | `vault/.brain/lance/` | **待清**(占位件,清前确认现行索引健康) |
| lan-linux2 冷备(二进制 / unit / key) | 原宿主 | **`enable` 即回滚** |
| ollama | **`disabled`**,二进制保留 | 让位,不删 |

### 7.5 两条运维判例(可复用,已入本节即算入账)

1. **断点续传会打穿 mmap 持有者** —— `curl -C -` **就地续写**正在被 mmap 的文件,会**SIGBUS 直接废掉模型**;`resume` 前**必须确认无残留写手**,且是**双向确认**:本地 `kill` 前先确认**远端不再写**,远端重启前先确认**本地不再拉**。
2. **`lastError` 是粘性字段** —— `rag/status` 的 `lastError` **成功后不回清**,**只有进程重启能清**;因此见到有值**先判历史残留、再判现行故障**,不得直接当「此刻还在错」。

### 7.6 挂账(DHCP 风险,**2026-12-12 同日已闭合**)

- **原挂账**:`192.168.88.12` 是**租约地址**(`valid_lft` **16min**)⇒ **地址漂移即断 RAG**,而 RAG 断是**静默降级**(检索类工具报错、非 RAG 工具照常),容易被当成新故障;遇到再判时先查本条;
- **原待 owner 项**:路由器侧做 **IP 保留**,或改绑 **tailnet IP**(二选一);当时**未处置**。
- **闭环(2026-12-12 同日)**:owner 已在路由器对 **lan-linux**(MAC **`1c:69:7a:a5:e1:ca`**)完成 **IP 绑定 → `192.168.88.12`** ⇒ **地址漂移风险已消**,本挂账闭合;
- **同日实测(服务健康)**:嵌入端点回 **401**(鉴权生效,**未带 key 的预期拒绝**,非服务故障)+ **响应 0.3ms** ⇒ 端点在线、鉴权在位。

### 7.7 边界

- **零值纪律**:本节只出**键名 / 路径 / 端口 / 维度 / 计数 / 时点 / sha256 前缀 / MAC 地址**,零值、零 token;
- **执行面归属**:装、迁、清库、重建、路由器 IP 绑定由 sysops / operator / owner 执行;curator 只做本节归档,**未复跑**;
- **不改历史**:前六节(归因 = 开关未开、排除项、边界)保持原样 —— 当时证据成立,本节是**后续状态**,不是对旧判据的推翻;
- **不得反推**:本条闭环**不证**「§六 的模型选型评估有错」,方案 B 正是按 §六 结论执行的;
