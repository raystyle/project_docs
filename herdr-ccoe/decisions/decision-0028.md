---
adr: true
title: cred-rotation-consumer-face-and-silent-degradation
status: proposed
date: 2026-12-09
tags: [decision, adr, cred, rotation, telemetry, degradation, coverage-gap]
---

# 轮换的消费方配置面清单 + producer 侧静默降级的机读发现

> **状态**：t29 于 2026-12-09 裁决**采纳**（按 v2 + 补充 A/B/C 落盘）；按裁定 frontmatter 保留 `status: proposed`，采纳事实记在 §15。
> 取代 v1 `cc-org-telemetry-zero-ingest-watchdog`（其"org 级零摄入"前提已被 A3 数据证伪，见 §3）。
> 本卡出决策与判据：不改代码、不派单、不碰凭据值。
> hc 侧同文：`arch-card-0003`（version 1）。

## 0. 时间锚纪律（先读）

- 一切时刻取 **OO 服务端 `_timestamp` 或文件 mtime**；账本 `observed_at` 超前真钟 1h46m~2h16m 的条目（11:35 / 11:40 / 12:05 +08:00）**不作锚**，只作规则参考。
- 本轮取数锚 = **2026-12-09T01:57Z**（行为验：`eve_telemetry` 两腿 01:56:58.260Z / 01:56:58.572Z 活写）。
- 判「恢复」只认**流里出现新样本**，不认配置文件/环境变量写对了（反例活证见 §8）。

## 1. H6 定义（升格）→ 紧随其展开：消费方配置面清单 C1–C5

**H6（定义性表述）：轮换的交付物不是"改好的密码"，而是一张"消费方配置面清单 + 逐端行为验"。**

（此句按**定义**使用，不是主张/描述：**凡不能产出该清单并逐端验完的轮换，按定义即未完成**。下面 C1–C5 就是该定义在本舰队的展开；字段形见 §7，验收判据见 §12。）

### 1.1 前提结构事实

CC 的"插件 env 段（endpoint / 两个 exporter）"与"ambient 认证头"是**两个不同真源**：
`~/.config/harness-plugins/otel.env` **只有 1 个键 `OTEL_EXPORTER_OTLP_HEADERS`**（无 endpoint、无 `OTEL_METRICS_EXPORTER`、无 `OTEL_LOGS_EXPORTER`）。
⇒ 轮换只覆盖后者；"改一处就全好了"的假设不成立。

### 1.2 C1–C5 清单

| # | 消费方 | 承载文件（配置真源） | 键名 | 谁 reload（生效条件） | 行为验形态（唯一正解） |
|---|---|---|---|---|---|
| C1 | CC 进程（本轮 pid 21247，启动 Dec 7 17:41） | `~/.claude/settings.json` → `env` 段 | `OO_INGEST_HEADERS`（14:55 前有 → 00:09 后无）→ 01:13:41Z 起 `OTEL_EXPORTER_OTLP_HEADERS`(len=108) | **无热生效**：env 启动时定型，改文件必须**重启该 CC 进程** | `cc_telemetry` 7 条 `claude_code_*` metrics 出现新样本（`max(_timestamp)` 前进且 age<900s） |
| C2 | CC 侧 exporter 参数 | `~/.config/harness-plugins/otel.env` | 仅 `OTEL_EXPORTER_OTLP_HEADERS` | 新会话 source（`plugins/config/scripts/hook.sh`、`plugins/herdr/scripts/herdr-mcp.sh`）；在跑会话不生效 | 同上（新样本到账） |
| C3 | eve 进程 | `~/.config/ccoe/env/eve.env` | 5 键（ingest 头部 + 回落凭据） | 进程启动注入；改文件需**重启 eve** | `eve_telemetry` 两腿（`eve_ops_tools`@logs / `eve_traces`@traces）新样本到账 |
| C4 | eve 代码回落链 | `agent/instrumentation/openobserve.ts:5-7` | `OO_INGEST_HEADERS` → `OO_ROOT_EMAIL`/`OO_ROOT_PASSWORD` → **全缺位 = 本目标不挂（静默降级）** | 代码级（需重启进程） | §6 的 `otel_degraded` 信号 + C3 到账 |
| C5 | 各容器 env | 各 compose/env 文件 | 同族 `OO_*` / `OTEL_*` | 容器重启 | 各自 org 新样本到账 |

### 1.3 轮换 job 动作形（硬闸 D1）

