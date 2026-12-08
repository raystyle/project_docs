# Vault 转换预研(2026-12-08)

> 起因:owner 评 Infisical「商业化气息太浓,没有 HashiCorp Vault 好用」→ 由挂账转立项预研。
> 性质:预研,不部署。决策卡见本文「结论」节。

## 结论(决策卡)

| 选项 | 判定 | 理由 |
|---|---|---|
| **迁(现在就换)** | ❌ 不推荐 | 能力收益当下用不上(单操作者、静态密钥、34 键分发已通);成本立即付(单机 raft **无容错**、secret-zero 新根链、强制值守/备份),而现在多跑一套 = 双倍运维面 |
| **不迁(堵死这条路)** | ❌ 不推荐 | Vault 社区(BUSL)版恰好补上 Infisical 社区版的三个短板(路径级 ACL / AppRole CIDR / 云 KMS auto-unseal),一旦触发器出现它就是明确更优解 |
| **暂缓(推荐)** | ✅ | 保持 Infisical 作分发副本;把预研结论、迁移成本、触发条件入册;届时只重写**传输面**,同步逻辑/工具面/cron 全复用 |

**触发条件(任一成立即重开此案)**:
- **T1** 第二个操作者出现(需按人授权区分),即 decision-0006 触发器③;
- **T2** 需要短期/动态凭据(AWS STS 或 DB 临时账号),即触发器①;
- **T3** 需要「按路径 + 按来源 IP」双重最小权限(工具面扩到多 agent 各自取密),即触发器②;
- **T4** Infisical 社区版升级被阻,或 `ENCRYPTION_KEY` 形态成为升级硬红线(现已知风险);
- **T5** 单机依赖风险不可接受时 —— 注意:**BUSL 版 Vault 也要 3 节点才谈容错**,不是“换了 Vault 就可靠”,届时成本按三节点算。

## 关键事实(全部一手来源)

### 0 · 许可证实读(修正此前二手口径)
`hashicorp/vault` main `LICENSE` = **BUSL-1.1**(非 MPL-2.0):`Licensor: IBM`、`Licensed Work: Vault Version 1.15.0 or later`、`Change License: MPL 2.0`、`Change Date: Four years from the date the Licensed Work is published`。Additional Use Grant 明写:**组织内部使用不算竞品** ⇒ 我们内部自托管被覆盖;但**非 OSI 开源**(不对外宣讲)、且若嵌进对外产品即触发商业许可。

### 1 · docker 单机部署形
- 官方镜像 `hashicorp/vault`;容器内配置位 `/vault/config`(HCL/JSON)、数据位 `/vault/file`、日志位 `/vault/logs`。
- 生产形单机 = `storage "raft"` + `cluster_addr`(官方:raft 必须给 `cluster_addr`)+ `disable_mlock = true`(官方:用 integrated storage 必须显式设置)。
- `vault operator init`(默认 Shamir 5 shares / 3 threshold,**生产必须 `-format=json` 落盘**);`unseal` 需 threshold 次。
- `-dev` 不能生产(官方原话:内存态、每次重启丢数据、单 unseal key、自动 unseal)。

### 2 · KV v2 = REST CRUD(决定“薄 HTTP 层”可行)
API 就是标准 CRUD,认证头 `X-Vault-Token`:
`GET/POST/PATCH/DELETE /<mount>/data/<path>`、`GET/LIST /<mount>/metadata/<path>`、`PUT /<mount>/destroy/<path>`。非标准的 `LIST` 动词有降级形(`GET ...?list=true`)。
⇒ **一个 ~30 行 HTTP wrapper 即可读写/列举,不需要任何 Vault SDK**(这也绕掉了对二线维护 TS SDK 的依赖)。
版本语义:`cas` / `cas_required` / `max_versions`(默认保 10 版);delete=标记删除可 undelete,destroy=真删。
**坑**:KV v2 的 policy **不支持** `allowed_parameters` / `denied_parameters` / `required_parameters`。

