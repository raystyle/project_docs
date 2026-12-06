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

## 实现 I:持久层接入(2026-12-05,commit ad1371e→merge b388066)

`src/gh_mcp/s3_store.py`(S3Store:has/download/upload,SHA-256 metadata 校验,四 env 全存在 + boto3 可导入才启用,桶名硬编码 gh-mcp-data)+ `graphify_tools.py` 接入(ls-remote HEAD → 精确 key 命中即还原;未命中走 clone+extract+镜像)。S3 未配置时行为零变化(测试断言 subprocess 序列)。`pyproject.toml` 新增 `s3` extra。verify 独立裁决 PASS(含 bundle 实验独立复现)。

**实现实证**:depth-1 克隆的 `git bundle create --all` 产物不可还原(`remote did not send all necessary objects`);HEAD-only bundle 还原正常——bundle 命令必须 `git bundle create <path> HEAD`(impl 发现 + verify 独立复现)。

## 实现 II:有界增长(2026-12-05,commits 5cbe0dc/0e90ca1→merge a48f568 + fix d6dbae9)

用户裁定升级(原话):"clone的仓库可以进s3 通过s3分析""用时本地还原 用完了以后呢"——**本地 = LRU 缓存,S3 = 权威层**:

- **本地 LRU 淘汰**:`GH_MCP_REPO_CACHE_MB`(默认 2048,0=禁用),build 后按组内 max(last_used) 升序淘汰;组内任一 mirrored=0 记录保护整目录;刚构建的目录豁免自淘汰(verify 发现的中级坑:store.put→evict→_read_graph 顺序会打穿成功 build,修复+测试)
- **S3 历史 GC**:`GH_MCP_S3_KEEP_COMMITS`(默认 3,0=禁用),按 LastModified 分 commit 组保留最新 K;正则逐仓 re.escape 全字匹配才可删(P4);失败仅 warning 不 fail build
- **graph_query 按需重取**:graph.json 缺失且记录 mirrored → 只下 graph.json 重查(不下 bundle)
- **rebuild 也允许 S3 还原**(ls-remote HEAD 已是 GitHub 当前,镜像命中即最新);graph_list/build 结果行带 `[s3]` 标记;query 成功才 touch LRU
- **schema**:graphs 表加 mirrored/last_used 两列;旧库不迁移直接删(用户裁定,当时为空库)
- **Windows rmtree 坑(真机 E2E 发现)**:git pack 文件只读位使 shutil.rmtree 报 PermissionError——全部目录删除收口 `_rmtree`(chmod+retry),测试用只读 pack 文件锁定
- 测试 166 全绿(基线 145 + LRU/GC/refetch/touch/rmtree 21);verify 独立裁决 PASS(三问题修复后复验)

**真机 E2E(验收原话场景)**:build(mattn/git-remote-s3,`[s3]` 标记)→ 删本地 graph.json+目录 → query **从 S3 重取走通**;1MiB 预算 + 2MiB 目录 → rebuild 触发真淘汰(目录消失)→ query 淘汰后记录仍可查(refetch 兜底)。

## 实现 III:生产线落地(2026-12-05,v0.5.0/v0.5.1)

**部署链**:tag v0.5.0 → Release CI 镜像 `:0.5` → t79 fleet 面(lan-linux compose pin 0.4→0.5)→ app_gh_mcp 四键注入 compose environment(SOPS 解密直写,600 面)→ v0.5.1 同链修复升级。CHANGELOG 补齐 0.4.4 段(此前 Unreleased 攒着未分段)。

