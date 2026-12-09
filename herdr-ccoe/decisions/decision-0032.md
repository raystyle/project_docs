---
adr: true
title: cred-distribution-unified-architecture
status: proposed
date: 2026-12-09
tags: [decision, adr, cred, distribution, vault, approle, faces, rotation, trust-domain-ttl, human-in-loop]
source_note: "由 architect 面 2026-12-09 按 owner 令落盘；hc 侧同文 arch-card-0007【version 1】；宪法层与 decision-0033 逐字相同；正文与 hc 2_body_md 逐字一致"
---
# 密钥分发统一架构：SOPS 真源 → Vault 副本 → 每机 AppRole → 端上渲染 → 进程注入

> 本卡边界：不改代码、不派单、不碰凭据值（全篇只点键名与机制）、不写 case-ledger、不写 tracking/ 索引与 decisions/README 索引、不改他人共享文档、不删不移任何笔记。
> hc 侧同文：`arch-card-0007`【version 1】；brainmd 镜像：`herdr-ccoe/decisions/decision-0032.md`。
> 标记口径：［裁］owner 已定；［转引］既有卡·台账·判例内容，本面未复核原始输出；［未验］明确未实测；［inferred］由两条事实推出、无源码直述；［owner 实证］owner 面实测转引；［须批］需 owner 批。

## §0 时间锚与引用标记保真纪律

- 卡生成时刻：2026-12-09T04:30Z（owner 令：两卡当日出生，由 architect 面落盘）。
- 现状取数：一律引矩阵与台账（矩阵第 4 列＝凭据 faces），本卡不自行盘点；矩阵缺值写成前置实勘单，不补猜。
- 口径三条：①只出现键名 / face id / role 名，不出现任何值；②已做／未做逐条标注；③凡「应该能通」一律标 ［未验］。
- **标记保真纪律**：凡引自 researcher 证据包且原包标 `unverified` 的数字或行为（含 Transit 官方延迟／吞吐、Git-Bash/MSYS 支持性），引用时必须原样保留标记，不得因「读起来像事实」而去掉；凡由两条事实推出、无源码直述的结论，一律标 ［inferred］（本轮三例：①旧 git 版本仍可被旧 age key 解密；②role 名实际不可变；③断网即硬失败）。标错这两类＝把推论读成事实（同族判例 `verify/verified_label_needs_object_in_same_sentence`）。

## §C 宪法层【不可变；本段与姊妹卡逐字相同】

> **核心仍是 SOPS + Age（配置进 Git），用本地 Docker Vault 做中心分发，配合 Tailscale 把所有机器连成一个安全私网。**［裁：owner 原话］

| # | 支柱 | 正位 | 现状 |
|---|---|---|---|
| 1 | **SOPS + Age** | 配置真源（`~/.ccoe` 金库） | 已成立 |
| 2 | **本地 Docker Vault** | 中心分发（lan-linux `100.64.0.5:18200`，raft，案 A） | 已成立 |
| 3 | **Tailscale** | 安全私网（五机＋云全在 tailnet；AppRole **CIDR 绑该机 tailnet IP**） | 已成立 ⇒ 按端吊销靠这一条落地 |

**owner 定性**［原话照抄］：「三支柱全在，卡 0007 的活是把它们接成分发链（金库 → Vault 同步已有 sync；缺的是每机拉取端：AppRole per machine ＋ 渲染 CLI per machine ＋ 落地 profile per machine），**不是新建**。」
「这句话同时**终结架构选型争议** —— **不引 Vault Transit、不换方案**，就这条线做到底。」

**由此三条自我收窄**：①**无选型章**（不出现要不要 Vault／要不要 SOPS／KV vs Transit 的对照）；②**争议空间归零、执行空间全开**（§2 只写分发链的实现选择）；③**未决只留四项**（Windows 面实测／CC `settings.json` 迁移形／`rs render`·`materialize` 命令形／service account → 网关终态的迁移判据）。

> 注：本段含对「卡 0007」的指称，在 0008 中原样引用不改字 —— 0008 引它的目的是说明「凭据面在地址面之前」。

## §1 决策项【一句话】

**三支柱不动；本卡只建「每机拉取端」三件**：AppRole per machine（身份）＋ 渲染 CLI per machine（取数＋渲）＋ 落地 profile per machine（注入）；`keys.yaml.faces` 是「谁要哪些键」的唯一真源；分发形＝**段 A 中心 push 到副本、段 B 各机 pull 到端上、端上渲染、进程注入**。

### §1.1 三条纪律（每条都带机读落点）

| # | 纪律 | 落点 |
|---|---|---|
| **D-1** | **Vault 是副本**：任一从 Vault 读到的值，必须能追到 SOPS 真源的键名与版本 | KV v2 每键 `custom_metadata`：`sops_key` / `sops_rev` / `sops_sha256_8` / `synced_at` / `len`；**打不出回溯行＝该键未入册＝禁止消费**（消费方启动即拒，不是警告） |
| **D-2** | **轮换完成判据＝逐端行为验**，不是「已写入」 | 沿 `decision-0028` §1.2/§1.3 与判例 `cred/rotation_needs_consumer_list`：任一 `consumers[].state != verified` ⇒ `rotate` **exit 非零**；`skipped` 必带 `skip_reason` 且**不计完成** |
| **D-3** | **凭据面不接受「临时手抄」**：过渡期也只允许 0600 文件直传，禁消息面／paste | 过渡形必须登记 `provenance: transitional-file-transfer`（谁传·从哪·落哪台·落盘后 ACL/mode 回读结果）；**未登记＝未发生** |