### 3 · AppRole 机器身份(社区版白送 IP 白名单)
- 流程:`auth enable approle` → 建 role → 取 `secret_id` → `POST auth/approle/login {role_id, secret_id}` 换 `client_token`;官方建议 **batch token**。
- `secret_id_num_uses`(0=不限)/ `secret_id_ttl` / `token_ttl` 齐备。
- **`secret_id_bound_cidrs` / `token_bound_cidrs` 在 BUSL/社区版就存在** —— 双重证据:①docs 全文无 `<EnterpriseAlert>`;②**源码级** `builtin/credential/approle/path_role.go` L67(`SecretIDBoundCIDRs`)与 L468(`token_bound_cidrs`)。
  ⇒ **这正是 Infisical 要企业版才给的 IP 白名单**。
- **待核实**:CIDR 比对的是 Vault 看到的 source IP;我们走 tailnet + docker 端口映射时,要按 bridge 网关或 host network 设计,否则 403。

### 4 · policy ACL(HCL)
- `path "secret/data/ali-*" { capabilities = ["read"] }`;**deny by default**。
- **glob `*` 只能出现在路径末尾**,不是正则;多策略命中取并集 + 最具体优先。
- `list` 必须作用在**前缀**上;且返回的 key 名**不被策略过滤** ⇒ 别把敏感信息编进键名。
- 社区版可用:`templated policies`(源码 `vault/policy.go` 有 templating 实现,docs 无 ENT 标记);**仅企业版**:Sentinel/RGP、namespaces。
- 官方技巧:`vault kv patch -output-policy` 可**自动生成最小策略**,建议进方案。

