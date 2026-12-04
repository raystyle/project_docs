---
adr: ADR-0001 → [[decision-0001]]
title: 目标运行时 = hc 编排 + herdr-app mod
status: accepted
date: 2026-11-09
tags: [decision, adr]
---

# 目标运行时 = hc 编排 + herdr-app mod

(原 harness-call adr.db;2026-12-04 迁入 vault,内容零改动)

状态: accepted
日期: 2026-11-09

## 背景

ai-ccoe 的功能要集成进 herdr 生态。集成面侦察(`.reference/` 快照证据)给出五条路径:

- **A** herdr-app mod 包:纯 JS(QuickJS),零编译,UI 全能力(面板/窗格头/浮块/弹窗/含活终端的浮窗),但逻辑随窗口亡;
- **B** herdr-core(`hc`)OpenRPC 编排面:32 方法(terminal.run 父子树 / send / wait / 事件流 / 跨机 / 文件 / 文档),外部编排器与 app 平权(app 自己只用 8/32);
- **C** herdr-app 控制通道:外部脚本驱动 app,无自定义 UI;
- **D** fork app 源码:Rust+Zig+vendored gpui 栈,维护重担;
- **E** 小接口:programs.json / OSC 7501 / hc 模板。

herdr-app 不带 core,启动找外部 `hc` 经 OpenRPC 连接;官方文档自荐 A+B 组合姿势(hc 起终端打 `--label herdr.space=<id>`,终端自动领养进 app 空间/标签)。

## 决策

1. 目标运行时定为 **A+B 组合**:编排走 hc,UI 用 mod 呈现。
2. 不 fork herdr-app 源码(D 仅引擎级诉求才启用);herdr-runtime 是独立产品线,出局。
3. 编排后端先用独立 TS 服务(ai-ccoe 存量续命;herdr-example service.js 范式由 mod 探测拉起),逐域下沉 hc 原语,以"hc 能否原生覆盖"为退役判据,不长期养两套原语。

## 后果

- herdr-ccoe 的产出形态:`mods/` + `layouts/`(herdr-winapp 为范本)+ 编排服务。
- ai-ccoe 原语域(agents/mesh/pipes/streams/tasks/shares)逐域对照 hc 原语,hc 覆盖者退役。
- 后台常驻不依赖 app 窗口:走 hc 终端(关窗不死)或外部服务。
- Windows 注意:mod `exec` 只认 PATH / `.cmd`(herdr-example 坑清单)。
