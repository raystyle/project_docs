---
name: adr-0012-openwrt-host-onboarding
title: ADR-0012 OpenWrt/ImmortalWrt 主机纳管 = 3+1 混合形(compose 自治 + 只读注册)
status: accepted
date: 2026-12-10
tags: [adr, ccoe-agent, openwrt, immortalwrt, pier, onboarding, readonly, accepted]
---

# ADR-0012 OpenWrt/ImmortalWrt 主机纳管:3+1 混合形

> **状态口径**:`accepted` —— owner 已批(O5 归档单)。本档是**裁定与口径**,不是操作手册;验收用例细节归 roadmap 第十节(O3)与 pierops 交付。
> **事实来源**:仓内 `docs/research/openwrt-host-onboarding.md`(方案全文:O1 预检 §2.6、写操作批文 §6.5、owner 裁定 §7)+ `docs/judgements.md`(J-01/J-02/J-03)+ `docs/roadmap.md` 第十节(O1–O3 落地记录)。curator 本面**无仓访问、无 node、未复跑**;凡未复跑者标「转述」,并在 §八 分栏。
> **仓内镜像**:`ccoe-agent/docs/adr/openwrt-host-onboarding.md`(与 `pier-devops-center.md` 同目录、同 frontmatter 风格)。

## 一、裁定(3+1 混合)

**OpenWrt / ImmortalWrt 主机接入 = 3 条 compose 自治面 + 1 条可选只读注册面。**

| # | 面 | 归属 | 真源 | 写权 |
| --- | --- | --- | --- | --- |
| 1 | 容器工作负载(compose) | 该机自己 | `ccoe-infra`(仓内真源) | 本机 compose;**Pier 不 deploy** |
| 2 | 网关/路由面 | 该机自己 | 该机 `/etc/config/*`(LuCI 口径) | 本机 |
| 3 | 观测/遥测 | 该机自己 | 该机 | 本机 |
| +1 | 面板可见性 + 观测注册(procd 形,**可选**) | Pier | 该机 procd 单元 + Pier registry | **只读**;九写面 403(§三) |

判据一句话:**机器自己的东西自己管,平台只读着看。**

- **不给平台反向写权**:不把该机容器生命周期交给 Pier ⇒ 平台故障不放大成网关故障(该机兼 LAN 网关 + DNS,单点属性最强)。
- **compose 面保自治**:真源在 `ccoe-infra`,部署形是「真源渲染 → 本机 compose」,不是「平台下发」。
- **只读注册是加分项,不是前置条件**:不注册也能跑(补偿见 §二);注册买到的只有两件 = 面板可见 + 观测接入。

## 二、放弃的两条(连理由与补偿一起记)

| 方案 | 放弃理由(结构性) | 补偿 |
| --- | --- | --- |
| ① 容器跑 agent(`host pid` / `host net`) | 必须 **docker socket 直通**;而 socket 到手 = 宿主 root(可起 privileged 容器挂 `/`)⇒ **隔离收益归零**,还多一层「看起来有边界」的错觉 | 改 **procd 形宿主机进程** + 代码闸(§三),不借容器假边界 |
| ② 完全不注册(隐形机) | **无观测面**:面板不可见、无心跳、故障不进台账 ⇒ 排障只能人肉 ssh | 域名/观测改走 **MagicDNS + edge-traefik**(下条) |

**②的补偿细则(易踩,单独钉死)**:该机 **Pier 域名功能一律不启**。理由具体而非偏好 —— Pier 的域名功能要在**目标机拉 `pier-traefik` 容器去抢 80/443**;而该机 **80 归 LuCI(管理面)、443 归 edge-traefik(反代面)** ⇒ 一启即抢端口,把管理面/反代面打掉。域名需求由 MagicDNS 记录 + edge-traefik 承担。

## 三、只读代码闸(不是口头约定)

- **开关**:`PIER_AGENT_READONLY=1`
- **九条写面一律 403**:`deploy` / `stop` / `promote` / `files` / `exec` / `shell` / `shell-cancel` / `mesh` / `auth-rotate`
- **判定序**:**未认证先 401**;认证通过后才进只读判定 → **403**。401 与 403 语义分开,不合并成「没权限」。
- **读面七条不受影响**(面板可见/观测/状态读取照常)。
- **owner 原话:「口头约定不算边界」** ⇒ 边界必须落在**代码**里;配置纪律、文档约定、部署说明一律不算。

