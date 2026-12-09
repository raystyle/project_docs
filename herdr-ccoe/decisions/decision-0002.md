---
adr: ADR-0002 → [[decision-0002]]
title: ai-ccoe 迁移策略 = 子域先行
status: accepted
date: 2026-11-13
tags: [decision, adr]
---

# ai-ccoe 迁移策略 = 子域先行

(原 harness-call adr.db;2026-12-04 迁入 vault,内容零改动)

状态: accepted
日期: 2026-11-13

## 背景

ai-ccoe(AI Cloud Centre of Excellence,云计算卓越中心,TS 单仓 v0.9.0,git 干净 @ `df75b19`)整体含:actl 多云执行面(AWS/阿里云/腾讯云/CF)、`plugins/` 原语域(agents/mesh/pipes/prim/shares/streams/tasks)、`knowledge/` 文档治理(adr/req/concepts/双链索引)、`src/commands/herdr.ts`(REQ-056,spawnSync 调 herdr CLI)。整体迁入会带入与 herdr-app 集成无关的多云死重。

## 决策

1. 先迁 herdr 相关子域:`plugins/` 原语域 + herdr 命令面 + `knowledge/` 文档治理(REQ/ADR 编号体系随之并入 `docs/`)。
2. 多云执行面(actl 的云 SDK 部分)缓迁/不迁,留在 ai-ccoe。
3. 迁移源 pin:`main@df75b19`。

## 后果

- herdr-ccoe 定位升级:参考档案(`.reference/`)+ 文档(`docs/`)+ 开发区(mods/layouts/编排服务)。
- `herdr.ts` 的 spawnSync 轮询式编排升级为 hc 原生编排(run/send/wait/label/events)。
- CLAUDE.md 同步新定位。
