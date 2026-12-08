---
adr: true
title: splashshell-fork-adapter-customization-precedents
status: accepted
date: 2026-12-07
tags: [splashshell, adapter, mcp, ipython-precedent, config-dir, preload]
---

# SplashShell fork:适配器目录定制 + REPL 预载的先例选型

## 背景

SplashShell fork(raystyle/SplashShell)需要让用户在应用数据目录自定义适配器(YAML + 集成脚本),目录可由环境变量指定;并让各 REPL 运行时(python/node/bun/pwsh)可预载第三方库且改库不重编译。初版把 polars 硬编码进 integration.py,用户否决——要求"yaml 和集成脚本解耦,自己到应用数据目录自定义配置"。

## 决策

对照 IPython/Jupyter 先例(ipython/ipython 16.8k★,REPL 配置域事实标准;jupyter/jupyter_core 继承其配置目录层)落地两机制:

1. **目录优先级链** `--adapters-dir` > `SPLASHSHELL_ADAPTERS_DIR` > `~/.splashshell/adapters`——与 IPython 的 `--ipython-dir` > `IPYTHONDIR` > `~/.ipython` 同构(docs/source/development/config.rst)。
2. **预载用受限 DSL 而非任意代码**:`SPLASHSHELL_PRELOAD` 逗号分隔 `module [as alias]`,经适配器 YAML 的 `process.env` 下发,集成脚本各自以原生机制导入(import_module / require→server.context / Import-Module)。**否决** IPython `exec_lines` 式任意代码行——攻击面大一档;**否决** PYTHONSTARTUP 式文件路径——仍是"脚本承载行为",没解耦。

跨进程一致性(本 fork 特有,超出先例):proxy 把解析到的目录以 `--adapters-dir` 显式传给 worker——worker 的干净环境来自用户令牌而非 proxy 进程环境,否则两边解析出不同适配器集。

## 备选方案

- **Jupyter `JUPYTER_PREFER_ENV_PATH` 式多源加权**:被否——单一变量链更简单,IPython 0.13 deprecate 多余变量时同样理由("complexity and confusion … not worth the aesthetic improvement")。
- **环境变量目录缺失时报错**:被否——静默降级到内嵌基线 + 一行 WARNING(先例 Jupyter #318:静默回退不可发现;默认目录缺失保持静默,因为那是全新安装的正常态)。
- **jshell 也做脚本级预载**:被否——jshell 是 regex-prompt + init-none(无集成脚本),预载走纯 YAML(CLASSPATH env + command_template 覆盖),不为它新增脚本管线。

## 后果

- 正面:改预载列表 = 改一行外部 YAML,不碰脚本不重编译;Az.* 预载使首条 AI cmdlet 免 30–70s 冷导入;机制经先例审查(IPython import_module 坑、Jupyter 缺目录告警坑均已修入)。
- 负面/成本:外部覆盖 YAML 必须是全量定义(无增量 patch),升级 fork 时需与内嵌 YAML 人工对齐;`SPLASHSHELL_PRELOAD` 是约定不是 schema 字段,新脚本型适配器要自觉实现;重库预载推迟 ready(prompt_start 不限时等待,天然免疫但不报错)。
- 测试锚(下轮 refine 验证):`--test` 内 18 项新断言(优先级 6 + 缺目录 3 + 机制内容门 9);`--adapter-tests` 契约 python 6 / node 5 / bun 6 / pwsh 9;端到端预载四家 + SPLASHSHELL_ADAPTERS_DIR 全链路已验。
- 实现落点:master @ 1bc487a + 33eb900(机制与先例修复)、测试 commit(本轮);上游同步时 npm/ 与 release.yml 保持零改动。

## 改名判例(2026-12-08,t7x 通告)

SplashShell → **ActShell**(CodeAct + Shell):GitHub raystyle/ActShell(旧 URL 重定向)、本地 D:\repos\actshell、二进制 actshell.exe 0.16.0(tag act-v*)、env ACTSHELL_PRELOAD/ACTSHELL_ADAPTERS_DIR、配置 ~/.actshell/、部署 %LOCALAPPDATA%\Programs\actshell。改名提交 f3fd649。

**对 vault 的意义**:本笔记域(splashshell/)与 [[decision-0022-uv-only-managed-python]]、[[tracking-tailnet-domains]] 里的 "SplashShell" 是改名前历史语境——引用时知道它就是 ActShell 即可,**不做批量改名**(vault 是 append-only 历史,改名会断 [[wikilink]] 语义);新笔记一律用 ActShell 名。三仓 runtime 统一标准(2026-12-07 定稿)的第三仓即此仓。
