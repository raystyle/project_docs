---
project: harness-plugins
tags: [pitfalls, script-face, run-55, rust-script]
---
# script 扩展面坑清单(run #55 pitfalls)

来源:vulnforge executor.rs/execute-machine.rs 实读 + rust-script 0.36 本机验装。

1. **execFile 死锁**:Windows 上 spawn Rust 子进程禁 execFile 形(缓冲死锁)——我们用 std::process::Command + status() 天然安全,但**别用 output() 收大输出**(同缓冲家族);stream 思想:vulnforge 用 spawn+stream 收,我们脚本面输出走 stdout 直传(不收集,让 CC 直接读)
2. **path 注入重写**:脚本内 `harness_call = { path = "@HARNESS_CALL@" }` 占位;运行时重写为实际 crate 源码路径——**寻址三级**:env `HARNESS_CALL_SRC` > 同仓 `crates/harness-call`(向上找) > 报缺位。重写发生在临时副本(不污染原脚本;vulnforge 同形)
3. **rust-script 缺位降级**:warn+指路(cargo install rust-script)+exit 0(外挂判例);**但脚本自身编译错误 = 脚本的问题**,透传 exit code+stderr(不吞)
4. **依赖白名单**:脚本 cargo 块只许 `harness_call`(path)+无其他网络依赖(脚本面定位=引擎扩展,不是自由依赖沙箱);lint 时检查,违规 advisory 警告(不硬拦,谁的地盘谁做主)
5. **首跑冷编译**:依赖 harness_call path 编译分钟级(rust-script 缓存后秒级);CLI 提示"首跑编译中"勿当卡死;遥测 span 记录脚本编译+运行总耗时(区分冷热的成本)
6. **信封纪律**:脚本输出不强制信封(vulnforge 强制 AgentResult 是因为消费方是状态机;我们消费方是 agent/人,直接 stdout);遥测在外层包 span(script 名/exit/总耗时)
7. **shebang + 元数据头**:`#!/usr/bin/env rust-script` + `//! name/description` 头(lint advisory 检查存在);script new 骨架自带
8. **Windows 文件锁**:rust-script 编译缓存与 target 锁;同仓并发跑两个脚本可能锁冲突——首版不管(单脚本串行是常态),文档披露
9. **测试形**:仓内 fixtures 脚本(minimal.rs 只调 harness_call 一个纯函数)+ lint 红绿测试(缺头红/合规绿);spawn 缺位降级测试(PATH 清空形)
10. **验收形态**:`harness-call script run fixtures/minimal.rs` 出正确输出;rust-script 从 PATH 撤走时 warn+exit 0;script new 生成的骨架可跑

## 验收形态(汇总)

- script run 实弹:fixtures 脚本调 harness_call::util 纯函数,stdout 出值
- script lint:缺 //! 头 → advisory 红;合规 → 绿
- script new:骨架落盘,骨架可直接 run
- 缺位降级:PATH 撤 rust-script → warn + exit 0
