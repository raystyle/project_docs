---
adr: true
title: budget-dual-axis-segment-vs-task
status: proposed
date: 2026-12-09
tags: [decision, adr, budget, telemetry, subagent, threshold, granularity]
---

# 预算双轴：判读粒度（段 / 任务）与阈值承载面

> 旧面名对照:self 面 = 现 surgeon 面
> **状态**：t29 于 2026-12-09 裁决**采纳**（按 arch-card 草案落盘）；按裁定 frontmatter 保留 `status: proposed`，采纳事实逐条记在 §14。
> 本卡出判据与规格：**不改代码、不派单、不动阈值表、不动 `instructions.md`**（后者留给改名批同窗口）。
> hc 侧同文：`arch-card-0004`（version 1）。
> 取数面：`otel_query` / org `eve_telemetry` / `eve_traces`@traces + `eve_ops_tools`@logs / `timeRangeSec=21600`。

## §0 开篇结论（现网诊断，先读这条）

**`query=120s` 落在段级（唤醒）p50 = 94.6s 与 p75 = 159.1s 之间 ⇒ 现行阈值表的最低档，主动切掉了约 40% 的正常段。6h 136 条 / 7d 194 条 `subagent_over_budget` 噪声的主因，是最低档定位太低，不是轴选择。**

t29 原话：**「修掉它今夜 136 条噪声会掉大半」**。

⇒ 这条决定本卡的**动作优先级**：重定位阈值（改数值）比补 `axis` 字段（改结构）更早见效，且不依赖任何新字段。**先把最低档从 120s 抬到 160s 量级，再谈 axis 落形。**

## §1 决策项重述（不是「加个 axis 字段」）

**D1（粒度）**：预算的判读单位是**段**还是**任务**。前提是把「段」钉死——
- **段 = 一次唤醒（`invoke_agent <face>`）**，**不是** `agent_run_id`。
- 任务 = 一个根会话（`gen_ai_conversation_id`），现行机制正是这一粒度。

**D2（承载面）**：两种粒度各自的阈值由哪个面承载、谁去读（事件面自证 / span 面旁路查询 / 父侧 span）。现行表把两者混在一句「该子 agent 基预算」里——本卡要拆的就是这句。

**D3（可自证）**：事件面目前**没有任何相关性 id**（§7 修正 B），任何粒度判据都只能是「事件 + 事后查询」；强度上限必须同写。

## §2 取数口径与单位（先钉单位，再谈轴）

```
① 段（会话级）: SELECT agent_run_id, gen_ai_agent_name, count(*) n, sum(duration) active_us,
                  max(end_time) mx, min(start_time) mn
   FROM "eve_traces" WHERE operation_name='agent.step'
   GROUP BY agent_run_id, gen_ai_agent_name
② 唤醒级      : SELECT span_id,duration,start_time,end_time,agent_run_id FROM "eve_traces"
                  WHERE operation_name LIKE 'invoke_agent%'
                 + SELECT reference_parent_span_id p, count(*) n, sum(duration) active_us
                  FROM "eve_traces" WHERE operation_name='agent.step' GROUP BY reference_parent_span_id
③ 任务级      : 按 gen_ai_conversation_id 聚合（子 span 的 conversation_id = 根会话 id，实测成立）
④ 现行表实况  : SELECT tool,tier,budget_ms,count(*),min(elapsed_ms),max(elapsed_ms)
                  FROM "eve_ops_tools" WHERE event='subagent_over_budget' GROUP BY tool,tier,budget_ms
```

**单位坑（比题面多两坑；同一行记录内就有两种单位 ⇒ 三单位表）**

| 字段 | 单位 | 同一行自证 |
|---|---|---|
| `start_time` / `end_time` | **ns** | `1796782243724000000` → `/1e9` = epoch 秒 |
| `duration` | **µs** | `2612000` = 2.612s = (end−start)/1e6 ✅ 同一行自洽 |
| `_timestamp` / `events[]._timestamp` | **µs** | `events[0]._timestamp = 1796782243724000` = `start_time/1000` ✅ 同一行自洽 |

⇒ `Σduration`（µs→`/1e6`）与 `max(end)−min(start)`（ns→`/1e9`）**必须先归一再除**；混算差 1000×，而结果仍「像个秒数」，属静默错。段级效率 min = 0.448 这类尾部值，全靠这个换算才成立。

## §3 两轴实测（三级粒度）

