---
title: ccoe-agent 2026-12-09 全天开发实录(R1-R5+自省+余账清)
date: 2026-12-09
tags: [devlog, ccoe-agent, rsi, hc-tools]
---

# ccoe-agent 2026-12-09 开发实录(日结)

> 接 [[ccoe-agent/devlog]] §01-06(R1-R4 详录)。本页=R5(hc 工具族)+自省+余账清的收口记录。

## R5:herdr hc 工具族(26 枚)

**上游研究**:kevmo314/herdr-mcp(25 工具 MCP server)→ 我们选原生薄壳形(eve-ccoe 判例 0022:execFile 一次一调,非上游常驻 JSON-RPC 桥)。

**交付**:26 枚工具(ls/get/run/send/wait/read/keys/interrupt/kill/rm/label/keep/put/templates/exec/file_read/file_write/file_edit/machine_list/status/gui_host/app_ls/app_status/app_commands/app_do/app_shot)+ lib 2 件(hc-core 含 base64 解码与非零退出 JSON 恢复面;herdr-app 含 GUI 探测共库)+ SKILL 3 枚(gui-host 方法论/terminal-ops 手册/window-ops 手册)。

**分层原则(owner 定)**:description=触发语义;hint=工具返回内当场判据;SKILL=高级工作流。三层互为指针不重复、不超工具域(零外部系统噪音)。

**坑史(R5 过程全录)**:
1. `--json` 尾部追加会被位置参命令吞(必须旗标区前置)——批量 python 补丁又咬 10 枚(引号剥离),回滚重修
2. **MSYS 路径转换**:跨机 exec 到 Windows,`/FI` 类斜杠旗标被 Git-Bash 转 `C:/Program Files/Git/FI`→`--env MSYS_NO_PATHCONV=1`
3. **pgrep -f 自指**:探测命令行含 "herdr-app" 匹配自己→`-x` 精确名
4. **ssh pwsh 引号地狱三层**:直接 `& "路径"` 转义失败→Join-Path 形;带参 JSON 的 `-Command` 引号被 bash 反引号替换吞→**终形=EncodedCommand(base64 UTF-16LE)+do 的 JSON 参数单引号包裹**
5. execFile 非零退出时 err.stdout 藏结构化 JSON(hc 常用非零码带 JSON 错)——hcCall 恢复面
6. **send 护栏判据三轮才收敛**:argv[0] 不行(宿主 shell≠前台)/foreground.name 不行(core 只给 agent 标前台,sleep 类 null)——**终判据=status.app 有无**(非 agent 台恒空)
7. blocked 语义三层补齐:description(wait≠成功/get 查 blocked/read 转告)+SKILL 工作流表+绝不 force
8. CLI `--bg` 是开关(默认前台)——bg 参数方向曾写反

**深度 gap 补齐**(agent 覆盖测试+我侧对拍后):run 补 env/outlive_parent/keep/rm/no_parent 五参;exec 补 env;put 补 text 直传;app_shot 新枚;SKILL 补 herdr.space 进空间+children 的 HC_TERMINAL_ID 隐性依赖。

## 自省闭环(RSI 第一圈完整形)

agent 自审 26 工具,七发现(带证据),我逐条独立复现验收:

| 发现 | 复现 | 处置 |
| --- | --- | --- |
| A. send 对 shell 台零护栏(静默注入) | ✅ | **修**:status.app 护栏,双控过 |
| B. run 返回体无 first_message 字段(SKILL 教验不存在的东西) | ✅ | **修**:判据改 turn>0+屏面 |
| C. wait 返回 reason 二义(exit/status) | 记录 | SKILL 下轮补 |
| D. blocked 全流程未测(唯一空核心路径) | 承认 | 明日受控实验 |
| E. hook filePath/path 键名 | 已修 | 单测锁键名——记 |
| F. 坏 SKILL 锁死热载链 | 已实证 | 编译期诊断——backlog |
| G. 未测面(wait output/children/outlive 等) | 诚实 | 明日补测单 |

**覆盖测试**:agent 自测 25 枚矩阵(23✓+1△+1✗→修)+我侧基线对拍(hostname/终端数/空间数全一致)。

## 验收方法论沉淀(本日新增判据)

- 探针文件清理注意 zsh glob 连坐(一个不匹配模式整条 rm 失败)——分次或逐个
- 正控探测消息发真 agent 台,用户收到=放行证明(副作用可忽略形)
- agent 的自省发现按「独立复现成立的才修」收——与判例 #107/#109 同族

## 明日批

R3/R4/R5 归档四件套(vault)+git init 首提交+D 受控 blocked 实验+G 补测单+C/E 小修+F 编译期诊断立项。

关联:[[ccoe-agent/devlog]] · [[ccoe-agent/adr/adr-0001-builtin-tools-and-real-bash]] · [[ccoe-agent/adr/adr-0002-herdr-status-protocol]]。
