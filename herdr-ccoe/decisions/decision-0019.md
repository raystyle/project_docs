---
adr: ADR-0019
title: ccoe fleet:Docker 舰队部署运维管理(三清单之 services 升级,compose-farm 形)
status: accepted
date: 2026-12-05
tags: [decision, adr]
---

# ccoe fleet:Docker 舰队部署运维管理(compose-farm 形)

## 背景

舰队 17 容器(三机)各仓 compose 自管(ohmymcp 拆栈收官 + watchtower 退役后,发版道 = 各仓手动 pull && up -d)。用户裁定:ccoe 作为部署、运维和管理中心——缺清单真源(谁在哪台机、什么镜像、谁管)、健康聚合面、版本对照面。

## 决策

1. **形制选 compose-farm(basnijholt/compose-farm,317★)而非 Portainer(38966★)**:agentless SSH + 声明式清单 + 各仓 compose 不动。否决 Portainer(agent 架构,多一层常驻,与各仓自管裁定相悖;坑史:Docker v26 断 console);否决 Dockge/Komodo(agent 形);否决 K8s/Swarm(重)。ccoe 已有 ssh 免密道 + hosts 金库真源,自建薄层(~170 行)而非引入工具(重复造轮 80%)。
2. **registry 真源 `~/.ccoe/fleet-registry.yaml`**:人写映射(服务→机/compose 位/属仓/上游形/例外注记)——docker label 直推不可靠(实证:qh project vs quake-mcp 容器名、vuln-db 真仓 vuln-db-server)。10 栈全舰队实勘基线入册。
3. **三动词**:`fleet status`(三机容器聚合:健康/镜像/compose project+位;init 容器 Exited(0) 判 done 不当红)/ `fleet versions`(registry 对照版本面,exception 注记直读)/ `fleet deploy`(逐栈部署命令**打印不代跑**——部署是 git pull + up -d 有意识动作,watchtower 退役判例的延伸)。
4. **各仓 compose 真源不动**(compose-farm 是 NFS 单目录约定,不适用):fleet 只做聚合面与编排入口,部署动作回归各仓。

## 备选方案

- Portainer 自托管:否决(agent 层 + UI 中心化,违自管裁定)
- compose-farm 直装:否决(多一层工具;ccoe ssh/hosts/emit 面已齐,自建更薄)
- Docker Swarm/K8s:否决(单机小舰队,重)

## 后果

正向:一发全舰队健康/版本/属仓视图(14 容器实测聚合);quake-mcp latest 例外形与 rustfs 重种挂账在版本面显性可见;新容器入 fleet = registry 加一条。
负向:registry 人写(新栈/迁移要手维护——漂移检测挂账:status 可对照 registry vs 实跑容器集报警);deploy 只打印不执行(初形,后续可加 --yes 代跑 + gateWrite 预览纪律);versions 的 ghcr 上游对照(远端 digest 比对)未做,upstream 字段先记账。
