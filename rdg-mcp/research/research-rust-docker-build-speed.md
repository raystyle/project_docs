---
name: research-rust-docker-build-speed
description: 研究先例：Rust Docker 增量编译正规方案——cargo-chef / buildkit cache mounts / sccache / dev 容器形态（rdg-mcp 编译提速行动清单）
project: rdg-mcp
status: done
tags: [research, rust, docker, cargo-chef, sccache, buildkit, compile-speed]
---

# Rust Docker 增量编译正规方案（Web 道研究）

> 触发（用户裁定 2026-12-06）：「研究正规的 rust 增量编译开发 docker
> 服务方法 提升编译开发速度」。研究日期：2026-12-06。
> 证据：cargo-chef README（LukeMathWalker，★2.8k）、sccache README
> （mozilla，★8k）、Docker Build Cache 官方文档。

## 四层方案对照（按开发形态选，不是全上）

| 方案 | 解决什么 | 形态 | rdg-mcp 适用 |
| --- | --- | --- | --- |
| **cargo-chef** | 镜像构建层缓存：依赖编译与业务代码分离 | Dockerfile 三段 prepare→cook→build | ✅ prod 镜像（依赖层不随业务改动重编） |
| **BuildKit cache mounts** | target/ 目录持久（RUN --mount=type=cache） | Dockerfile RUN 修饰 | ✅ prod 构建提速；dev 用 volume 已覆盖 |
| **sccache** | 跨构建编译产物缓存（ccache 形，S3/本地盘） | 编译器包装器 | ✅ 可选：CI 与多容器共享；单机 dev 收益小 |
| **dev 容器（bind mount + cargo-watch）** | 开发热加载（我们已有） | 长跑容器 + volume | ✅ 已运行（PoC-2 起的形态） |

## cargo-chef 标准形（prod 镜像正确姿势）

三段式——依赖编译独立成层，业务代码改动不触发依赖重编：

```dockerfile
FROM rust:1.94-bookworm AS chef
RUN cargo install cargo-chef --locked
WORKDIR /build

FROM chef AS planner
COPY . .
RUN cargo chef prepare --recipe-path recipe.json

FROM chef AS builder
COPY --from=planner /build/recipe.json recipe.json
# 依赖编译层：只依赖 recipe.json（Cargo.toml+lock 骨架），改业务不触发
RUN cargo chef cook --release --recipe-path recipe.json
COPY . .
RUN cargo build --release -p rdg-app
```

优势 vs 我们手搓的「占位 lib.rs + cargo fetch」：

- chef 的 recipe.json 自动抽取 workspace 全部 manifest 骨架
  （我们手写占位 + 5 个 COPY Manifest，多 crate 加一碰就漏）
- chef cook 编译**全部依赖到目标 profile**，比 cargo fetch（只下载）
  多赚一层「依赖二进制缓存」——业务层 COPY 后只重编业务 crate
- 判例：chef 明示「不要本地跑」（prepare 会覆盖文件）——只在
  Dockerfile 内用

## BuildKit cache mounts（prod 构建层内提速）

```dockerfile
RUN --mount=type=cache,target=/build/target \
    --mount=type=cache,target=/usr/local/cargo/registry \
    cargo build --release -p rdg-app && \
    cp target/release/rdg-app-cli /out/
```

- target/ 与 registry 挂 cache mount：跨次构建共享（不走镜像层）
- 语法要求 BuildKit（docker 29 默认有）；`# syntax=docker/dockerfile:1`
  头行保险
- 判例：cache mount 与 multi-stage 组合时，产物要显式 cp 出来
  （层缓存不进最终镜像）

## sccache（跨容器/CI 共享编译缓存）

- 编译器包装器：RUSTC_WRAPPER=sccache cargo build
- 后端可选 **S3**（rustfs 直接当后端！bucket 里存编译产物指纹）
- 适用场景：CI 多 runner、多容器并行构建、跨机共享
- rdg-mcp 判定：单机 dev 容器已用 target volume（增量即本地），
  sccache 收益在 CI 与「dev/prod 双容器共享依赖编译产物」——
  可选后置，不急

## dev 容器形态（我们已对的）

- bind mount 源码 + named volume 挂 target/（Linux 原生 FS）
- cargo-watch 监听业务 crate 目录
- 我们缺的：dev 容器重建后 target volume 里的依赖产物与新
  toolchain 不匹配会全量重编——toolchain 锁定（1.94.1）已缓解

## rdg-mcp 行动清单（从本研究的落点）

1. **prod Dockerfile 换 cargo-chef 三段式**（替代手搓占位 rlib 方案
   ——占位方案已有一次 mtime 复用翻车判例，chef 是正规解）
2. **prod 构建加 cache mounts**（target + registry 两挂）
3. dev 容器维持现状（bind mount + cargo-watch + target volume）
4. sccache 后置：CI 接入时再评估（S3 后端连 rustfs 的方案已记）
5. 判例归档：cargo-chef 不本地跑；cache mount 产物要 cp 出；
   chef recipe 覆盖 workspace manifest 骨架（多 crate 免手抄）
