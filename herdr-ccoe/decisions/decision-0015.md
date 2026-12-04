---
adr: ADR-0015 → [[decision-0015]]
title: OpenObserve 运维接管进 ccoe(照 ClickHouse 模式)
status: accepted
date: 2026-12-03
tags: [decision, adr]
---

# OpenObserve 运维接管进 ccoe(照 ClickHouse 模式)

(原 harness-call adr.db;2026-12-04 迁入 vault,内容零改动)

状态: accepted
日期: 2026-12-03

## 背景

OpenObserve(lan-linux:5080,单容器 distroless)是应用遥测日志服务,三条消费道已通:gh-mcp/vuln-db OTLP 遥测、harness-call tlm(仅 traces)、openobserve-mcp(实例内置 MCP,v1.1+)。但运维面缺位:归 ohmymcp 舰队 compose 管但镜像 latest 未 pin、无 watchtower label(升级无人管)、21 流 retention 全 0(=永久,唯一无声增长维度)、services.yaml 无登记、root/ingest 凭据无轮换源。用户裁定:接管进 ccoe,照 ClickHouse 运维形态对齐(ADR-0012 → [[decision-0012]]/0013 已立的 deploy/health/app 模式)。

## 决策

1. **拆栈不迁数据**:容器 ownership 从 compose -p ohmymcp 转 ccoe 新项目 ccoe-oo;部署位 /opt/openobserve(舰队 /home/srv 数据域纠偏);数据+凭据首迁一次性 cp(96M 同文件系统);cutover 撞名约束(container_name+5080)= 通用 project-label 清位守卫,代码面零旧路径硬编码。
2. **镜像 pin v1.2.0**(latest 实测 = v1.2.0);升级流程成文:快照前置(跨版本迁移不可逆)→ 改 tag → up -d → healthz+StreamList 对照基线。
3. **配额对照物 = per-stream retention**(非 CH 式每应用一账号):当前 3 消费端规模,单 org + service_name 区分够用;retention 治理走 OO REST settings API(实测形:PUT 裸 {"data_retention":N} + readback 验证,#7180 文档形有 200-不生效坑)。
4. **查询面不自建**:agent 会话道 = 实例内置 openobserve-mcp(对照 clickhouse-mcp 定位,零部署);编程道 = lib/openobserve.ts(fetch REST,对照 chdb.ts @clickhouse/client)。第三方 AngelMsger/openobserve-cli(查询 CLI)不集成——与内置 MCP 重复构成第三查询道,违 chq.py 判例的消费面去重裁定。
5. **探活外部化**:distroless 容器内无 shell,healthcheck 不可行;oo health = /healthz 外部探 + 磁盘水位(懒删除留余量)+ retention 审计。

## 备选方案

- **留舰队+ccoe 覆盖(ohmymcp 建议)**:部署真源不动,ccoe 只做健康/数据面。否决:用户裁定拆栈对齐 CH 模式;且舰队 compose 无 pin/无 watchtower,升级治理两头不靠。
- **集成 AngelMsger/openobserve-cli 作查询面**:agent 友好(JSON+结构化错误+companion skill)但构成第三查询道。否决,记为后续选项(若实例 MCP 面不足再启)。
- **oo query 子命令(SQL 查询)**:否决——查询走内置 MCP(agent)/REST 编程道,CLI 面只做运维。

## 后果

正向:运维四面对齐 ch(deploy/health/streams/retention ↔ ch 的 deploy/health/query/app);升级路径从空白到成文;retention 从全 0 到显式治理。
负向:cutover 需 ohmymcp 仓同步删块(否则 git pull + up -d 会抢回容器);凭据轮换(金库 openobserve_root_* 键)挂账后续;logs 信号缺失(gh-mcp 三信号断言)与 traces 单 default 流共流为已知态,首巡修复属采集侧仓。

