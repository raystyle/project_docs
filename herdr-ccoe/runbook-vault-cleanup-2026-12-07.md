---
title: 金库清理 69 死键 + ccoe 六域能力验收(2026-12-07,lan-mac 侧)
tags: [runbook, vault, ccoe, cleanup, secrets]
---

# 金库清理(86→44 键)与六域能力验收(2026-12-07)

接 [[decision-0021]](ccoe cli node 化迁移)。用户指令:"清理掉一些重复用不到的或定义错误的密钥和密码" + "全部验证是否可用"。

## 清理方法论(三面判定,缺一不删)

1. **本机源码引用**(rg 全量字符串面)
2. **远端全仓对拍**(lan-win herdr-ccoe 打干净 tar 拉回本地 rg;`-uu` 直扫远端是坑:node_modules 拖死,submodule 目录 gitlink 不带出 → tar 排除形是正道)
3. **部署位消费对拍**(docker inspect 容器 env + compose/.env 键名——部署位 env 与 vault 键**不同名**,各服务自持 .env,vault 不灌)

坑:首轮键名正则 `^[a-z_0-9]+:` 漏连字符键(`cloudflare_r2_*-backup` 等 28 键逃检)——键名提取用 `rg -o '^[a-zA-Z0-9_-]+:'`。

## 两批删除(共 69 键,sops unset 批删)

| 批 | 键组 | 判定依据 |
|---|---|---|
| 45 | rustfs_app_* 十键(grant 改 SOPS 交付件后残留)/cloudflare_r2_{chrome,env,reader_dl}+cf_r2_envci_{oma,ome}(oma/ome 双拼 = 定义错误实锤)/ssh_{default,github,herdr,mesh,immortalwrt,routeos} 六组旧身份键(现役走 ssh_fleet_*+设备 rage 文件)/gh_token/adguard/cf_dns_caddy/chdb_app_testapp/glmkvm/headscale_*/overcast_gateway_key/routeos_{admin,wifi}/rustdesk_*/opengist_* | 双侧源码零引用 + 部署位 .env 自持 |
| 24 | cloudflare_r2_{arkime,ohmygh×2,omc-r2-env-*ci×4,pkgs-dl,registry-store,x-quake} 备份/CI 键(20——对拍 fleet-registry 在役 14 服务全不在列 = 退役服务残留)/*_ssh_pubkeys 四主机公钥归档(公钥可重采非秘密) | 对拍在役服务清单 |

**删法**:`sops unset <file> '["key"]'`(sops 3.13 子命令形,`--unset` 旗标形是错——flag not defined);SOPS_AGE_KEY_FILE 指向 ~/.config/age/keys.txt。

## 终态(44 键)

- 云凭据:ali/tencent/aws 各三副、cloudflare_master_token、cf_r2_registryci_*
- grant 动态键:app_gh-mcp/rdg-mcp/vuln-db-server_age_pub(+rotate 后缀)
- 基础服务:chdb_mcp_admin_password、rustfs_{access,secret}_key、openobserve_root_*/ingest_headers
- 通道:ssh_fleet_{private,public}、ssh_host_fingerprints、lan_ssh_password、read/write_token、registry_auth_*、hosts/lan_hosts/mesh_peers/mesh_map、nsm、opengist_pat/restic(vault.yaml 层保留;opengist .env 另持)

## 验证(全部实跑)

- `secrets status`:vault/tokenEntry/master/entries read-write/双云三副全 true
- `key list` 九档案全 present;`costs`(云 API)/`mesh status`/`inventory`(13 资产)/`fleet status`(两节点 18 容器)六域抽验全通
- 删除验证:69 死键零残留(sops decrypt keys 对拍)、44 活键完整

## 判例

- **金库清理三面判定**:源码引用/远端对拍/部署位消费——本机零引用 ≠ 死键(要三面)
- **grant 体系键(app_*_age_pub)是动态拼键**(`app_${name}_age_pub`),rg 静态扫不到——判定时先查动态拼接面
- **退役服务的 R2 备份键**:对拍 fleet-registry 在役清单是权威判据
- 用户裁定:本机不备份,清理即最新形态(金库真源 lan-win 侧仍在,可再对齐)
- vault.yaml 层的 opengist_pat 等"部署位自持"键:本次保(有金库消费链待查),下轮再裁

## 挂账

- lan-win 侧金库同步同删(双机真源漂移:本机已 44 键,lan-win 仍 113)
- opengist_pat/opengist_restic_password 等边缘键的 vault 层消费链复查