### 3.1 段内：`active/span ≈ 1` ——「换轴」对单段数值几乎无影响

会话级复算（n=81）：效率 p25 = 0.96 / **p50 = 0.984** / p75 = 0.993 / **min = 0.424**。

**结论成立**：步骤背靠背，**段内**没有空转 ⇒「墙钟含等待所以远大于活跃」在**段内**不成立。这条与直观预期相反，是本卡的实测地基。

### 3.2 但「段」按 `agent_run_id` 切会造出假效率

按**唤醒**切（n=88 次唤醒 / 74 会话）：

| 面 | 唤醒数 | 均 span_s | 均 active_s | eff（唤醒级） | eff（会话级，误口径） |
|---|---|---|---|---|---|
| self | 24 | 200.8 | 188.6 | 0.94 | 0.94 |
| exec | 21 | 103.7 | 90.2 | 0.87 | 0.89 |
| vault | 7 | 285.5 | 254.4 | 0.89 | 0.89 |
| **architect** | **7** | **105.0** | **104.6** | **1.00** | **0.53** |
| review | 7 | 71.8 | 71.4 | 0.99 | 0.99 |

**architect 面 0.52 不是「天然长思考」，是多唤醒口径 artifact**：会话 `…41XY1B` 的 span 848.6s 由 **4 次唤醒**（159.9 / 26.5 / 78.6 / 95.8s）构成，唤醒之间的 **487.8s 空档**被并进了「段 span」。按唤醒切，architect 是**全舰最背靠背的面（1.00）**。

### 3.3 任务级：**Σ(全部 agent.step) 会 > 墙钟 ⇒「活跃和 + 间隙和」算式在任务级不成立**

| 根会话 | spans | 墙钟 wall_s | Σ(全部 agent.step)_s | eff | 解读 |
|---|---|---|---|---|---|
| …PPDK82 | 2354 | 1981.3 | 4491.3 | **2.27** | 父子步重叠 + 子 agent 并发 |
| …JR8TMK | 2769 | 2959.2 | 4901.9 | **1.66** | 同上 |
| …Z42X0A | 2200 | 2857.6 | 4368.1 | **1.53** | 同上 |
| …H1MWB7 | 903 | 896.7 | 1053.0 | **1.17** | 同上 |

父步在等子步、多个子 agent 并行（实测多个 `invoke_agent` 的 `start_time` 完全相同 = 同一批 fan-out）⇒ 累加即重复计数。**任务级给不出「活跃和 + 间隙和」两段算式**；只能给「墙钟 = 根自身活跃 + 子段区间并集 + 真间隙（并集须按区间去重）」。这条必须写死，否则实现方会照题面算式写出一张恒 >1 的「效率」表。

### 3.4 三级粒度分位（决策表）

| 粒度 | n | active_s p50/p75/p90/p95/max | span_s p50/p75/p90/p95/max | >120s 占比 |
|---|---|---|---|---|
| **唤醒（真段）** | 88 | 94.6 / 154.4 / 318.6 / 418.3 / 751.8 | 96.1 / **159.1** / 330.6 / **452.6** / 768.4 | **39.8%** |
| 会话 `agent_run_id` | 81 | 111.0 / 187.7 / 358.4 / 448.7 / 751.8 | 121.5 / 214.7 / 400.6 / 618.2 / 848.6 | 46.9% |
| 任务 根会话 | **4** | — | 897 / 1981 / 2858 / 2959 | — |

### 3.5 现行阈值表的运行实况（从事件面读出，不依赖 `instructions.md`）

`subagent_over_budget` 6h **136 条** / 7d **194 条**；档位实测：`query = 120s`、`implement = 300s`、`deploy = 900s`，另有 `intervene_2x = 240s`、`hardstop_3x = 360s`。**同一 `task_id` 常见 3 连上报**（例 `self-c08nd2`：120003 → 300011 → 900011，单调递增 ⇒ 累计量、跨档不重置）。

## §4 决策：段级为准，且「段」= 一次 `invoke_agent`（唤醒）

（t29 裁决 1，逐条见 §14）

- **判读单位 = 段（唤醒）**。判据量 = 该次唤醒的 `spanMs`。
- **`agent_run_id` 明确是错误粒度**：74 个非根会话里 **11 个含 2–4 次唤醒**，按 `agent_run_id` 聚合会把多次唤醒与之间空档并成一段（architect 面 0.53 即此 artifact）。
- **任务级不做 2x/3x 判据**，只保留三个信号位：**墙钟看门狗**（任务总时长越过人定的天花板就报一次）+ **父子比**（Σ子段 span / 任务墙钟）+ **并发度**（同窗并行子段数）。信号位**不产生「慢子 agent」判决**。

