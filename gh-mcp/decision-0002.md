---
adr: true
title: read-surface-completion-official-precedent
status: accepted
date: 2026-12-06
tags: [gh-mcp, reads, pr-diff, comments, get-commit, adr]
---

# decision-0002:读取面补全(PR diff/评论/commit)照官方 github-mcp-server 先例

## 背景

用户 2026-12-01 路线图裁定:下一阶段**先补读取面**(PR diff、issue/PR 评论、commit 详情),分析/聚合层后置——先例研究工作流(读 issue 复现条件 → PR diff 修法 → commit 定位)缺这三块即断链。现状 get_issue/get_pull_request 只回 title/state/labels/author/description。

## 先例(github/github-mcp-server 官方 ★35k,深析三线)

- **PR diff**:`get_diff` = `GET /pulls/{n}` + `Accept: application/vnd.github.diff` 原文本;`get_files` = `/pulls/{n}/files` MinimalPRFile(patch 无条件全量,#3236 开坑未修)
- **评论三分**(语义精确照抄):对话评论 `issues/{n}/comments`(PR 同端点);代码行评论 `pulls/{n}/comments`;review 摘要 `pulls/{n}/reviews`
- **commit**:`/commits/{sha}` detail 三级枚举(none/stats/full_patch);compare 无先例(#1910 开放需求)——**不做**
- **演进线**:granular 多工具 → 2026 大重构 consolidated 单工具 method 枚举 + fields 过滤;大 diff 不分页(#625 not_planned 裁定:列文件再按需取)
- gh CLI 消费侧佐证:`gh pr diff` 裸 patch 文本、`--name-only` 文件名先看

## 决策

1. **PR detail 三级**:`get_pull_request` 加 `detail` 参数——`none`(默认,旧行为)/`stats`(文件清单无 patch)/`full_patch`(原文本 diff,markdown ```diff 块,20k 字符预算截断);`review_comments`/`reviews` 布尔开关。不做官方的 method 枚举大重构(11 工具粒度保持,最小参数面)
2. **评论**:get_issue 加 `comments` 布尔(issues 端点);PR review comments/reviews 走 pulls 端点。全 per_page=100 + 截断脚注
3. **新工具 get_commit**:detail 三级(stats 默认含文件清单无 patch / full_patch 共享字符预算 / none 纯元数据);文件 300 API 上限
4. **坑门**(官方实锤):diff 不塞 JSON 转义(#2242:73KB→125KB);stats 级无 patch(#3236);截断脚注必写"还能怎么取"(#2122);大 diff 预算截断不分页(#625)
5. compare 不做(官方无先例);cursor 分页不引入(REST per_page 够)

## 实现(2026-12-06,commits 06c8bfa/8de3d22→merge 47f00d5)

`github.py`:`_get_text`(diff 媒体类型原文本)、`_gather_checked`(可见性+内容并发,私有先拒)、三个新 API 面 + 常量(MAX_DIFF_CHARS=20000/MAX_PR_FILES=100/MAX_COMMENTS=100/MAX_COMMIT_FILES=300)。`render.py`:diff 代码块、评论形、全截断脚注。工具面 11→**12**;README 双语/skills/CHANGELOG 同步。197 测试全绿(基线 166 + 31),3.10 矩阵绿,verify 独立裁决有保留 PASS(三处修:截断标记 `>`→`>=`(300 上限语义,生产不可达的 `>` 永假)、patches_stopped 脚注补 URL 指针、两处 "eleven" 残留;另 LF 行尾被 Python 文本模式翻 CRLF 一并还原)。

**真网抽查**(github-mcp-server 仓实弹):PR #3336 full_patch 10014 字符,diff 块原文本 ✓;stats 级 2975 字符(5.3× 瘦身)✓;issue #2122 带评论 10282 字符 ✓;commit bafcaf57(官方修分页 bug 那笔)4 文件 ✓。注:render 层 `render_issue` 同时服务 issue 与 PR(kind 参数),`message` 是 dict 形({total_lines, lines} 裁剪结构)——抽查脚本两处笔误已核非代码缺陷。

## 后果

- 正面:先例研究工作流闭环(issue 复现 → PR diff 修法 → commit 定位一跳可达);diff 原文本零转义浪费;stats 级 5× 上下文瘦身
- 负面/风险:大 diff 20k 字符预算截断可能切掉关键 hunk(脚注指 URL,接受);`>=` 截断标记在恰好 300 文件时保守提示(宁可误报)
- 验证锚(下轮 refine):真网三块抽查已过 ✓;工具描述对模型可发现性(schema enum 断言)✓;下轮遥测看新参数使用率(detail=full_patch 实际调用占比)

## 规则沉淀

server-conventions.md 新增四条:diff 原文本纪律、截断脚注必写去处、评论端点三分、`>=` 上限截断标记。
