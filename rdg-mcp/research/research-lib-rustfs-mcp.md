---
name: research-lib-rustfs-mcp
description: 库/部件参考：rustfs/mcp 官方 S3 MCP server（109 工具）——存储层现成 MCP 部件与工具注解/安全护栏范本
project: rdg-mcp
status: done
tags: [research, rustfs, s3, mcp, component, tool-annotations]
---

# 库/部件参考：rustfs/mcp（官方 S3 MCP server）

> 源：github.com/rustfs/mcp（crates.io rustfs-mcp，Rust 单二进制，
> 测过 RustFS/AWS S3/MinIO 三后端）。研究日期：2026-12-05。
> rdg-mcp 存储层相关的现成部件：**管理面 MCP 已有官方现成**。

## 是什么

rustfs 官方出品的 S3 MCP server：**109 工具 21 域**，单 Rust 二进制
（Docker 多架构 + cargo-binstall + crates.io）。覆盖桶/对象 CRUD、
版本、加密（SSE 三种）、生命周期、复制、Object Lock、CORS、事件、
标签、预签名 URL、STS 临时凭据、S3 Select、Glacier restore，
RustFS Admin API 工具（--enable-admin 门控）。

## 对 rdg-mcp 的三个用途

1. **不重复造轮的边界裁定**：rdg-mcp 的 library_* 工具面只做
   「资料库语义」（入库/书架/阅读状态），**桶级运维（建桶/策略/
   生命周期/复制配置）指路 rustfs-mcp**——agent 可以同时挂两个
   MCP，rdg-mcp 不重复 109 工具面
2. **安全护栏范本**（比能力面更值得抄）：
   - **全量工具注解**（readOnlyHint/destructiveHint/idempotentHint）
   - **--read-only 服务端模式**（启动期锁死只读）
   - **--allowed-buckets 白名单**（对象级授权边界）
   - --session-token STS 临时凭据支持
   - **变更前本地校验 + ACL/复制删除的回读验证**
   - 全 SDK 错误链（{:#}）透传
3. **连接配置形态**：AWS_ENDPOINT_URL/AWS_ACCESS_KEY_ID/
   AWS_SECRET_ACCESS_KEY/AWS_REGION 标准环境变量组——rdg-mcp
   连 rustfs 应沿用同一组 env 名（agent 已熟）

## 部署形态参考

Docker 一行挂载、bind-mount /data 供上传下载、Linux io_uring
feature 门控——rdg-mcp 的部署文档可同构。

## 与 rdg-mcp 工具面的分界（写进 PRD）

```text
rustfs-mcp（现成）：桶运维/对象原生操作/策略/生命周期/预签名
rdg-mcp（自建）：入库管线（下载→存→提取→索引）/
  资料语义（书架/阅读状态/划线）/ 检索（混合搜索）/
  阅读（行号+页节）/ 抓取（网页/arxiv）
两 MCP 并挂互补，rdg-mcp 内部直连 rustfs API（不经 MCP）
```