① 改真源 → ② **写回金库** → ③ 按 C1–C5 逐端 reload/重启 → ④ **逐端行为验（看流，不看文件）**；
**任一端未验 ⇒ 轮换命令 `exit` 非零**。清单必须含**在跑进程**（C1 本轮就是"文件已改对、进程跑了 1d16h 没吃到"）。

## 2. 根因链（新地基）

| # | 时刻 (UTC / OO 钟) | 事件 | 锚 |
|---|---|---|---|
| R1 | 2026-12-08T15:49:42Z | `~/.claude/settings.json` 被写入（轮换 job） | 备份名 `settings.json.bak-rot-20261208T154942Z` 自证（`rot`=轮换）+ 文件 mtime |
| R2 | 14:55 → 00:09 键集差 | 该文件 `env` 段：前有 `OO_INGEST_HEADERS`，后无；今晨 01:13:41Z 再写才有 `OTEL_EXPORTER_OTLP_HEADERS`(len=108) | exec 面键名差（值未打印） |
| R3 | +3.1s → 15:49:45.093Z | CC 遥测最后一批（7 条 metrics 同微秒；`default`@logs 15:47:59.407Z） | 本面直测 |
| R4 | +8.4s → 15:49:50.789Z / 15:49:51.378Z | eve 旧配置遥测最后一批（traces / logs） | 本面直测 |
| R5 | 机制 | `agent/instrumentation/openobserve.ts:5-7`：认证 = env `OO_INGEST_HEADERS`，缺位回落 `OO_ROOT_EMAIL/OO_ROOT_PASSWORD`，**全缺位 = 本目标不挂（静默降级）**；`:31-33`：ingest token 只对 ingest 路径有效、读面 401，故写入面独立成 org，CC 遥测留在 `cc_telemetry` | 代码原文 |
| R6 | +36m43s / +36m49s → 16:26:33.648Z / 16:26:40.502Z | eve 在 `eve_telemetry` 新 org 第一条 | root 取证（本面已复核两腿现活写，见 §10-A4） |
| R7 | 2026-12-09T01:13:41Z | `settings.json` 写入新 `OTEL_EXPORTER_OTLP_HEADERS`；但**发遥测的 CC 进程 pid 21247 = Dec 7 17:41 启动、已跑 1d16h，settings 改动对它不热生效** | root 取证（进程启动时刻） |

⇒ **H-D 成立**：轮换 job 改了 producer 侧配置真源，producer 静默降级；**服务端与凭据全程健康**。

## 3. 被排除 / 被推翻的（含本卡 v1 自纠）

| 旧结论 | 现结论 | 依据 |
|---|---|---|
| org 级零摄入 | **证伪**：该 org 接受过写 | `cc_telemetry/eve_probe`@logs 1 条 `_timestamp=2026-12-09T00:23:34.569Z`（本面独立复核 `1796775814569143`，n=1） |
| — 强度上限（引用时必须同写） | `_timestamp` 是**客户端事件时刻** ⇒ 只证"通道接受过写"，**不证写发生在那一刻** | 同上 |
| 平台级事件 | **排除**：同窗切片 [15:48Z,16:27Z] `pve_mcp.default`@logs 落 1936 行（137516−135580） | root 取证 |
| **H-B 凭据失效** | **排除**：org passcode 在 OTLP 面 `POST /api/cc_telemetry/v1/logs` 带非法 body → **400（认证已过）**，与 root Basic 逐字节同形；`Bearer`/`Basic(passcode)` 两形 401；假口令 401（阴性对照有效）；`observe streams` 200 | root 取证 |
| 同窗另一条腿 | `llm_telemetry/llm_gateway_request` 在 [15:49Z,16:26Z] **0 行**（宽窄窗均 779）⇒ 15:49Z 是**多消费方共起点** | root 取证 |
| H-A / H-B / H-C | **全部作废** | 上四行 |
| **v1 的 org 级共死判据 + "eve 两腿当 org 内对照腿"** | **作废**：eve 两腿自 15:49:50Z 起同样 stale，org 内**没有活腿**；相应负控前提一并证伪（§10-M1） | 本面直测 |
| v1 的"org_state 单一健康位" | **语义作废**：把诊断压在 org 位会把"producer 没推"误读成"接收面坏了"（v1 正是这个方向） | §9 |

## 4. 决策项

- **D1（预防面 / 硬闸）**：凭据轮换必须连带 **producer 配置面清单**并**逐端行为验**；任一端未验 ⇒ `exit` 非零。（清单 = §1 H6 定义 + §7 字段形）
- **D2（发现面）**：**"静默降级"必须可被机读发现**——代码里"全缺位 = 静默降级"要长出显式 `degraded` 信号；服务端到账断言作第二条腿。
- 不再是"org 静默多久要告警"：org 静默只是现象，不是可诊断对象。

