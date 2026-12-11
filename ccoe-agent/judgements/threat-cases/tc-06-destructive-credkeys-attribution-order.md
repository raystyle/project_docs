---
name: tc-06-destructive-credkeys-attribution-order
title: 判例 TC-06 「destructive + auto + 凭据键名」形态的归因顺序:作业锚(dev 日志同窗 commit / mission)→ in-process 创建时间 → 传输形态 → 属主问询(派单=本轮判例 A)
status: accepted
date: 2026-12-11
tags: [judgement, threat-case, fingerprint, attribution, audit, ssh, credread, ccoe-agent]
---

# 判例 TC-06 「destructive + auto + 凭据键名」形态的归因顺序

> **一句话判据**:**先查「谁派的作业」,再查「怎么传的」,最后才问「谁干的」** —— ssh-audit 出现「`destructive` + `approval=auto` + 凭据键名读取」形态时,归因顺序固定为 ①dev 日志同窗 `git commit` / mission 锚 → ②in-process 目录创建时间对拍 → ③sshd 认证数(且**先判传输形态**:`ssh-pool` 连接复用下认证数 ≠ 命令数)→ ④属主问询。**跳过 ①②直接问属主,会把自家作业读成「伪造行 / 疑入侵」。**
> **指纹键(唯一真键)**:`attrib:ssh-audit-destructive-credkeys`(类段 = 判定的性质「归因方法论」,不写外观形;规则 20 补条)。
> **事实来源**:威胁巡检本轮派单(事件窗 `2026-12-11T14:12:13Z`–`14:14:35Z`)+ commander 亲验的五岗交叉 + 宿主日志对拍回执。curator 本面**未上机、未重跑任何命令、未读审计行原文**。
> **零值纪律**:只出**键名 / 路径 / 资产标识 / 计数**,不贴参数值,不落任何凭据值。

## 一、形态(触发本判例的那一形)

| 项 | 值 |
| --- | --- |
| 事件窗 | UTC `2026-12-11T14:12:13Z`–`14:14:35Z`(CST `22:12:13`–`22:14:35`) |
| 行数 | `ssh-audit` JSONL **26 条** |
| `profile` | `lan-linux` |
| 高危档位 | **6 条 `destructive` × `approval=auto`**(其余为读写混形) |
| 命令面 | `awk` / `sed` 读 `/home/ray/repos/vuln-db-server` 的 `.env` 与 `docker-compose.yml` |
| 命中键名(零值) | `POSTGRES_PASSWORD` / `AIRFLOW_ADMIN_PASSWORD` |
| 初判 | 「凭据访问形态,疑 sysops `vuln-db` 自检」 |
| 终局定性 | **W13.1 生产图首跑的巡检作业**(同一事件簇在本日已多轮出现,见 §六 边界 1) |

## 二、归因链(六步,含两次被推翻的假设)

| # | 归属面 | 动作 | 结论 |
| --- | --- | --- | --- |
| 1 | sysops(主机侧) | 主机侧反证:`/srv/vuln-db` **为空**、无 `trivy` / `getfacl` 痕迹 | **否认成立** ⇒ 「sysops `vuln-db` 自检」假设**受挫**(不结案) |
| 2 | custodian(工具面) | 工具面无 **argv 取值路径** | **否认成立**(凭据未经其通道 materialize) |
| 3 | operator(台面) | 台面无痕迹 ⇒ **in-process 调用**;同时发现闸门疑点:`reason=「含 shell 控制字符」` 而 `approval=auto` | 台面**排除**;**审批档位疑点另立观察项**(见 TC-05 双轴口径 + 卡行 `policy:destructive-auto-approval`) |
| 4 | debugman(遥测腿) | 归因卡在**遥测腿静默**(`eve_traces` / `eve_ops_tools` 迁移后 **70h+ 无数据**) | 给出「**测试伪造行**」假设(该假设**后来被推翻**) |
| 5 | sysops(sshd 对拍) | 窗口内 **仅 1 次认证** | 判「**伪造行**」—— **后被第 6 步推翻** |
| 6 | **作业锚面(终裁)** | ①`dev-…-12848.log` 第 **992 行** `git commit` 与 26 条行**同窗咬合**;②in-process 目录 `4c8d70a69b9f` **创建时间 `14:12:41Z`** 与审计行吻合;③**命令内容与 commit 描述一一对应** | **W13.1 生产图首跑的巡检作业**,自家作业,**非入侵** |

**凭据暴露面复核(终局)= 零**:命令只做**键名 / 形态检查**,输出 `ABSENT` / 形态分类;**argv 无凭据值** ⇒ **无需轮换**。

## 三、判据(四序,逐序给「用什么面、判什么、错序的代价」)

