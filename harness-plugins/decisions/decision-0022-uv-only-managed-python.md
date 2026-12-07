---
adr: true
title: uv-only-managed-python-fleet
status: accepted
date: 2026-12-07
tags: [runtime, uv, python, fleet]
---

# decision-0022:uv 正门管理 python——only-managed 全 fleet 统一

## 背景

runtime 统一标准三仓定稿(harness-plugins/herdr-ccoe/SplashShell,2026-12-07):python 走 uv 正门(uv 自管解释器/venv/PEP 723),系统 python 不装包(PEP 668 管制)。需求:uv 如何设置用户默认 python 且不破坏系统 python。

## 决策

各机用户级 uv 配置设 `python-preference = "only-managed"`:
- Windows:`%APPDATA%\uv\uv.toml`(追加,不动已有 index 配置)
- Unix:`~/.config/uv/uv.toml`
- 版本默认交给 uv 自动下载(managed 目录);项目精确版用 `.python-version`(`uv python pin`,工作目录→用户级解析链)

## 备选方案(否决理由)

- `UV_PYTHON` 环境变量:优先级压住一切含项目 pin,禁用(坑 #1)
- `uv python install --default`:experimental,Windows 遮蔽(#9817/#23131)、旧版忽略(#21125)、rc 不生效(#15237)多坑,否决
- 默认偏好 `managed`:行为不连贯(#11039 维护者认可 only-managed 为 workaround),不用
- python-build-standalone tarball(t7x 临时态):不留长期,uv 落地后弃

## 后果

**positives**:五机实证 uv run 全解析 managed python(win: D:\agent-runtime\uv\python\3.12.14 / linux: ~/.local/share/uv/...3.12 / mac: ...3.13 / pve: ...3.11 / ubuntu: 3.12.15),系统 python 原样隔离(uv managed 自带 EXTERNALLY-MANAGED 标记;不碰 PATH 不碰注册表系统条目)。
**negatives**:无 pin 首跑及离线机需先下载 managed python(fleet 已预装 3.12 化解);`uv init` 曾有无视 only-managed 的坑(#10766),抽查项。
**验证锚**:下轮 refine 抽查 uv init 行为;新机接入清单加"uv.toml only-managed + uv python install 3.12"。

来源:docs/concepts/python-versions.md + configuration-files.md + crates/uv-python-types/src/request.rs(优先级链);坑史 #11039/#9817/#23131/#21125/#15237/#10766;本机与四 LAN 机实弹。