## 5. 方案分层与取舍

| 层 | 作用 | 形态 | 性质 | 谁改 |
|---|---|---|---|---|
| **L1 轮换清单（预防）** | 让"改配置"不可能只改一半 | §1.2 清单 + 逐端重启 + 逐端行为验，未验 exit 非零 | **硬闸** | 轮换 job 属主（cred 面） |
| **L2 producer 自报降级（可见）** | 让"静默"这个失败形态消失 | 启动 banner `otel=degraded` + `eve_ops_tools` 一条 `otel_degraded`（只报键名，不报值） | 软信号 | 代码面（`agent/instrumentation/`） |
| **L3 到账看门狗（事后）** | 兜住 L2 覆盖不到的部分（**CC 是第三方客户端，改不了代码**） | §8 断言 + §9 契约 | 本批软闸，下批硬闸 | 巡检面（`fleet-status` / monitor） |

**选了这三层组合**，理由：本轮三重失效恰好对应三层各缺一条——L1 缺（job 只改文件不验端）、L2 缺（代码把缺位写成静默）、L3 缺（静默 10h 靠人捞）。
**否决**：①只做 L3（v1 的路子——能报"静默"，但永远解释不了"为什么"，CC 侧改不了代码就永远靠猜）；②只做 L1（清单靠人执行，漏项仍静默且无检测）；③把 CC 侧改成 sidecar/常驻（逆客户端直推形态，新增常驻面与凭据面，L1 漏项照样静默）；④提高 metrics 采样率（偏题）。

## 6. 静默降级的机读发现

- **现状（病灶）**：`agent/instrumentation/openobserve.ts:5-7` 注释自己写明「全缺位 = 本目标不挂（**静默降级**）」⇒ 失败被**设计成不可见**。本轮 10h 静默，这条是直接成因。
- **要求**：缺键时不得静默。最小形两件：
  1. **本地 banner**：启动打 `otel=degraded`（与 `eve-dev-env` 现有 `otel=ready` **同族词**，便于 grep/断言）；
  2. **到账事件**：往 `eve_ops_tools` 打 `event=otel_degraded`，字段 `missing_keys=[...]`（**只报键名，不报值**）。
- **两条腿不可互相替代**：degraded 事件走的就是同一条 OTEL 通道——通道坏了它也发不出 ⇒ 本地 banner 是必须的第二条腿；banner 在 stderr，无人值守时没人看 ⇒ 事件是必须的第一条腿。
- **机读判据**：`eve_ops_tools` 出现 `event=otel_degraded` 且 `missing_keys` 非空 ⇒ watch/escalate（本批软闸），**与到账看门狗是否绿无关**（降级状态下看门狗本来就是绿的）。
- **边界**：CC 是第三方客户端，**改不了代码** ⇒ L2 对 CC 腿零覆盖，CC 腿只能靠 L1 + L3。不许把 L2 当万能。

## 7. `consumers.json` 字段定义 + `rotated_at` 写入口（本卡给出）

### 7.1 现状缺口（已实测，作为本节的立项依据）

- H6 里只有**文字内容清单**，**没有字段清单、没有 `rotation_id`**；
- `ccoe secrets rotate` **未实现**（`secrets --help` 9 个子命令无 `rotate`）；
- 全舰队 `find -name consumers.json` **0 命中**。

⇒ 本卡给的是**字段定义与落点规格**；实现（命令、写盘、校验）属代码面，需单独立项。

### 7.2 字段定义

```json
{
  "schema_version": "consumers/1",
  "rotation_id": "<rotation-id>",
  "rotated_at": "<ISO8601Z>",
  "secret": "<逻辑名，禁止写值>",
  "truth_source_written_at": "<ISO8601Z>",
  "drift": {"checked_at": "<ISO8601Z>", "kv_copy_stamp": "<ISO8601Z>", "drift_seconds": 0},
  "stamped_at": "<ISO8601Z>",
  "consumers": [
    {
      "id": "c1-cc-settings-env",
      "face": "C1",
      "file": "~/.claude/settings.json",
      "section": "env",
      "keys": ["OO_INGEST_HEADERS"],
      "reload": "process-restart",
      "reload_targets": ["pid-list 由轮换执行时枚举，禁止写死"],
      "verify": "cc_telemetry/claude_code_* metrics 新样本到账（max(_timestamp) 前进且 age<900s）",
      "state": "pending|reloaded|verified|skipped",
      "skip_reason": null,
      "verified_at": null
    }
  ]
}
```

