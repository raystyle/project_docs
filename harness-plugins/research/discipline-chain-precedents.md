---
project: harness-plugins
tags: [research, discipline-chain]
---
# 写作纪律链业界先例研究(2026-12-05)

七条纪律链(写前查规则/改有规则/写有流程/读有流程/新写有参照/参照有记录/写完有验证/验证有流程)的业界对标。

## github/spec-kit(153k stars,官方 SDD 工具包)——最强先例

| 我们的纪律 | spec-kit 同形物 |
|---|---|
| 写前查规则 | **Constitution**(项目宪法,内存 /memory/constitution.md;plan 阶段强制 Constitution Check——违例 ERROR) |
| 改必有规则 | Constitution 非协商(non-negotiable),冲突自动 CRITICAL |
| 写必有流程 | /speckit-specify→plan→tasks→implement→converge 严格序;各命令独立可审查 |
| 写完必有验证 | **converge 循环**:implement 后收敛检查,报告 Converged 才许过 |
| 验证必有流程 | quality gate 挂 extension hook(workflows 面自动跑);bug 修复独立三步(assess/fix/test)终态 verdict verified/partial/failed |
| 动态约束 | extension runtime events(生命周期事件钩)+ hooks.before_* (命令前钩子)+ preset(组织/合规标准强制) |

## spec-kitty(1.7k,Charter 治理)

Specs 告诉 agent 建什么;**Charter 治理怎么建**——git-native missions + enforceable workflows + 工程标准。与我们 rules(治理面)+ skill(流程面)同构。

## 判定

- 七条纪律链在业界全部有同形物,无生造概念;我们独有优势 = **程序化更强**(spec-kit 的 constitution 靠 prompt 遵守,我们的规则靠 paths 域自动载入 + md-guard 程序 deny)
- spec-kit 用 markdown 模板 + prompt 纪律;我们用 hook + lint 程序门——同一哲学不同执行深度
- 待吸收:converge 循环(实现后收敛检查)可补进 refine 骨架;constitution 的 gates 形可丰富 evo.json 声明

参照记录进 vault,同域新写先查此笔记。