### §1.3 加密配置进／不进 Git（先破「真源＝全进 Git」的错觉）

**事实［裁］**：我们的加密配置**没有全进 Git** —— `vault.yaml` 留运行面，`registry/` 与配置类进仓。这是有意为之，不是遗漏。

| 类别 | 进 Git？ | 例 | 为什么 |
|---|---|---|---|
| 配置类（加密） | ✅ | `registry/`、服务与基础设施定义、反代／编排配置 | 需要版本化＋code review＋可回滚；改动的审计价值 ＞ 副本扩散成本 |
| 运行面金库 | ❌ | `~/.ccoe/vault.yaml` | 密文在运行面**即可解密**（同机有 age 身份）⇒ 进 Git 等于把可解密副本扩散到每个 clone |
| 渲染产物 | ❌ | `<profile>.env`（0600）、`settings.json` | 派生品；进 Git ＝ 制造第二真源 |
| 身份私钥 | ❌ | `SOPS_AGE_KEY` / `age.key` / fleet ssh key | 是解密权，不是配置 |
| 服务 `.env` | ❌ | 各 compose `.env` | 同运行面；现状多为 0600 明文，属待收金库项 |

**判据三条（按序判，任一命中即「不进」）**：①**可解密面判据**——该文件所在位置能否就地解密？能 ⇒ 不进（Git 会把解密面复制出去）；②**审计价值判据**——改动是否需要人工 review 或回滚到历史版本？需要 ⇒ 进（且必须带 recipients 清单）；③**派生判据**——是否是别的真源的产物？是 ⇒ 不进。

**附带纪律**：凡进 Git 的加密配置，**必须能列出 recipients 清单**（谁能解）；recipient 变更＝权限变更，须 owner 批；**清单进 Git，私钥不进**。

## §D 细节层五条（增量；逐条 采纳／不采纳 ＋ 理由）

### §D1 Vault Transit engine —— **不采纳**（定案）

**定案：保持 age key per machine。** 三条理由（owner 口径）：①**私钥集中＝单点**，与案 A「分片全入金库」的哲学相反；②我们**已在跑**（age key per machine）⇒ 迁移成本 ＞ 收益；③**消费面多是吃 env 值的工具**，Transit 要「每次用都调 Vault」，与离线／断网面冲突。

**何时值得复议（写死一句）**：当**某机不再持有任何私钥**、且该机**可接受在线依赖**（Vault 不可达即不可用）时，才重开此议题；复议必须先推翻下面 §D1.1 的断网硬失败。

#### §D1.1 旁证（researcher 先例包；只说明为何不用，不作选项）

| 旁证 | 内容 | 强度 |
|---|---|---|
| 官方语义 | Transit 的明文只在 Vault 内可解 —— **要拿明文必须把密文送回 Vault 解密** | 事实 |
| SOPS 侧实现 | `hc_vault_transit`：**每次 decrypt 都是一次 HTTP 写调用，且无缓存** | 事实 |
| 推论 | ⇒ **断网＝硬失败**（不是降级、不是重试后成功）；这正是理由③的机制证据 | **［inferred］** |
| 性能 | 官方延迟／吞吐数字 | **`unverified` —— 引用必须带此标记** |

### §D2 sops 渲染道备选 —— 采纳，但**按平台分形**

| 平台／面 | 形 | 依据 |
|---|---|---|
| 中心面（持 age 身份）· POSIX · 需「值只进进程 env、不落盘」 | `sops exec-env` | 宪法第 1 条真源在此；一次性 job／调试 |
| 中心面 · POSIX · 需落盘供多进程读 | `sops exec-file` → 0600 临时文件（用完即删） | 落盘需求不要用 env 面硬凑 |
| 端机（不持 age 身份） | `ccoe env render --write`（Vault 拉取＋端上渲染 0600） | 宪法第 2 条；端机不需要解密权 |
| **Windows 面** | **不押 `sops exec-env`**：走 `exec-file` 或**由分发端渲染 0600 文件后落地** | 见下实证 |

**Windows 实证（researcher 先例包，锚齐）**：Windows 的 exec 实现是 **`cmd.exe /C`**（`exec_windows.go`）；**`--same-process` 与 fifo 明确不支持 Windows**；env 只接受**扁平标量**（复杂值直接报错、key 不能含 `=`）；**Git-Bash（MSYS）支持性上游零记录 ⇒ `unverified`**（不得写成「不能用」，也不得写成「能用」）。

⇒ **Windows 面不允许把「能否用 exec-env」当前置假设去排期**；`exec-env` 保留给「持有 age 身份的中心面／一次性 job」。

#### §D2.1 必测三项

