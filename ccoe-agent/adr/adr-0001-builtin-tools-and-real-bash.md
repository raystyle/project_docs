---
adr: true
title: adrs-tools-native-builtin-and-real-bash
status: accepted
date: 2026-12-09
tags: [adr, tools, sandbox, bash]
---

# ADR-0001:初始工具全用 eve 内置集成,零自定义声明;bash 必须走 HostSandbox 真 shell

## 背景

ccoe-agent day-one 需要定工具面与执行面。eve 框架自带内置工具组(defaultTools),且 sandbox 有两档:默认 just-bash(JavaScript 假 shell+虚拟 FS)与 HostSandbox(真机直跑)。owner 需求:「eve 的初始工具都要集成,然后需要真 bash」。

## 决策

1. **工具面**:不设 `defaultTools:false`,`agent/tools/` 零声明——bash/read_file/write_file/edit_file/glob/grep 六件由框架默认全开。定制按需逐枚升级:建 `agent/tools/<同名>.ts` 壳文件(存在即覆盖内置)。
2. **执行面**:显式写 `agent/sandbox.ts` 用 HostSandbox(真 shell 真文件系统),参数形:`HostSandbox.environment({ cwd: 仓根, inheritEnv: true, loginShell: false, env: {凭据自剥} })` + `defineSandbox(() => environment.open())`。

## 备选方案(否决)

- **显式声明六枚工具文件**:仅在 defaultTools:false 时需要;新仓无剥离需求,纯冗余——否决。
- **保持默认 just-bash**:虚拟 FS 下一切真机操作静默假绿(命令"成功"结果全空),对开发/运维 agent 是致命坑——否决。
- **Docker/Vercel sandbox**:隔离更强,但本 agent 目标是真机开发底座,引入容器面=维护成本前置——后置,出现不可信执行需求时再议。

## 后果

- 正:零声明起步,升级路径平滑(同名文件覆盖);真 bash 直接可用。
- 负:HostSandbox 无隔离(模型可碰真机全境)——靠 instructions 边界+凭据自剥名单+owner 监督;sandbox.ts 改动需重启 eve(装载面启动期定型)。
- 关联研究:限制与坑全录 [[ccoe-agent/devlog]] §06(R1.3 七坑+限制表)。
