---
adr: ADR-0007 → [[decision-0007]]
title: 首役补完:system-lint 八查消融 + hooks 治理
status: accepted
date: 2026-12-03
tags: [decision, adr]
---

# 首役补完:system-lint 八查消融 + hooks 治理

(原 harness-call adr.db;2026-12-04 迁入 vault,内容零改动)

状态: accepted
日期: 2026-12-03

## 背景
首役(42cb8f1)只消融了四件体系工具,system-lint 8 查与三 hook 留存;第三/四/五役标准确立后按新标准补完。

## 决策
- system-lint.mjs 8 查全吸收 relations(skill 面/质量/hook 面/孤儿/断链 → project_skills_shape/hook_shape/doc_gates_echo)
- guard-dangerous/verify-evidence/with-node 删;危险命令转 permissions.deny
- ADR md 迁 harness-call adr(sqlite 本地);skill 消融(用户裁定):self-reflection → dev 插件 evo/reflect skill

## 备选方案
保留双轨(md 正本 + db 检索面)——否决:双源编号撞车(0006 两义)已实证漂移。

## 后果
正:标准统一到五役形;负:ADR 历史文档引用消融物(scan_exclude 豁免,历史陈述非当前使用)。