### 5 · 社区版 vs 企业版边界(逐条有据)
| 能力 | 版本 |
|---|---|
| 云 KMS auto-unseal(AWS/GCP/Azure) | ✅ 社区版(官方原句:All Vault versions support auto-unseal for AWS/GCP/Azure,但 seal wrapping 需 Enterprise) |
| 多 audit device | ✅ 社区版(官方建议至少 2 个) |
| templated policies | ✅ 社区版 |
| HSM auto-unseal(PKCS#11)、seal wrap | ❌ 仅企业版 |
| namespaces、replication(perf/DR)、Sentinel/RGP、MFA、FIPS、Control Groups、Transform(需 ADP) | ❌ 仅企业版 |

> 判定方法学:官方 docs 对企业能力统一打 `<EnterpriseAlert>` 组件,因此“该页有/无此组件”是**可检索的硬标记**,不是推断。

### 6 · 运维成本(如实)
- **硬件最低要求:官方 docs 无明写**(已逐页检索,进待核实);只有 mlock/OOM 的实践告警。
- 单机 raft:**官方 strongly discourage**;建议至少 5 节点、最低容错 2;单节点 quorum 数学上无容错,卷丢=全丢。
- 备份:`vault operator raft snapshot save|restore`;**恢复命令在“验证接受快照”时就退出**,必须等服务日志出现 post-unseal complete 才算完。
- unseal 值守:Shamir 是**手工过程** ⇒ 每次重启/断电都要人;解药 = 云 KMS auto-unseal(社区版可用),但官方同时警告:**对 seal 机制形成严格生命周期依赖,若 seal 密钥永久丢失,集群连备份也救不回**。

## 迁移成本表(Infisical → Vault,若 T1~T5 任一触发)

| 面 | 现状 | 换 Vault 要做什么 | 工作量 |
|---|---|---|---|
| 同步逻辑 | `ccoe_cli/src/core/infisical-sync.ts`:33 键常量表 + SOPS 作用域读取 + `buildSyncDiff` + 三档(dry-run/apply/prune)+ `unmanaged` 保护 | **一行不用改**:纯逻辑与后端无关 | 0 |
| 传输面 | 同文件:`syncToken` / `syncApply` / `syncPrune` / `syncFace` | 重写为 Vault 形(UCS→AppRole、`/data` `/metadata` 路径、`cas` 语义) | 小(4 个函数) |
| 工具面 | 8 个 `infisical_*` 工具 + `infisical-core` API 层 | 改 API 层与鉴权形(登录→role_id/secret_id 换 token);工具签名可保持(env 必填口径不变) | 小~中 |
| 密钥搬迁 | 34 键在 Infisical prod | 从 SOPS 重推(幂等),不需从 Infisical 导出 | 小 |
| 运维面 | Infisical 三容器、全库备份 | Vault 单容器 + raft snapshot;或 3 节点 | 中(含 secret-zero 链重建) |

## 风险
1. **单机=无容错**:Vault 单节点 raft 不比 Infisical 单机更可靠;要容错就上 3 节点(成本跳级)。
2. **secret-zero 链重建**:`vault operator init` 产物(5 shares)是新的根秘密,需落进现役金库并解决“谁来解封”的值守问题。
3. **auto-unseal 的反面**:省值守,但 seal 密钥丢失 = 不可恢复(官方原话),且引入云依赖。
4. **许可**:BUSL 非 OSI,不对外宣讲;嵌对外产品需商业许可。
5. **CIDR 与 NAT**:docker 端口映射下 `secret_id_bound_cidrs` 的匹配 IP 未验(待核实),设计错会直接 403。

## 部署方案初步形(lan-linux2 · docker · 仅方案,未执行)
- 镜像 `hashicorp/vault`(pin 具体 tag)、容器端口 8200/8201、宿主 **18200/18201**(避开 8080)。
- 卷:`/srv/vault/config` → `/vault/config`、`/srv/vault/file` → `/vault/file`。
- `config.hcl`:`ui=true`、`disable_mlock=true`、`api_addr`/`cluster_addr`、`listener tcp 0.0.0.0:8200`(`tls_disable=true`,仅 tailnet;对外一律 TLS)、`storage raft { path=/vault/file, node_id=lan-linux2 }`。
- 顺序:`operator init -format=json` → unseal ×3 → `secrets enable -version=2 kv` → `auth enable approle` → 建 role(带 CIDR) → `policy write` + `-output-policy` 复核 → 至少两个 audit device → raft snapshot + 外拉 → 首日 revoke 初始 root token。
- ⚠️ 与 Infisical 同机对照跑不冲突(端口错开),但**同时跑两套=双倍 secret-zero 链与备份面**,非必要不做。

## 待核实清单(不进结论)
1. 最小内存/CPU(官方 docs 无量值;需查 Validated Design 或 helm chart 默认);
2. docker 端口映射下 `secret_id_bound_cidrs` 的实际匹配 IP;
3. 单机 raft 卷丢失的逐场景恢复边界;
4. 社区版 audit device 数量上限;
5. BUSL 各版本 Change Date 逐年到期表(本仓按发布日逐版本算);
6. templated policies 的首个可用版本号(docs 无 since 标注)。



## 风险登记(置顶语义,以本节为最高优先读)

> owner 2026-12-08 裁定 **案 A**(unseal 5 分片 + root token 全入金库,换取完全无人值守自愈)。因此下面这条是**整个 Vault 部署的最高级风险**,读本笔记时优先于其它节:
>
> **金库失 = Vault 失。**
>
> SOPS+age 金库(单一保管面)同时存储了 Vault 的 5 个 unseal key 与初始 root token;它在,则金库泄露=Vault 泄露;它丢,则 Vault 永久不可恢复(连 raft 快照也救不回,官方口径:seal 密钥丢失则集群不可恢复)。等价表述:**Vault 并未引入新的可用性等级,它把生死挂在了我们已有的那个单点上**。
>
> 已知缓解(不消除风险):raft 周快照 + 外拉到 rustfs + 季度恢复演练;金库本身的多机副本与备份链。
>
> 另外两项随案 A 定的节奏(owner 裁定,取代原“日快照+月演练”):
> - 快照:**周**一次(密钥变动频率低,快照价值随变更频率走);
> - 恢复演练:**季度**一次(首次安排在部署后一周内跑过一次)。



## 部署落地与 runbook(2026-12-08 当日收口)

**已落地形态**:`hashicorp/vault:1.21.4`(BUSL-1.1)/ 容器 `vault` / `/opt/vault/compose.yml` / `network_mode: host` / `storage raft` 单节点 / 监听 `100.64.0.5:18200` + cluster `100.64.0.5:18201`(均 tailnet-only、无 TLS)/ `disable_mlock=true` / `cap_add IPC_LOCK` / 卷 `/srv/vault/{config,file,logs}`。域名 `vault.ts.d3fend.cn` 经 headscale extra-records 热载 + fleet-proxy 反代(仅 UI 用途;API 走 tailnet 直连)。**登记面已入册(services 67→68)**。

**身份与密钥面**
- unseal:Shamir **5/3**;5 把分片 + 初始 root token 全入金库(`vault_unseal_key_1..5`)。⇒ **案 A:金库失=Vault 失**(见本文风险登记节)。
- KV v2:mount `secret`;**34 键已平移**(33 枚 SYNC_KEYS + `rdg_api_key`),逐键长度对拍 `match=34 mismatch=0`。
- AppRole:`eve-ccoe-automation` → policy `vault-sync`;`token_type=batch`、`token_ttl=1h`、`token_max_ttl=24h`、`secret_id_ttl=0`、`secret_id_num_uses=0`;**双向 CIDR 绑 `100.64.0.11/32` + `100.64.0.4/32`,已正反实测**(非白名单源地址 → `unauthorized by CIDR`)。`vault_approle_role_id` / `vault_approle_secret_id` 入金库。另有 `vault-reader` policy(未绑 role)。
- 审计:file 设备 → `/srv/vault/logs/audit.log`,权限 `0640 _apt:ubuntu`(ubuntu 可读,other 不可);**无 logrotate 规则**(待补,新建须 `create 0640 _apt ubuntu`)。

**root token 已 revoke**:`revoke-self` 204 → 同 token 再打 403;AppRole 日常道不受影响(login 200 / LIST 34 键 200)。金库里 `vault_root_token` 已改为哨兵值 `revoked-2026-12-08`(该仓 `ccoe secrets` 无 delete 实现,故只能哨兵化;是 CLI 缺口)。

**runbook · 需要 root 时(灾难恢复 / 改 AppRole CIDR / 加 policy / 开新 audit)**
```sh
export VAULT_ADDR=http://100.64.0.5:18200
vault operator generate-root -init                       # 取 nonce / otp
# 从金库取任意 3 份 vault_unseal_key_1..5,各跑一次:
vault operator generate-root -nonce=<NONCE> "$(sops -d --extract '["vault_unseal_key_1"]' ~/.ccoe/vault.yaml)"
vault operator generate-root -decode=<ENCODED_TOKEN> -otp=<OTP>   # 得新 root,用完即 revoke-self
```

**runbook · unseal(重启/断电后)**
```sh
# 1.21.4 的 `vault operator unseal` 硬性要求 tty ⇒ 用 write 形,key 走 stdin(不进 argv/ps)
for k in 1 2 3; do sops -d --extract "[\"vault_unseal_key_$k\"]" ~/.ccoe/vault.yaml \
  | ssh ubuntu@100.64.0.5 'docker exec -i -e VAULT_ADDR=http://100.64.0.5:18200 vault vault write sys/unseal key=-'; done
```

**已知边界**:单机 raft 容错 0(靠周快照 + 季度演练);`saveVaultEntries` 写盘期间有 `plain-<pid>.yaml` 短暂窗口(库既有行为);`ccoe secrets` 缺 delete/list 子命令;反代为整站透传(域名仅解析到 tailnet IP,非公网暴露)。