| # | 必测项 | 判据 | 状态 |
|---|---|---|---|
| 1 | Windows 下 `sops -d` 能否解 ＋ `SOPS_AGE_KEY_FILE` 路径形 | **Windows 形必须成功；Git-Bash 形必须失败** —— 后者失败才证明路径口径判得对（同族判例 `hc_file_read/not_found`） | 未测 |
| 2 | `exec-file` 产物权限与临时文件残留 | 权限只认 **`icacls` 输出**（`chmod` 在 Windows 是 no-op）；进程退出后**无残留**（含异常退出那一路） | 未测 |
| 3 | 缺键 fail-loud | 缺键必须非零退出 ＋ **点名键名**（不打印值） | 未测（活样本：`ENV_KEYS_MISSING` 是 `env render` 的门，不是 `sops` 的门 ⇒ 两支各自验） |

### §D3 多接收者与「撤销」—— 两条硬事实先立

| # | 事实 | 强度 |
|---|---|---|
| 1 | **`updatekeys` ＝只重包数据密钥**：不换 data key、不重加密 payload | 源码锚（`updatekeys.go`） |
| 2 | **`rotate` ＝换 data key ＋全量重写 payload** | 源码锚（`rotate.go`） |
| 3 | **移除某机 recipient 后，旧 git 版本仍可被旧 age key 解密** | **［inferred］** |

**撤销三步（写死，禁写成「删 recipient 即撤销」）**：**① `rotate`（换 data key ＋全量重写）② 轮换真实凭据值 ③ 认定旧 data key 已泄露**（按泄露处置，不按「已移除」处置）。

**纪律**：`updatekeys` 的价值是「**加**接收者而无需重写大数据」（低风险日常动作）；**撤销是高风险动作**（rotate ＋换值），两者不许混用一个命令名。

**recipient 数（分发语义下自洽）**：分发走 Vault ⇒ 端机只 pull 明文 ⇒ **端机不需要 recipient ⇒ 单钥在分发语义下自洽**。**加接收者三条件全中**：①该机需**独立解密权限**而非仅消费明文；②该机不能走 Vault 拉取；③该机的解密权有人负责（进清单、随私钥一起轮换）。**现状数＝实查未做**；线索：金库留守含 age 公钥 5 ［转引］⇒ 写「待实查线索」，不写「现状 5 个」。

### §D4 SSH CA（Vault SSH engine 签短期证书）—— 长期项，邻位挂在 0008

现为静态 key ＋ tailnet；升级方向是 Vault SSH engine 签短期证书。**不急**：静态 key 已在 tailnet 内工作，CA 会引入「在线依赖＋短周期证书分发面」，且与 Tailscale 已提供的身份面重叠。等出现「按人／按次授权」的真实需求再谈。**不入任何排期。**

### §D5 dev 形（`VAULT_DEV_ROOT_TOKEN_ID` 一类）—— 不采，一句带过

参考资料的 dev 形**不适用于我们**：生产形＝raft ＋ root revoke ＋ AppRole ＋ 双 CIDR；dev 形的内存态／单 unseal／自动 unseal 会把这三条纪律同时抹掉。不展开。

| # | 细节项 | 判定 | 一句理由 | 状态 |
|---|---|---|---|---|
| D1 | Vault Transit | **不采纳** | 私钥集中＝单点 ／ 已在跑 age per machine ／ 消费面吃 env | 定案 |
| D2 | `sops exec-env` | **采纳为备选**（限持 age 身份的机） | 按消费面选：不落盘 vs 落 0600 | **Windows 面 `unverified`** |
| D3 | 多接收者 | **单钥在分发语义下自洽**；加接收者须三条件全中 | 端机只 pull 明文 ⇒ 不需要解密权 | **recipient 数待实查** |
| D4 | SSH CA | **长期项**（邻位 0008） | 与 Tailscale 身份面重叠 | 不入排期 |
| D5 | dev 形 | **不采** | 生产形远优 | 不展开 |

## §2 分发链的实现选择（争议空间归零，执行空间全开）

### §2-A AppRole per machine：命名与 CIDR（写死的定形）

| 项 | 定形 | 判据／反例 |
|---|---|---|
| role 名 | `m-<machine>-<face-scope>`（例 `m-lan-win-cc`、`m-lan-mac-eve`） | **名里不出现位置信息**（分部／岗位变了名不变）；这是 #8598 的后果约束，不是风格 |
| CIDR | **双绑同值 `/32`**：`secret_id_bound_cidrs` ＋ `token_bound_cidrs` 都写该机 tailnet IP | 只绑一个＝拿到 token 后可异地下发；绑 `100.64.0.0/10`＝等于没绑；负控：第三台机登录必回 `unauthorized by CIDR` |
| token | `batch` / `token_ttl=1h` / `token_max_ttl=24h` ［转引现状］ | 一次性机应把 `num_uses` 改 1，常驻机保持 0 |
| policy | `p-<machine>`：只含该机 faces 覆盖的 KV 路径 | 用 `vault kv patch -output-policy` 生成后人工收窄；**禁**直接给 `secret/data/*` |
| 拆共享 role | 现 `eve-ccoe-automation` 绑 **两个** CIDR（`100.64.0.11/32` ＋ `100.64.0.4/32`）⇒ **必须拆** | 不拆则「按端吊销」物理上做不到（吊销一端＝换 role＝打断另一端）；**唯一需要 root 面的动作**［须批］ |

