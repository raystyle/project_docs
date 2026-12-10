---
name: research-dokploy-deploy
title: 研究在 lan-linux 搭建 DevOps 平台中心(Dokploy)
status: done
date: 2026-12-10
tags: [research, ccoe-agent, dokploy, devops, lan-linux]
---

# Dokploy 部署研究(lan-linux)

owner 令:「研究在 lan-linux 搭建我们的 devops 平台中心 https://github.com/dokploy/dokploy」+「我们设置了 docker 镜像拉取的快速代理中转」。

## Dokploy 基本面(README 源码级)

- 开源 PaaS(Vercel/Heroku 自托管替代):应用部署(nixpacks/buildpacks/Dockerfile/compose)/数据库管理(PG/MySQL/Mongo/Redis/libSQL)/域名 HTTPS(Traefik)/回滚/预览部署/700+ 模板/**官方 MCP server**(Built for AI Agents——与我们 agent 生态天然咬合)
- 安装:`curl -sSL https://dokploy.com/install.sh | bash`(装 dokploy-traefik+swarm 网络+3000 面板;systemd boot 服务dokploy-traefik.service)
- **硬性端口要求:80/443/3000**

## lan-linux 实勘(2026-12-10)

| 项 | 实况 | 判 |
|---|---|---|
| 硬件 | x86_64 / 61G 内存 / 759G 盘 | ✅ 充裕(现 4.2G/61G 用) |
| docker | 29.8.1 + swarm inactive | ✅(dokploy 会自己 init swarm) |
| 镜像代理 | registry-mirror 1ms.run 已配(daemon.json) | ✅ dokploy/dokploy:canary 实测可拉 |
| **端口 3000** | 127.0.0.1:3000 被占(本地服务) | ⚠️ 需移或换面 |
| **端口 80** | **caddy(pid 1996127)占用** | ❌ 硬冲突 |
| 端口 443 | 空 | ✅ |
| 现役容器 | 10 个 MCP 服务(rdg/gh/vuln-db/pve/context-gateway/servo/ch…) | 不冲突 |

**核心冲突**:lan-linux 的 caddy 是舰队反代(linux2 TLS 终点体系的一部分?)占 80。Dokploy 自带 Traefik 也要 80/443——**两反代不能同抢 80**。

## 三方案(待 owner 裁)

| 方案 | 形 | 代价 |
|---|---|---|
| A. **退役 caddy 让 dokploy-traefik 接管** | dokploy Traefik 当全机反代;现 caddy 的路由迁进 dokploy(或 traefik file provider) | 路由迁移工作量;caddy 若只是本机反代则简单 |
| B. caddy 前置,dokploy 端口让位 | dokploy 3000→改 3001+,traefik 80/443→只绑内网 IP;入站仍走现有 caddy 反代 | dokploy 的自动 Let's Encrypt 失效(须 caddy 转发 ACME);Traefik 价值折半 |
| C. 独立机部署 | 全新 VM/换机(如 lan-pve 开 VM) | 最干净但加资源面 |

**先查清 caddy 在 lan-linux 的角色**(`Caddyfile` 路由面)再定 A/B。若它只是 mcp 服务的本地反代(域名都走 linux2 的 caddy),方案 A 近零成本。

## 与我们生态的咬合点(价值面)

1. **官方 MCP**:[[Dokploy/mcp]]——ccoe-agent 可加 deploy 岗(或 sysops 扩工具)经 MCP 直接部署/回滚/看日志,人零参与
2. secrets 可拉 Vault——与三支柱(ADR-0004)的 Vault 分发链同源
3. compose 栈原生——现役 10 个 MCP 容器可逐步迁入 dokploy 管理(compose 不变)
4. 遥测:Loki/Prometheus 出口可入 openobserve(可配)

## 部署前检查单(若批)

1. caddy 角色审计(Caddyfile 路由清单)→ 定 A/B
2. 3000 占用者确认(127.0.0.1 本地服务,可让)
3. install.sh 逐段审(它装 DOCKER_VERSION 28.5 会 pin docker——**需改跳过 docker 安装**,已有 29.8)
4. dokploy 域名:deploy.ts.d3fend.cn?(DNS 已有 *.ts 通配?)
5. 装完:面板初始化(root 用户)→ MCP server 接入 → 首 app 部署验证

## 引用

- README/ install.sh 源码;lan-linux 实勘(ss/docker info/daemon.json/镜像拉取实测)