**生产实弹发现的两个新坑(均已修)**:
- **P19 bundle 克隆无浅边界标记**:`git clone <bundle>` 产物没有 `.git/shallow`,git 视缺父对象为损坏——后续 rebundle(如仓库更新后 re-mirror)在 git < 2.4x 炸 `Failed to traverse parents`(bookworm 2.39 实锤;本机 Windows git 2.56 不炸,故本地 E2E 未暴露)。修法:还原时补写 `.git/shallow` = commit;测试锁定"还原→rebundle 往返"。本地 3.12 全绿掩盖了它,CI 矩阵 + 生产容器才暴露——**跨环境矩阵是 bundle 类操作的真测试面**。
- **P20 旧 schema 库跨界残留**:线上数据挂载是 bind `/opt/gh-mcp/data`(非 docker 卷;inspect Mounts 才是真相),`no column named mirrored` 两度炸 store.put。清毒两次:一次删错卷(docker volume,实际无关),一次删对 bind 位。升级含 schema 变更时的教训:**先 inspect 真实挂载点,再清**。

**收官验证(线上实弹)**:`graph_build mattn/git-remote-s3` → 从 S3 镜像还原(graph_e4c43760,110 节点,`[s3]` 标记,零 GitHub 克隆)→ `graph_query` 正常应答。S3 持久层全链生产态:容器 build → 镜像上桶 → 任意机器(本机/容器)按需还原。

## 收尾:欠账清零(2026-12-06,commit d717ae7)

用户裁定"不要欠账",两笔验证锚欠账当日清:

- **README 文档**:中英双语各加 "S3 持久化(可选)" 一节——四 AWS_* env + `[s3]` extra 启用条件、`[s3]` 标记语义、SHA-256 校验/单 PUT、`GH_MCP_REPO_CACHE_MB`(LRU + 按需重取)、`GH_MCP_S3_KEEP_COMMITS`(每仓 keep-K)
- **S3 GC 真机单验**:生产 rustfs 直播实测——gc-probe 仓播 4 个 commit(各 bundle+graph.json 共 8 对象)→ `_prune_s3_history(keep=3)` → **最旧 commit 的 2 对象被删、最新 3 组保留**,探针对象全清。首跑断言写错(6 keys ≠ 6 commits——每 commit 两对象,修正断言后过),GC 行为本身首跑即正确

至此本决策全部验证锚兑现:refetch ✓ / LRU 淘汰 ✓ / S3 GC ✓ / 跨机器还原 ✓ / 生产线实弹 ✓。唯一存留风险(rustfs root 凭据重种)是 ccoe 域挂账,不属本项目,轮换时同步换 app 凭据即可。

## 备选方案

- 逐对象存储(每 git object 一 key)——❌ N+1 请求慢路,两先例均弃
- packchain 引擎(dekobon)——❌ GC/compaction/锁运维面纯负担
- latest.json + ETag 指针(mattn)——❌ SQLite 已是权威索引,重复
- remote helper 协议(git-remote-s3 类)——❌ gh-mcp 不需要作为 git remote 暴露
- 旧 SQLite 迁移(PRAGMA/ALTER)——❌ 用户裁定空库直接删,一步建最终 schema

## 后果

- 正面:跨机器共享达成;本地盘占用有界(LRU);S3 侧每仓有界(keep-K);refetch 兜底使"用完清掉"无代价;文档双语齐备
- 负面/风险:readwrite 是全桶策略(桶隔离靠凭据纪律 + 代码硬编码桶名单);[s3] 标记可过期(GC 清掉后 refetch 失败回退 missing 报错,rebuild 可恢复);rustfs root 凭据重种挂账中(ccoe 域,轮换须同步换 app 凭据)

## 坑清单(实现轮逐条对照)

