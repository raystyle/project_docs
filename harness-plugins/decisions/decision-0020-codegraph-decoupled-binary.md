---
project: harness-plugins
tags: [decision, codegraph, decoupling, plugin-architecture, harness-call]
---
# decision-0020: codegraph 拆为独立外挂二进制,不进 harness-call 主包

**status**: accepted
**date**: 2026-12-06

## 背景

codegraph 研究裁定 MVP 栈(tree-sitter + 六语言 grammar + petgraph)给主二进制带来 +10-15MB/+1-2min 编译。用户裁定方向:能否拆为插件解耦体积。

## 决策:外挂增强二进制形(ast-grep/alint 同款先例)

仓内已有成熟的"外部门"先例——ast-grep(code_anchor 用)、alint/rumdl(lint 用):binary 缺位警不阻门,check_tool 检测+安装指导。codegraph 沿此形:

1. **主二进制零膨胀**:harness-call 不引 tree-sitter;`harness-call graph code` 改为**派发器**——找 `harness-call-codegraph`(PATH → ~/.config/harness-plugins/bin → 仓内 target),找到就转发子命令(defs/refs/callers/callees/impact/map),缺位时一行警告+指路安装命令(与 code_anchor 的 warn 完全同形,fail-open)
2. **新 crate `harness-codegraph`**(同仓 workspace):tree-sitter 六语言 + petgraph,独立编译产物;发布形 = scripts/bin/ 第二平台目录 + CI artifact + setup check_tool 检测
3. **插件面**:config 插件 scripts/bin/ 收其二进制(体积进 config 包不进核心分发);setup.sh `check_tool harness-call-codegraph "cargo install --path crates/harness-codegraph(或 releases 下载)"` 
4. **缓存**:图索引落 `.claude/codegraph.json`(gitignore,同 flows.db 项目自持形),git 提交时间戳失效判定(与 graph.rs 时间源同判例)

## 判例依据

- **体积正交**:statusline/hook 主链路不需要代码图——重依赖跟着用它的功能走,不跟着仓走
- **外部门纪律已验证**:ast-grep 缺位时 code_anchor 警跳过,零事故;alint 缺位时 lint 警不阻门——fail-open 生态位已存在
- **编译时长**:CI 三平台 ×2min 额外,拆出去后主仓 CI 不动
- **先例对齐**:briancai/sdsrss 两参照都是独立 CLI;gh-mcp 的 graphify 也是服务端独立件

## 后果

- 正:主二进制维持轻量(单二进制分发原则不破);codegraph 可独立迭代发版(不用 bump config 主版本);缺位降级路径已验证
- 负:两二进制版本协调(codegraph API 变更需主二进制派发器兼容);多一个安装步骤(setup 检测+指导,不自动装)
- 后续:graph code 派发器进 harness-call(小改);harness-codegraph crate 走 adr 流程落地(implement 派 evo:impl worktree)
