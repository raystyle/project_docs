---
adr: ADR-0011 → [[decision-0011]]
title: 死代码清理:knip 扫描三死文件删除 + ccoe_cli devDeps 去重
status: accepted
date: 2026-12-03
tags: [decision, adr]
---

# 死代码清理:knip 扫描三死文件删除 + ccoe_cli devDeps 去重

(原 harness-call adr.db;2026-12-04 迁入 vault,内容零改动)

状态: accepted
日期: 2026-12-03

## 背景

用户令「清理项目多余的文档和死代码」。文档面已由 ADR-0008 → [[decision-0008]]/0009 两轮清完;本轮收窄到代码级死代码。标准工具先例 = knip(webpro-release/knip,TS 死代码检测标准形:unused files/exports/dependencies 三面),本机实证道 bun x knip 直扫。

## 决策

1. **knip 扫描坐实三类死代码,全删**:src/lib/hostsync.ts(挂账未接线的纯函数切片,零 importer;sync verb 诚实桩不依赖它)、src/lib/keyring.ts(D46 移植件从未接线)、src/lib/kvstore.ts(D35 移植件从未接线)——git 历史可溯,云域批收编时按需复活
2. **ccoe_cli devDeps 去重**:eslint 四件(@eslint/js/eslint/eslint-plugin-local-rules/typescript-eslint)+ globals 与仓根 package.json 双份,lint 门在仓根跑——ccoe_cli 只留 typescript + 三 @types
3. **不删的 knip 发现**(带理由基线):28 个 unused exported types = zod 推导类型导出(消费方类型面,刻意公开);115 个 unused exports 多为跨文件候选 API(命令面元数据),删除属行为变更非清理,超出本轮边界;host.ts 注释引用同步清

## 备选方案

- 全量清 115 个 unused exports——否决:大量是 CLI verb 面函数,删除即功能变更;死代码清理不做行为变更
- ts-prune——否决:维护弱于 knip,knip 已是标准形

## 后果

正:ccoe_cli 减 362 行死代码 + 4 个重复 devDeps;knip 命令入清理工具箱(bun x knip --no-exit-code)
负:云域批收编时 keyring/kvstore/hostsync 需从 git 历史翻回(挂账在案)
验证锚:下轮 refine 复扫 knip,三文件不在报告;typecheck/40 测试/build/门禁全绿保持
