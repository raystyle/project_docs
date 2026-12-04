---
adr: ADR-0010 → [[decision-0010]]
title: 对照业界先例改进配置面:rules 30 行纪律与 re-inject 成本
status: accepted
date: 2026-12-03
tags: [decision, adr]
---

# 对照业界先例改进配置面:rules 30 行纪律与 re-inject 成本

(原 harness-call adr.db;2026-12-04 迁入 vault,内容零改动)

状态: accepted
日期: 2026-12-03

## 背景

用户令「对比研究业界先例 改进项目」。检索域:Claude Code 配置组织(RULES/CLAUDE.md 组织);头部先例 = abhishekray07/claude-md-templates(principles.md,引 Anthropic 官方 + HumanLayer + claude-code#32057/#23478/#45587 实测)与 lailai0916/lailai0916.github.io(AGENTS.md map + .agents/rules path-scoped 索引形)。

## 决策

1. **rules 单文件 ≤30 行、全仓 3-8 文件**(先例:rule 文件随 tool result re-inject,30 调用 × 11 文件实测烧 46% 上下文;成本 = 文件 token × 调用次数):herdr-app-ops 45→38 行、skill-authoring 49→17 行(晋级纪律移总纲职责);全仓 8 文件 180 行达标
2. **map 与 rule 严格索引关系**(先例:"Don't restate their content;extend the file itself"):CLAUDE.md 15 行纯索引已合规,保持
3. **path-scoped 触发语义入坑清单**:paths 只被 Read 触发(#23478);globs 键 = 无条件全量(官方陷阱)——关键红线不依赖单 rule 触发(布局红线已有 VIEWS-GUIDE/rule/skill 三入口)
4. skill 正文体量纪律(skill-authoring rule)对齐先例 ≤500 词与渐进披露

## 备选方案

- 布局文件写入加 settings.json deny(硬强制)——否决:deny 是子串匹配,不精确(判例 b761ccd rm 面误拦逼出绕行);红线靠三入口覆盖已足
- 采纳 mitos(SQLite+Qdrant ADR 检索)——否决:功能与 harness-call adr 重叠

## 后果

正:rule 注入成本可控(8 文件全 path-scoped、行数达标);每 rule 单主题;skill-authoring 只管编写、晋级纪律归总纲
负:30 行纪律要求判例深挖走 references,rule 正文牺牲部分上下文(可接受,渐进加载本就是既定方针)
验证锚:下轮 refine 抽查 rules 行数不超标、无新增无 paths 或 globs 键误用的 rule 文件