#### §2-A.0 与官方 best practice 的偏离（显式记账）

official best practice ＝**一应用一 role**；我们＝**一机一 role**。**这是偏离，不是更好的实践**，理由只有一条：宪法第 3 条要求按端吊销，而共享 role 物理上做不到（现行双 CIDR 就是反例）。

| # | 代价 | 锚 |
|---|---|---|
| 1 | secret_id 数量爆炸会让 **role 删不掉**（25K＋ 时 `DELETE role` 回 500） | `vault#8598`［open］ |
| 2 | 该路径**无法分页**：`secret-id-accessor/lookup` 无分页 ⇒ 数量一大就清不动 | 同上 |
| 3 | **按 role 批量吊销**是长期缺口 | `vault#3478` |
| 4 | **role 名实际不可变**（改名＝新 role ＋清旧 role，而清旧可能撞 #1） | **［inferred］** |

#### §2-A.1 两域两策（信任域分域）

**判据句（写死）**：「**凭据的信任域＝tailnet 内 ⇒ 无 TTL；信任域外 ⇒ 有 TTL。**」判内域需同时满足：①该持证端在 tailnet 内；②该端在 owner **全控**之下（物理＋管理面）。两条不齐 ⇒ 归外域；**两判据冲突时取更严**。

| 维度 | **内域**（LAN 五机） | **外域**（出 tailnet 的凭据） |
|---|---|---|
| 实例 | AppRole per machine（`m-lan-*`） | grant 交付件（`vuln-db`／`rdg-mcp` 两份为第一类实例）、云端、任何出 tailnet 的凭据 |
| `secret_id_ttl` | **0（长期有效）** | **短 TTL，两档：7d ／ 30d**［裁：owner 定值］ |
| `secret_id_num_uses` | **0（不限次）** | **0（不限次）**；改 1 ＝每次 login 消耗一个 ⇒ 每次渲染发新 secret_id ＝**制造增长率**（比 ttl=0 更快撞 #8598）。两域同此理 |
| **数量守卫（#8598 的唯一控制）** | 每 role 活跃 secret_id **≤ 3**；超阈 ⇒ **拒绝渲染**并报「该 role 有 N 个活跃，先清理」 | 每个交付件活跃 secret_id **≤ 3**；超阈 ⇒ 拒绝签发 |
| 守卫检查时机 | **发新 secret_id 之前查**（不是之后；守卫不许自己制造堆积） | 同左 |
| **换即销** | **轮换时才换**，换完立刻 destroy 旧 —— **不再是 TTL 的配对条件**（本域无 TTL） | **强制且是同一动作**：滚动重发即换即销 |
| 重发时点 | 无（不重发） | **到期【前】滚动重发**（`expires_at - 7d` 发起）—— 写成「到期后重发」＝断供的另一个名字 |
| 失效信号 | **没有「到期」这个信号** ⇒ 活性只由逐端行为验 ＋ 周期 login 抽检给出（§2-A.4） | 到期日**可机读** ⇒ 到期前 **7d / 1d 两档告警** |
| 吊销 | 删 role（前提：≤3 ⇒ 删得掉）；失控态退化为隔离不删（§2-A.2） | 同左 ＋ 到期自然失效作为第二条腿 |
| 吊销后必须做 | ①该机 0600 文件删 ②faces 驱动逐端 reload ③逐端行为验 | 同左 ＋ 交付件使用方通知 |

**三条设计依据**［裁：owner 口径］：①**TTL 解决的是「凭据失控后的自愈窗口」**——LAN 五机是 owner 全控环境，**secret_id 泄露＝整网已失守**，TTL 救不了什么；②**短 TTL 在 LAN 内只制造续期摩擦＋断供风险**（过期忘续＝agent 停摆）；③**外域才真有失控敞口** ⇒ TTL 是那里的正确代价；④顺带解掉一个复合风险：**批 3 的四机 CLI 没铺完之前，TTL 会把断供窗口放大**。

**机读落点（给 `secrets grant` 规格）**：签发时写 `trust_domain: inner|outer` ＋ `ttl_tier: none|short|medium`；`ttl_tier != none` 时必填 `expires_at`；`expires_at` 缺失 ⇒ **拒绝签发**（不是警告）。

#### §2-A.2 调和形：删 role 与隔离（写死，两条不打架）

> **「删 role」的正确前提是先清 secret_id**（数量守卫保证 ≤3 ⇒ **删得掉**）；**若数量已失控删不动，退化为「隔离不删」**（`token_bound_cidrs` 指向黑洞 `127.0.0.1/32` ＋ policy 改 `deny`）—— **后者等效且可回退**。
> 一句话口径：**正常态删 role（手动但可控）；失控态隔离（不赌 #8598 那个 500）。**

**操作序（M0 拆 role 收尾照此走）**：①列 accessors → 数量 ≤3？是 ⇒ destroy 全部 → `DELETE role`；否 ⇒ **不删**，直接 ②；②`token_bound_cidrs = 127.0.0.1/32` ＋ 旧 policy 改 `deny`；③回读验：用旧 role 从任一机登录必须被拒，**文案点名 `unauthorized by CIDR`，不按状态码判**（判例 `authz/status_code_blind`）；④回退＝恢复 CIDR 与 policy（role 还在 ⇒ 零成本）。

