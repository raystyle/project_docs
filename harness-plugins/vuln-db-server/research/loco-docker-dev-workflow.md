# Loco+Docker 分离开发研究(vuln-db-server /evo:adr,2026-12-07)

**status**: accepted
**需求原话**: "loco前后端没有分离开发,研究loco配合docker快速开发的正规流程"

## 核心结论:本仓已在官方正形上,缺的只是"把 dev 形写成第一公民"

loco.rs 官方旗舰参考 examples/reference_spa 即 React 19 + vite + TanStack Query + ts-rs bindings——与本仓栈完全同构。官方裁定的分工:

- **Dev = 双进程原生跑,不进 docker**:terminal 1 `cargo run --bin xxx-cli -- start`(:5150);terminal 2 `cd frontend && pnpm dev`(:5173,proxy /api → 后端)
- **Prod = 单源单二进制**:frontend build 打进镜像,Loco spa 中间件托管;`cargo loco generate deployment docker` 生成多阶段镜像
- 官方 vite.config.ts 形:loadEnv 读 PORT 与后端 get_env 对齐;判例(CHANGELOG 1.2.0)proxy 硬编码 5150 而 PORT 被覆盖时静默全错——本仓 VITE_API_TARGET 已规避
- Bindings 再生成 = cargo test 副作用,committed 进 VCS,CI 断言零 diff——本仓已同形

## Docker 场景(需要容器时)

- compose override 形:docker-compose.dev.yml 仅覆盖后端服务(bind mount 源码+named volume 挂 target/ 防 Windows bind 慢);前端永远本机 vite(HMR 进容器无收益)
- vault rdg-mcp 研究既有判例:dev 容器 = bind 源码+named target volume;prod 提速 = cargo-chef 三段+BuildKit cache mounts(勿混入 dev)

## Windows 本机+lan-linux 适配裁定

- 前端:本机 vite dev,proxy 指 VITE_API_TARGET(本地后端或 lan-linux compose)
- 后端:日常本机 `cargo run -p vuln-db-app`(官方 dev 原生形);lan-linux compose 留给集成/部署验证
- 数据面:本地 dev 用本地 SQLite(vuln-db.toml);不挂生产数据卷

## 坑清单

1. proxy 端口硬编码 vs PORT 可配(官方 1.2.0 修)——本仓 VITE_API_TARGET 已规避
2. Windows bind mount target/ 跨 OS 慢——named volume 或本机原生跑
3. vite build 不做类型检查——本仓已 tsc -b && vite build ✓
4. dev 期 /api 代理 + /ui base 并存——base:"/ui/" 已正确(ADR-015)

## 最小落地方案(默认零代码改动)

1. runbook"开发流"节升格:双终端原生跑为第一公民,docker compose 标注"仅集成/部署"
2. docker-compose.dev.yml 可选 override(仅后端服务,若需容器后端)
3. vite.config.ts 维持现形(变量名口径差异记一行注释)
