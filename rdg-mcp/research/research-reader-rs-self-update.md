---
name: research-reader-rs-self-update
description: reader_rs self update：双通道成对回落、三步舞自替换、更新锁与陈旧收割、ark 拦截、双名替换（第 5/7 篇）
project: rdg-mcp
status: done
tags: [research, reader_rs, self-update, release, binary-replace]
---

# reader_rs self update（第 5/7 篇）

> 源：src/selfupdate.rs（926 行，全仓最大模块）。上级：[[research-reader-rs-overview]]。
> 对齐家族自更新统一标准（REQ-059，build-release 公共契约第六节）。

## 总流程（self_update 函数）

1. ark 管理布局先拦（网络动作前）：exe 同目录 ark-managed 落痕，或
   用户面 bin 目录（~/.local/bin）存在指向本 exe 的符号链接——CTA 指路
   ark update reader
2. 取 exe 旁更新锁（create_new 语义 + pid 陈旧收割）
3. sweep_stale 收割陈旧升级残留
4. fetch_channels 双通道成对取「信息 + 资产」
5. freshness 判新三态（semver 只升不降）
6. 解包取 reader/rr 双名二进制 → replace_all 三步舞替换 → Outcome

## 双通道成对回落（fetch_channels）

- 镜像通道：latest.json（Tauri 形状）取本平台条目 + 资产名比对（防清单指错资产）
  + 下载清单所指资产。任一步失败该通道整对作废，回落 GitHub——
  防判新与下载混源
- GitHub 通道：api.github.com 直连（GH_TOKEN/GITHUB_TOKEN 注入提配额）；
  403/限流回退 gh api（本机 gh CLI 登录态）；404 报「尚无正式 release」
- digest 锚校验在通道裁决之后统一做：sha256 不符属安全问题硬拒不回落
  （镜像同源重取也是同一份坏件）；错误信息带「重试 + 手动下载 + 开单」三步 CTA
- 坏清单按失败处理（版本非数字、sha256 形状不对、缺本平台）——
  免得坏清单把判新短路成「已是最新」

## 判新三态（freshness）

- Update：latest 严格大于 current（三元组比较，非数字段按 0 计）
- Current：字面相等（--force 仍可重装）
- LocalNewer：本地领先不动（预发布 latest 对正式本地也算 local_newer）；
  --force 不豁免降级

## 三步舞自替换（swap_and_proof）

旧件挪 pid 备份（.bin.bak-{pid}）→ 新件入位 → --version 自证五次重试
（每次 200ms * i 递增退避，防杀软瞬时锁）→ 证毕清备份；证败回滚并复核终态
（rollback_and_verify：坏新件挪走、备份回位、确认 exe 在位；任何一步失败
报精确自救路径）。

细节裁定（评审号 G1-G4，值得抄）：

- chmod 755 先于备份挪位：夹在两 rename 间失败会把安装位打空；挪前只动暂存草稿
- 双名（reader/rr）：自身必换且自证不过即败；兄弟存在即一并换（同自证），
  失败降级为警示不影响自身；资产缺兄弟件明示跳过不无声少报
- 暂存目录落 exe 同目录（防跨文件系统 rename）
- 镜像回落 GitHub 后默认匿名，撞限流再回退 gh api

## 更新锁与陈旧收割

- lock_path：exe 旁 .reader-selfupdate.lock，create_new 语义写 pid
- LockGuard drop 时清锁（盖 panic 面）；SIGKILL 面靠陈旧收割
- pid_alive：linux 查 /proc；他端保守判活不收割（宁可不收不误杀）
- AlreadyExists 时读锁内 pid：已死即收割重取一次；竞态面后到者回读让位
- sweep_stale 分类：暂存目录（.reader-selfupd-*）与 new 草稿恒清；
  old/bak 只在对应二进制在位时才清——缺位即中断升级的唯一可恢复副本，
  保留并打「手动复原 mv」提示

## 资产面

- asset_target 按 cfg 硬编码五平台三元组（无资产给源码安装 CTA）
- Windows zip / 其他 tar.gz；DOWNLOAD_LIMIT 128MB（包约 35MB 留四倍余量）
- 解包只取顶层文件名匹配（rsplit('/') 取 basename，防打包路径前缀）
- 资产中未找到 reader 二进制时报「打包形态与预期不符」带 CTA

## MCP 封装视角

- MCP server 封装的是库调用不是进程，self update 在 MCP 面可以不暴露——
  升级归 ark/CLI 侧；但若做 server 版本管理，锁/三步舞/成对回落模式可移植
- 「判新与下载同源」（整对回落）是防中间人混源攻击的关键设计，
  任何 MCP 侧的版本更新都应继承