| 字段 | 必填 | 语义 / 用途 |
|---|---|---|
| `rotation_id` | ✅ | 一次轮换的唯一标识；与 `rotated_at` **同级**。用于把"这次轮换"与它影响的每一端绑定。 |
| `rotated_at` | ✅ | **语义 = 轮换被执行的时刻**（不是改文件时刻、不是发现时刻）。ISO8601 **带时区**。**用途句：用于把任何一端的断流 / 401 / 零摄入断点对时到具体一次轮换。** 占位示例一律写 `"<ISO8601Z>"`，**不得造假事实**。 |
| `secret` | ✅ | 只写**逻辑名**（如 `openobserve_root_password`），**禁止写值/指纹**。 |
| `truth_source_written_at` | ✅ | 真源（金库/部署面）写回时刻，与 `rotated_at` 分开记。 |
| `drift` | ✅ | sync 收口结果：`kv_copy_stamp` / `drift_seconds`。`drift_seconds != 0` ⇒ 禁止 stamp（见 §7.3）。 |
| `stamped_at` | ✅ | `rotated_at` 落盘时刻（audit 用，与 `rotated_at` 分开）。 |
| `consumers[].id/face` | ✅ | 对应 §1.2 的 C1–C5，逐端一条，**不许合并**。 |
| `consumers[].file/section/keys` | ✅ | 承载文件 + 段 + **键名列表（不含值）**。 |
| `consumers[].reload` | ✅ | 生效条件，形如 `process-restart` / `session-source` / `container-restart` / `none-hot-reload`。 |
| `consumers[].verify` | ✅ | **行为验形态**（看流，不看文件）；空 = 该端不可验 ⇒ 轮换不得判完成。 |
| `consumers[].state` | ✅ | `pending / reloaded / verified / skipped`；`skipped` 必须带 `skip_reason`，且**不计入完成**。 |

**整体判据**：任一 `consumers[].state != verified` ⇒ 该 `rotation_id` **未完成** ⇒ 轮换命令 `exit` 非零（D1 硬闸）。

### 7.3 `rotated_at` 的写入口与**顺序硬约束**（t29 裁 a 案）

- **写入口**：并入 `secrets sync --apply` **同批 stamp**（不做独立 `secrets rotate` 命令）。
- **顺序钉死（硬约束）**：**先 `sync` 收口漂移 → 同一批内再 `stamp rotated_at`**。
- **判据（反演）**：**在漂移之上 stamp 时刻 = 给错值贴对标签。** ⇒ `drift.drift_seconds != 0` 时 **stamp 必须拒绝执行并 `exit` 非零**，不允许"先 stamp 后 sync"、也不允许"先重启后写金库"。
- **漂移实况锚（本卡立此约束的直接依据）**：`openobserve_root_password` 的 KV 副本停在 **12-08T17:07:06Z**，真源写回在 **12-09T01:31:37Z** ⇒ 若在这段漂移上 stamp，标签时刻(01:31:37Z)与实际被消费的值(17:07:06Z 的旧值)**不符**，`rotated_at` 立刻失去对时价值。
- 与判例链的一致性：改真源 → **写回金库** → 消费方 reload/重启（`cred/rotation_window_401_is_healthy` 的顺序铁律）；本卡在其前加 **drift=0 前置**，在其后加 **逐端 verified 收口**。

## 8. 机读判据（阈值 / 取数面 / 窗口 / 闸门性质）

