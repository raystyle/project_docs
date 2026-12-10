---
name: research-dokploy-deploy
title: 研究在 lan-linux 搭建 DevOps 平台中心(Dokploy)
status: done
date: 2026-12-10
tags: [research, ccoe-agent, dokploy, devops, lan-linux, https]
---

# Dokploy 部署研究(lan-linux)

owner 令:「研究在 lan-linux 搭建我们的 devops 平台中心」+「docker 镜像快速代理中转」+「dokploy-traefik 可以实现内网 https 么?」+「d3fend.cn 现在在阿里云上」。

## Dokploy 基本面(README+install.sh 源码级)

- 开源 PaaS:应用部署(nixpacks/buildpacks/Dockerfile/compose)/数据库管理/域名 HTTPS(Traefik)/回滚/预览部署/**官方 MCP server**(Built for AI Agents)
- 安装:swarm service(dokploy 面板:3000)+ docker run(dokploy-traefik:80/443);配置挂 /etc/dokploy/traefik/traefik.yml + dynamic/
- 硬性端口:80/443/3000

## 内网 HTTPS 能力判定(owner 问题)

**dokploy-traefik = 原生 Traefik v3,内网 HTTPS 三条路全通**:

| 路 | 形 | 适用 |
|---|---|---|
| ① 泛域名 DNS 挑战(推荐) | d3fend.cn DNS 在阿里云(实勘 hichina NS)⇒ Traefik DNS-01 挑战发 `*.ts.d3fend.cn` 泛域名 Let's Encrypt 证书;**内网域名不用暴露任何 80 端口**(DNS-01 走 API 不走入站) | 只需阿里云 AccessKey 给 traefik(或 acme sidecar);一次配置全内网子域 HTTPS |
| ② 自建 CA/自签证书 | issue #2605(已 completed)确认支持自定义证书;traefik dynamic config 里 `certificatesResolver` 换文件型 cert ⇒ 自建 CA(甚至接 step-ca/Vault PKI)签内网证书 | 全离线内网;客户端要装 CA 根 |
| ③ 复用现有舰队证书 | 既有 caddy 体系(linux2 TLS 终点)已管理的证书;traefik dynamic file provider 直接读同目录证书 | 与现役 caddy 共存形态 |

**判定:能。** 首选①:阿里云 DNS API + DNS-01 泛域名证书,内网域名全自动 HTTPS,零公网暴露。

## lan-linux 实勘(补充 caddy 角色认定)

| 项 | 实况 | 判 |
|---|---|---|
| 硬件 | x86_64/61G/759G | ✅ |
| docker | 29.8.1,swarm inactive | ✅ |
| 镜像代理 | 1ms.run mirror 已配 | ✅ canary 拉取实测通过 |
| **80 占用者** | **fleet-proxy 容器**(Caddyfile=/opt/fleet-proxy/)——纯 HTTP(:80)反代 vuln-db/gist/servo/rdg 等 mcp 服务;全 HTTP 无 TLS;兜底 404 | 迁移面小 |
| 443 | 空 | ✅ |
| 3000 | 127.0.0.1 本地服务占用 | 可让 |

**caddy 角色定性**:fleet-proxy 是本机 mcp 服务的 HTTP 反代(路由 8 条内,全 http:// 前缀,无 TLS 终点)——**不是 linux2 TLS 终点体系的一部分**。迁移=把 8 条路由改写成 Traefik dynamic config,低风险。

## 推荐方案(A 形落地)

1. **dokploy-traefik 接管 80/443**:fleet-proxy 的 8 条路由迁成 Traefik dynamic file(`/etc/dokploy/traefik/dynamic/fleet-proxy.yml`);fleet-proxy 退役
2. **DNS-01 泛域名**:阿里云 AccessKey(最小权限:仅 DNS 读写 d3fend.cn)进 Traefik certificatesResolver;`*.ts.d3fend.cn` 一张泛域名证书覆盖全部内网子域——deploy.ts.d3fend.cn/现有 mcp 域名全 HTTPS
3. 3000 让位后装 dokploy;面板域名 deploy.ts.d3fend.cn(同证书)
4. install.sh 改造:跳过 docker 安装(已有 29.8)
5. MCP 咬合:装完接 [[Dokploy/mcp]] → ccoe-agent sysops 岂扩 deploy 工具

## 内网 HTTPS 落地后的全景

- 入站:`*.ts.d3fend.cn` → dokploy-traefik(443,DNS-01 泛证书)→ 按 Host 分流到 dokploy 管理的服务 + 既有 mcp 服务(dynamic config)
- 现 linux2 caddy TLS 终点体系不动(它是另一条线);lan-linux 从此有自己的 HTTPS 面
- mcp 服务逐步迁进 dokploy compose 管理(compose 不变,只换宿主)

## 待 owner 批的执行序

1. 阿里云 RAM 子账号(AccessKey,仅 DNS 权限)——须 owner 在阿里云控制台建
2. fleet-proxy 路由迁移表确认(8 条映射列出)
3. dokploy 装机(改造版 install.sh)
4. 面板初始化+MCP 接入

## 引用

- README/install.sh/issue #2605(自定义证书 completed)/traefik dashboard 源码
- lan-linux 实勘:daemon.json/fleet-proxy Caddyfile/swarm 状态/canary 拉取实测
