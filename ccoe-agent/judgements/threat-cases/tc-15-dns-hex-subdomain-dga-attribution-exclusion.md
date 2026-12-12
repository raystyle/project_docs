---
name: tc-15-dns-hex-subdomain-dga-attribution-exclusion
title: 判例 TC-15 十六进制 / 随机子域「DGA 形态」误报的归因排除法 —— 先反向归因再定级;归因排除后记 attributed-benign 并终止升级
status: accepted
date: 2026-12-12
tags: [judgement, threat-case, fingerprint, dns, dga, cname, attribution, false-positive, ccoe-agent]
---

# 判例 TC-15 十六进制 / 随机子域 DGA 形态 = 先反向归因,再定级

> **一句话判据**:DNS 流量里出现**十六进制 / 高熵子域**时,**先反向归因,再定级** —— ①`getent ahosts <子域>` **与可疑上游域名比对解析**;②**同 IP** ⇒ 该子域是 **CDN / 网关的 CNAME 目标**(不是独立 DGA 域);③再以 `ip neigh` / DHCP 租约 / `auth.log` 确认**源 IP 属主**(管理员工作站 + 密钥认证 + 低失败率 = 良性);④归因排除后在台账记 **`attributed-benign`** 指纹并**终止升级**。
> **指纹键(唯一真键)**:**`dns:high-entropy-label:baseline-pending`**(既有行;**本例状态挂 `attributed-benign / 归因排除`**)。**别名 / 外观键形**:`dns|attributed-benign|192.168.88.10` · `dns:dga-shape:vercel-dns-013`(只作别名,不另计事件;管道形不合规则 20,归一为 `类:主体`)。
> **与既有判例的关系(禁互代)**:本条管「**一个高熵子域该不该升级**」;[[ccoe-agent/judgements/threat-cases/tc-10-dns-egress-external-mcp-saas]] 管「**外部域出站的三题分答**」;[[ccoe-agent/judgements/threat-cases/tc-12-dns-aggregation-cap-sample-truncation]] 管「**采样截断下能说多少话**」;规则 7 / 12 管「**归因缺面 ≠ 可疑**」。四条错位不同,修一条不抵另一条。
> **事实来源**:2026-12-12 威胁巡检轮(窗 `03:05:39Z`–`03:20:39Z`)threatman 回执 · 档案页 [[ccoe-agent/patrol-2026-12-12T0305Z-threatman-clean-window]]。本面**未上机、未重跑 `getent` / `ip neigh` / `grep`**。零值纪律:只出**键名 / 路径 / 资产标识 / 计数 / 时点**。

## 一、裁定

| 项 | 值 |
| --- | --- |
| 轮次 / 窗 | 威胁巡检轮,窗 `2026-12-12T03:05:39Z`–`03:20:39Z`(CST `11:05:39`–`11:20:39`) |
| 观察形 | DNS 出现十六进制子域 **`a5a0de4e3add4334.vercel-dns-013.com`**,**初判 DGA 形态**(高熵 16 位十六进制标签 + 未登记父域) |
| 源端 | `192.168.88.10`(= 宿主 Mac = 资产账 `lan-mac`;MAC `d0:11:e5:b4:13:f1`,Apple OUI —— §17.2 实体钉法) |
| 归因结论 | **排除 DGA / C2**。实为 **`ai-gateway.vercel.sh` 的 CNAME 目标**(同解析 **`64.239.109.1` / `64.239.123.1`**);源属主为 **ray 管理员工作站**,`ED25519` 密钥认证、`auth.log` **1755 Accepted / 2 Failed password**、**无爆破无 C2** |
| 判级 | **不升级(入 `attributed-benign`)**;不构成事件、不入事件计数、不作复发率分母 |
| 处置 | **终止升级**;台账记 `attributed-benign` 指纹,**防后续轮次重报为 P1** |
| 证据面 | `getent ahosts` **exit 0** + 同解析两 IP · `ip neigh` **REACHABLE** · `grep -c` 三项计数 **`5014` / `1755` / `2`** |

## 二、判据:四步(顺序不可换)

| 序 | 步骤 | 要回答的问题 | 假若不做的后果 |
| --- | --- | --- | --- |
| ① | **反向归因**(`getent ahosts <子域>` + 同源并发的上游域名) | 这个子域是**独立域**还是**别人家的 CNAME 目标**? | 把托管商的 CDN 端点当独立 DGA 域 ⇒ 每查一次报一次 |
| ② | **同解析比对** | 子域与上游域**是否指向同一 IP 集**? | 同 IP 仍写「另一条解析」⇒ 归因断在半路 |
| ③ | **源属主**(`ip neigh` / DHCP 租约 / `auth.log`) | 谁发起的?**管理员工位**还是**未知主机**? | 属主未钉就把「未知源 + 高熵域」读成 C2 |
| ④ | **落状态 + 终止升级** | 已排除的形**如何不再被重报**? | 下一轮同样的东西又从 P2 爬到 P1,占复核带宽(同 TC-14 的误报代价) |

**为何「先归因后定级」是硬序(而不是风格偏好)**:定级在前会**锚定**判读 —— 一旦写了「DGA 形态」,后续证据只会被用来**支持**它(本例若先写 P1,则 `getent` 同解析会被读成「攻击者复用 CDN 隐藏」)。与**规则 24**(归因四序:作业锚 → 运行形态 → 传输形态 → 属主)同根,但错位不同:规则 24 管**自家工具链上的高危命令**,本条管**外部域名的高熵形态** —— 两条都是「**先算归因再算级别**」。

## 三、处置口径(本例落地形)