- **窗口只由 `timeRangeSec` 承载**；**禁止 `WHERE _timestamp >= …`**：该谓词被**静默忽略**（两个不同阈值同得 2345012 全量），字符串形报 20008。取回 `max(_timestamp)` 后在**客户端**与阈值比。
- 断言形：`SELECT max(_timestamp) AS last_ts, count(*) AS n FROM "<stream>"`，配 `timeRangeSec`、`streamType` **与真实流类型对齐**。取数面 = OO `_search`。
- **阈值与基数（逐基数分开写）**：`watch = 900s`；对**低频腿**（均隔 14.1s）≈ **63.8×**；对**活跃腿**（均隔 6.8s）≈ **132×**。结构性约束：**7 条 metrics 末条同微秒 ⇒ 末条时刻 = 一次批量 flush 的时刻** ⇒ **阈值须 ≥ flush 周期**（SDK 默认 60s 量级；900s 满足并留 15× 余量）。
- 分级：`ok / stale(watch) / silent(escalate) / expected_silent(必带 expires_at，≤7d) / unknown`。
- **闸门性质（必须写明）**：**本批是软闸**——"取数失败 ⇒ `state=unknown` ⇒ 按 escalate 呈现"目前只是契约口径与人工巡检判据，**无机器落点**：`agent/` 全树无 `process.exit`/`exitCode` 调用，`telemetry-health/1` 仓内 0 命中。**硬闸落点 = 下批**：断言脚本对 `unknown` 显式 `state:"unknown"` + **非 0 退出**，先例 `scripts/pitfalls-check.mjs:13`。硬闸落地前，本卡只声明软闸，不得声称已拦。
- **"恢复"的行为验**：目标流出现**新样本**（`max(_timestamp)` 前进且 age<900s）。**反例活证**：今晨 01:13:41Z `settings.json` 已写入 `OTEL_EXPORTER_OTLP_HEADERS`(len=108)，而 `cc_telemetry` 仍静默 ⇒ "文件写对了"不是恢复证据。

## 9. `telemetry-health` 契约（冻结；语义按新层级改）

```json
{"schema":"telemetry-health/2",
 "generated_at":"<OO 服务端 _timestamp 锚，非 agent 钟>",
 "orgs":[{"org":"cc_telemetry",
   "org_ingest":{"state":"ok|reject_auth|reject_body|unknown",
     "anchored_by":"eve_probe@logs last_ts=2026-12-09T00:23:34.569Z",
     "caveat":"_timestamp=客户端事件时刻；只证通道接受过写，不证写发生在此刻"},
   "producers":[{"producer":"cc-client",
     "legs":[{"stream":"claude_code_token_usage","stream_type":"metrics",
       "last_ts_utc":"...","age_sec":0,"state":"ok|stale|silent|expected_silent|unknown",
       "whitelist_expires_at":null,"query":"SELECT max(_timestamp) ..."}]}]}]}
```

**语义改动**：
- **org 不再是单一健康位**。`org_ingest` 只答"这个 org 还收不收写"（由 probe 流 / 路径面二分探针锚定，带强度上限 caveat）；`producers[].legs[]` 答"各 producer 各腿还推不推"。
- **两条轴分开**，任一轴 `unknown` 都不许判绿。理由：本轮故障在 producer 侧，压到 org 位就会得出 v1 那个错方向。

## 10. 反证与负控（三条**可失败**控制）

| # | 控制 | 构造 | 通过判据 | 不通过说明 |
|---|---|---|---|---|
| **C1 正抑制** | 合法静默可被抑制 | 夜间无会话：7 条 CC 腿全标 `expected_silent`（expires 30min） | 状态=`expected_silent`，不 alarm；到点自动回 `stale` | 豁免机制不生效 / 被写成永久 |
| **C2 不可屏蔽（关键）** | **全豁免 = 全绿** 必须被禁止 | `cc_telemetry` 的 **10 条 core 腿（7 CC metrics + CC `default`@logs + eve 两腿，后者已迁出）全部 stale 且全部标 `expected_silent`** | **必须 alarm** | 屏蔽把系统静音成哑巴；本轮原始故障正是"静默"，若 C2 不成立，机制会复现同一失败 |
| **C3 取数失败** | "看不见" ≠ 健康 | 查必不存在流名 / 超时 | `state=unknown` 且按 escalate 呈现（本批软闸；下批非 0 退出） | 看不见被当健康 |

**M1 原文纠正（保留）**：v1 写过"置 `expected_silent` 后 org 仍须 watch（因 eve 两腿活写）"——该前提已被 **A3 自身数据证伪**：eve 两腿自 15:49:50Z 起同样 stale。org 内没有活腿 ⇒ org 级共死判据与其负控**一并作废**，改由 C1/C2/C3 + `org_ingest` 轴承担。

**excluded 逐条列名（不用"5 类"这种说法）**：
- `cc_telemetry/probe_ccorg_metric`@**metrics**（1 doc，12-05）——**处置已批：由"清理"改为"改造为 ingest sentinel 心跳"**，并须在 core/excluded 枚举中**显式登记**；
- `cc_telemetry/eve_probe`@**logs**（1 doc，00:23:34.569Z；本次"org 仍收写"的锚）——**显式登记为 excluded（诊断锚，不入 core）**；
- **本 org 实见 probe 流恰 2 条**：logs 面 3 条 = `default`/`eve_ops_tools`/`eve_probe`；metrics 面 8 条 = 7 条 `claude_code_*` + `probe_ccorg_metric`（本面两轮枚举复核）；
- metrics 父名壳（0 doc）、exemplars 类低频流、已退役族（`gh_mcp` 旧 `http_client_duration` 族）**不入 core**，按"归档候选"另行治理。

