---
adr: ADR-0005 → [[decision-0005]]
title: 仓内 Claude 开发体系(会话反哺闭环)
status: accepted
date: 2026-11-27
tags: [decision, adr]
---

# 仓内 Claude 开发体系(会话反哺闭环)

(原 harness-call adr.db;2026-12-04 迁入 vault,内容零改动)

状态: accepted
日期: 2026-11-27

## 背景

本仓的 Claude 配置此前只有"静态资产"(skills/rules/memory)——会话产生的数据(transcript)用完即弃,踩过的坑靠 memory 判例手工沉淀,没有系统的反哺闭环。同时 vulnforge 仓已实践出一套"归档→量化→自省→晋级"的开发体系(intent-trace / self-reflection / REVIEW 正本 / reviewer 独立审查),需要决定是否引入本仓以及以什么形态引入。

## 决策

1. **会话反哺闭环五件套**(全仓内实现,蓝本 = vulnforge,按本仓约定适配):
   - **归档**:SessionEnd hook(`.claude/hooks/archive-session.mjs` 经 `with-node.sh` 跨平台找 node)增量镜像 transcript 到 `.claude/sessions/<id>.jsonl`——字节游标追加防全量重写,`.jsonl` 实体 gitignore(transcript 可能带粘贴密钥),`INDEX.md` 指针进 git
   - **量化**:`tools/intent-trace.ts`(node `--experimental-strip-types` 直跑)trace 每个 Edit/Write 的驱动 prompt + thinking,输出每文件"何时、为何、按什么顺序改"的轨迹;transcript 按不可信输入对待,剥离 CSI/OSC 控制序列
   - **自省**:`self-reflection` skill——量化画像 → 五类信号(重复指令/术语纠正/边界裁定/卡壳重试/中断集群)→ 晋级裁定 → 验证指标 → 指纹候选表(corroborations ≥2 强制裁定,单次事件是噪声、两次独立出现就是模式)
   - **守卫**:`guard-dangerous.mjs`(PreToolUse deny:危险命令 + 本仓红线[布局文件写入 / pvesh 写动词 / qm·pct 销毁面];rm 走**保护路径表**模型[safe-rm 先例,2026-12-01 裁定]:只拦根/盘符根/系统目录/用户家/删全,具体路径放行——字面拦 `rm -rf` 会逼出 find -delete 绕行])+ `verify-evidence.mjs`(Stop observe:代码面新于最近 commit 提醒跑门禁)
   - **审查**:仓根 `REVIEW.md` 正本(blocking/report/never-report 分级)+ `reviewer` agent(独立新上下文,规则从 `git show main:REVIEW.md` 读——变更不能修改自己的检查)
2. **与 vulnforge 的差异**(服从本仓 CLAUDE.md 分工):自省结论落 `docs/planning/dev-system-notes.md`(非 `.research/`);晋级落点多一层 **memory 判例**(Windows 陷阱/远端坑);测试经 `ccoe_cli` vitest `--root` 仓根跑(仓根无 package.json);vulnforge 的 guard/verify 原文不搬,红线按本仓事故史重写(布局红线/PAT 纪律/submodule 指针入 blocking,中文文档入 never-report)。
3. **体系一致性门禁**:`tools/system-lint.mjs` 五查(skill 面/hook 挂载/CODE_DIRS 存在性/测试面/自省落盘契约)——孤儿 hook、skill 缺 SKILL.md、落盘契约断链这类资产图漂移在 lint 面拦截。
4. **guard 的拦截出口设计**:守卫拦 agent 命令,不拦脚本通道——被拦时的既定出路是把命令写成脚本文件 scp 到远端执行(留痕、可审)。这是特性不是绕过:guard 面向"模型即时行为",人工复核过的批量操作走文件通道。

## 备选方案

- **vulnforge 原样照搬**:否决——两仓约定不同(本仓 docs 三分离、中文文档、memory 判例面),照搬会把 `.ad_records/`/`.research/` 结构带进来与 docs 治理冲突。
- **只做静态资产强化(不加 hook/工具)**:否决——没有归档就没有分析原料,没有 lint 就没有资产图守恒;用户明确要"intent trace 自省"。
- **guard 加远端目标白名单豁免**:否决——守卫保持内容级判断(危险模式),不按目标放行;批量破坏性操作走脚本通道 + 人工确认,单一通道更可审。

## 后果

- `.claude/` 从静态配置升级为带反哺闭环的体系;CLAUDE.md 导航与 `.claude/README.md` 分工总纲同步更新。
- 每会话结束自动归档(transcript 落仓);首次自省(2026-11-27,session 4807f693)画像:91 文件 274 事件,热点集中在 work-state(21)/gh-mcp 源码(15×3)/statusline 链(services×8),重复指令最高"再增加一个工具" 64 次(事件级归并口径,非用户重复输入 64 次)。
- 晋级纪律与判例固化走 self-reflection skill 流程;后续 ADR 的原料来自自省结论,不再是"想起来才写"。
