---
name: decision-0001-repo-boundaries
description: 治理裁定：rdg-mcp 仓的文件文档边界——vault 为知识单一真源、本地 md 白名单三件、PoC 归 poc/ 目录、不自建工具走 harness-plugins
project: rdg-mcp
status: accepted
tags: [decision, governance, boundaries, md-guard]
---

# decision-0001：rdg-mcp 仓文件文档边界

**日期**：2026-12-05 ｜ **状态**：accepted

## 背景

rdg-mcp 进入实现期（PoC-1 已起骨架）。之前会话曾把研究文档误写
本地后纠正（用户裁定「归档到 brain 不存本地」）；本仓起步必须
先定边界防止再次发散。本仓无任何自建工具（tools/hooks/脚本零个），
gov 流程的「消融」面为空——治理形态 = **从零按插件形态起步**
（新机零自建：装插件即全套）。

## 决策

1. **知识单一真源 = brain vault**：research/prds/decisions/plans/
   journal 全住 `rdg-mcp/` 子目录，本地不写第二份
2. **本地 md 白名单三件**：README.md / CHANGELOG.md / CLAUDE.md
   （md-guard deny 白名单制，白名单外 .md 一律指路 vault）
3. **PoC 布局**：`poc/POC<N>-PLAN.md`（计划随仓走）+
   `poc/poc<N>-<slug>/`（实验体）；结论不留在 PoC 目录内，
   回写 vault `journal/`
4. **仓自建工具面 = 零**：lint/graph/trace/session-archive 全走
   harness-plugins 插件（harness-call）；未来有工具需求先查
   插件面再考虑自建（gov 对照表纪律）
5. gitignore 边界：模型（*.gguf）/索引（index/ .know-index/）/
   秘密（.env*）/数据库/Claude 本地态（.claude/state/）不进版本
6. git 基线提交：README + CLAUDE + .gitignore + PoC-1 骨架

## 备选方案

- **研究文档存本地 docs/**（reader_rs 形）：否决——用户裁定
  vault 是归档地；本地 docs/ 会形成第二真相
- **PoC 也进 vault**：否决——实验体是代码，必须 git 可复现；
  但结论（知识）进 vault，双轨各归其位
- **自建 lint 脚本**：否决——harness-call lint 六面已覆盖

## 后果

**正面**：知识可检索（vault 全文/语义）、仓极简（99 文件全部
有归属）、新机起步 = git clone + 装插件；避免 reader_rs 式
巨型 docs 树的维护负担。
**负面**：跨系统查阅（写代码时查研究结论需过 vault MCP）——
由 Loco 自带 skill 进仓（poc1 的 .claude/skills/loco/）部分缓解
（框架知识本地化）；rumdl 对生成物 skill 文档报噪声（豁免处理，
手写面为零容忍）。