**A4 对照 org（逐 org 写 stream+type；不许裸 `default`）**：

| org | 活的流（stream@type） | 末条 | 24h 行数 | 备注 |
|---|---|---|---|---|
| `gh_mcp` | `mcp_requests`@**metrics** | 01:47:17.687Z | 21391 | 另有 `default`@**traces** 活写；**其 `default`@logs 已断更 ~3.0–3.7d、n=9** ⇒ 拿 `default` 不加 type 当 gh_mcp 活性证据是错的 |
| `llm_telemetry` | `llm_gateway_request`@**logs** | 01:48:47.0Z | 12060 | — |
| `pve_mcp` | `default`@**logs** | 01:48:55.5Z | 339610 | — |
| `rdg_telemetry` | `mcp_tools_calls`@**metrics** | 01:48:53.3Z | 545 | — |
| `eve_telemetry` | `eve_ops_tools`@**logs** / `eve_traces`@**traces** | 01:56:58.572Z / 01:56:58.260Z | 4126 / 10340 | 迁移目的地两腿现活写 ⇒ eve 进程当前推得动，排除"eve 整体挂" |

## 11. 坑清单

| 坑 | 避法 |
|---|---|
| **`WHERE _timestamp >= …` 被静默忽略** | 窗口只由 `timeRangeSec` 承载；`max(_timestamp)` 回客户端比 |
| `doc_time_max` "滞后 ~29min" **无仓内锚**（`agent/` 全树 0 命中） | 改定性句："已知会滞后、幅度待实勘"；且 **StreamList 只覆盖 `cc_telemetry`** ⇒ 跨 org 判活不得用 StreamList |
| 路径口径 | 一律写 `agent/...`；`app/agent/**` 在本机**不存在** |
| 时钟 | 只用 OO `_timestamp` / 文件 mtime；账本超前条目不作锚 |
| `streamType` 不对齐 | 20002 会被误读成"流丢了" |
| org 单一健康位（v1 教训） | 拆 `org_ingest` × `producers` 两轴 |
| "配置改对了"当恢复 | 只认新样本到账（§8 反例活证） |
| 全豁免 | C2 不可屏蔽 |
| 探针自身坏了 | 探针不落库 = unknown→escalate，不是 skipped |
| 把 L2 当万能 | CC 侧改不了代码，L2 对 CC 零覆盖 |
| **在漂移之上 stamp** | §7.3：drift≠0 时 stamp 拒绝执行 |

## 12. 验证锚

1. §1.2 五个消费方逐个有"承载文件 + 键名 + reload 条件 + 行为验"四字段；缺字段即清单不合格（机读：清单 schema 缺键 ⇒ 轮换 job exit 非零）。
2. §7.2 字段定义可机读校验：`rotation_id` / `rotated_at` 存在且同级、时间形为 ISO8601 带时区、无任何凭据值字段。
3. §7.3 顺序可测：构造 `drift_seconds=283271`（= 12-09T01:31:37Z − 12-08T17:07:06Z）的样本 ⇒ stamp 必须 `exit` 非零且不写 `rotated_at`。
4. §10 三条控制可失败（C1/C2/C3 各给出预期状态）。
5. §8 阈值基数可复算：900/14.1=63.8、900/6.8=132、900÷flush周期(60s)=15。
6. §9 快照里 `cc_telemetry.org_ingest.state` 必须能复现 `eve_probe` 锚，`producers[].legs[]` 必须能复现 15:49:45.093Z / 15:49:51.378Z 两条末条。
7. 恢复验只在"新样本到账"上成立。

## 13. 连带改动