**推论(口径)**:闸是**承重件**。以「临时排障 / 先跑通」为由加 bypass 环境变量或白名单绕道,视为拆边界。真需要写面能力时,正解是**为该机单独设计写面并走 owner 批**,不是放宽全局闸(同 `case-ledger` #129 `fail_closed_gate_is_load_bearing` 口径)。

## 四、落地约束(三坑,判例级 · 交叉引用 judgements J-03)

三条都已在真机上踩过,不是理论:

| # | 坑 | 症状 | 正确形 |
| --- | --- | --- | --- |
| 1 | `procd` 的 env 参数 | `procd_set_param env` **每行一个变量** ⇒ **只有最后一个生效**,前面的静默丢 | `procd_set_param env A=1 B=2 C=3` —— **单次调用、多参数** |
| 2 | 自签证书版本/扩展 | 客户端(rustls 系)拒连,报 **`UnsupportedCertVersion`** | 证书必须 **X.509 v3 + SAN**(域名/IP 全进 SAN;v1 或无 SAN 一律被拒) |
| 3 | BusyBox 工具集缺件 | `install: not found`(或装出不可执行文件) | **BusyBox 无 `install`** ⇒ 用 `cp -p` + `chown` + `chmod` 三步替代 |

形态共性:**三条都不是「配置写错」,是「目标环境不是你以为的那个环境」** —— init 系统是 procd 不是 systemd;TLS 栈是 rustls 的严格校验;用户态是 BusyBox 不是 coreutils。照抄 systemd / OpenSSL 宽松态 / coreutils 的写法,在这台机上必错。

判例归属:`docs/judgements.md` **J-03**(本面无仓访问,只按派单交叉引用编号,不复制其原文;J-01 / J-02 同源,内容未取)。

## 五、验收口径(A1–A17 单)

- **验收单真源**:roadmap 第十节 O3 + pierops 交付;本 ADR 只记**口径与结果**,不复制用例细节。
- **已跑结果**:**13 项已跑,12 过**;唯一不过 = **A16-3**。
- **A16-3 的内容**:「**不存在的栈**」请求回 **500**,且响应体**泄出宿主绝对路径**。
  - 定性:不是功能缺陷,是**信息泄露**面(报错即证据面,泄路径 = 侦察起点)。
  - 处置:**安全面修复已完成**,`patch#5` **进行中**。
  - 收口判据(建议):同一请求改为 **404/422** 语义 + 响应体**零绝对路径**;修完须**回填验收单**,并把本 ADR 的「12/13」改「13/13」。
- **待核(口径缺口,不猜)**:验收单编号是 **A1–A17(17 号)**,而已跑 **13 项** —— 两者为何不一一对应(合并号?还是 4 项未跑?),本面无仓访问**未核**。合并闸时请在验收单一句话注明,避免以后被读成「跑了 17 项」。

## 六、事实锚点(防过拟合:事实是判据,不是契约)

| 面 | 锚点 |
| --- | --- |
| OS / 包管 | ImmortalWrt **25.12**;包管理 **apk**(不是 opkg) |
| 硬件 | **N5105 / 4C16G** |
| 存储 | overlay 可用 **f94G** |
| 容器 | docker **29.6.1** + compose **5.1.4** |
| 网络模式 | dockerd **`iptables=false`** + 容器**全 host 网络** |
| 易失位 | **`/var -> tmp`**(重启即空) |
| 升级保面 | `sysupgrade` **只保 `/etc`** |

**使用纪律(必读)**

1. **台号 / 临时端口不写死**:本档不记「第几台」、不记排障期临时端口;需指认时用**角色名**(网关 / DNS 宿主)。
2. **锚点会漂移**:版本号、内存、overlay 容量属**读数**不是承诺;引用前先复测(判例账 `probe/anchor_must_exist` 同族:锚点必须现取)。
3. **两条由锚点推出的硬约束**(标 **inferred**,不得当实测引用):
   - `iptables=false` + 全 host 网络 ⇒ **端口即暴露面**,没有 NAT/桥作缓冲层;凡新增监听须显式绑回环或 tailnet 地址(`pier-agent` 绑 tailnet 侧即按这条走,见 §七)。
   - `/var -> tmp` + `sysupgrade` 只保 `/etc` ⇒ 任何**要活过重启**的东西不许落 `/var` 默认位(docker data-root、日志、运行态、agent 状态文件全在此列),必须显式指向 `/etc` 或 overlay 下的持久路径。

## 七、资产面登记(本单同批)

`agent/memory/services.yaml` 的 **openwrt 组**补登 1 条(与既有 garage / sing-box 条目同形):

```yaml
- name: pier-agent
  node: openwrt
  port: 3001
  note: Pier agent(只读注册面;绑 100.64.0.1,九写面 403)
```

- 语义对齐 §三:本条 note 里的「九写面 403」**不是备注,是闸的登记投影**;`PIER_AGENT_READONLY=1` 一旦被去掉,这条登记就该同步改。
- 绑定 tailnet 地址 = **不对 LAN 裸开**(§六 纪律 3)。
- 真源分工:机器/服务/端口的**登记面在 `services.yaml`**;本 ADR 只解释「为什么是只读」。两处**不互相复制**。

## 八、实测 / 推断分栏

| 项 | 归类 | 依据 |
| --- | --- | --- |
| 3+1 混合裁定;放弃容器 agent / 隐形机 | **裁定(owner)** | 派单转述 owner 批文(研究稿 §7) |
| 容器 agent 隔离收益归零(docker socket = 宿主 root) | **裁定理由(转述)** | 研究稿 §1;本面未复跑 |
| Pier 域名功能在目标机拉 `pier-traefik` 抢 80/443 | **转述(方案稿)** | 研究稿;本面未读原机容器面 |
| 该机 80 归 LuCI / 443 归 edge-traefik | **实测(转述)** | 资产面既有记录同口径(2026-12-09 总账:`openwrt.ts` 无 site 属设计) |
| `PIER_AGENT_READONLY=1` + 九写面 403 + 未认证先 401 | **实测(转述 commander)** | O2 写操作批文 §6.5;读面七条不受影响 |
| 三坑(procd env / X.509 v3+SAN / BusyBox 无 install) | **实测(判例级,转述)** | judgements **J-03** |
| 验收 13 项 / 12 过 / A16-3 挂(500 + 泄绝对路径) | **实测(转述 pierops 交付)** | roadmap 第十节 O3;`patch#5` 进行中 |
| A1–A17 编号 vs 13 项已跑的对应关系 | **未核(缺口)** | 本面无仓访问;不猜 |
| 平台/版本锚点(25.12 / apk / N5105 / f94G / 29.6.1 / 5.1.4) | **实测(转述)** | 研究稿 §2.6(O1 预检) |
| `/var -> tmp`、`sysupgrade` 只保 `/etc` ⇒ 持久位约束 | **推断(由锚点推)** | §六 纪律 3 |
| `iptables=false` + 全 host 网络 ⇒ 端口即暴露面 | **推断(由锚点推)** | §六 纪律 3 |

## 九、边界

- **不 deploy**:Pier 不接管该机 compose 生命周期;不引入平台下发面。
- **不启域名功能**:该机 Pier 域名功能永久不启(端口冲突是硬理由,不是偏好)。
- **只读闸不得降级**:不设 bypass、不加白名单、不以「临时排障」为由关闸(§三 推论)。
- **不动既有分工**:LuCI(80)/ edge-traefik(443)/ MagicDNS 记录的现分工不改;`openwrt.ts` 无 site 保持「设计内」,不补站。
- **不复制验收细节**:用例正文归 roadmap 第十节 O3 + pierops 交付;本档只留口径、结果与收口判据。
- **不改兄弟文档**:`docs/judgements.md` / `docs/roadmap.md` 原文不动(J-03 只被引用)。

## 关联

[[ccoe-agent/adr/adr-0011-cross-machine-vault-import]] · [[ccoe-agent/research/pier-vault-index]] · [[ccoe-agent/day-2026-12-10-r8-pier-api-closeout]](Pier 平台面现状) · [[herdr-ccoe/reference/asset-inventory]](机器/服务/域名总账) · [[ai-ccoe/inventory/services]] · [[ai-ccoe/inventory/machines]] · [[ccoe-agent/devlog]]

仓内面:`docs/research/openwrt-host-onboarding.md` · `docs/judgements.md`(J-01/J-02/J-03) · `docs/roadmap.md` 第十节 · `agent/memory/services.yaml` · `agent/subagents/pierops/instructions.md`

## 十、O5 归档补记(派单口径 · 待仓内主档回填) · 2026-12-10

> 本节由 curator 在 **O5 归档收尾单**追加。两条口径来自 O5 派单(转述),**仓内主档 §五/§六 尚未逐字载明**;回填由 commander / owner 在仓内落,本页**不代仓内改主档**。

- **`/opt` 已入 `sysupgrade` 保留清单**:§六 的「`sysupgrade` **只保 `/etc`**」是**默认面**;本机已把 `/opt` 显式加入保留清单 ⇒ 「要活过重启的东西」的合法持久位 = **`/etc` + `/opt`**。§六 纪律 3 的「必须指向 `/etc` 或 overlay 下持久路径」按此收窄读法:`/opt` 是首选落点(docker data-root / 日志 / 运行态 / agent 状态文件同此列)。
- **日志通道暂不开**:注册面本轮只买两件 = **面板可见 + 观测注册**;日志采集通道**不开**(另单立项,不在本 ADR 内开口子)。

**互链(双向)**:本页 ↔ 仓内主档 `ccoe-agent/docs/adr/openwrt-host-onboarding.md`(同内容,主档为本页的镜像源)· 方案全文仓内 `docs/research/openwrt-host-onboarding.md`(**结论见 ADR-0012**;该研究档顶部互链行待仓内补,本面无仓访问)。