## §5 阈值建议与「进表口径」

### 5.1 建议值（标分位 / n / 外推风险）

| 粒度 | 建议值 | 由哪个分位推出 | n | 外推风险 |
|---|---|---|---|---|
| **段级 watch** | **≈160s** | 唤醒 span p75 = 159.1 | 88 | 中低：单机、单模型 `ds-cx-flash`、6h 窗、11 面 |
| **段级 escalate** | **≈450s**（±30s 不稳） | 唤醒 span p95 = 452.6 | 88（>452s 仅 4 条） | **中高**：尾部样本太少，分位在抖 |
| 段级 hardstop | 沿用现行（360s / 900s） | — | — | 数据不支持：6h 内无 >900s 唤醒段（max 768.4），**deploy 档从样本推不出来**，如实写「沿用、未验」 |
| 任务级 2x/3x | **不设**（§4） | — | 4 | 极高：n=4 不足以立任何阈值 |
| 任务级墙钟看门狗 | 参考 p90 = 2929s（仅参考） | 任务 wall p90 | 4 | 极高：只作信号位，不作判据 |

**对齐诊断**：`query=120s` 位于唤醒 p50 与 p75 之间 ⇒ 切掉约 40% 正常段；`implement=300s` 贴近 p90（330.6s）⇒ 约 12.5% 触发；`deploy=900s` 在 max 之外（实测 deploy 档事件 elapsed 900031–903257，而 span 面同窗最长唤醒 768.4s ⇒ 两面对不上，见 §13-6）。

### 5.2 进表口径（**本节是给 self 面实施用的规格；本卡不实施**）

**① 这是「新增一条段级轴」，不是「替换 query/implement/deploy 三档」。二者不是同一形状：**

| 维度 | 现行三档 | 新增段级轴 |
|---|---|---|
| 分类键 | `tier`（query / implement / deploy，dispatch 时声明的任务类型） | `axis = segment`（判读粒度） |
| 判量 | `elapsed_ms`（**任务累计**，跨档不重置） | `spanMs`（**单次唤醒**墙钟） |
| 档数 | 单值 `budget_ms` 一档 | 两值 `watch_ms` / `escalate_ms` |
| 上报次数 | 同任务 3 连（120 → 300 → 900） | **每次唤醒至多 1 条** |
| 与另一维关系 | — | 与 `tier` **正交**：段级判据**不吃 tier**（span 面无 tier，见 §13-1），故不存在「段级 query 档」这种组合 |

⇒ 若实现方按「替换三档」落：会丢掉 `tier`（任务类型）维，并把两值表硬塞进单值字段。**这种落法必须拒绝。**

**② 字段语义（表位置/字段名由 self 面按现行阈值表落点定，本卡只钉语义）**：
- `axis = "segment"`；`unit = "一次 invoke_agent（唤醒）"`。
- `watchMs = 160000`、`escalateMs = 450000`（**建议值，最终值 owner 定**）。
- 判据量 `spanMs`；`activeMs` 只作附带指标入库，**不设阈**；`measuredBy` 必填（`span|event`），防「拿不到 active 就用墙钟顶上」。
- 去重键 = `sessionId + wakeupIndex`（对应 `invoke_agent` span 的唯一性）；**现行「同任务 3 连」在段级轴下必须废止**。
- 单位：表内一律 **ms**；`activeMs = Σduration(µs)/1000`，`spanMs = (end−start)(ns)/1e6`。

**③ 实施方 = self 面**（t29 落表动作另派）。**本卡只出规格，不含任何实施**。

## §6 误报后果对照（两害相权）

| 判据 | 漏什么 | 误什么 | 现网证据 |
|---|---|---|---|
| **段级（唤醒）** | 「多段续单拖很久」（architect 848.6s 会话、4 次唤醒各 ≤160s → **全绿**） | 几乎不误：单次长 burn 真慢，抓得到 | self 751.8s / 203 步 / **1 次唤醒** → 该报 |
| **任务级** | 基本不漏长任务 | 把**父在等 / 人在回执 / 并发扇出**记成子 agent 病；同任务 3 连上报 | 父侧 `execute_tool eve__task_wait` 6h **118 条、max 300.2s**，这段等待**直接计入** `elapsed_ms` |

