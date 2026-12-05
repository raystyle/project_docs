---
name: research-rustfs-cli
description: 库/部件参考：rustfs/cli（rc）S3 客户端——rdg-mcp 存储层的管理客户端先例：alias 机制、v3 JSON 契约、类型化退出码、保护文件制度
project: rdg-mcp
status: done
tags: [research, rustfs, s3, storage, cli, json-contract]
---

# 库/部件参考：rustfs/cli（rc）（1 篇）

> 源：github.com/rustfs/cli（★202，Apache-2.0/MIT 双许可，v0.1.39，
> RustFS 官方 CLI）。研究日期：2026-12-05。
> 口径：**rdg-mcp 存储层部件**——rustfs S3 是 rdg-mcp 文档资料的
> 对象存储底座，rc 是其官方管理客户端与设计参照（mc 迁移兼容）。

## 是什么

`rc`：S3 兼容 CLI（对标 MinIO mc），RustFS 官方出品。命令面覆盖
alias/桶/对象（ls/mb/rb/cp/mv/rm/cat/stat/find/mirror/tree/share/
du）/版本/标签/配额/生命周期 ILM/复制/事件/CORS/匿名访问/watch/
completions，加 admin 面（IAM/集群/heal/扩缩容/再平衡/站点复制）
与 Iceberg 表目录。aws-sdk-s3 走数据面，reqwest+sigv4 走 RustFS
Admin API。

## workspace 结构与依赖边界（AGENTS.md 绝对禁令）

3 crate：cli（命令/输出/退出码）/ core（alias/config/error/
traits/transfer/retry 等业务核）/ s3（SDK 封装）。

**「cli crate 禁止直接 use aws_sdk_s3，必须走 core trait 抽象」**
是列在 Absolute Prohibitions 第一条的架构铁律——传输 SDK 永远
关在最底层 crate，命令层只见 trait。rdg-mcp 同构映射：S3 SDK
（或 rustfs 客户端）封在独立 crate，MCP 工具层只见存储 trait。

## alias 机制（连接配置面）

- `rc alias set local http://localhost:9000 ak sk`：
  ~/.config/rc/config.toml 的 [[aliases]] 数组（schema_version=1）
- **环境别名**（临时凭据）：
  RC_HOST_session='https://AK:SK@host?session_token=URL_ENCODED'
  rc ls session/——单进程凭据不落盘，token 不进 alias 输出；
  换新整组换。rdg-mcp 连 rustfs 的凭据面可直接仿此双形态
  （持久 alias + env 临时）
- 凭据安全全套：secret_input.rs（交互输入）/ private_file.rs
  （权限收紧落盘）/ encryption.rs（aes-gcm）/ zeroize /
  AGENTS.md「日志与错误禁打印凭据」禁令

## 类型化退出码（9 值，比 reader 的 0/1/2 细一档）

0 成功 / 1 一般 / 2 用法 / 3 网络可重试 / 4 认证权限 / 5 未找到 /
6 冲突前置失败 / 7 后端不支持 / 130 中断。

- exit_code.rs 是**保护文件**（改动须走 Breaking Change 流程）
- Error enum（thiserror）每个变体映射退出码（error.exit_code()）
- DataTransfer 嵌套错误透传内层退出码；multipart 失败附
  abort 状态上下文（upload_id 转义 + 截 256 字符防终端注入）
- 「网络错误可重试」单列退出码 3——脚本消费方据此重试，
  rdg-mcp MCP 工具错误码设计可直接采用这套分级

## JSON 输出三版本契约（对 rdg-mcp 最有价值的部件）

**schemas/ 目录存 JSON Schema 文件（v1 4.6KB / v2 26KB / v3 92KB），
测试用 jsonschema crate 校验真实输出**——输出契约机器可验证。

- 新命令族显式采用 v3，存量命令保持 v1/v2 不动；
  「加 v3 不静默改存量输出」是明文纪律
- v3 包膜：{schema_version: 3, type: <命令族>, status:
  success|error|partial, data | error, meta}——比 reader 的
  {ok,data,meta} 多了 family 与 partial 态
- pagination 对象：{truncated, continuation_token}（token null
  即无下页）——分页契约与 reader next_offset/cta 同类但更规范
- 流式命令（watch/metrics）走 **JSON Lines**：每行一条完整
  v3 record 独立可校验；文档明令「不得整流当一个 JSON 解析」
- 错误记录写 stderr（success 写 stdout）——与 reader 错误面
  同构；partial 态保留 data（部分成功可区分「已完成 vs 待处理」，
  rm 版本删除的 planned/removed/failed 分离）
- unsupported_feature 类型化错误（含 capability 名）——
  S3 后端能力差异的诚实报告

## 其他工程面

- AGENTS.md：TDD 红-绿-重构流程；md-only 改动免检例外；
  禁删测试「修」CI；跨层重构须 ADR；--no-verify 禁令
- 集成测试：docker compose 起 S3 后端 + --features integration
- golden fixtures：output_v3 全族的成功/空/错误样例进
  tests/fixtures/output_v3/
- cp 批量传输的流式分页：首个 listing 页到达即开始拷贝，
  后续页经有界队列流入（内存与桶对象数无关）——大桶拷贝
  的背压设计，rdg-mcp 批量下载/入库可仿
- rc du：live 扫描 vs 后台 scanner snapshot 的权衡
  （大桶扫描贵，snapshot 是时点估计带 observed 时间戳）
- undo 命令：rm 可撤销（trash 语义）
- completions 四 shell；DEB/RPM/homebrew/scoop/cargo/docker
  全渠道分发

## 对 rdg-mcp 的映射

| rc 概念 | rdg-mcp 采用 |
| --- | --- |
| alias（持久 + env 临时凭据） | 连 rustfs 的配置面 |
| S3 SDK 封在底层 crate + trait 边界 | 存储层 crate 边界铁律 |
| 退出码 9 值分级 | MCP 工具错误码枚举 |
| v3 包膜 + schemas/ 机器校验 | MCP 工具返回的契约纪律 |
| pagination/continuation_token | 大结果分页 |
| JSON Lines 流式 | watch/进度类工具输出 |
| partial 态（部分成功） | 批量下载/入库的失败语义 |
| cp 流式分页 + 有界队列 | 批量入库背压 |
