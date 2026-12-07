---
adr: true
title: herdr-app-lan-win-remote-lan-mac-space
status: accepted
date: 2026-12-07
tags: [decision, adr, herdr, remote, fleet]
---

# lan-win herdr-app 正式远程连 lan-mac herdr core(远程 space 形态)

## 背景

需求原话:"我们的herdr app在lan-win上,先正式远程连到lan-mac的herdr core上,本地的界面看不到"。事实:herdr-app GUI 只装在 lan-win;lan-mac 跑着 hc 会话(workspace w9,含 eve dev TUI);lan-win 界面看不到 lan-mac 的会话。第一方先例 = herdr-app 官方 skill 文档(`herdr-app --skill`)远程 space 章 + ops skill window manual 的 `--machine` 形。

## 决策

1. **远程空间形态**:`herdr-app do space.new --name "lan-mac eve" --machine lan-mac --folder /Users/ray`(第一方标准形)——folder 在远端,space 内 tabs/splits 全落远端机器;`--focus false` 可后台建不抢焦点。
2. **机器层是前置**:远程 space 依赖 hc 机器注册(lan-win 的 hc 里 lan-mac 已 `state: connected`,经 `hc machine ls` 验);连接真身是 hc 的 ssh 道,herdr-app 只是显示面。
3. **远程分格**:`herdr-app do pane.split --pane <远程pane址> --direction right`——pane 地址跨机带前缀(`lan-mac/p…`),split 落在远端;远端台从本机 hc 侧 `hc send <台>` 送命令同样通(同一 core)。

## 坑清单(实勘)

| 坑 | 根因 | 避法 |
|---|---|---|
| "本地界面看不到" ≠ 连接断 | hc 机器层 connected,但 herdr-app 无绑定该机的 space——**显示面与机器层是两层** | 建远程 space 即显,无需动 hc |
| 旧 `herdr` 多路复用器 pane(如 w9:p2)在 herdr-app 里看不到 | herdr(旧 multiplexer)与 herdr-core(hc)是**两套系统**,herdr-app 只显示 hc 的台 | 要进界面的台用 hc/herdr-app 建,不用旧 herdr |
| files/changes 面板空 ≠ 远程 bug | ccoe-files/ccoe-changes mod 数据源 = **聚焦 pane 的 cwd + git**;聚焦台 cwd=/Users/ray(非 git 仓)必空 | 聚焦切到 git 仓内的 pane,10s 内面板自动刷 |
| ccoe-changes mod `watchFolder(root)` 不带 `on` 参数 | mod 代码次要缺陷:远程时文件夹监听失效,仅剩 10s 定时刷新兜底 | 可接受;后续修 mod 时给 watchFolder 补 on |
| lan-win PowerShell 引号层层剥蚀 | ssh → pwsh → exe 参数转义丢引号 | exe 调用用 `cd $env:…; .\xxx.exe` 形,不用 `&` 内联引号串 |
| `herdr pane split --current` 失败 | 需 HERDR_PANE_ID env(agent Bash 里没有) | 直传 pane_id 参数形 |

## 备选方案

- lan-mac 装 herdr-app GUI:否决——需求明说 GUI 在 lan-win,远程 space 是第一方标准形态。
- 旧 herdr 多路复用器会话整树搬进 herdr-app:否决——两套系统,应新台走 hc。

## 后果

正向:lan-win 一个界面统看全舰队(本机 + lan-mac + lan-linux + lan-ubuntu 全部远程 space 已在位);后续任何机器的会话同形接入。
负向:ccoe-changes/ccoe-files 的 watchFolder 远程监听缺陷挂账(10s 轮询兜底可用);跨机 peek 后 keep-as-tab 有边角(上游 issue,ops skill 已记)。

## 验证锚(下轮 refine 对照)

- 远程 space 建立后 `herdr-app ls` 里 `machine: "lan-mac"` 且台址带 `lan-mac/` 前缀 ✓(2026-12-07 实证)
- 视觉验收:lan-win 截屏见 eve TUI + 分割格 + Files/Changes 面板有数据 ✓(2026-12-07 截屏 /tmp/herdr-verify.png)
- 聚焦切远程 git 仓 pane 后 10s 内 changes 面板出内容 ✓