**选段级**，三条理由：
1. 段内两轴等价（eff≈1）⇒ 阈值**单值可承载、口径唯一**；任务级「活跃和」会 >1（§3.3），算式本身失效。
2. 任务级墙钟含**父在等**（实测 `task_wait` 118 条）与人回执 ⇒ 与「子 agent 病」不同源，用同一张表判必然误报。
3. 样本量：段级 n=88 可出分位；任务级 n=4，任何阈值都是拍脑袋（违反「按实测分位校准、不要拍脑袋平移」）。

## §7 `axis` 字段最小形 + 实现难度（两条对原前提的修正）

### 7.1 字段形（最小集）

```json
{
  "event": "subagent_over_budget",
  "axis": "segment",
  "unit": "segment=一次 invoke_agent（唤醒）",
  "tier": "query|implement|deploy",
  "tool": "architect",
  "taskId": "architect-8dpsj9",
  "sessionId": "session_01M9C7RWJPBADHNN65N241XY1B",
  "wakeupIndex": 2,
  "traceId": "…", "spanId": "…",
  "spanMs": 159867,
  "activeMs": 159442,
  "steps": 8,
  "measuredBy": "span",
  "budgetMs": 160000,
  "elapsedMs": 159867,
  "overBy": 0
}
```

（`event` 名不动——改名归改名批；`tier` 只作标注，不参与段级判决，见 §5.2-①。）

### 7.2 修正 A：父侧「看不到子段边界」**不成立**

父会话里每段都有一条 `execute_tool <face>` span，子侧 `invoke_agent <face>` 以 `reference_parent_span_id` 指向它（实测 architect：父 span 165.9s 包住子 invoke 154.6s）。⇒ **段边界两端都现成可读**，不需要新口径，也不需要「让父侧长出新事件」。

### 7.3 修正 B：`call.settled` 这个 join 目标**不存在**

`eve_ops_tools` 7d 枚举只有两类事件：`tool_call`（4489）/ `subagent_over_budget`（194）——**没有 `call.settled`、也没有 `task.started`**；span 面 81 种 `operation_name` 里同样没有。⇒「父侧 `activeMs` 需 join `call.settled` 面」这依赖是空中楼阁，**从设计里删掉**。

### 7.4 真实实现难度（如实写，不是一行改动）

1. **事件面零相关性 id**：`tool_call` / `subagent_over_budget` 都不带 session / trace / span ⇒ 事件 × span **无法 join**，只能靠 tool + 时间窗对时（不确定度 ±秒级）。补 id 是跨面改造，**1 天量级**。
2. **`activeMs` 只能由 span 面算**（Σ 子 `agent.step`）；事件面拿不到 ⇒ 要么事件面直读子 span（同进程可、事后/跨进程不可），要么旁路查询回填（有延迟，判据变软）。
3. **`tier` 只在事件面、span 面没有 tier 属性** ⇒ 分位只能按 face 出、**不能按 tier 出**（§5.1 的 160/450 是「全 tier 混算」值，与现行 tier 制不同轴，见 §13-1）。

## §8 决策依据 / 反证（被推翻的三条题面前提，保留骨架）

| # | 原前提 | 实测结论 | 依据 |
|---|---|---|---|
| **R1** | 「architect 面效率 0.52 = 天然长思考，可当负控」 | **推翻**：按唤醒切 eff = **1.00**；0.52 是 `agent_run_id` 把 4 次唤醒 + 487.8s 空档并段的 artifact | §3.2 |
| **R2** | 「父侧目前看不到子段边界，需 join `call.settled` 才能补 `activeMs`」 | **推翻两条**：① 父侧已有 `execute_tool <face>` span 包住子段（边界现成）；② `call.settled` 在事件面/span 面都不存在 | §7.2 / §7.3 |
| **R3** | 「任务级可给『活跃和 + 间隙和』两段算式」 | **不成立**：Σ(全部 agent.step) > 墙钟（eff 1.17–2.27，父子重叠 + 并发扇出）⇒ 任务级无「活跃和」可用 | §3.3 |

> t29 评语（保留）：R1 若写进负控，会推出「低效率面放宽阈值」的结论，**方向正好反了——差点把结论带反**。R1 是本卡最有保留价值的一条。

## §9 负控（可失败）

