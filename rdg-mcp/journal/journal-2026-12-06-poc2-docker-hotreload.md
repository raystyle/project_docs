---
name: journal-2026-12-06-poc2-docker-hotreload
description: PoC-2 战报：Docker 热加载开发回路全绿——lan-linux 容器 cargo-watch 增量编译、rustfs roundtrip、跨网 MCP 远程接入、改码生效
project: rdg-mcp
status: done
tags: [journal, poc, docker, hot-reload, rustfs, remote-mcp, lan-linux]
---

# PoC-2 战报：Docker 热加载开发回路（2026-12-05 深夜 ~ 12-06）

> 验证目标：把 PoC-1 裸进程形态搬进 Docker 开发容器
> （用户裁定：rdg-mcp 是 Docker 项目，容器内热加载式增量开发部署测试）。
> **结论：七条验收全绿，开发回路正式成立。**

## 验收结果（七条全绿）

| # | 标准 | 结果 |
| --- | --- | --- |
| 1 | deploy 文件（Dockerfile.dev + compose） | ✅ rust:1.94-bookworm + cargo-watch + target named volume |
| 2 | lan-linux 同步 | ✅ ~/build/rdg-mcp，git reset --hard origin/main 同步流 |
| 3 | 容器热编译 | ✅ cargo-watch -w src -w migration，增量重编 |
| 4 | 热加载改码生效 | ✅ 宿主改 ping.rs 加 hot_reload:"v2" → push → reset → 容器自动重编重启 → 跨网 curl 看到新字段 |
| 5 | 跨网 8790 可达 | ✅ http://lan-linux.ts.d3fend.cn:8790（尾网 only） |
| 6 | rustfs roundtrip | ✅ /api/storage：upload/download/delete 全绿，桶 rdg-mcp-data，SOPS 凭据 env 注入生效 |
| 7 | 跨网 MCP 远程接入 | ✅ Windows → initialize + tools/call get_status（db_connected true）全链路 |

## 开发回路最终形态（日常操作）

```text
本机（Windows）改代码
  → git push
  → lan-linux: cd ~/build/rdg-mcp/poc/poc1-loco-mcp
    && git fetch origin && git reset --hard origin/main
  → 容器内 cargo-watch 检测变更 → 增量重编 → 自动重启
  → curl http://lan-linux.ts.d3fend.cn:8790 验证
（增量编译分钟级；target named volume 持久缓存）
```

## 修复链判例（六坑全记 vault 追记，此处索引）

1. MSRV 锁：loco-rs 1.4 要 rustc 1.94（SeaORM 2.0 连锁）→ FROM rust:1.94
2. gitignore 裸目录误杀 src/models、src/data → 锚定 /models/ /data/
3. profile duplicate（loco 模板自带同段）
4. storage 双坑：serde tag 是 kind 非 driver；Aws 变体需 storage_aws_s3 feature
5. **BINDING 变量**：Loco 绑定变量名是 BINDING 非 ADDR（缺省 localhost）
6. rustup 工具链对齐：toml 钉的版本必须等于镜像内置（1.94.1），
   否则 rustup 重拉官方 channel 网络卡死
7. **rmcp allowed_hosts**：StreamableHttpServerConfig 缺省只放行回环
   Host（防 DNS rebinding）——跨网 403 Forbidden；MCP_ALLOWED_HOSTS
   env 白名单注入（逗号分隔；空 = dev 关闭校验）

## 关键细节

- Loco Storage 走 aws-sdk：上传/下载/删除直通 rustfs，
  path-style 由 SDK endpoint 自适应，**没有撞 Linkwarden 的
  CRC32 checksum 坑**（Loco 的 aws driver 封装未启 checksum 头）——
  后续换直连 aws-sdk-s3 时要重验此判例
- ccoe 已知会 rdg-mcp-infra 频道（PoC-2 进度 + fleet registry
  入册申请 dev 形态）
- 容器 force-recreate 会清 target volume（compose 行为）——
  日常 git reset 流不受影响，但重建容器要接受一次全量重编

## 下一步（PoC-3 候选，按 PRD v3 PoC 清单）

剩余三项：zvec vs lancedb(S3) 检索对比、CPU 嵌入吞吐实测、
servo-fetch 引入方式。外加正式化：workspace 三 crate 重组
（rdg-core/rdg-types/rdg-app，见 research-rust-workspace-compile-strategy）。