#### §2-A.3 生效前提（边界声明，不是免责）

内域「无 TTL」的安全性**最终落在主机面，不在凭据面**：能读到该机 0600 secret_id 的攻击者**已经在那台机上**，CIDR `/32` 对他不构成屏障。⇒ **本卡不为「单机失守」提供任何缓解**；那部分在主机面（0600／`icacls`、最小权限用户、审计）。把安全边界的真实位置写出来，比让人以为「有 TTL 就安全」要好。

#### §2-A.4 内域两条补偿（无 TTL 后的两个盲区）

内域放弃 TTL 之后，「长期有效」有一个退化形态：**长期无人验**。两条补偿：

| # | 补偿 | 理由 | 判据 |
|---|---|---|---|
| A | **活性抽检**（每 role 每 30d 真 login 一次 ＋ `lookup-self` 验 policies 含预期项） | 内域没有「到期」这个信号 ⇒ 死 role 会静静躺着 | 抽检失败 ⇒ 该端标 `unknown`，**不许当绿**（同族 `probe/existence_double_witness`） |
| B | **吊销演练**（每季度在惰性 role 上真跑「删 role → 重建」） | owner 说吊销「手动但可控」—— **可控必须被演练过才成立** | 演练记录进台账；失败记风险不记事故 |

### §2-B 渲染 CLI per machine：分发形（四机零台可用，这是第一现场）

| 机 | 现状［owner 实证］ | 落地形 | 顺序 |
|---|---|---|---|
| lan-mac | 只能 `node` 直跑 | **零新代码**：`node <cli entry> env render ...`，包成薄脚本 | **① 先通这台的整链样本** |
| lan-win | shim 断在旧路径 | 修 shim；**但分发形不押 npm** | ② |
| lan-linux ／ lan-ubuntu | 无 CLI | 单文件 bundle ＋ `sha256` 逐机 pin | ③ |

**为什么不押 npm**：npm 分发的失败形已在册（`npx tsc` 解析到同名空壳包、输出 not the tsc command 且 **exit 0** ⇒ 假绿；判例 `blind-trust/tool/exit0_and_name_collision`）。渲染 CLI 是凭据链的一环，**不允许「跑了但跑的是别人的东西」**。

**定形**：单文件 bundle ＋ `sha256` 逐机 pin ＋ 启动自报 `cli_rev=<sha8>`。三条判据：①`cli_rev` 必须等于登记面 pin 值（不等 ⇒ **拒绝渲染**，不是警告）；②`--version` 与 `cli_rev` 同源；③升级＝换文件＋改 pin＋重跑渲染，**不重启任何服务**。

**每台「可用」的判据**：该机 `env render --profile <p> --check` **绿**（不是 `--write` 成功）。

### §2-C profile 落地与注入（端上三段）

| 段 | 形 | 判据 |
|---|---|---|
| 落盘 | `tmp → chmod 0600 → rename`；**内容寻址**（sha 相同则不落盘，防 mtime 抖动误触 reload） | 回读 `stat` mode ＋ 内容 sha 双验 |
| 注入 | 启动包装 `set -a; . <file>; set +a; exec <proc>`；banner `env-profile=<p> rev=<sha8>` | 只报键名＋len；**禁整行 env 直出**（判例 `cred_env_dump/forbidden_form`） |
| 生效判据 | **重启后新会话**：env 键集＝profile 键集 **且** 行为验（到账／401→200） | 「文件已改对」不作证据（`decision-0028` R7 反例活证） |

## §H 人机交互通道【owner 新指令，本节为落盘增补】

**owner 原话**［裁］：「**需要人类输入时，人类操作台在 lan-win 的 herdr app 上 —— 可以针对那个台用 herdr core 操作弹窗输入。**」

**1｜为什么本卡必须有这一节**：本卡的分发链里有**必须人工录值的节点**（`secrets set` 的隐藏输入、金库补键、一次性授权），而「人恰好在哪台机」不是可依赖的前提 —— 今天补 `context_gateway_gh_bearer` 就是活例。若通道未定，人只能在某台机上就地 `export`／粘贴，**同一条值会以不同形态落到不同面**，D-3 直接失守。

**2｜标准形**：**由 herdr core 在 lan-win 的人类操作台触发交互弹窗 → 人类在 herdr app 里粘值** ⇒ 值**自然零回显**、不进 argv、不进 shell history、不进日志；**单写者收口不变**：值只经「金库写入」这一条路进入分发链，其余面只读键名。

| 项 | 定形 | 反例 |
|---|---|---|
| 触发面 | herdr core → lan-win herdr app 的输入弹窗 | 让人在自己机器上 `export`（值落到该机会话） |
| 值的路径 | 剪贴板 → 弹窗 → 隐藏输入 → 金库 | 消息面／paste 到文件正文／写进 issue |
| 回显 | 零回显（含回执里也不回显） | 掩码模板（`sed` 在 macOS/BSD 会静默失效，判例已作废） |
| 单写者 | 不变：金库仍是唯一写入口 | 多面并行写值 |