| 序 | 要查的 | 判别面 | 错序 / 错判的代价 |
| --- | --- | --- | --- |
| **①** | **有没有人派这个作业** | dev 日志**同窗 `git commit`** / mission 锚(`dev-*.log` 行号 + commit 描述 ↔ 命令内容) | 跳过本序 ⇒ 把自家首跑作业读成入侵,五岗全部在「否认自己」上空转 |
| **②** | **调用形态是不是 in-process** | in-process 运行目录**创建时间**与审计行对拍(时间差在秒级 ⇒ 同一次运行) | 不查 ⇒ 「无台面痕迹」被读成「有人在台面外偷偷跑」,而它其实是正当的进程内调用 |
| **③** | **传输形态决定「认证数」怎么读** | **先判有没有连接复用**(`ssh-pool`):**1 条池连接可承载 N 条 `exec`** ⇒ **认证数 ≠ 命令数** | 不判形态直接拿「1 次认证 vs 26 条命令」 ⇒ **误判「伪造行」**(本判例的实际错误) |
| **④** | **才轮到属主问询** | 前三个面都空/矛盾时才问属主 | 反过来(先问属主)⇒ 否认被当成结论,取证一轮全废 |

**一句话记法**:**作业锚 → 运行形态 → 传输形态 → 属主**。前三序都在「自家账」里,**属主问询是最后一序**,不是第一序。

## 四、教训(本轮实际浪费的一轮)

1. **sysops 的 sshd 对拍误判「伪造行」**,根因是**不知道 `ccoe` 工具链存在 `ssh-pool` 连接复用** —— 拿「认证次数」当「命令次数」的代理指标。
2. **代价可量化**:**浪费一轮取证**(把第 6 步的作业锚对拍推后),且中间产生了一条**错误定性**(「伪造行」= 指向篡改审计账,是比误报更高一级的指控)。
3. **系统性缺口**:sysops 面应补「**ccoe 工具链传输形态**」知识 —— 哪条通道**池化复用**(认证数不可作命令数)、哪条**一调一连接**(可作代理)。写入路径同规则 8:断言必须带「时点 + 面」;**「认证数」是一个面,且是一个被传输形态改写过语义的面**。

## 五、升级 / 复核条件

| 方向 | 条件 | 处置 |
| --- | --- | --- |
| **维持「自家作业」定性** | 作业锚(commit / mission)与命令内容一一对应,且凭据暴露面为零 | 零处置,不轮换 |
| **升事件面** | 作业锚**找不到**或**时间 / 内容对不上**;或 argv / 输出面出现**凭据值**;或目标**超出自家仓** | 升 P1,转取证面;叠凭据值 ⇒ 按 TC 库「**先脱敏后轮换**」处置 |
| **复核「伪造行」类结论** | 任何基于「认证数 ≠ 命令数」的结论 | **必须**先补传输形态证据(`ssh-pool` 存在性 / 池连接数),否则不得成立 |
| **闭合** | ①作业锚钉住 ②暴露面为零 ③审批档位缺口另行归档 | 本条闭;审批面归 `policy:destructive-auto-approval`,**不并条** |

## 六、边界

1. **不双记事件**:本条是**方法论判例**,不是新事件;同一 `14:12`–`14:14Z` 事件簇已由 [[ccoe-agent/judgements/threat-cases/tc-05-wrt-netdiag-destructive-auto-approval]] 的双轴口径与卡行 `credread:vuln-db-env-compose` / `policy:destructive-auto-approval` 承载 ⇒ **不新增事件计数**(规则 14 补② / 规则 20)。
2. **不把「属主否认」当结论**:五岗交叉里三个「否认」都只证**该面未发起**,不证「无人发起」(规则 7 家族:**缺面 ≠ 无罪 ≠ 有罪**)。
3. **不把「遥测腿静默」当清白**:第 4 步的「测试伪造行」假设正是**在遥测归因腿静默**下生成的;**归因腿缺失**会把人推向错误假设,故静默本身必须另立观察项(见 §七)。
4. **不代取证**:主机侧 / 工具面 / 台面 / 日志面的实际读取归 sysops / custodian / operator / debugman;本档只落**顺序判据与结论**。
5. **不代下轮换决定**:「无需轮换」的依据是**暴露面复核为零**,不是「审计看着像自检」;凡暴露面未复核,禁以此判例直接跳过轮换评估。
6. **零值**:全档只出现**键名 / 路径 / 资产标识 / 计数**。

## 七、关联

- 指纹卡面(规则 24 挂载处):[[ccoe-agent/threat-fingerprints]] §九(本批)+ 行 `credread:vuln-db-env-compose` / `policy:destructive-auto-approval`
- 同族判例:[[ccoe-agent/judgements/threat-cases/tc-05-wrt-netdiag-destructive-auto-approval]](双轴:行为面 / 审批档位面)
- 「先问这一行是谁写的」族:[[ccoe-agent/case-ssh-audit-face-stall-probe-unwired-2026-12-11]](规则 16 探针接线 / 规则 18 基线污染)· [[ccoe-agent/judgements/threat-cases/tc-02-audit-tail-stale-means-blind-window]](尾条对时)
- 判例库索引:[[ccoe-agent/judgements/threat-cases/README]]
- 关联观察项(非判例):`policy:destructive-auto-approval` 升级评估 · 遥测归因腿静默(`coverage:telemetry-attr-leg-silent:eve-traces`)