| # | 坑 | 避法 | 来源 |
|---|---|---|---|
| P1 | 逐对象存储 clone 慢(N+1) | bundle 形态 | awslabs #36 / dekobon 重写史 |
| P2 | 大 bundle 全内存读 | download_file 分块 | awslabs #42 |
| P3 | 多仓还原串行慢 | 批量+线程池(暂单仓串行,量级未到) | awslabs #36→#37 |
| P4 | list(prefix) 字节前缀误匹配 | key 判等用精确 key + GC 正则全字匹配 | awslabs #45 / dekobon #94 |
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
| P16 | 自淘汰打穿收尾读 | keep_dir 豁免(verify 裁决) | 本轮 verify |
| P17 | Windows git pack 只读位炸 rmtree | `_rmtree` chmod+retry 收口 | 本轮真机 E2E |
| P18 | 并发淘汰可删并发 build 的克隆目录 | 可重试不丢数据(未镜像受保护);文档化接受 | 本轮 verify 观点 |
| P19 | bundle 克隆缺 .git/shallow,git<2.4x rebundle 炸 | 还原时补写 shallow 标记 | 生产部署实弹 |
| P20 | 旧 schema 库跨界残留(挂载点误判) | 升级清库先 inspect Mounts | 生产部署实弹 |

资源底账:桶 gh-mcp-data(lan-linux2 rustfs);凭据 rustfs_app_gh_mcp_key/secret(金库)+ grant-rustfs.yaml + .ccoe-grant/identity-gh-mcp.txt(项目根,均已 gitignore)。



## 附:root 重种挂账已建运行手册(2026-12-06)

"轮换时同步换 app 凭据"的执行面不再是口头交接——落地为 [[runbook-rustfs-root-reseed]](gh-mcp/runbook-rustfs-root-reseed.md):重种清数据目录 = IAM 连带清空,gh-mcp 侧六步跟轮(重建 IAM → grant rotate-identity → 重发交付件 → compose env 换四键重启杀旧容器 → 容器内 boto3 + 线上 graph_build 验证 → 回执)。t79(ccoe 域)已收到交接通知,重种轮开时照单执行。



## 附:幂等缓存先例对照 + 毒化双闸(2026-12-06,merge 5dad368)

用户两问闭环:"归档 S3 的仓库是否已记录不会重复 clone"——**幂等实测成立**(commit 寻址 + ls-remote 命中即还原;新 data dir 探针:子进程序列 `[ls-remote, clone-from-bundle]`,零 GitHub 克隆);"业界同款先例和坑"——研究 fork 三线:

**最同款先例**:agentconnect-md/agentconnect Source Cache(S3 + git bundle + 跨 pod 复用,bundle 不可变 + DB pointer)与 Lore-Hex/quill-router GCS mirror(实测级验证链:bundle verify 是幌子,clone 溯源才是真闸)。机制族:bazel remote cache(内容寻址 + REAPI digest 强校验)。

**对照裁定**:commit 寻址天然幂等(= bazel action_key 语义)、HEAD-only bundle 规避单分支假镜像(K3)、下载侧 SHA-256 复验 = REAPI 消费侧半——三者已够;**两实锤缺口**(K1 坏对象可入库 / K6 坏对象消费无隔离)当日修复(merge 5dad368,202 测试):

- **闸 1(上传侧)**:`git bundle verify` 预筛(先例判例:verify 可被位翻转骗过,故只是预筛)+ upload 回读(put 后 head 比对 metadata SHA-256,失配 delete+raise)——verify 与回读叠加闭环
- **闸 2(消费侧自愈)**:SHA 验过但 clone 失败 = 毒对象 → delete 该 bundle key(graph.json 不删)→ 走 GitHub 克隆 → 下次 build 重镜像好副本;传输损坏(复验失败)不删 S3 维持 raise;download 先验保证"走到 clone 必然字节无损"的结构性论证成立

**verify 保留意见(低危,接受)**:毒判定无法区分存储侧缺陷与本地环境失败(磁盘满/AV 拦截)——持续故障本地环境会有删/传抖动,后果良性(自愈重传);并发同 key 回读可能读到他人 metadata → 误判失配删好对象,last-writer-wins 退化为 delete-and-retry,反投毒性质保持。K7(孤儿上传)由 GC 保 K 近似兜底,versioning 可后置。

坑清单追加:P21 坏 bundle 可上传成功(K1,bazel#3360 同族)→ 双闸;P22 毒对象无限重下(K6)→ 自愈删除。
