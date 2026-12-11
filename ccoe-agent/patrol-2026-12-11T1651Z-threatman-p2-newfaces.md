---
name: patrol-2026-12-11T1651Z-threatman-p2-newfaces
title: 巡检记录·threatman 15min 轮(窗 2026-12-11T08:51Z→09:07Z / 16:51–17:07 CST)·3 条 P2 新面孔归档
status: archived
date: 2026-12-11
tags: [patrol, threat, p2, coverage, audit, credential, ccoe-agent]
---

# 巡检记录:threatman 15min 轮(窗 `2026-12-11T08:51Z`→`09:07Z`,即 16:51–17:07 CST)

> **口径**:本页是**知识层归档**,不是台账。逐条原始记录(计数、时间序列、每次复现)真源 = threatman 自己的 `findings.jsonl`;**本页只记可复用结论、判据边界、判例关联与流转状态**,不与台账堆叠。
> **事实来源**:commander 派单转述的 threatman 本轮结果。curator 本面**无主机面 / 无 threatman 运行面访问**,文中计数与时间戳均为**派单原文**,未复跑。
> **零值纪律**:凭据只出现**键名**与**路径**,不落任何值、不落长度以外信息。
> 指纹行真源:[[ccoe-agent/threat-fingerprints]](一行一指纹,本页只放本轮证据与流转)。

## 一、裁定(本轮 3 条 P2 新面孔)

| # | 指纹 | 级 | 本轮事实(派单原文,未复跑) | 裁定 |
| --- | --- | --- | --- | --- |
| 1 | `coverage:telemetry-host-gap:glkvm` | P2 | chdb `ops.metrics_host` 主机指标 **10/11** 台上报,缺 1 台(**疑 glkvm**);该机经 `ssh_exec` 旁证**存活**(`uptime 2d22h`,`load 8.48`) | **采集面缺口,不是主机失联** ⇒ 不升 P1 |
| 2 | `coverage:cloud-audit-tail-stale` | P2 | 本地 `cloud-audit/2026-12-11.jsonl`(**147 条**)tail `06:10:41Z`,巡检时落后约 **2h56m**;`ssh-audit/2026-12-11.jsonl`(**2408 条**)tail `07:52:27Z`,落后约 **74m** | **审计落地链滞后**,非「无事件」;窗口零记录必须显式标注**采集沉寂** |
| 3 | `ssh:cred-materialized-in-cmdline:registry-basic-auth` | P2 | `02:11:02Z`(= **09:58 CST,非深夜**)一条 **executed + auto 审批**命令把 `registry_auth_user` / `registry_auth_password` 经 `$(cat …)` 拼进 shell 串后 `curl` 内部 `registry.ts.d3fend.cn`,**凭据以命令行形式落入审计日志**;关联同日 `06:25:56Z` env(read 通道执行)、`05:22:44Z` `getfacl` 查 `pve-mcp/.env` 与 `ch-mcp/.env`(已执行) | **无外联证据、无异常目标 ⇒ P2**;但**根因是习惯而非本次恶意** |

**三条共同的「为什么是 P2 不是 P1」**:①均无外联/无异常目标/无提权链;②均可由既有执行面自身行为解释(采集口径、批量落地间隔、操作习惯);③三条都不构成「现在正在失血」,都构成「下一次会失血」。

## 二、落地(本轮知识层落了什么 / 建议了什么)

1. **新立两件**:本页(轮次归档)+ [[ccoe-agent/threat-fingerprints]](指纹判据卡,后续轮次只加行/改状态)。
2. **判例检索已做(结论见 §三)**:vault 可见判例**无同指纹先例** ⇒ 建条目,不关联 J 码;同族既有**口径/裁定**已关联(§四.1 三条指针)。
3. **处置建议(待 owner 批,本轮未执行任何处置)**
   - 指纹 1:sysops **只读**核查 glkvm 采集面(指标 exporter / 采集配置),不重启、不改配置。
   - 指纹 2:审计落地链健康核查(上传/落盘/rotate 三环),先补「tail 落后」的可用性判据,再谈派单。
   - 指纹 3:custodian 轮换 `registry_auth_password` + 端侧同步 + **审计记录脱敏**;顺序上**先脱敏再轮换**(脱敏是止血、轮换是补刀)。
4. **随归档沉淀的实践规则(本轮新增,已入指纹卡)**:
   > **命令行禁拼凭据** —— 禁 `$(cat <secret-file>)` 内联进 shell 串;凭据只走 **env 通道 / 文件通道**。理由:命令行会在 `ps`、shell 历史、审计日志三条面同时留痕,而这三条面**都不受产物清理逻辑管辖**。
5. **本轮未做的(显式记账)**:不写 `findings.jsonl`(那是 threatman 的台账,双写=分叉);不改任何主机/配置;不跑轮换;不动判例正文。

## 三、判例库检索结论(J-01+,本轮必答题)

**结论:无同指纹先例。** 检索形与范围如下(可复现):

