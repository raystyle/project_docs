---
adr: true
title: graph-persistent-layer-rustfs-s3-bundle
status: accepted
date: 2026-12-05
tags: [gh-mcp, rustfs, s3, git-bundle, graph, adr]
---

# decision-0001:graph 持久层选 rustfs S3 + git bundle 形态

## 背景

gh-mcp graph 功能的仓克隆与 graph.json 全落本地盘(`~/.gh-mcp`),跨机器/容器不可共享,重装即失。需求(用户原话):"研究使用 rustfs s3 存储git项目和graph功能配合 参考https://github.com/mattn/git-remote-s3 / dekobon/git-remote-object-store";验收裁定:"graph.json 和仓库都要取文件存储通"。

四线先例研究(2026-12-05,三 fork):
- **mattn/git-remote-s3**:整仓 bundle 快照 + latest.json ETag 指针;S3 面极窄(Put/Get/条件写);项目太年轻无坑史
- **awslabs/git-remote-s3 ★858**(研究补入的真头部,Python/boto3 同栈):bundle 形态 + 分块下载 + 线程池并行;33 issues 坑史全扫
- **dekobon/git-remote-object-store**:bundle/packchain 双引擎;Java→Rust 全量重写弃逐对象存储(N+1 慢路实锤);**RustFS 是其官方测试夹具**(换掉 MinIO)
- **rustfs/rustfs ★36.9k**:S3 兼容面逐项裁定——SigV4/path-style/ListV2/条件请求/版本控制/checksum 全支持;MPU 高并发弱区(#8822/#9936)

vault 既有判例:[[research-rclone-rustfs-signature]]——botocore/SigV4 对 RustFS 全通(rclone 403 是其客户端 bug)。

## 决策

1. **存储形态 = git bundle 整仓快照**(`s3://gh-mcp-data/owner/repo/<commit>.bundle` + `owner/repo/<commit>/graph.json` 同前缀)。不做逐对象、不做 packchain——mattn 与 awslabs 独立趋同 bundle 形,dekobon Rust 重写弃逐对象,rustfs 兼容面单对象 PUT 是安全区
2. **客户端**:boto3 path-style + grant 文件 SOPS 解密 env 注入(`SOPS_AGE_KEY_FILE=.ccoe-grant/identity-gh-mcp.txt` 强制指定,防环境抢跑);下载走 `download_file` 分块(awslabs #42 修法);完整性用内容 SHA-256,不信任 ETag
3. **无锁无哨兵**:单写者 + SQLite 权威索引(awslabs per-ref 锁对我们纯负担)
4. **还原路径**:`git clone <bundle> <dir>` 跨机器还原,graph_query 只需 graph.json
5. **凭据**:app_gh_mcp(t79 grant 铸 + rc 建置,lan-linux2:9000 / us-east-1 / path-style)

## 实现(2026-12-05,commit ad1371e→merge b388066)

`src/gh_mcp/s3_store.py`(S3Store:has/download/upload,SHA-256 metadata 校验,四 env 全存在 + boto3 可导入才启用,桶名硬编码 gh-mcp-data)+ `graphify_tools.py` 接入(ls-remote HEAD → 精确 key 命中即还原;未命中走 clone+extract+镜像)。S3 未配置时行为零变化(测试断言 subprocess 序列)。`pyproject.toml` 新增 `s3` extra。145 测试全绿(基线 126 零回归);verify 独立裁决 PASS(含 bundle 实验独立复现)。

**实现实证**:depth-1 克隆的 `git bundle create --all` 产物不可还原(`remote did not send all necessary objects`);HEAD-only bundle 还原正常——bundle 命令必须 `git bundle create <path> HEAD`(impl 发现 + verify 独立复现)。

## 备选方案

- 逐对象存储(每 git object 一 key)——❌ N+1 请求慢路,两先例均弃
- packchain 引擎(dekobon)——❌ GC/compaction/锁运维面纯负担
- latest.json + ETag 指针(mattn)——❌ SQLite 已是权威索引,重复
- remote helper 协议(git-remote-s3 类)——❌ gh-mcp 不需要作为 git remote 暴露

## 后果

- 正面:跨机器共享达成;commit 寻址天然去重(rebuild 不重传);Docker 卷外的第二持久层
- 负面/风险:readwrite 是全桶策略(桶隔离靠凭据纪律 + 代码硬编码桶名单);rustfs MPU 高并发弱区(bundle 形态绕开,将来加 multipart 须避持续并发);rustfs root 凭据重种挂账中(轮换须同步换 app 凭据)
- **验证锚兑现(2026-12-05 E2E 实测,验收原话场景)**:本机 build(mattn/git-remote-s3@17ba58d5a2,110 节点)→ 新 data dir + 空 SQLite 模拟新机器 → build #2 **从 S3 还原**(无 GitHub 克隆、无 graphify 重跑,commit 保持,graph_query 可查);桶内对象形态核对:`mattn/git-remote-s3/17ba58d5a2….bundle` + `…/graph.json` ✓。新机器还原、rebuild S3 读写两锚兑现;readwrite 越桶写防护由桶名硬编码常量承担(下轮 refine 抽查)

## 坑清单(实现轮逐条对照)

| # | 坑 | 避法 | 来源 |
|---|---|---|---|
| P1 | 逐对象存储 clone 慢(N+1) | bundle 形态 | awslabs #36 / dekobon 重写史 |
| P2 | 大 bundle 全内存读 | download_file 分块 | awslabs #42 |
| P3 | 多仓还原串行慢 | 批量+线程池(暂单仓串行,量级未到) | awslabs #36→#37 |
| P4 | list(prefix) 字节前缀误匹配 | key 判等用精确 key | awslabs #45 / dekobon #94 |
| P5 | ETag 语义不确定 | 内容 SHA-256 自校 | rustfs 线 |
| P6 | MPU 高并发 503/NoSuchKey | 单对象 PUT 绕开 MPU(TransferConfig 阈值 8GB) | rustfs #8822/#9936 |
| P7 | bucket quota 串行化 PUT | 桶不开 quota | rustfs #9690 |
| P8 | presigned HEAD 403 | 直连 SDK | rustfs #5840 |
| P9 | SigV4 客户端坑 | boto3 + env 明文判例 | vault rclone 判例 |
| P10 | 键含 `*`/`=` 历史坑 | git 键全 hex 天然免疫 | rustfs #3299/#2477 |
| P11 | S3 流 body 不可重放 | 文件路径传参非流 | dekobon #301 |
| P12 | 个人 SOPS_AGE_KEY_FILE 抢跑 | 脚本强制指向 grant 配发 identity | grant-fleet 判例 |
| P13 | sops\|yq 管道 pipefail 吞错 | 先收变量再逐行 export | t7j 判例 |
| P14 | head_bucket 兼容坑 | 探活用 head_object 单对象 | t79 实测判例 |
| P15 | grant identity 落发起仓 cwd | 跨仓交付显式 CCOE_GRANT_DIR | t79 判例(已回填 skill) |

资源底账:桶 gh-mcp-data(lan-linux2 rustfs);凭据 rustfs_app_gh_mcp_key/secret(金库)+ grant-rustfs.yaml + .ccoe-grant/identity-gh-mcp.txt(项目根,均已 gitignore)。