**3｜边界（人在环，不是自动化）**：①**无人应答 ⇒ 超时／取消，不得留半写**（半写＝真源有值而副本无值，或反之，比没写更糟）；②它**不取消任何红线** —— 值仍不经消息面、不进文件正文、不进 git；③**它不是可编排的依赖**：任何 job 不得把「等人弹窗」写成流水线步骤，只能写成「前置条件未满足 ⇒ 停手上报」。

**实战验证（2026-12-09）**［owner 实证］：owner 用**本机 expect 伪 TTY 形**补上了 `context_gateway_gh_bearer`（值经剪贴板、零回显）⇒ `env render --check` **6/6 ready**，`ENV_KEYS_MISSING` 阻断解除，`--write` 已批落 `claude` profile。**⇒ 本卡的「渲染道」从「待通」改为「已通」。** 该形属过渡执行面（本机 expect ≠ herdr core 弹窗），**标准形仍是本节 §H-2**。

## §3 分层判定（谁写／谁读／不许越层）

| 层 | 写者 | 读者 | 不许越层 |
|---|---|---|---|
| L0 真源（SOPS） | owner 人工改（唯一） | 段 A 同步器 | 端机**不许**读 SOPS 原件；Vault **不许**回写真源 |
| L1 副本（Vault KV v2） | 段 A（中心，单写者） | 段 B（各机 AppRole） | 段 B **不许**写 KV（否则副本变真源）；端机**不许**持 root token（root 已 revoke 是永久态） |
| L2 身份（AppRole） | owner／root 面（改 role 须 root ⇒ `generate-root` 5/3） | 端上 CLI | 端上**不许**自建 role／改自己的 CIDR |
| L3 端上物（0600 profile） | 端上 CLI（唯一写者） | 端上消费进程 | 中心**不许**直接写此文件（除过渡形，须 `provenance`） |
| L4 进程 env | 启动包装（唯一） | 进程 | 进程**不许**持久化它（不写回 settings.json／日志） |
| L5 视图（矩阵／台账） | curator／registrar | 人 | **不许**有任何东西从矩阵取凭据当值（视图不是真源） |

**越层检测两条机读判据**：①Vault audit 出现 `secret/data/*` 的 **write** 且 client ≠ 段 A 身份 ⇒ 越层（副本被当写面）；②任一端出现对全库文件的 `sops -d` ⇒ 越层（端机读真源）。

## §4 迁移路径（M0–M5）

| # | 动作 | 判据 | 回退 | 属谁 |
|---|---|---|---|---|
| M0 | 拆共享 role（前置） | 每 role 恰 1 个 secret_id CIDR ＋ 1 个 token CIDR（同值 `/32`）；负控见 §2-A | 单机回退＝恢复旧 role 的 CIDR（旧 secret_id 未 destroy） | 需 root 面［须批］ |
| M1 | KV 每键补 `custom_metadata`（D-1） | 键覆盖数＝KV 键数；`explain` 对未入册键必须报错 | 删 metadata（不动值） | cred 面［须批］ |
| M2 | faces 接线（`keys.yaml.faces` → render / rotate） | ①同键在两 profile 渲出不同键集 ②`rotate` 生成的 consumers 覆盖 faces 全集（缺一即 exit≠0） | 停用 faces ⇒ 退化全键全渲（不安全但可用） | cred 面［须批］ |
| M3 | 渲染 CLI 分步落地（§2-B） | 每台 `--check` 绿 ＋ `cli_rev` 等于 pin | 该机保留上一版 0600 文件 | 第四圈队列 |
| M4 | CC 侧 `settings.json` 退出明文（三步灰阶） | 步骤 2 的双验（键集＋行为验） | 单机恢复备份 ＋ 去包装 | 需 owner 批 |
| M5 | Windows 面（`icacls` ＋ CLI 修复） | 必测三项（§D2.1）全绿 | 回退＝恢复旧 shim ＋ 保留 settings 明文（**须登记**） | 第四圈队列 |

**顺序铁律**（判例 `cred/rotation_window_401_is_healthy` ③）：改真源 → **写回金库** → 消费方 reload。**先重启后写金库＝白重启一轮。** M1–M2 必须在 M4 之前完成。

## §5 坑清单

