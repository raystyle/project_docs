---
adr: ADR-0012 → [[decision-0012]]
title: ch deploy 原生化:真源渲染部署(替换脚本道诚实桩)
status: accepted
date: 2026-12-03
tags: [decision, adr]
---

# ch deploy 原生化:真源渲染部署(替换脚本道诚实桩)

(原 harness-call adr.db;2026-12-04 迁入 vault,内容零改动)

状态: accepted
日期: 2026-12-03

## 背景

chdb 三道认证接入时踩部署位漂移事故:/opt/ch-gateway/ch-gateway-compose.yml 手工 sed 缺 networks 段,compose up 重建丢 chdb_default 连接 → vector 采集 502 风暴。根因 = 部署位与 repo 真源无同步机制(ch deploy 旧实现只出计划,执行道 = "脚本待写"诚实桩)。用户令:集成到项目运维,研究 TS 面 ssh/docker compose 运维先例。

## 决策

1. **先例**:Peon-sh/Peon(TS SSH 部署平台)——sshPool.exec + 模板渲染 + compose up 三层;安全红线 = 禁裸插值(pr-review-security.mdc);compose project 名显式(bare compose 只见目录默认 project 判例)。
2. **ch deploy 原生化**(替换诚实桩):repo 真源(gateway/instances 模板)→ `sudo tee` 落盘(引号包裹防注入)→ `docker compose -p <project> up -d`(显式 project);gateWrite 预览制(默认 preview,--yes 执行)。
3. **infraRoot 环境化解耦**:单文件二进制不含 infra 资产(文件树非 import 图),CCOE_INFRA_DIR env 指仓根;dist/cli.js 道维持 __dirname 解析。
4. **目标面扩双实例**:chdb + gateway(部署位真名 ↔ 仓内名映射)。

## 备选方案

- 脚本道(bash deploy.sh)——否决:双源漂移正是本轮事故根因
- 全量走 hc exec 传命令——否决:引号地狱判例,模板落盘走 base64/tee

## 后果

正:部署位 = 真源投影,漂移类事故(本轮 502 风暴)根除;--yes 闸门语义修复(citty args.yes 未声明恒 undefined 的静默跳闸 bug)
负:二进制跑部署需 CCOE_INFRA_DIR(编译嵌资产挂账);gateway compose 的 networks 段本仓 compose.yml 有 external: chdb_default,部署后需验证不重连
验证锚:下轮 refine 复跑 ch deploy gateway --yes 幂等(docker compose 不重建);502 风暴不复发
