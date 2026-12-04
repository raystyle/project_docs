---
adr: ADR-0013 → [[decision-0013]]
title: chdb 应用接入面:每应用一库 + 采集账号 + 配额(riptide 配方)
status: accepted
date: 2026-12-03
tags: [decision, adr]
---

# chdb 应用接入面:每应用一库 + 采集账号 + 配额(riptide 配方)

(原 harness-call adr.db;2026-12-04 迁入 vault,内容零改动)

状态: accepted
日期: 2026-12-03

## 背景

chdb 定位 = 日志服务,更多自家应用要接(现有:ops 资产负载遥测、llm 网关日志,均 vector 采集)。用户裁定:每应用一库;MCP 管理员权限已就位(ADR-0012 → [[decision-0012]] 三道认证)。

## 决策

1. **隔离模型 = 每应用一库**(用户裁定):数据隔离走库边界,行级 policy 不用(自家应用过重)。新应用接入 = `ccoe ch app <name>` 一条命令:建库 + 采集账号(app_<db>,INSERT/CREATE/DROP on <db>.* only)+ 配额(`q_<db>@<db>`,riptide 判例:配额全服扁平命名空间必须 @db 限定)+ TTL 模板(retention 参数)。
2. **采集道不变**:vector → ch-gateway:9443(vector_user 注头),新库只是新写入目标;应用账号走 8123 密码道(密码手工入金库,secrets set 弹窗道)。
3. **权限语义实测**:INSERT-only 采集账号 SELECT 被拒(ACCESS_DENIED 验证);读面归 mcp_admin/ops_reader。
4. **CH 26.8 配额正典**(上游 tests/01297):`MAX queries = N, MAX errors = N`(带等号;`MAX WRITES N` 形非法);用户先建配额后挂(TO 是 role 语义);`@` 名进 SQL 要反引号。

## 备选方案

- 共享库多表前缀——否决:隔离弱,TTL/配额无法 per-app
- riptide 行级租户隔离(CHECK barrier + row policy)——否决:per-app-per-table policy 对象爆炸,自家应用无跨租户诉求

## 后果

正:新应用接入零人工(ch app <name> --yes 一条命令);资源面(配额/账号/库)可审计(system.quotas_usage)
负:demo_logs 验证库留在了 chdb(演示态,offboard 挂账)
验证锚:下轮 refine 复跑 ch app <name> --yes 幂等;quota_usage 可查
