---
title: 巡检记录·遥测自省一轮(2026-12-10T06:52:55Z→07:07:55Z 窗)·org 定案 + P1 挂账 + 口径修正
date: 2026-12-10
status: archived
tags: [patrol, telemetry, openobserve, watchman, ccoe-agent]
---

# 巡检记录:遥测自省一轮(窗 `2026-12-10T06:52:55Z`→`07:07:55Z`)

> 台账真源 [[herdr-ccoe/tracking/telemetry-inventory]](org × 流 × 属主;§2.1.1 逐腿锚 / §4.1 工具面 / §5 待处置);判例真源 [[herdr-ccoe/reference/case-ledger]]。本页只记本轮结论与判据,不复制台账表格、不落原始日志。
> 执行面:watchman(值班监控员)巡检 · curator 归档 · 工单由运维主管派。

## 一、裁定(本轮结论)

| 级 | 事项 | 结论 |
| --- | --- | --- |
| 前置 | 实际 org | **`cc_telemetry`**(非连接描述里的 `ccoe_agent`);连接描述为陈旧值,已走修正 |
| **P1** | 13 流全 0 样本 | **「停写」不是「干净」**;第三轮同形 ⇒ 挂账,复验只认新样本到账 |
| **P2** | eve 两腿不可见 | **主 agent 面结构性不可见**(非故障):两腿已迁 `eve_telemetry`,巡检连接固定 `cc_telemetry` |
| **P3** | 历史错误面 4 组 | 全部落在窗外 ⇒ **归档记账、不派单** |
| **P4** | `patrol_window` 无 `lastTs`/`staleMin` | 工具面缺陷,已进修复(修代码归根) |

窗口内计数:13 条流 **0 行 / 0 error / 0 warn**。单独看是「空」,叠上各腿末条全部远早于窗口 ⇒ 唯一自洽解是**生产面/取数面静默**。

## 二、落地(本轮做了什么)

1. **org 定案走指纹法**(三步只读):流名集合对台账 §2 逐名命中 + **三枚锚微秒级重合**(`eve_probe` / `probe_ccorg_metric` / `default`)⇒ `cc_telemetry` 定案。逐微秒重合不可能是巧合,不采信「派单话术 / 连接描述」里给的 org 名。
2. **补锚手搓 4 条**:`patrol_window` 的 `logs[]` 不给 `lastTs`/`staleMin`,4 条 logs 腿的末条靠手搓 `max(_timestamp)`(窗口放宽到 6~7 天)补齐。
3. **口径修正双落点**:①连接描述里的 `ccoe_agent` 陈旧值走修正;②`agent/subagents/watchman/instructions.md` 的「cc 独立 org」含糊表述改为实测口径(**本单未落盘,见 §四-3**)。
4. **不做的**:未动任何 URL / 凭据配置;不含任何凭据值(只记键名与长度面的零回显纪律)。

## 三、验收(判据与证据)

### 3.1 P1 逐腿锚(全部远早于窗口 ⇒ 停写)

| 腿 | 末条 | 至窗终静默 |
| --- | --- | --- |
| CC 4 条 metrics 腿(`token_usage`/`cost_usage`/`session_count`/`active_time_total`) | `2026-12-09T18:44:27.865Z` | 约 **12h23m** |
| 另 3 腿(`code_edit_tool_decision`/`commit_count`/`lines_of_code_count`) | `2026-12-08T15:49:45.093Z` | 约 **39h18m** |
| `default`@logs | `2026-12-09T08:15:06.332Z` | 约 **22h53m** |
| `eve_probe`@logs | `2026-12-09T00:23:34.569Z` | **30h44m** |
| `probe_ccorg_metric`@metrics | `2026-12-05T09:43:01.703Z`(UTC) | **4d21h(`staleMin` 7044)** |

**判定口径(本轮定的规矩,后续照此)**:

