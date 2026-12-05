---
project: harness-plugins
tags: [research, ast-grep, code-search, requirements]
---
# ast-grep 与代码图搜索先例 + 需求映射解法(2026-12-05)

## 三层代码搜索谱系

| 层 | 工具 | 匹配什么 | 本仓用途 |
|---|---|---|---|
| 文本 | ripgrep | 正则字符串 | Grep 工具道(日常) |
| **结构** | **ast-grep(sg)** | **AST 节点,模式=代码同构形($ 大写通配)** | 需求→代码映射(本轮新解) |
| 语义图 | gh-mcp graph | 跨仓调用链/耦合面(build+query) | 先例研究深潜 |

ast-grep 先例实读(8k 星,tree-sitter 基,本机 0.51.3):模式是普通代码形(),非正则非 DSL;YAML 规则可成 lint(scan 面);--rewrite 改写面。

## 关键贯通(用户裁定):ast-grep = 需求映射代码的机械道

audit 缺口①(需求→测试锚)的解法:**决策笔记的验收形态写成 ast-grep 结构模式,模式即锚**——

- 验收形『hook 面 fail-open』→ 模式 `catch_unwind($$$)`(结构上必须存在)
- 验收形『每命令有遥测锚』→ `telemetry::start($NAME)` 计数对齐命令面
- 验收形『deny 形 hook 有 deny reason』→ `"permissionDecision": "deny"` 结构出现

流程:需求(ADR 第 1 节)→ 结构模式列(决策笔记)→ `ast-grep -p` 跑仓 → 命中=锚存在,零命中=验收失败。**文本 grep 误报/漏报(注释里的字符串也中)在结构层消失。**

实弹三例(本仓):
1. `telemetry::start($NAME)` → 精准列五命令锚(statusline.render/graph/lint/release/trace)
2. hook 面函数签名模式 → 八 hook 处理函数全列(与 dispatch 表对得上)
3. Option 返回函数模式 → 精准命中(无一处文本误报)

## 落法(下轮)

- audit skill 需求覆盖面升级:验收形态=ast-grep 模式,映射检查机械化
- relations 新 kind 可选:`code_anchor` 声明 {pattern, min_hits} 进 evo.json,lint 时 ast-grep 验(引擎外部门形,同 alint 模式)

## 判例

- ast-grep 模式里的 $$$ = 多节点(参数列表/语句块),$X = 单节点——同正则 . 与 .* 的区分
- 需求映射用 -p 单模式即够;成套规则上 scan + YAML(规则进 git)


## 辅助搜索面(追补同日)

七面(即时搜/改写/规则/自测/调试/过滤/报告)实弹验过;关系规则(inside/has+constraints)是文本搜索做不到的包含关系证明;宏内 KV 模式坑与 /tmp 规则文件坑入判例;工具道分工:rg→run→scan→graph 四层。
