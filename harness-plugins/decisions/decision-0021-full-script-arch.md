---
project: harness-plugins
tags: [decision, full-script-arch, rust-script, materialization]
---
# decision-0021: 全量脚本化架构——harness-call/codegraph 脚本化,config 插件承担预热编译与物化安装

**status**: accepted
**date**: 2026-12-06

## 用户裁定

harness-call 与 harness-call-codegraph 全部脚本化(.rs 单文件 + 内嵌 cargo 块);claude code runtime 插件(config)负责:预热编译(warm cache 预先建立)+ 物化库模式安装部署(crate 源码物化到本机,rust-script path 依赖)。

## 实测支撑(2026-12-06 本机)

| 形 | 延迟(每调用) |
|---|---|
| 预编译二进制 spawn | ~52ms |
| rust-script warm(依赖 serde_json) | ~111ms 首查后 34ms |
| rust-script warm(依赖全量 harness-call crate) | **34ms**——比二进制还快(缓存产物直 spawn,零 cargo 元数据查询) |

冷路径(依赖变更/新机):分钟级编译——由 config 插件预热环节吸收(见下),交互路径永远 warm。

## 架构(四件)

1. **脚本化拆分**:crates/harness-call → tools/*.rs 单文件脚本族(statusline.rs/hooks.rs 派发壳/lint.rs/graph.rs/flow.rs/trace.rs/release.rs/script.rs;codegraph 同形拆 codegraph.rs 或整体保留一个脚本)。每个脚本内嵌 cargo 块,依赖物化库(path 注入 @HARNESS_CALL@ 形,rust-script --gen-cargo-only 或宿主重写)
2. **物化库模式**:harness_call lib crate 源码物化到本机固定位(~/.config/harness-plugins/lib/harness-call;codegraph 同位)——插件分发源码,运行时 rust-script 编译,产物缓存于 rust-script 自身缓存;引擎升级 = 更新物化源码 + 失效缓存
3. **config 插件三职责**:a) setup.sh 物化库安装/更新(源码拷贝 + 版本戳) b) 预热编译(setup 末尾跑一遍各脚本建立 warm cache;新机首装即热) c) 派发壳(harness-call 兼容入口:找 rust-script+物化库,转发子命令——旧命令面零破坏)
4. **回滚面**:预投放二进制路径保留一个版本周期(判例回退);彻底稳定后 scripts/bin 退役

## 连带影响(必须同轮处理)

- hook.sh/harness-call-render.sh 的寻址序改写:物化脚本位 > PATH > 仓内(fail-open 不变)
- setup-harness-call.sh 大改:编译安装段 → 物化+预热段
- CI:三平台编译 job 改为脚本冒烟(rust-script 存在性 + warm 一次)——不再产 artifact
- 遥测/遥测面零变化(脚本 main 里照发)
- LAN 分发:各机只需 rust-script + config 插件;无 Rust 机器仍需预编译产物通道(判例回退口)

## 风险

- rust-script 缓存失效面(依赖树 hash 变化即重编译):物化库版本戳联动失效,预热只在安装/升级时跑
- 环境依赖:全机要 rust-script(cargo install);无 Rust 机器(pve)走回退口
- 热路径边界:statusline 10 分钟降采样 + hook 每 34ms spawn 可接受(实测);CC 事件风暴时 hook 串行无锁问题(文件锁判例已在 pitfalls)
