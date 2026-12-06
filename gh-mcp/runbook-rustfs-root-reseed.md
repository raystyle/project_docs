---
title: rustfs-root-reseed-ghmcp-rotation
tags: [gh-mcp, rustfs, ccoe, rotation, runbook]
---

# rustfs root 重种时的 gh-mcp 凭据轮换运行手册

**触发**:ccoe 域执行 rustfs root 凭据重种(挂账项,须清数据目录重启,破坏性单独一轮——见 [[decision-0016]] 判例:首启后才写 .env 不重种,重种 = 清数据目录 + 重启)。

**为什么 gh-mcp 必须跟轮**:app_gh_mcp 账号与凭据存于 rustfs IAM/数据目录;root 重种清数据目录时 **IAM 账号与 policy 一并清掉**,线上 gh-mcp 容器的旧凭据立即失效(InvalidAccessKeyId),graph S3 持久层断链。

## gh-mcp 侧同步步骤(重种完成后立即执行)

1. **重建 IAM**(rustfs 新实例上):`rc admin user add rustfs app_gh_mcp <新 secret>` + `rc policy attach readwrite app_gh_mcp`(或单桶 policy,rustfs uncured 判例维持 readwrite + 桶名硬编码防线)
2. **重铸凭据**:ccoe grant 面 `grant rustfs gh-mcp --policy gh-mcp-data --rotate-identity --yes`(金库键 rustfs_app_gh_mcp_key/secret 更新;rotate 形换 age 对 = 泄露隔离)
3. **重发交付件**到 D:/repos/gh-mcp/:`grant-rustfs.yaml` + `.ccoe-grant/identity-gh-mcp.txt`(SOPS+age;`CCOE_GRANT_DIR=D:/repos/gh-mcp` 显式指,防落发起仓)
4. **线上容器换 env**:lan-linux `/home/ray/srv/gh-mcp/compose.yml` environment 段四键同步新值(SOPS 解密直写),`docker compose up -d` 重启;**杀旧容器强制新 session**(判例:凭据轮换后旧 session 容器不死即 InvalidAccessKeyId)
5. **验证**:容器内 boto3 `list_objects_v2 gh-mcp-data` 通;线上 `graph_build` 一次既有仓(mattn/git-remote-s3)应 `[s3]` 还原;桶内对象在(root 重种若连桶数据一起清,`gh-mcp-data` 桶与镜像全失,须重新 `mb` 桶 + rebuild=true 重镜像;本仓数据非唯一真源,GitHub 仍可重建,损失 = 缓存)
6. **回执**:hc send gh-mcp 工位(t7f)或 streams 留痕,本手册步骤 1-5 勾完

## 判例链

- grant rotate 形带日期后缀,旧 identity 解不了新 grant = 泄露隔离([[decision-0017]])
- rustfs-mcp 旧 session 容器不死即 InvalidAccessKeyId(herdr-ccoe work-state 判例)
- 跨仓交付显式 CCOE_GRANT_DIR(grant-fleet skill,decision-0001 P15)
- gh-mcp 侧只吃 env:代码不读 grant 文件,compose environment 是唯一注入面
- 主决策:[[decision-0001]](gh-mcp/decision-0001.md 后果节挂账即本手册)