| # | 构造 | 通过判据 | 失败说明 |
|---|---|---|---|
| **A 段级正抑制（关键）** | architect 会话 `…41XY1B`：墙钟 848.6s，4 次唤醒 159.9 / 26.5 / 78.6 / 95.8s，唤醒级 eff = 1.00 | 段级**全绿**（各唤醒 ≤ watch）；任务级判据**必红** ⇒ 两种粒度必须给出**不同判决** | 段级红 ⇒ 判据仍在按会话墙钟切；任务级不红 ⇒ 粒度没真改 |
| **B 真慢必报** | self `3d8722984702660d`：751.8s / 203 步 / **1 次唤醒**（span 768.4s） | 段级**必红**（> escalate） | 不红 ⇒ 阈值上界被抬到无意义 |
| **C 空转可测** | 人造一段：步背靠背但单步 > 1 个阈值，或段内 eff 掉到 0.5 | 段级**必红** | 不红 ⇒ 说明只测了墙钟，`activeMs` 没真进判据 |
| **D 推翻项（保留）** | architect 面 eff 0.52 | 按唤醒切为 **1.00** | 把 0.52 当「天然长思考」写进负控 ⇒ 会得出「低效率面放宽阈值」 |

**历史事件会不会重判（判断，非定论）**：**不建议回溯改判**。7d 194 条旧事件无 `activeMs`、无 tier↔span 关联，重判只能按 `elapsed_ms` 平移 ⇒ 等于「用新表给旧账重贴标签」，会造出「136 条里 X 条是误报」的假精确。建议：旧账只做一次性**离线标注、不写回事件流**；新表只对 t0 之后生效（t0 = 阈值表生效时刻，owner 定）。统计旧账时**必须按 `task_id` 去重**，否则任务数被放大 3×。

## §10 坑清单

| 坑 | 避法 |
|---|---|
| **三单位混算**（ns / µs / `events` µs） | 先归一再除；脚本断言 `duration*1000 == end-start` |
| 按 `agent_run_id` 当「段」 | 74 会话里 **11 个多唤醒**（2–4 次）⇒ 段必须 = `invoke_agent` |
| 任务级把 `Σ(全部 agent.step)` 当活跃 | 实测 eff **1.17–2.27 > 1** ⇒ 必须区间并集去重，或干脆不给任务级活跃 |
| `call.settled` / `task.started` 当现存依赖 | 7d 枚举不存在；引依赖前先枚举事件名 |
| 事件面当可 join | 事件**零 id**；任何「事件 × span」结论须同写强度上限 |
| 3 连上报 | 统计按 `task_id` 去重；一张慢任务 ≠ 3 条告警 |
| `budget_ms = 80/120` + `tier = intervene_2x/hardstop_3x` 共 10 条（`task_id`：`call_parent_1`、`call_00_aaRet…`、`call_05_hp5qq…`） | 疑似**单位错位或自测样本**混入生产流 ⇒ 需 owner 认账，**别计入误报基线** |
| `WHERE _timestamp >= …` | OO 静默忽略（decision-0028 §8 已立）；窗口只靠 `timeRangeSec` |
| `streamType` 不对齐 | traces 流不传 `streamType=traces` → 20002，会被误读成「流丢了」 |
| 事件 `elapsed_ms` 达 903s 而 span 面最长唤醒 768.4s | 两面对不上（窗口截断或钟差）⇒ 别拿事件 elapsed 当 span 墙钟 |

## §11 验证锚

1. **单位自证**：任取一条 span，`(end_time−start_time)/1000 == duration`，且 `events[0]._timestamp == start_time/1000`。
2. **三级粒度可复现**：`execute_tool <face>`（父，段边界）→ `invoke_agent <face>`（子，`reference_parent_span_id` 指父）→ `agent.step`（`reference_parent_span_id` 指 invoke）。
3. **段级分位可复算**：p50 96.1 / p75 159.1 / p90 330.6 / p95 452.6（n=88），取数形见 §2-②。
4. **任务级 eff>1 可复现**（`…PPDK82`：2354 spans / wall 1981.3 / Σactive 4491.3 = 2.27）。
5. **现行表实况可查**：`(tier,budget_ms)` = query 120000 / implement 300000 / deploy 900000 / intervene_2x 240000 / hardstop_3x 360000。
6. **负控 A 断言语义**：同一任务上段级全绿 + 任务级红——两种粒度必须给出不同判决，否则粒度没真改成。

## §12 连带改动（谁动、要不要人批）

