---
title: "决策:lan-linux/lan-linux2/lan-pve 重装组建 Talos K8s 集群"
project: ai-ccoe
status: accepted
date: 2026-12-14
tags: [decision, k8s, talos, migration]
---

# 决策:三台重装组建 Talos K8s 集群

## 背景

K8s 方案讨论(2026-12-12~14)后拍板。原绿地方案(新建 3CP VM + NUC 裸金属)与现役生态冲突——经对拍实况:headscale 已在役(tc-bj)、OpenObserve/ClickHouse 已在役(lan-linux)、lan-linux2 跑 vault/registry/rustfs/brain、PVE 富余(92G/56G free,仅 vulhub 靶场 VM)。

## 决策

1. **目的定位**:新能力底座(iii 编排总线)在 K8s 基建稳定后再谈;现役 compose P2 estate 的服务**重建**,不迁移——"我们完全可以重建"。
2. **拓扑**:lan-linux + lan-linux2 + lan-pve **三台全重装**为 Talos(裸金属,各配 1×CP = 真跨物理机 HA);PVE 上的 vulhub 靶场随之消亡(按需重建,不常驻)。
3. **先行转移**:overcast + hashicorp vault → **lan-mac**(colima);其余全部数据备份 → **lan-win E:\fleet-backup-20261214**。
4. **Headscale 复用**(tc-bj),不重部。本地推理(Ollama)砍掉,无 GPU 依赖。
5. **顺序约束**(生死攸关):先转移/备份(T0)→ lan-linux2(15G,首个 CP)→ lan-linux(61G,CH/OO 重建)→ lan-pve 最后(32T/92G 最大节点)。

## 备选否决

- **过渡集群热迁**:否决——owner 明确"完全可以重建",冷备份+重建比热迁简单一档。
- **在 PVE 起过渡 K8s VM**:否决——同上,重建哲学下无必要。
- **vault 进集群**:否决——vault 是集群的依赖(证书/密钥),不能住在集群生命周期里(鸡生蛋);且 [[ai-ccoe/inventory/machines]] 的 fleet 标签"ali-bj vault 宿主"已实证为陈旧(ali-bj 无 vault),lan-linux2 是唯一实例。
- **NUC11 重装**:否决——NUC11=lan-linux,但它在三台清单内,owner 接受其重装(生产服务重建承担)。

## 后果(执行实况,2026-12-14)

### 已完成
- lan-mac colima 起(4C/8G/120G;首次 6G 因 vault bolt mmap 不够重建为 8G)
- **overcast → lan-mac 完成**:镜像 cli-proxy-api:v8.0.25-dialog21(291MB amd64,QEMU 模拟可跑,IO 型可接受)经中继传输 MD5 对拍;容器 Up,8 clients 加载,:8317 LAN 探活 200。源端已停。
- **vault → lan-mac 数据面完成**:amd64 镜像在 colima arm64 上 bolt `cannot allocate memory`(mlock 不可模拟)→ 换 arm64 原生镜像解决;raft 数据完好恢复(Initialized/Sealed/5 shares/threshold 3 与源一致)。**unseal 待 owner 亲手执行**(`ssh lan-mac 'docker exec -e VAULT_ADDR=http://127.0.0.1:18200 -it vault vault operator unseal'`,3 把 key)。源端已停。
- vault 配置改形:容器内 0.0.0.0:18200 + 端口映射(tailnet 100.64.0.11:18200 可达);node_id 保留 `lan-linux2`(raft 身份随数据)。
- lan-win E: 直连通道:lan-linux/lan-linux2 公钥入 authorized_keys。**坑:ray 是 administrators 组,生效文件是 `C:\ProgramData\ssh\administrators_authorized_keys`**,用户目录那份不生效。
- 备份落 E:(MD5 对拍一致):ll2-bundle(brain/fleet-proxy/registry 配置 118M)、vault 双保险两份、o2-bundle(1G,WAL file-changed 警告=近一致快照可接受)、ll-docker-volumes(命名卷)、overcast bundle+image 归档。registry 卷实测**空**(纯配置件)。

### 进行中(打包中)
- chdata-bundle(CH 27G)→ E:
- rustfs-bundle(12G)→ E:

### 待办(备份完成后)
- lan-linux2 重装 Talos(首个 CP)→ lan-linux → lan-pve
- 集群内重建:registry/CH/OO/MCP 服务(从镜像与 E: 备份)
- ccoe-infra 增 k8s/ manifests 真源(先 kustomize,P2 治理面三台退出)

## 关键判例
- colima VM 内存给足:vault raft bolt 需要 mmap 余量,6G 不够 8G 稳
- amd64-only 镜像在 colima arm64:IO 型服务可 QEMU,凡 mlock/mmap 类(vault)必须 arm64 原生
- 传输中的 tar 文件不能当完成品传(scp 竞争写文件=截断);先打包完再传,MD5 全程对拍
- Windows authorized_keys 双文件面(administrators 组判定走 ProgramData),排错先看生效文件

关联:[[ai-ccoe/inventory/machines]] [[ai-ccoe/inventory/services]]



## T0 收官(2026-12-14 04:40)

全部备份落 E:\fleet-backup-20261214,共 **26.65GB / 11 件,全 MD5 对拍一致**:

| 文件 | 内容 | 大小 |
|---|---|---|
| lan-linux/chdata-bundle | CH 27G 数据 | 16.7G |
| lan-linux/ll-configs-bundle | opengist/gist-mcp/servo-mcp/context-gateway/gh-mcp/pier/ch-gateway/vuln-db + chdb 配置 | 2.3G |
| lan-linux/o2-bundle | OpenObserve(WAL 近一致) | 520M |
| lan-linux/ll-docker-volumes | qh/rdg×4/vuln-db pg×2/gh-mcp 命名卷 | 295M |
| lan-linux/overcast-{bundle,image} | 归档双保险 | 74M |
| lan-linux2/rustfs-bundle | rustfs 12G | 7.2G |
| lan-linux2/ll2-bundle | brain/fleet-proxy/registry 配置 | 118M |
| lan-linux2/vault-bundle + ll2-vault-dup | vault 双保险 | 3.8M |
| lan-linux2/ll2-registry | registry 卷(实测空) | — |

**T0 状态:完成。** 唯一挂起项:vault unseal(owner 亲手,3 把 key)。
三台(lan-linux2 → lan-linux → lan-pve)自此刻起随时可重装 Talos;源机 /tmp 的 bundle 中转件在确认 E: 可读后可清。
