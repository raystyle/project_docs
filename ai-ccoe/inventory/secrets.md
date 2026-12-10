# 密钥与口令登记(age/SSH/金库/服务账号)

> 解耦自 credential-inventory §1-§3。token/派生键另见 [[ai-ccoe/inventory/tokens]];消费矩阵见 [[ai-ccoe/inventory/tokens]] §机器。零值投影:只键名/计数/len/h6/指纹。

## age(SOPS 收件人)——结构性病根(明日第一前置)
- 身份 1 把:lan-mac `~/.config/age/keys.txt`(600);收件人公钥 `age1wsgck…`(h6=01d334,与 vault recipient 一致)。
- **分发面残缺**:8 台无法解 SOPS ⇒ 凭据全走明文 .env——tc-hk/tc-bj/ali-bj/lan-pve(root) 四台 keys.txt **0 字节空壳**;lan-ubuntu/pi-server/glkvm/immortalwrt **无身份**。
- 补法:先 `sops updatekeys` 扩接收者,再补 keys.txt(600);优先 lan-linux/lan-ubuntu。

## SSH 公钥(24 文件/86 行/17 指纹,全 opts=none)
- **单指纹 `+nHu1SQ8…` 覆盖 8 机 9 账号**(含 ali-bj root、glkvm root、lan-win Administrators);`xVSN0f2S…` 也 8 机。
- 86 条公钥**零** `from=`/`restrict`/`command=`。
- 权限异常:lan-pve authorized_keys **777**;lan-linux id_ed25519_omc_fleet **777**。
- 缺口:immortalwrt dropbear 指纹未取(无 openssl/python3)。

## 金库三库
- **SOPS/age 87 凭据键**(单层扁平,~/.ccoe/vault.yaml;~/.ccoe 另有 20 份 .bak 残留)
- **HC Vault 39 键 ⊂ 87**(Vault-only=0;48 键只在 SOPS,其中 6 infisical_* 为退役孤儿)
- **Infisical 已退役**(2026-12-08 删;6 孤儿键候选清理)

## 服务账号(弱形清单=待决策)
| 服务 | 账号 | 弱形 |
| --- | --- | --- |
| rustfs | 7 身份(rustfsadmin/app_gh_mcp/app_rdg_mcp/app_vuln_db_server/openobserve/opengist_restic/rustfs_mcp) | **全部内置 readwrite 全桶**(无 per-bucket;app_vuln_db_server 无消费方);无到期;涉 pin ccoe-rs 1.0.7 须另单 |
| openobserve | root+ccoe+2 otlp 用户;23 org(12 空) | otlp 用户持 admin;root 口令 len=40 强形 |
| opengist | gistadmin(admin)/gist | 唯一 token 挂 admin 无到期(应立 bot+到期) |
| headscale | ray 单账号 | 9 preauthkey(多条过期/reusable 未清) |
| postgres | airflow ×2 实例 | **SUPERUSER+口令 len=7==用户名+两机同值** |
| garage | 6 key | 各单桶读写(良好);key-backup.txt 明文历史;管理面静态 token 共用 |
| chdb | 7 用户/8 host | plain_user 无密码(已限网段);ops_reader 名读实写(DROP/ALTER/TRUNCATE);mcp_admin ::/0 |
| herdr-core | 无账号模型 | unix socket 同 uid(无网络面) |
| caddy basic-auth | 1(redmap `one`) | 已随 redmap 删除;其余 5 份 Caddyfile 零认证;4×admin :2019 无鉴权 |

## 孤儿键/缺口键
孤儿:infisical_* ×6 · rustfs_app_vuln_db_server_*(无消费方)· rustfs_app_rustfs_mcp_*(疑似残留,消费位是 /opt/rustfs/mcp.env AWS_*)· app_vuln-db-server_age_pub-20261204。
缺口(消费者有、键不可派生):pve-mcp OTEL headers(106/322059)· gh-mcp OPENOBSERVE_AUTH_TOKEN(86/f1f251)· 金库 ingest_headers 内层(86/1c1dd9)· pi-server AWS 键/XAI_API_KEY(len=0 空值)。



## 补记·2026-12-09 夜(admin 账号 + gist 面完整化)

