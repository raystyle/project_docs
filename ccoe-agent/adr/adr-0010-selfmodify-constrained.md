---
name: adr-0010-selfmodify-constrained
title: ADR-0010 约束自修改工具(只许工具改 agent/ 文件)
status: accepted
date: 2026-12-10
tags: [adr, ccoe-agent, self-modification, constraints]
---

# ADR-0010 约束自修改工具

## 裁定(owner 原话)

「参考自修改的方法,是否开发约束的自修改工具?只能用工具改项目的文件」+ 粘贴 eve 官方 self-modification 文档。

## 现状判定(源码级)

- eve 自带 local self__modify 子 agent(dev 期自动挂载):自然语言→直接改 agent/ 源文件→热加载;仅 localDev() 会话可见;无自带约束面(HostSandbox 全权)
- 我们已挂载(t5b 工具面清单实证)
- 差分需求:约束形=「只能用 write_file/edit_file 工具改 agent/ 树;bash/shell 写禁用」——bash 写绕过 tslint/mdlint(hook 只盯工具调用)

## 决策:约束自修改子 agent(自建 selfm,不替换官方)

结构:subagents/selfm/(agent.ts + instructions 宪法)
机械约束三层(不靠提示):
- 文件白名单:agent/ 树 + scripts/;agent/data/ 外数据、.eve/、.git/ 拒(hook 扩闸)
- bash 写拦截:含 >/>>/tee/sed -i/cp/mv 指向 agent/ 即拒
- 三闸保留:typecheck+测试+热载日志;.md 即生效;.ts 失败保旧

## 与官方形态关系

- 官方 local=无约束全权(单人本地人盯);remote=PR 形(生产,我们不挂)
- selfm=约束本地形:同热加载+三层机械闸

## 关联

[[ccoe-agent/adr/adr-0005-keeper-subagent]] · [[ccoe-agent/adr/adr-0007-team-personas]](第七岗:自修改操作员)
