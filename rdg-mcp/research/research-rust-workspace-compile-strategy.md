---
name: research-rust-workspace-compile-strategy
description: 研究先例：Rust 项目 workspace 组织与编译效率——重依赖物化为独立 lib crate、types 单源、默认成员裁剪、dev profile 三层优化（rdg-mcp 四先例合成）
project: rdg-mcp
status: done
tags: [research, rust, workspace, compile-time, hot-reload, dev-efficiency]
---

# Rust workspace 组织与编译效率（先例研究）

> 触发：用户裁定「热加载和开发效率与项目组织方式有关，rust 编译慢，
> 需要物化一些库，使用 workspace 开发方式；研究下先例」。
> 四先例：loco-rs 自身、servo-fetch（我们已深研）、FluxDown、know-mcp。
> 研究日期：2026-12-05。

## 四先例 workspace 形态对照

| 仓 | workspace 布局 | 关键技巧 |
| --- | --- | --- |
| loco-rs | 主 crate（loco-rs）+ xtask + loco-gen 为 members；**starters/ examples/ 全 exclude** | exclude 把不常改的模板/示例移出工作区——**不参与编译图**；publish 时 exclude 再剥网站/媒体 |
| servo-fetch | crates/{核心引擎, types, cli} + bindings/*；**default-members = cli** | **default-members：`cargo build` 默认只编 cli 一条链**，bindings/node exclude；types 单独成 crate |
| FluxDown | members = native/* + crates/* + scripts/desktop-dev（glob 成员） | glob 成员即插即拔；third_party patch 隔离；profile.dev.package."*" O1 |
| know-mcp | 3 crate：know-core / know-server / test-support | 最简形态（我们没有继承它的原因正是单 crate 太大——server 2100 行混 CLI/daemon/mcp） |

## 核心结论：物化（crates 拆分）的编译经济学

Rust 增量编译以 **crate 为单元**：改一个 crate 只重编它和下游依赖链。
单巨 crate（know-mcp 形）任何一行改动全量重编该 crate；多 crate
拆分后**改业务 crate 不动重依赖 crate**。对 rdg-mcp 的映射：

```text
rdg-workspace（规划）
├─ crates/rdg-core      # 慢面物化：嵌入引擎(llama-cpp-2)+zvec/lancedb
│                        # +reader 家族(anydoc/pdf-inspector/ppocr-rs)
│                        # 依赖树最重、改动最少——独立 crate 后改动
│                        # 业务不触发其重编
├─ crates/rdg-types      # wire DTO 单源（servo-fetch-types 同型）：
│                        # MCP/REST/worker 三面共享；serde+schemars 可选
│                        # feature——类型改动才重编，且下游面小
├─ crates/rdg-app       # Loco 应用（controllers/models/workers/mcp 挂载）
│                        # 热改区——依赖 core/types，自身轻编译快
└─ deploy/              # Dockerfile + compose（不进编译图）
```

**拆分判据**（从先例提炼）：按「依赖树重量 × 变更频率」排序——
重而稳的进 core（物化边界），轻而频的进 app（热编译边界）；
DTO 独立成 types 是 servo-fetch 的三面共享方案。

## 编译效率技巧清单（四先例 + 本 PoC 判例）

1. **default-members**（servo-fetch）：日常 `cargo build` 只编
   主 bin 链；bindings/tests 用 `-p` 显式点名——CI 与本地都省
2. **workspace.dependencies 统一版本**（四家全用）：依赖声明
   集中根 Cargo.toml，成员 `{ workspace = true }`——防版本分叉
   导致重复编译同 crate 不同版本
3. **profile 分层**：
   - `[profile.dev.package."*"] debug = false / opt-level = 1`
     （loco 生成模板与 servo-fetch 都带）：第三方依赖剥调试信息，
     编译提速明显且不影响本 crate 断点
   - FluxDown：第三方 O1（链接器 16MB eh_frame 上限）+ librqbit
     单独 O3（BT 数据面 dev 提速 5 倍）——**热路径 crate 单独
     提档**的先例
   - `[profile.ci]` 独立 profile（servo-fetch/loco）：CI 与本地
     分离，strip+无增量
4. **sccache / target 复用**：容器热加载场景 target 必须 named
   volume 持久（我们 compose 已做）——**增量编译的缓存就是编译
   速度本身**；冷缓存全量首编 vs 热缓存增量差距 10 倍级
5. **cargo-watch 监听面裁剪**：`-w src -w migration` 只盯改动
   面（我们 Dockerfile 已做）——config 改动不触发重编
6. **重依赖 feature 门控**：rmcp 只开 server+streamable+macros；
   loco 不带 db-postgres（dev 用 sqlite）；发布镜像才全量
7. **工具链版本锁 MSRV**（本 PoC 实测判例）：loco-rs 1.4 要求
   rustc 1.94（SeaORM 2.0 MSRV 连锁）——Dockerfile FROM rust:1.94
   必须显式锁，1.88 撞 cruet 1.89+ 全家报错；rust-toolchain.toml
   同步钉（本地 1.100.1 编过，容器 1.88 翻车——跨环境工具链
   漂移的实证）

## 对 rdg-mcp 的直接裁定建议

1. **PoC 后期重组为 workspace**：当前 poc1 单 crate 是脚手架
   原形；进入正式开发时按 core/types/app 三 crate 拆
   （PRD v3 的「types（DTO）+ core（业务）+ server」结构
   从「目录语义」升格为「编译单元语义」）
2. **rdg-core 物化四件**：llama-cpp-2（含编译巨慢的 llama.cpp
   C 源码）、zvec/lancedb、anydoc/pdf-inspector/ppocr-rs
   （reader 家族）、servo-fetch 引擎——全进 core crate，
   app 层只见 trait
3. **default-members = rdg-app**：日常开发只编 app 链
4. **dev profile 三件套**：`[profile.dev.package."*"] debug=false
   + opt-level=1`、workspace.dependencies、cargo-watch -w 裁剪
5. 嵌入模型加载不走编译图（GGUF 运行时文件）——已是正解，
   勿把模型塞进 build.rs

## 反例（避免）

- know-mcp 的 server 单 crate 混装 CLI/daemon/MCP 三面——
  改 MCP 工具重编整个 server 链（我们要拆的直接原因）
- 不加分析的「每个模块一个 crate」过度拆分——crate 边界 =
  依赖边界，无依赖隔离收益的拆分只增加构建图复杂度
  （判据回到：依赖树重量 × 变更频率）