- **新账号 admin/admin 已建**(owner 实测浏览器登录成功;`sops set --value-stdin` 写入金库:`opengist_admin_username`/`opengist_admin_password` 两键,5B/5B)——内网域弱形,owner 裁定「我们是内网」接受,按 #110 分级记为**内网域弱口令(可选轮换)**。
- 原 `gistadmin`(admin)仍在,PAT/程序面走它;web 面新增 `admin` 备用入口。
- CLI 通道(运维正道):容器 `docker exec opengist /app/opengist/opengist admin create-user|reset-password|toggle-admin`;**密码传 stdin**(`--password-stdin`),不进 argv。创建回执原文「User admin has been created with administrator privileges.」
- 注:本服务登录路由 = `/-/login`(非 /login);curl CSRF 头形(`X-CSRF-Token`)在该 echo 版有 500 假阴性坑,浏览器实测为准——「401/5xx 不能当登录失败判据」同 #112 精神。
- gist 地址:`https://gist.ts.d3fend.cn`(内网 `100.64.0.4:6157`);MCP 面经 context-gateway gist target(3 gists:两枚 mcp-smoke-test + mcp-smoke,均 gistadmin 私有)。

## 补记·2026-12-10(Pier token 跨机录入 + 收件人面现役读数)

- **新增键**:`pier_api_token`(**len = 48 chars**;值零回显;名形符合 `vault_set` 入参 schema `^[a-z][a-z0-9_]{2,47}$`)—— 服务面见 [[ccoe-agent/research/pier-vault-index]](Pier 在 lan-linux `100.64.0.4`,API base `/api/v1`,无 token `GET /api/v1/projects` → **401**)。
- **跨机事实(本次登记的理由)**:该键首次录入落在 **lan-win**(`ccoe secrets set`,**local scope**),mac 侧金库本无此键 ⇒ 跨机取键在存量工具里无解(`vault_sync` 只有「本机 SOPS→KV」单向)。结构诊断与 backlog 见 [[ccoe-agent/adr/adr-0011-cross-machine-vault-import]]。
  > **对本页计数口径的直接影响**:「金库是每机一份 local scope」⇒ 下文「金库三库」段的键计数**只对某一台机的金库成立,不是舰队总数**;引用时请带机名。
- **收件人面现役读数(实测,mac 金库)**:`vault_status` 报 `recipient = age1wsgckl…`(**单收件人**)、`dataKeys: 92`。⇒ **单收件人写是本仓现役事实**,不是 2026-12-10 跨机录入引入的偏差(本页不记公钥全文,只记前缀)。
- **计数未回扫**:本页「金库三库」段的 `87 / 39 / 48` 等旧计数**未**因本次新增键重算(避免用陈旧数字冒充现状);下次全量盘点时一并修正(接 #111 / #109:计数与载荷不符按实际值与出处记)。

**勘误(2026-12-10,commander 亲核;改本补记上段,不改上段原文)**

- 上段「收件人面现役读数:`vault_status` 报 `recipient = age1wsgckl…`(单收件人)⇒ 单收件人写是本仓现役事实」**作废**。
- **真读数**:mac `~/.ccoe/vault.yaml` 的 age recipients = **3 枚**(`age1ezhu3…` / `age1kxhhr…` / `age1wsgck…`,只记前缀);`grep -c 'ENC\['` = **92**。
  - **错因**:采信了 `vault_status` 的**单行回显**(只报一枚),未取集合面。
- **写面后果**:写入器 `agent/lib/vault-core.ts:287` 硬编码单 `--age` + `saveVaultEntries` 多接收者拒写闸(`countSopsAgeRecipients>1` → `VaultMultiRecipientWriteBlocked`)⇒ **mac 金库整体写冻结**(fail-closed,盘面零改动);今日 `vault-import-stdin.ts` 真写被闸拒、零字节写入。
- **不是 2026-12-10 引入的偏差**:三件各自都是既有结构态,本次只是第一次把冻结撞出来。
- 判例:`vault/status_single_line_is_not_recipient_set`(#128)· `vault/fail_closed_gate_is_load_bearing`(#129);结构档与修订沿革见 [[ccoe-agent/adr/adr-0011-cross-machine-vault-import]] §5 / §八。
