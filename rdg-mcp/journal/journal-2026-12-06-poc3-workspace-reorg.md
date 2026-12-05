---
name: journal-2026-12-06-poc3-workspace-reorg
description: PoC-3 战报：workspace 三 crate 重组（rdg-core/rdg-types/rdg-app）全绿收官——热加载回路不回退、编译经济学落地
project: rdg-mcp
status: done
tags: [journal, poc, workspace, rust, reorg, hot-reload]
---

# PoC-3 战报：workspace 三 crate 重组（2026-12-06）

> 目标：编译经济学落地（research-rust-workspace-compile-strategy
> 裁定）——为 PoC-4 检索内核物化铺好 crate 边界。
> **结论：五条验收全绿，热加载回路不回退。**

## 验收结果

| # | 标准 | 结果 |
| --- | --- | --- |
| 1 | 三 crate（rdg-core/rdg-types/rdg-app） | ✅ 77 文件重组提交 96da420 |
| 2 | default-members = rdg-app | ✅ 日常 cargo build 只编 app 链 |
| 3 | 热加载回路不回退 | ✅ 跨网三面全绿（ping/storage roundtrip/MCP initialize），`"app":"rdg_app"` 新名生效 |
| 4 | 单测分布 | ✅ rdg-core 内存假存储 roundtrip 单测绿（框架无关逻辑随 core） |
| 5 | CLAUDE.md 命令面 | ✅ -p 形态更新 |

## 结构终态

```text
poc/poc1-loco-mcp/
├─ Cargo.toml           # workspace：members=crates/*，default-members=rdg-app
├─ crates/
│  ├─ rdg-types/        # wire DTO 单源（echo/storage roundtrip 起步）
│  ├─ rdg-core/         # 框架无关核：StorageOps trait + roundtrip 纯逻辑
│  │                    # + 内存假存储单测——PoC-4 检索内核落位处
│  └─ rdg-app/          # Loco 壳：controllers/workers/hooks/mcp 挂载/migration
└─ deploy/              # Dockerfile.dev + compose（-s shell 形态）
```

## 判例链（四条，workspace 化特有）

1. **include_dir! 按 cargo CWD 解析**（非 crate 根）：mailers 模板
   路径要 `$CARGO_MANIFEST_DIR` 前缀展开
2. **bin 名出现三处须同步**：`[[bin]]` 定义 / 入口 `use` /
   **cargo-watch CMD**——漏 CMD 服务静默停（容器活着但无监听）
3. **Loco config 发现根是 CWD**：config/ 在 crates/rdg-app/config/，
   须 `cd crates/rdg-app && cargo run`
4. **cargo-watch `-x` 只接 cargo 子命令**：`cd ... && ...` 复合命令
   报 "no such command: cd"——用 `-s`（shell 形态）

## 编译经济学实证

- PoC-2 时代单 crate：任何改动全量重编单 crate（含全部业务代码）
- 现在：改 rdg-app 只重编 app + 链接；rdg-core/rdg-types 冷却
  （PoC-4 后改业务代码不触发 zvec/llama.cpp/reader 家族重编）
- 重组代价：一次搬迁 + 四判例；收益从此复利

## 下一步（PoC-4）

检索内核物化进 rdg-core：zvec vs lancedb(S3) 对比 PoC +
CPU 嵌入吞吐实测（Qwen3 Q8/Q4 vs gte-small 级小模型）。