1. **轮换 job 本体**（硬闸 D1）：加 §1.2 清单枚举 + 逐端重启 + 逐端行为验，未验 exit≠0。属 cred 面 ⇒ **需人批**。
2. `consumers.json`：按 §7.2 落字段形；`rotated_at` 按 §7.3 并入 `secrets sync --apply` 同批 stamp（先 sync 后 stamp）。**实现未做，需立项**（`secrets --help` 无 `rotate`、全舰队 0 命中）。
3. `cred/rotation_needs_consumer_list`（**draft**）：补"轮换执行时刻"字段（= §7.2 的 `rotated_at`）+ 消费方按 §1.2 逐条（含在跑进程）+ eve 自身进程；升 `active` 需 t29。
4. `agent/instrumentation/openobserve.ts:5-7`：回落链改**显式 degraded**（banner + `eve_ops_tools` 事件双腿）。代码面 ⇒ 我只出 spec，**需 owner 批**、不写码。
5. `eve-dev-env` banner 词表补 `otel=degraded`（与 `otel=ready` 同族）。
6. 台账 `herdr-ccoe/tracking/telemetry-inventory.md`：§2.1 标"CC legs stale since 15:49:45.093Z；eve 两腿已迁 `eve_telemetry`"，§3.1/§3.2 接入面按 §1.1 更新。**写面归 owner/librarian。**
7. **`probe_ccorg_metric` 处置（已批）**：由"清理"改为**改造为 ingest sentinel 心跳**，并显式登记进 core/excluded 枚举（§10）。改造后它从 excluded 迁入 `org_ingest` 轴的锚点来源；凭据属主需 owner 指定（最小权限、只写该 org）。
8. **"分立六步"验收判据改写（已批）**：原"双验收含 CC 无断流"已被现实打穿（CC 断流就是这次）。新判据 = ①新 org 两腿活写 ②旧 org 不再有新样本 ③**CC 腿到账**；**缺一条不算过**。
9. `fleet-status` / monitor 巡检固定项接线 §9 契约。

## 14. 取证缺口

1. **105.686s 可测但不足判单/双事件**：7 条 metrics 末条同微秒 = **单次批量 flush**；CC `default`@logs 末条 15:47:59.407Z 早 105.686s，落在**单批周期量级**内 ⇒ 不能据此判"两个事件"。
2. **eve 迁移形状**：新 org 首条 16:26:33.648Z / 16:26:40.502Z，与旧腿末条相隔 **36m43s / 36m49s** ⇒ **排除瞬时切换**；但**不排除**"停旧 → 37min 后启新"的**停机迁移形**（谁停的、谁启的，无面可查）。
3. **`settings.json` 无写入方审计**：只有 mtime + 键名差，**没有 job 侧日志**（谁调的、job 的消费方清单是什么）⇒ R1→R3 的因果是**时间序拼合**，不是 job 自证。
4. **轮换执行时刻仍无权威字段**：15:49:42Z 只能由备份名 `settings.json.bak-rot-20261208T154942Z` 自证，且只覆盖 CC 侧这一个文件、不覆盖 C2–C5；§7.2 的 `rotated_at` 是补这个洞的**设计**，尚未实现。
5. **"机队里哪些机在跑 CC"仍无登记面** ⇒ "预期静默"不可机读 ⇒ C1 只能人工给豁免；C2 是它的兜底（不可屏蔽）。

## 15. 根裁三态

- ☑ **采纳**（t29，2026-12-09）：按 v2 + 补充 A（H6 定义升格）/B（`consumers.json` 字段定义）/C（`rotated_at` 写入口与顺序硬约束）落盘；另 §13-7（probe 改造）、§13-8（分立验收改写）同批已批。
- ☐ 退回（理由：）　☐ 待补（缺：§14-3 job 侧日志 / §14-5 机队登记面 / sentinel 凭据属主）

## 16. 追记:watchman 轮窗口观测(2026-12-10T03:53:24Z → 04:08:24Z;+08 11:53→12:08)

> **append-only**:本节只记**观测实例与状态**,不改 §1~§15 任何正文;§13-7 / §13-8 的裁项与判据原样有效,本节报的是它们的**落地实况**。
> 取数纪律照旧:窗口只由 `timeRangeSec` / `/streams` 的 `start_time`·`end_time` 承载,活性只认 `_search` 的 `max(_timestamp)`(§8 / §11)。
> 本窗口结论:`cc_telemetry` org 内 **13 条流全部 0 行 / 0 error / 0 warn** ⇒ 记 **`degraded`/`unknown`**,**不得记绿**(空 ≠ 干净;上窗 03:38→03:53 同为 0 ⇒ 非新发)。

### 16.1 §13-7(probe 改造为 ingest sentinel)实况:未落地 ⇒ `org_ingest` 首个 `unknown` 实例