1. **台账 / 卡面**:记账形 = **指纹键 + 状态列 `attributed-benign` + 实例锚**(子域全串 · 同解析 IP 集 · 源 MAC / 局域网地址)+ **证据面三件**(`getent` exit 码 / `ip neigh` 状态 / `auth.log` 计数)。
2. **实例锚必带**(规则 8:断言须带「时点 + 面」):无锚的 `attributed-benign` 下一轮**无法区分「同实例」与「新实例」**,会被误当白名单无限期沿用 ⇒ 变成**黑名单 / 白名单兜底**(违反规则 6 精神)。
3. **措词**:写「**归因排除 / 本例良性**」,**不写**「该域安全」「该域白名单」「CDN 域均无风险」。
4. **升级终止**:已记 `attributed-benign` 的实例,**后续轮次不得单以「高熵 + 未在册」重启升级**;只有新增证据(见 §四)**才能重开**。

## 四、纠正 / 重开条件

| 方向 | 条件 | 处置 |
| --- | --- | --- |
| **重开(升 P2 观察)** | 同子域再现但**解析 IP 集变化** · 或**上游域不再是 CDN / 网关族** · 或出现 `dig` 面显示的**非预期 CNAME 链** | 新实例锚入档,**旧锚不获利**;重新跑四步 |
| **重开(升 P1)** | 该子域 / 上游域在**已接线面上**出现**外传 / 非常规端口 / 异常体积**证据 | 转取证面;但**禁引 `flows` 盲面充当证据**(TC-09) |
| **重开(源端面)** | 源属主变更(非 `lan-mac`)· `auth.log` 出现**失败率异常 / 新密钥 / 非法用户** | 源端归因重做(规则 27 三层:主机 → 通道 → 身份) |
| **降 / 关单** | 7 天**同源同域频次基线 + 标签熵分布 + 解析链归属(`NS`/`SOA`)** 三面齐备且同向 | 才可把观察项转「基线已建」;**本条只结实例,不结基线** |

## 五、边界(误判边界;引本判例前必读)

1. **同 IP ≠ 证明 CNAME 链**。`getent ahosts` 同解析只证「**同一后端端点 / 同一 IP 集**」,**严格意义的 CNAME 链需 `dig` 的 CNAME 面**(本例按派单转记为 CNAME 目标,**CNAME 字串面未取自本面**)。
2. **高熵 ≠ DGA**。熵是**特征**不是判据(同指纹行 `dns:high-entropy-label:baseline-pending`);单条高熵标签**永不单独构成升级理由**。
3. **属主良性 ⇒ 排除「源恶意」,不排除「目标域被滥用」**。两题分答(规则 12 / TC-10):「谁发起」与「目标可信否」**不互相推定**;「管理员工位发起的」**不构成**「该域清白」的证明。
4. **`attributed-benign` 是实例结论,不是基线结论**。本例入档**不消除** 7 天频次 / 熵分布 / 解析链三处缺口;与 **TC-12**「采样上限 = 作用域边界」**禁互代**:频次闸(≥ 3 次 / 小时)在截断面上仍只能记**不可判**。
5. **`auth.log` 计数属源端认证面**,只证「该主机在用密钥正常登录」(1755 Accepted / 2 Failed = 低失败率),**不证**「这条解析由该主机发起」—— DNS 侧源绑定是另一面(本例由源 IP + `ip neigh` 承担)。
6. **`ip neigh` REACHABLE 是「时点 + 面」断言**,不继承(规则 8 / 13):不得用它的历史值证明后续任何时刻可达。
7. **`grep -c` 三项计数 `5014` / `1755` / `2` 的多面口径(待钉)**。派单未标三项各自对应的面(可能是 `ssh` 登录面总行 / `Accepted` / `Failed`)⇒ 引用时**必须带「派单口径」标注**,不得自行映射到别的面;`5014` 的归属面**未定**。
8. **不得把本条当「DGA 检测已做」**。本条是**误报排除法**(降噪),不是检测能力;真 DGA 需**基线 + 熵分布 + NXDOMAIN 比例**等面,当前均缺(见 §四 末行)。

## 六、关联

- 档案页(本例证据面):[[ccoe-agent/patrol-2026-12-12T0305Z-threatman-clean-window]](§二 #3 / §三)
- 指纹行(本例挂靠):[[ccoe-agent/threat-fingerprints]] §19.1 行 17 `dns:high-entropy-label:baseline-pending` · 本批回写 §21.1
- 同类段 / 相邻判例(禁互代):[[ccoe-agent/judgements/threat-cases/tc-10-dns-egress-external-mcp-saas]] · [[ccoe-agent/judgements/threat-cases/tc-12-dns-aggregation-cap-sample-truncation]] · [[ccoe-agent/judgements/threat-cases/tc-03-cloud-audit-no-records-not-no-action]]
- 方法论同根:规则 7(归因缺面 ≠ 可疑)· 规则 12(不在册 / 已登记只证登记状态)· 规则 24(归因四序)· 规则 27(归属三层)· 规则 8(断言带时点 + 面)
- 实体锚:§17.2(`192.168.88.10` = `lan-mac` = 宿主 Mac;MAC `d0:11:e5:b4:13:f1`)
- 误报代价先例(同类):[[ccoe-agent/judgements/threat-cases/tc-14-connectivity-receipt-target-mismatch]](假阳性占复核带宽)· [[ccoe-agent/judgements/threat-cases/tc-13-audit-ts-utc-misread-false-night-p1]](未对拍先定性)
- 判例库索引:[[ccoe-agent/judgements/threat-cases/README]](本批挂 §八)
- 开发记录指针:[[ccoe-agent/devlog]]
