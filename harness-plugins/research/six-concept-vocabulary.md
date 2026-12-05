---
project: harness-plugins
tags: [research, vocabulary, flow]
---
# 六概念词表业界对照(2026-12-05)

流程体系六概念(用户点题):边界/锚定/覆盖/目标/门禁/产物。业界流程系统词汇对照:

## 对照表

| 我们的概念 | 本仓现形 | Bazel 同形 | GH Actions 同形 | spec-kit 同形 |
|---|---|---|---|---|
| 边界 boundary | flow 节点 write glob(flow-guard deny) | visibility(目标可见域)+ strict deps | permissions(job 权限收窄) | 无直接同形 |
| 锚定 anchor | graph 边(事实源→派生物,STALE=锚漂移) | label(//pkg:target 唯一锚) | id/uses(job 锚) | constitution 引用 |
| 覆盖 coverage | spec 文件×规则匹配 + md_governance 白名单 ⊇ | query 覆盖分析(为什么重建/不重建) | needs 传播闭包 | 规则覆盖率(spec verify) |
| 目标 goal | flow 节点(带 deps 的待完成单元) | target(构建目标) | job(带 needs) | command(/speckit-*) |
| 门禁 gate | lint 六面 + hook deny + ship 五门 | 无内置门(build 即验证) | required check(merge 门) | quality gate + convergence |
| 产物 artifact | flow 状态 + vault 笔记 + 测试输出 | declared outputs + implicit outputs | outputs(step 输出串联) | spec/plan/tasks/评估 md |

## 关键发现

1. **六概念在我们体系已有完整对应物**且比业界单点工具更齐全:Bazel 无内置门(靠外部 CI)、GH Actions 无产物溯源(graph 无)、spec-kit 无边界约束(prompt 层)
2. 词汇唯一性风险:我们「锚定」在 graph 语境是事实源锚,在 vault 语境是 backlinks 锚——同词两义;建议规则块定形:锚=事实源(Bazel label 同形),vault 引用关系叫链接(wikilink)
3. Bazel 的 strict deps(目标只能依赖声明过的)与我们 flow-guard(只能写声明过的)是同构概念——业界名 dependency hygiene / sandboxing;我们的 deny 理由文案可借鉴其报错哲学:告诉用户怎么补声明,不是只说不行
4. GH Actions 的 required check + branch protection = 门禁的程序化保护(不过门不许合并)——我们的 ship 五门同形,但我们的门也护 pre-commit(编辑时点),比它早一步

## 吸收动作(轻)

- evo-governance 规则块加一行:六概念词表定形(边界/锚定/覆盖/目标/门禁/产物的本仓唯一含义)
- flow-guard deny 文案已是“怎么补声明”哲学,保持

参照:bazel.build common-definitions(label expansion/visibility)、actions/runner、spec-kit README(quality gate/convergence)。
