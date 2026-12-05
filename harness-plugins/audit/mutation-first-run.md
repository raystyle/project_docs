---
project: harness-plugins
tags: [audit, mutation]
---
# audit 缺口③闭环:mutation 首轮(cargo-mutants,relations.rs,2026-12-05)

## 结果:7 caught / 104 missed(6.3% mutation score)

**104 个变异存活 = relations.rs 的测试盲区实锤**:删掉整个函数体(replace doc_gates_echo with ())测试都不红——lint relations 引擎的 17 个 kind 无一有单测锚,全部靠六面 lint 的运行时红绿(集成态),变异在单测层不可见。

## 判读

- 这不是『测试烂』,是**测试形态错配**:relations 引擎的测试面是 evo lint: 6 面全绿(skills/sessions/memory/evo/relations/alint) 全流程(红态实弹),不是单测——mutation 工具看不到集成门
- 但数据揭示真缺口:**引擎函数无单测层**,改坏一个  为  只有六面 lint 恰好踩到那个分支才红。风险:lint 引擎自身回归靠眼缘
- 修法方向(下轮):relations.rs 纯函数(glob_match/has_word 类)补单测;dispatch 表补『红态注入』型测试(喂坏声明看输出)

## 工具判例(补)

- cargo-mutants 默认 scratch 模式(--in-place 会重写源行尾)
- 结果产物 mutants.out/{missed,caught,timeout,unviable}.txt + outcomes.json
- 全仓跑太慢:按模块单文件跑(-f),CI 增量策略(PR 改动面)