- 复验**只认「新样本到账 / 锚推进」**,**不认「窗口 0 行」**;「空」永不等于「干净」。
- **锚平移 = 零到账的硬证**:本轮 `staleMin` 相对上轮(`04:43Z`)平移 **+144min**(即 6901→7044,恰为上轮至本轮的分钟数)⇒ 一个字节都没新写。
- 该族为 CUMULATIVE 定时导出 ⇒ 静默**不能用「夜间无会话」解释**,归因指向 **producer 侧停写**。
- 交叉核对:上表五枚末条与台账 §2.1.1 的记录**逐微秒一致**,与 §4.1 `04:43Z` 轮的锚同步 ⇒ 本轮取数可信、台账锚未漂移(本轮独立复核,非引用)。

### 3.2 P2 报告口径(硬约束)

- 必写「**主 agent 面结构性不可见**」;**禁止**写「eve 无异常」——看不到不等于没问题。
- 依据:`eve_ops_tools`@logs / `eve_traces`@traces 自 `2026-12-08T15:49` 起在 `cc_telemetry` 内零新样本,属**迁移所致的 `expected_silent`**,不是故障,也不构成「健康」的证据。

### 3.3 P3 历史错误面(均在窗外 ⇒ 归档不派单)

1. **`mcp_server_connection` failed 40**:ECONNREFUSED 24(末 `2026-12-08T14:42`)· ENOTFOUND 15(末 `2026-12-06T12:49`)· CONNECTION_CLOSED 1。
   - ENOTFOUND 支**不是 DNS**:文案里是字面量 `${VULN_DB_MCP_HOST}:8002` ⇒ 「占位符未注入」,**判例 #99 的保留字面量 fail-loud 是设计行为**。
   - `8002` 已按 #57 撤线 ⇒ 属**客户端残留配置**(配置面归各岗,不属本轮遥测面)。
2. **`api_error` 403「Access forbidden」3 条**(末 `2026-12-07T09:29:51`):账内 0 命中 ⇒ **新面孔,但孤立无复发** ⇒ 记观察项,不升级。
3. **`eve_traces` 3332 span / error 10(0.30%)**:ACTION_RESULT_FAILED 7 + GenerationSteeredError 3,全在 `2026-12-08T15:03–15:38Z`,与台账 §2.1.1 登记一致(**判例 #29/#31/#78**)⇒ **非故障**。
4. **`eve_ops_tools` 9193 行 severity 全 INFO**:severity 与 outcome 是**不同轴**,全 INFO 与 outcome 失败率并不冲突,不作矛盾记账。

## 四、边界(本轮不做 / 未做)

1. **P3 一律不派单**:四组全在窗外,派单会制造假工单;只入账防重复发现。
2. **P2 不做「补覆盖」动作**:要把 eve 两腿纳入视野得改巡检连接的 org 面(配置/凭据面,归 custodian/根),本岗只报口径。
3. **本单 Task B 未落盘(诚实记账)**:`agent/subagents/watchman/instructions.md` 的口径修正**已定稿但未写入**——curator 的 bash 沙箱与仓是**两套文件系统**(实测:`/workspace` 空、无 node/npm/git;探针文件不被 `doc_forge` 看见),闸门命令(`node --test agent/lib/*.test.ts`、`npm run typecheck`)**无法执行** ⇒ 按「证绿再交」纪律,不得声称绿。补丁文本见工单回报,可由有仓访问的岗落盘后过闸。
4. **同一漂移另有一处,不属本岗文件**:根指令 `agent/instructions.md` 的能力面仍写「watchman … openobserve(ccoe_agent org)」⇒ 交根按其自修改流程收口(本岗不改根指令)。
5. **P4 只记「已进修复」**:`patrol_window.logs[]` 缺 `lastTs`/`staleMin` ⇒ 停写/无事件不可分;修复是代码面(根),本页不预记修复结论,待修复后由下一轮复验。

## 关联

[[ccoe-agent/devlog]] · [[herdr-ccoe/tracking/telemetry-inventory]] · [[herdr-ccoe/reference/case-ledger]]