| 坑 | 避法 |
|---|---|
| 多机共享一个 role ＋ 多 CIDR（现状既成事实）⇒ **按端吊销做不到** | M0 拆 role；拆完之前卡内**不许**声称已具备按端吊销 |
| 把「按端吊销」吹到**所有**凭据 | 分两类：**身份凭据**（AppRole，每机一份 ⇒ 可逐端吊销）／**业务凭据**（OO token、rdg key 等被分发的值 ⇒ 只能「停止向该端分发＋换值」）。混为一谈是本卡最易犯的错 |
| **只上短 TTL 不上换即销**：把「1 条永不过期」变成「每 90 天多 1 条」——增长率变了，问题没变 | §2-A.1：TTL 与换即销是两件不同的事；内域靠守卫，外域靠滚动重发 |
| 守卫在**发之后**查 | 守卫必须在签发**前**查，否则守卫自己制造堆积 |
| Windows 上 `chmod 600` 是 no-op，`ls -l` 看不出 | 0600 等价形只认 `icacls` 输出 |
| Git-Bash 与 Node CLI 路径口径不同（`/d/...` 与 D 盘符形、`~` 解析不同） | 包装脚本**不拼路径**，用 CLI 解析出的绝对路径（判例 `hc_file_read/not_found`） |
| 渲染对 mtime 敏感 ⇒ 内容没变也触 reload | 内容寻址：sha 相同则不落盘 |
| 拉不到值就当「没配置」静默降级 | 空值拒写盘 ＋ `cred=degraded missing_keys=[...]`（只报键名）；banner 与到账事件两条腿不可互替（`decision-0028` §6） |
| 改 `settings.json` 后拿「文件已改对」当生效 | 只认重启后新会话的键集＋行为验 |
| 删 role 撞 `DELETE role` 500 | §2-A.2 调和形：正常态删（≤3）／失控态隔离不删 |
| 用 `100.64.0.0/10` 当 CIDR | 等于没绑；必须 `/32` |
| 端机持 root token 的「方便」念头 | root 已 revoke 是**永久态**；需要 root 走 `generate-root` 5/3（配 `lookup-self` 自证 ＋ accessors 清点两条收口） |
| 用 `sed` 掩码／整行 env 直出 | 只报 `KEY present len=<n>`；取值走结构化 `jq`，永不进 stdout（判例 `cred_env_dump/forbidden_form`） |

## §6 验证锚（逐条标 已做／未做）

| # | 锚 | 状态 |
|---|---|---|
| 1 | **渲染道已通**：`env render --check` **6/6 ready**，`ENV_KEYS_MISSING` 阻断解除，`--write` 已落 `claude` profile | **已做（2026-12-09，owner 实证）** —— 本卡第一条 red → green |
| 2 | 缺键 fail-loud（`ENV_KEYS_MISSING` 点名键名、不打印值） | **已做**（同上，活样本） |
| 3 | Vault 副本可溯：任取一键 `explain` 打得回 `sops_key` ＋ `sops_rev` | **未做**（M1） |
| 4 | 单机 role 负控：第三台机用该 role 登录回 `unauthorized by CIDR` | **部分**（现状共享 role 已双向实测 ［转引］）；**拆成每机一 role 后须重做** |
| 5 | faces 真在过滤：同键在两 profile 渲出不同键集 | **未做** |
| 6 | rotate 硬闸：删掉一个 face ⇒ `exit != 0` | **未做**（`secrets rotate` 未实现，`decision-0028` §7 实测 0 命中） |
| 7 | 幂等：同 profile 连渲两次，第二次不落盘（mtime 不变、sha 相同） | **未做** |
| 8 | Windows 必测三项（§D2.1） | **未做** |
| 9 | 内域补偿（活性抽检／吊销演练） | **未做** |

## §7 风险（陈述，不列待定）

1. **Vault 单机 raft 容错 0**；按案 A，unseal 分片与 root 都在金库 ⇒ **金库失＝Vault 失**。本卡不改变这一点，只是把更多凭据挂上去 ⇒ 风险敞口变大。
2. **audit 无 logrotate** ［转引］⇒ 长期跑会填盘。
3. **`secrets rotate` 未实现** ⇒ D-2 硬闸**目前只有规格没有落点**，不得声明「已拦」。
4. **Windows 面 CLI 断供未修** ⇒ 本卡在 lan-win 上**不能宣称覆盖**。
5. **单机失守不在本卡缓解范围**（§2-A.3 边界声明）。

## §8 连带改动

| # | 改动 | 面 | 人批 |
|---|---|---|---|
| 1 | `keys.yaml` 沿用 `faces`，新增旁挂小节 `face_registry:`（`file`/`keys`/`reload`/`verify` 四字段） | cred 面 | ［须批］ |
| 2 | `ccoe secrets rotate` 实装（H6 机制化）：读 keys.yaml → 展开 faces → 生成 consumers.json → 逐端 reload → 逐端验 → 未验 exit≠0 | 代码面 | 第四圈队列 |
| 3 | `ccoe vault explain <key>`（D-1 落点）／`env render --check`（只比对不落盘，drift ⇒ exit≠0） | 代码面 | ［须批］ |
| 4 | `secrets grant` 增 `trust_domain` / `ttl_tier` / `expires_at`（§2-A.1 机读落点） | 代码面 | ［须批］ |
| 5 | 判例沉淀：`cred/rotation_needs_consumer_list` 升 active ＋ 本条「身份凭据 vs 业务凭据两类吊销」 | **review 追加面（本面无写权）** | — |
| 6 | decisions/README 索引 ＋ 矩阵第 4 列对拍 | **librarian／registrar** | 本面不写 |
| 7 | 证书／ACME 私钥走本卡 face 分发（0008 引用） | 接缝 | — |

### §8.1 MCP 面：终态与过渡（owner 拍）

