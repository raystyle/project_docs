---
project: harness-plugins
tags: [research, rust-script, cache-gc, deep-study, decision-input]
---
# rust-script 缓存机制深度研究(源码+坑史+演进,2026-12-06)

深度档三面(src 全读/issues/commits)+ 本机实测(1.5GB 缓存解剖)。服务于 decision-0021 全量脚本化的缓存与 GC 设计。

## 机制真相(源码级)

**双层缓存**:projects/\<id\>/(Cargo.toml+脚本副本快照)+ binaries/release/(共享 target-dir,`<pkg>_<id>.{exe,d,pdb}` + build/ 148 crate 中间物 405MB——所有脚本共用,依赖编译一次全脚本复用,34ms warm 的原因)。

**缓存键(main.rs:683 compute_id)**:文件脚本**只 hash 绝对路径**(Sha1 截断 24hex),不 hash 内容——同路径改内容原地覆盖(无泄漏);**移动/改名 = 新 id,旧 id 整目录成孤儿**(#125)。表达式模式才 hash 内容+依赖。

**双门新鲜度(main.rs:415-440)**:rust-script 自管门(binary ctime ≥ 脚本副本 mtime 且 ≥ manifest mtime → 直 spawn 零 cargo)→ 门不过才 cargo build(cargo 增量决定)。ctime 优先 fallback mtime(#108 Windows 判例)。

**清理现状**:每次运行末尾顺带清 projects/ 超 7 天目录;**binaries/ 零清理**(孤儿 exe/pdb 永生,我方 1.5GB 实测);--clear-cache 原子弹全删。六年演进从未做过 GC(#10/#125 open,维护者只修 clear 的 bug)。

**致命坑 #122/#162(open PR 未合并)**:path 依赖源码变化**不触发失效**——新鲜度只看脚本自身与 manifest,物化库改了源码脚本照跑旧依赖。PR #162 修法:manifest 有 path 依赖就跳过自管门、信 cargo(维护者弃"stat 依赖树 mtime"——每跑一遍走树太贵)。**我们必须自带此补丁**(物化库正是 path 依赖)。

## 本机实测补充

- 同 stem 内容变更 v1→v3:hash 不变复用同条目(cargo 判重编译)✓ 安全
- 改名 gc-probe-a→b:新旧条目共存 ✓ 泄漏源确认
- .d 文件含完整依赖闭包(物化库全部源文件清单)
- 66 projects vs 152 exe:孤儿已存在

## 我方 GC 设计裁定(用户令"学习 GC 机制")

**标记-清扫 + 年龄兜底**(弃纯分代/引用追踪:分代误杀月跑脚本;引用追踪方向反了——.d 是产物依赖谁,我们要的是谁是根):

1. **根集 = 物化脚本注册表** `~/.config/harness-plugins/registry.json`:每脚本 {name, path-hash, 物化版本戳}——根是"注册过的物化脚本"(封闭已知集,与 rust-script 任意文件的差异)
2. **标记**:GC 时(setup/升级后触发,**不挂每次运行**——避开每跑 walk 开销)标活 projects/\<id\>/ + binaries 的 `<pkg>_<id>.*` 三件套
3. **清扫**:未标记的孤儿产物删;build/ 共享中间物不动(cargo 指纹自管,标记成本高收益低)
4. **年龄兜底**:registry 记上次标记时间,连续 N 次 GC 未标记 + 超 7 天 → projects 兜底清
5. **版本戳联动失效**:库升级 = 更新物化源码 + registry 戳 + 主动失效(删产物/touch 脚本副本)——#162 逻辑 + 版本戳双保险防 stale

**继承清单**:双层缓存/共享 target-dir/ctime 优先/Defer 失败回滚/manifest 覆写触发/#162"信 cargo"。
**避开清单**:路径即 id(用户项目脚本移动即孤儿)/binaries 无清理/每次运行挂清理。

出处:main.rs:192-198/227-268/288-296/415-440/469/683-735;platform.rs:47-51;consts.rs;issues #10/#122/#125/#152/#24;PR #162。