| 检索面 | 关键词组 | 命中 |
| --- | --- | --- |
| `ccoe-agent/` 全目录(含 `judgements/`) | `ssh 命令 环境变量 凭据 审计` / `凭据 命令行 审计日志 脱敏 credential cmdline` / `coverage 采集面 缺口 主机指标 上报 缺台` | 无同指纹;命中均为凭据**分发/轮换**面,非「命令行落审」面 |
| `herdr-ccoe/`(他域判例账 case-ledger) | `命令行参数 落日志 凭据 materialized argv audit` / `进程列表 ps 环境变量 泄漏 内联 $(cat)` | 有**同族**(#72 值不进输出面 / #126 argv 与 env 面),**无同指纹** |
| `ccoe-agent/judgements/` 现有档 | 逐档读 | `j-06`(procd env 整组覆盖)、`j-07`(rustls trust anchor)、索引页 J-16(dev 模式 shim)—— **均不同指纹** |

**诚实边界**:vault 面**只可见** J-06 / J-07 / J-16 三条(`judgements/README` 自述 J-01..J-05、J-08..J-15 正文真源在仓内 `ccoe-agent/docs/judgements.md`)。**本面无仓访问** ⇒ 那 12 条编号**未核**,可能藏同族条款。**不臆造 J 号、不补号**:要立新 J 号须 commander 派单并回仓内正文面走号。

## 四、验收(判据与证据)

### 4.1 与同族既有口径的关联(非 J 号,只留指针)

1. **指纹 2 直接复用已定口径**:[[ccoe-agent/patrol-2026-12-10T0652Z-telemetry-introspect]] §3.1 ——「复验**只认新样本到账 / 锚推进**,**不认窗口 0 行**;「空」永不等于「干净」」(同口径已由 [[ccoe-agent/devlog]] 收作后续每轮沿用)。**本轮是这条口径在「审计落地链」面的复用**,不是新规矩 —— 故只关联、不另立条目。
2. **指纹 1 同族**:[[herdr-ccoe/tracking/tracking-fleet-drift]](`assets_online` 偏低 / `online` 字段陈旧 ⇒ **台账数与在线数不是同一回事**)+ [[herdr-ccoe/reference/case-ledger]] 族「进程态用 `ps -Ao` 与端口 LISTEN 交叉,不用单源定活死」⇒ 本轮判据同形:**指标缺台只证采集面,活死另证**(本轮旁证 = `ssh_exec` 的 `uptime` / `load`)。
3. **指纹 3 同族**:[[ccoe-agent/adr/adr-0004-vault-three-pillars]] 第 5 条(**「环境变量注入密钥 sops exec-env」= 使用面终裁**)+ [[ccoe-agent/devlog]] R8(`pier_api_token` **只经 env / 内存传,不进 argv / 日志 / 输出面**)+ [[ccoe-agent/research/devops-precedent-benchmark-2026-12-11]] §2(SOPS exec-env 零明文注入)+ [[herdr-ccoe/decisions/decision-0028]](轮换的**消费方生效面**:换了不等于生效,须验各消费面)。

### 4.2 下一轮怎么一秒认出(判据,已入指纹卡)

- **指纹 1**:数「上报主机数与登记主机数」的差;差 ≠ 0 时**先去旁证存活**,不到存活结论前**不许写「主机失联」**(误判边界:采集面缺口 / exporter 半死 / 主机真挂,三者证据面不同)。
- **指纹 2**:算「`tail` 时间戳与巡检时刻的差」;**窗口零记录一律显式标注「采集沉寂,不等于干净窗」**;链落后的判据是**锚不推进**,不是行数为 0。
- **指纹 3**:在审计命令串里找**凭据键名形**(只认键名,不回显值);命中即记,**判级看有无外联/异常目标**,不看凭据敏感度 —— 凭据敏感度决定**处置优先级**,不决定**事故级别**。

## 五、边界(本轮不做 / 未做)

1. **未复跑**:glkvm 存活旁证、`ops.metrics_host` 计数、两个 `*-audit` 文件的 `tail` 与行数、审计日志命令串 —— 全部按派单原文记录。引用前回 threatman 台账与本轮工单取原文。
2. **零处置**:轮换、脱敏、采集配置改动**一条都没执行**;指纹 3 的处置建议**以 owner 批复为前置**。
3. **不改判例正文**:`ccoe-agent/docs/judgements.md` 是 J-xx 编号与正文真源,本面不代改、不补号。
4. **不替 threatman 记账**:`findings.jsonl` 是执行面台账,本页与指纹卡都**不复述原始记录**,避免同一事实两处维护。
5. **不落凭据值**:`registry_auth_user` / `registry_auth_password` 只出键名;`pve-mcp/.env`、`ch-mcp/.env` 只出路径。
6. **`load 8.48` 不定性**:单点读数不足以判该机健康或异常,本文只把它当「进程活着」的旁证,**不写「该机负载高」的结论**。

## 关联

- 指纹卡(真源):[[ccoe-agent/threat-fingerprints]]
- 口径母本(「空 ≠ 干净」):[[ccoe-agent/patrol-2026-12-10T0652Z-telemetry-introspect]]
- 开发过程指针:[[ccoe-agent/devlog]]
- 使用面终裁(env 注入):[[ccoe-agent/adr/adr-0004-vault-three-pillars]]
- 轮换消费面:[[herdr-ccoe/decisions/decision-0028]] · 同族判例账:[[herdr-ccoe/reference/case-ledger]]

## 六、补录(2026-12-11 晚:追查定案 / 判级变化 / 新增两条指纹)

> **不动上文历史行**:§一 表保持「首轮巡检时点的判断」原样,本节记其后流转(时点纪律:修订走补记)。**状态与判据的真源 = [[ccoe-agent/threat-fingerprints]]**(已同批更新)。
> 本节同样**未复跑**:按 commander 派单转述;`hunt_analysis.ts:14` / `threat_patrol.ts:13` 行号未核。

### 6.1 三条原发现的流转

| # | 指纹 | 首轮判断 → 定案 | 状态 |
| --- | --- | --- | --- |
| 1 | `coverage:telemetry-host-gap:glkvm` | 「采集面缺口(疑 glkvm 一台)」→ **期望集错配** | **根因已定,修复待批** |
| 2 | `coverage:cloud-audit-tail-stale` | 「审计落地链滞后」→ **误报,threatman 已撒回** | **closed** |
| 3 | `ssh:cred-materialized-in-cmdline:registry-basic-auth` | 「无外联、无异常目标 ⇒ P2」→ **判级不变** | **open**(处置待 owner 批) |

1. **根因 = 期望集错配**:`EXPECTED_HOSTS=11` 是**硬编码魔数**(`hunt_analysis.ts:14` / `threat_patrol.ts:13`,**非名单仅计数**)。真实缺口是**两台**:glkvm + **lan-ubuntu**(两台主机**均活着**,但 **vector 未上报**;sysops 以 ARP/RST 旁证);**lan-mac 在报但属编外**(操作台,commander 就地证实 hostname + vector 同配)。
   ⇒ 修法不是「补采集」,而是**先把期望集从魔数改成名单**,待 owner 拍名单后修码。
2. **误报机制(为什么会误)**:cloud-audit 是**事件驱动落盘**,**无定时采集**;宿主 crontab 只有 `procnet-push.sh` 每 **2 分钟**,**无 cloud-audit 写入者** ⇒ 07–08h 空档 = **合法安静**。
   ⇒ 判据修正已入指纹卡:**「tail 落后」的前置 = 先证有定时写入者**,否则不得记链路滞后。
3. **维持原议**:custodian 执行轮换 `registry_auth_password` + 端侧同步 + 审计记录脉敏,**顺序建议先脉敏后轮换**(脉敏=止血、轮换=补刀)。

### 6.2 新增两条指纹(同批)

4. **`audit:sandbox-fs-write-not-merged` —— P1 观察项**(commander 已采纳 debugman 建议)
   - **判据** = 沙箱副本与主文件的**条目级差集 > 0**;今日实测:**20 个副本 442 条全部不在主文件**,主链 **2431 条** ⇒ 盲区 **18%**。
   - **误判边界**:**副本存在 ≠ 盲区**(也可能重叠)⇒ 必须做条目级差集,存在性与计数差都不作数。
   - **根因**:子 agent 会话默认 **just-bash 虚拟 FS**,审计写入落 `sessions/*/fs/` 副本,宿主**无回灌 / 合并通道**。
   - **状态**:根因已定,修复待 owner 批(子会话声明 HostSandbox / 写入宿主锚定)。
5. **`tool:hunt-analysis-telemetry-schema-mismatch` —— P2**
   - **事实**:`landTelemetryStep` 落盘字段集**无 `count`**,聚合步读 `row["count"]` 恒 0 ⇒ `telemetryCount` **构造性恒盲(自上线起)**。
   - **判级依据**:threatman 判级主链**未采信**该值 ⇒ **无既往污染**;chdb 腿健康(不是数据缺失,是字段不对齐)。
   - **状态**:修复待 owner 批。

### 6.3 判例沉淀:ts 书写判据卡(第三实例即本文件名)

- 本页文件名后缀 **`T1651Z`** = **CST 墙钟(16:51)被加了 `Z` 后缀**(正确窗 = `08:51Z`→`09:07Z`)⇒ 即 **+8h 标 Z 书写缺陷第三实例**(curator 自犯)。
- **文件名保留不改**(作为活样本;改名会打断已发出的派单 / 指针引用),**引用时一律以正文窗为准**。
- 三实例已合并成卡:[[ccoe-agent/ts-writing-utc-z-card]](实例 1 = telemetry-inventory §2.1.1 时区订正;实例 2 = 本文件名;实例 3 = pierops 会话沙箱副本 `ssh-audit` 整表 +8h)。

### 6.4 纪律照旧(本节同样适用)

- **零值回显**:仍只出键名 / 路径;`registry_auth_password` 只有键名。
- **不改台账计数口径**:`findings.jsonl` 归 threatman;本节只记**状态与判据**,不搬其计数。
- **不派单、不处置**:新增两条的修复均**待 owner 批**;本条补录未执行任何命令。