| | 形 | 为什么 |
|---|---|---|
| **终态** | **MCP 面经 `context-gateway` 代理**，客户端只带**网关 Bearer**；**org 级 token 不外发** | 凭证留网关一处 ⇒ 吊销面从 N 端收敛到 1 个 |
| **过渡** | **OO service account token**（每端可吊销）＋ 0600 文件分发 ＋ `jq` 注入 | 有「每端一份、可单独作废」的身份形，比共享 root 强 |
| 为什么不是 root Basic | **根凭据最小面原则**：四机散 root 是反模式（一处泄露＝全 org 读写＋管理面） | — |
| 为什么不一步到位改网关 | 现 `route-config.yaml` **无 openobserve 路由**，要新建＋验证 ⇒ 不在本事件窗口内 | 这是窗口约束，不是技术不可行 |

**过渡 → 终态的迁移步**：①网关加 openobserve 路由（单独立项）②每端切「客户端 → 网关（Bearer）」，保留 service account token 一个周期作回退 ③作废全部 SA token（这一步才允许删键回落）。

**终态达成的机读判据**：**全舰队客户端配置文件里，不再出现任何 org 级 token 形态的值**（只允许网关地址＋网关 Bearer 键名）；取数面＝`consumers.json.keys` ＋ 各机 profile 键名全集（只报键名）。

### §8.2 矩阵列 → 卡／单 映射（本卡只负第 4 列）

| 列 | 真源 | 责任人 | 缺口 |
|---|---|---|---|
| 4 凭据 faces | `keys.yaml.faces` | **本卡** ＋ rotate（消费者） | `face_registry` 四字段未成文；CC／Windows 两端未接 |
| 其余七列 | 见 `arch-card-0008` §8.3 全表 | 0008／gatekeeper／observer／librarian | — |

## §P 排期形（凭据面；行单位 ＝ (svc, face)，不是 svc）

**总纪律**：**批 1 只做 P0 的 2–3 条**；每批三件齐（验收判据／回退／对拍）；**任一端未 verified ⇒ 该批不判完成**（D-2 硬闸）。

| 批 | 条目（svc · face） | 为什么这批先 | 验收判据 | 回退 |
|---|---|---|---|---|
| **批 1**（P0，2 条＋1 对照） | ①`vault` · `core`（M1 元数据 ＋ 拆 role 前置）**——本卡第一条 red→green 已在渲染道上拿到（§6-1 6/6 ready），批 1 认这条为起点** ②`openobserve` · `api/ingest`（SA token 过渡）③`registry` · `core`（**无凭据对照行**） | ①是分发链的根，不先做后面每条都在裸奔；②是今天已二次实锤的断流实例；③故意放一条无凭据的行，验排期流程本身 | ①`explain` 打回 `sops_key`；负控 `unauthorized by CIDR` ②两 org 新样本到账 ③矩阵该行落「无需凭据」判据（不是留空） | ①删 metadata（不动值）②回退 SA token 并重启该端 ③无 |
| 批 2（P0） | `rustfs` · `s3`（root→IAM）／`rustfs` · `console`／`fleet-proxy×2 + edge-caddy` · `tls`（**证书当 face**） | 先把「faces 也能喂证书」打通（0008 依赖它） | ①SDK 直连 200 ＋ 签名负控失败 ②控制台登录 200 ③证书 face 的 verify ＝链可验＋到期日可读 | 上一版值与证书留原地，只停止刷新 |
| 批 3（P0 余＋机队） | `headscale` · `core`／`chdb` · `http`／**四机 CLI 分步（§2-B）** | ③是「每机拉取端」的物理前提，必须在 P1 之前 | ③每台 `--check` 绿 ＋ `cli_rev` 等于 pin ＋ 重启后键集对拍 | 逐机关掉该机 profile 刷新，保留上一版 0600 |
| 批 4（P1，MCP 入口 7 个） | 先 `context-gateway`，再 `gh-mcp`／`pve-mcp`／`gist-mcp`／`servo-mcp`／`rdg-mcp`／`ch-mcp` ＋ `search-harness` | 先做网关，后面 6 个才有「终态往哪收」的落点 | 客户端只持网关 Bearer 后的通达性验 | 保留原 per-service token 一个周期 |
| 批 5（P1，面板 4 个） | `brain` · `web`／`pve-web` · `web`／`opengist` · `web`／`openobserve` · `web`（与批 1 的 `openobserve` 是不同 face） | 面板凭据风险低于命脉 | 登录 200 ＋ 会话创建 | 同批 4 |

**排期禁区**：①**不许把 P0 压成一批**（「一次 71 条」的同型病）；②**不许跨批并行同一 svc 的不同 face**（共一份 0600 文件，会互覆）；③**批 1 的对照行不可省**（省了就无法回答「矩阵缺值是真无凭据还是没人填」）。

## §9 根裁三态

☐ **采纳**　☐ **退回**（理由：）　☐ **待补**（缺：①Windows 面实测 ②CC `settings.json` 迁移形 ③`rs render`／`materialize` 命令形 ④service account → 网关终态迁移判据）

---

本卡边界重申：不改代码、不派单、不碰凭据值（只点键名与机制）、不写 case-ledger、不写 decisions/README 索引、不动他人在飞文档。凡属代码面／执行面动作，本卡只出规格与判据。