- 两枚可用于 `org_ingest` 的锚**均已过期**:`cc_telemetry/eve_probe`@logs 末条 `2026-12-09T00:23:34.569Z`(距本窗 **27h44m**)、`probe_ccorg_metric`@metrics 约 **4.8 天**前。
- 按 §9 契约,`org_ingest.state` 取值域是 `ok / reject_auth / reject_body / unknown` ⇒ 本轮如实落 **`unknown`**。**`unknown` 不是绿**(§9「两轴分开,任一轴 unknown 都不许判绿」;§10-C3「看不见 ≠ 健康」)。
- ⇒ §13-7 的「改造为 ingest sentinel 心跳 + 显式登记进 core/excluded 枚举」仍是**未实施项**;落地前 `org_ingest` 轴**必然随锚老化漂向 unknown** —— 这不是新故障,是裁项未落地。
- 连带:§3 / §5.1 里 `eve_probe` 的「通道接受过写」强度上限,在锚过期后**更弱**(只证某历史时刻通道接受过写),不得用来越权补绿。

### 16.2 §13-8(分立六步验收判据)实况:条件③「CC 腿到账」只到 **4/7** ⇒ 整条判**未过**

- 事实:4 条 CC metrics 腿(`token_usage` / `cost_usage` / `session_count` / `active_time_total`)末条 **`2026-12-09T18:44:27.865Z`**(静默约 9h24m;**CUMULATIVE 定时导出** ⇒ 静默即 producer 侧停,不用「夜间无会话」解释);另 3 腿(`code_edit_tool_decision` / `commit_count` / `lines_of_code_count`)末条仍 **`2026-12-08T15:49:45.093Z`**(与 R3 轮换断点逐微秒相同)。
- 不可判的根:恢复期唯一生产者 session `243a4b3f…`(`windows` / `glm-5.3[1m]`;`12-09T02:49`→`18:44` 共 **32,988 点**)**零 Edit/commit 动作** ⇒「无此类事件」与「仍未验证到账」两解**不可区分**。
- 判:按 §13-8「缺一条不算过」⇒「CC 腿到账」这一条**未完成**,分立六步验收**整体未过**;台账/回执一律写「**4/7 腿到账、3 腿不可判**」,**不得写「已恢复」**(§8 反例活证:配置写对 ≠ 恢复;三腿无新样本 = 没到账)。
- 附带形状差:`cc_telemetry/default`@logs 末条 `2026-12-09T08:15:06.332Z`(静默 19h53m),早于 metrics 停 **10h29m**;12-08 那次两者只差 **105.686s**(§14-1),本次形状不同 ⇒ 只能判「窗口内无事件」或「logs 通道单独失效」,**不可区分**,随 P1 一并定级。

### 16.3 §11 坑清单「跨 org 判活不得用 StreamList」补充实例

- eve 两腿已迁 `eve_telemetry`(R6),而本巡检连接的 `StreamList` **org 固定 `cc_telemetry`** ⇒ 迁移后的 eve 面在本面**结构性看不见**;同时 `cc_telemetry` 内 `eve_ops_tools`@logs / `eve_traces`@traces 自 `12-08T15:49` 起零新样本属 **`expected_silent`**(迁移所致,非故障;记时必须带成因,不得记死流)。
- 取数活证(同批):带 `type=logs` 枚举只回 **3 条**(漏流),无 type 过滤才见全 13 条;窗口只由 `start_time`/`end_time` 承载;活性只认 `_search` 的 `max(_timestamp)`,不认 `StreamList` 的 `doc_time_max`。⇒ §11 三行措辞不变,本批只是又一实例。

### 16.4 历史错误面(近 7d,**迁移前**基线;非当前诊断依据,引用必须同写此标注)

- `eve_traces`:3332 span,`ERROR 10 / UNSET 3321 / OK 1`;10 条 ERROR 全在 `2026-12-08T15:03–15:38Z`,类型 `ACTION_RESULT_FAILED`(`read_file` 路径不存在、`hc_send` 目标终端 `not_found`)与 `GenerationSteeredError`;**无连接/鉴权/超时/丢弃类**。
- `eve_ops_tools`:`completed 8984 / failed 104 / interrupted 5 / 空 outcome 100` ⇒ 失败率 **1.15%**;`interrupted` 按判例 `case-ledger:codeact/interrupt_is_not_failure`(#78)**单列不混算**。
- `cc_telemetry/default`@logs 近 7d **110,989 行**:非空 severity 仅 **14 行且全 INFO**;`match_all('error')` **44 行全部早于 12-09**。
- 定级口径:上述三面**全部落在迁移断点之前**,对本轮「静默 9h24m / 19h53m」**零解释力**;只作历史基线,不得当当前诊断依据。
