---
project: harness-plugins
tags: [research, rust-script, vulnforge-precedent, architecture]
---
# rust-script 架构先例研究:vulnforge 实读(2026-12-06)

用户令方向:把 harness-call 变为 rust-script 架构的框架,参考 D:\repos\vulnforge。

## vulnforge 的真实架构(ADR-004 + src/rs/ 实读,纠正"全脚本化"误解)

三层分工,引擎从不脚本化:

1. **物化基础库 vf_rust_lib**(编译 crate):AgentResult 信封/原子错误七词集/rustls 双配置/状态机模板/HTTP/payload/OOB——"脚本作者调构造器,无外部注册表无知识库"
2. **内容物 exploit.rs**(rust-script 单文件):`#!/usr/bin/env rust-script` + `//!` 元数据头 + ```cargo 依赖块(依赖几乎只有 `vf_rust_lib = { path = ... }`);一个漏洞一个脚本;状态机化模板强制(rs_edit lint 查 Machine::new 存在性)
3. **宿主执行机**(TS/pi 扩展):executor spawn rust-script(stream 收集,execFile 死锁判例)+ cargo 块 path 重写(跨机源码位置无关)+ lint→spawn→parse 状态机 + 超时 kill 兜底 + rs_new 骨架生成 + rs_search(FTS5 检索)+ rs_export(zigbuild 交叉编译导出)

关键语义:**rust-script 是"内容物的运行时",不是"引擎的替代"**——vf_rust_lib 与执行机都是编译产物;变成 .rs 的是业务脚本(exploit),引擎为它们提供信封/模板/兜底。配置分层(pi 数据目录全局 + workspace .vulnforge.json 覆盖)+ vf_init 幂等环境检测(检测 rust-script/cargo 就绪,缺项 MISSING+指引)。

## 映射 harness-call:裁定方向

harness-call 已具备宿主形(hook 派发/命令摊平/遥测信封/fail-open);对齐 vulnforge 三层:

| vulnforge | harness-call 对应 | 状态 |
|---|---|---|
| vf_rust_lib 物化库 | harness_call lib crate(模块面) | 已有 |
| 宿主执行机(TS) | harness-call 二进制(spawn 面/超时/遥测) | 已有 |
| exploit.rs 内容物 + rust-script 运行时 | **缺**:脚本面——单文件 .rs 工具脚本,rust-script 拉起,内嵌 cargo 块只许依赖 harness_call(path 注入) | 本轮新裁定 |

**新命令面设计(草案)**:
- `harness-call script run <path.rs> [args]`:spawn rust-script(PATH 探测 + 版本探测 15s 超时判例),脚本内 `harness_call = { path = "..." }` 由派发器重写为本机 crate 位(跨机位置无关,vulnforge executor.ts:91 同形);遥测 span 包裹(script 名/耗时/exit);rust-script 缺位 warn+指路(外挂判例)
- `harness-call script lint <path.rs>`:`//!` 元数据头 advisory + cargo 块连续性 + 信封存在性(结构化输出一行)
- `harness-call script new <name>`:骨架生成(#! 头+//! 头+cargo 块+遥测信封模板)
- 脚本归宿:项目 `.claude/scripts/*.rs`(gitignore 或进 git 由项目定);skill 生态位 = 项目定制扩展(本仓 lint/relations 之外的项目专属检查、一次性数据搬运、flow 节点的小工具)——**引擎不迁脚本**,脚本是引擎之上的用户扩展面

## 判例(从 vulnforge 直接吸收)

- execFile 死锁:Windows 上 Go/Rust 子进程用 execFile 会死锁——spawn+stream(vulnforge 实弹教训,我们 subprocess 面同风险)
- path 重写注入:脚本作者写占位 path,运行时重写——源码位置无关
- 内容物/引擎/宿主三分:引擎编译分发不变,内容物脚本运行时编译,宿主管兜底
- rust-script 缺位 = 环境项不是错误(vf_init MISSING+指引;我们 warn+exit 0)

## 与上轮混合架构裁定的合并

上轮判定(hook/statusline 热路径必须预编译)依然成立;vulnforge 先例补上了正确形态:**不是把现有命令改写成脚本,而是新增脚本扩展面**——harness-call 从"工具集合"升格为"框架"(引擎+脚本运行时),工具本身保持编译态。