1. **阈值表**：本卡只给建议（段级 160 / 450）与进表口径（§5.2），**owner 定值**，不擅改。
2. **`instructions.md`**：**本批不动**（t29 原话，留给改名批同窗口）；卡内只留一句「axis 措辞待改名批」。
3. **落表实施**：另派 **self 面**；本卡只出规格，不含实施。
4. **事件形补 id**（`traceId/spanId/sessionId/wakeupIndex/axis/measuredBy`）：代码面，需立项 + owner 批。
5. **span 面补 `tier` 属性**：否则阈值永远无法按 tier 校准（当前 tier 与分位不同轴）。
6. **台账/索引**：归 librarian，本面不写。
7. **闸门性质**：本卡是**软判据**（与 decision-0028 §8 同族），无机器落点；硬闸下批。

## §13 取证缺口

1. **`tier` 不在 span 面** ⇒ 分位只能按 face 出、不能按 tier 出。§5.1 的建议值是**全 tier 混算**，与现行 tier 制**不同轴**，**不能直接替换三档**。*（t29 裁决 3：不阻塞落盘；分位与 tier 暂不同轴，卡内明示。）*
2. **`task_id` ↔ `agent_run_id` 无映射面**（`self-wm963r` vs `session_01M9…`）⇒ 事件与 span 的关联只能靠 tool + 时间窗。*（同上：不阻塞落盘。）*
3. **样本口径差**：题面 78 段 / 效率 n=72；本面 81 段 / 88 唤醒 / 74 会话；另有 7 个会话的步父不是 `invoke_agent` span（父是父会话自身 step 或 trace 根）⇒ 需一次口径对账，才能定「段」的边界异常率。
4. **外推面窄**：单机、单模型 `ds-cx-flash`、6h 窗、11 面；跨模型 / 跨机 / 夜间低负载未验。
5. **`call.settled` 能否有**：本 org 7d 内不存在；若仍要这条依赖，需先立事件源。
6. **事件 `elapsed_ms` 903s vs span max 768.4s** 的差，未定位是窗口截断还是钟差。

## §14 采纳记录（t29，2026-12-09，逐条）

1. **粒度钉死**：**段级为准，且「段」= 一次 `invoke_agent`（唤醒）**。`agent_run_id` 明确写为**错误粒度**——74 个非根会话里 11 个含 2–4 次唤醒，按会话聚合会并段（architect 面 eff 0.53 即此 artifact）。
2. **阈值进表**：**160s / 450s 进表**（段级 watch ≈160s、escalate ≈450s）；**任务级不做 2x/3x 判据**，只留「墙钟看门狗 + 父子比 + 并发度」信号位。进表口径见 §5.2——**明写这是新增的段级轴，不是替换现行 query/implement/deploy 三档**（两者形状不同：分类键 / 判量 / 档数 / 上报次数四项全不同）。**落表动作另派 self 面，本卡只出规格。**
3. **两个缺口登记**：`tier` × span、`task_id` ↔ `agent_run_id` 映射写进 §13（1/2 条），并标注**不阻塞落盘**、**分位与 tier 暂不同轴**。
4. **现网诊断单独成节并加粗**：见 §0——**`query=120s` 落在唤醒 p50(94.6s)–p75(159.1s) 之间 ⇒ 主动切掉约 40% 正常段；6h 136 条 / 7d 194 条噪声的主因是最低档定位太低，不是轴选择**。t29 原话：「修掉它今夜 136 条噪声会掉大半」。

> 另：t29 要求保留 §8 的「推翻三条题面前提」骨架，其中 **R1（architect 0.52 是会话级 artifact）**被点名「差点把结论带反」，为该节最有保留价值的一条。
> frontmatter 按裁定保留 `status: proposed`（采纳事实记在本节，不靠 status 位）。

## §15 根裁三态

- ☑ **采纳**（t29，2026-12-09）：段级为准 / 段 = 一次唤醒 / 160–450 进表（新增段级轴，非替换三档）/ 任务级降信号位 / 两缺口登记不阻塞。
- ☐ 退回（理由：）
- ☐ 待补（缺：§13-1 `tier`×span、§13-2 `task_id` 映射、§13-3 样本口径对账、§13-5 `call.settled` 是否立源）

> 本卡边界：不改代码、不派单、不动阈值表、不动 `instructions.md`、不碰凭据面。**「阈值进表」属代码/配置面动作，待 self 面实施，本卡只出规格。**
