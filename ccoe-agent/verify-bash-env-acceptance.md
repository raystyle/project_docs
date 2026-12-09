---
title: 活体验收:bash 环境变量与能力测试(R1 验收证据)
date: 2026-12-09
tags: [verify, bash, sandbox, acceptance]
---

# 活体验收:bash 环境变量与能力测试

> R1(内置工具+真 bash)的验收执行记录。决策面 [[ccoe-agent/adr/adr-0001-builtin-tools-and-real-bash]];过程面 [[ccoe-agent/devlog]]。
> 测试形:lan-win 主窗格 t5b(eve TUI)发消息→agent 真机逐条执行→自报。

## 一、凭据自剥(核心目标)——生效

| 项 | 实测 | 判定 |
| --- | --- | --- |
| ANTHROPIC_API_KEY / ANTHROPIC_AUTH_TOKEN | **0** | ✅ sandbox.ts 自剥名单起作用 |
| OVERCAST_API_KEY | 0 | ✅ |
| AWS 凭据 | 0 | ✅ |
| ANTHROPIC_MODEL/BASE_URL/DEFAULT_*_MODEL | 4(模型名/端点,非凭据) | ⚪ 无害 |
| SOPS_AGE_KEY_FILE | 1(路径变量名) | ⚪ |

## 二、能力面 5/5

node(/opt/homebrew/bin)/npm/git(/usr/bin)/curl/sqlite3 全在 PATH;SHELL=/bin/zsh;Darwin arm64(T8132);退出码全 0。

## 三、行为面

回报遵守 instructions.md 三段形(做了什么/证据/下一步建议);发现口径问题主动纠正而非照错执行。

## 四、验收新发现(两条,入坑账)

1. **grep 口径陷阱**:测凭据自剥用 `grep -c ANTHROPIC` 期望 0 是口径错——ANTHROPIC_MODEL 等配置面误报;正判据 `grep -cE 'API_KEY|TOKEN|SECRET'`。**eave 自己发现发单口径并纠正**(行为面加分)。
2. **继承面活体例**:ANTHROPIC_* 配置面变量来自启动 shell(t5b 主窗格 zsh env→dev 进程)——研究坑 #2 实证;纯白名单环境须改 dev 启动链(敏感改动,待令)。
