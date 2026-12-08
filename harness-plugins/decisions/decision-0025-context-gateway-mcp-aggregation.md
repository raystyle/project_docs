---
adr: true
title: context-gateway-agentgateway-mcp-aggregation
status: accepted
date: 2026-12-08
tags: [mcp, agentgateway, gateway, mcps, decision]
---

# context 类 MCP 聚合进 agentgateway 网关

## 背景

用户需求:远程 MCP 统一管理。学习 agentgateway 纯 MCP 部署(本机实弹 v1.8.1:混合聚合/前缀/instructions 拼接全验),后裁定聚合面为 context 类型三件:gh-mcp + brain-md + gist(opengist)。

## 决策

**按通道形态与语义分界聚合**:

- **并网关**(context-gateway,lan-linux:3900,agentgateway v1.8.1 用户级 systemd):gh-mcp(http,同机零跳)+ brain-md(http)+ gist(opengist-mcp stdio——通道虽 stdio 但语义是远程 context 检索,无本地窗口;网关与 gist 服务同机)
- **不并**:openobserve(遥测域,org 路由在 URL 里物化,网关单 target 绑单 org);servo-fetch/herdr-mcp(本地 stdio,会话域工具,网关加跳);actshell(本地 stdio,**窗口可见性是核心价值**,网关化窗口开在网关机 = 自废,用户裁定本机直连)

客户端 `.mcp.json` 四条收敛:gh-mcp/brain-md → context-gateway 一条;工具名前缀化(`gh_*`/`brainmd_*`/`gist_*`),gh-research/brain-md 两 skill 31 处迁移。

## 备选方案

- **全部 MCP 都并**:否决——openobserve 的 org URL 物化、本地 stdio 语义不符(ActShell 窗口判例最硬)
- **自写聚合层**:否决——agentgateway 6.7k 星 Rust 实现,backendAuth/CORS/聚合/instructions 拼接全套现成;自造即违背"能引库不自创"
- **CC 客户端逐 server 直连(现状)**:否决——五条注册面维护成本高,凭据散在各客户端;网关化后凭据集中网关 env(0600),客户端零凭据

## 后果

**positives**:客户端一条注册面连 45 工具;凭据集中(网关 EnvironmentFile 0600);context 类新增 = 网关 config 加 target,客户端零改动;instructions 聚合一次拿全。

**negatives**:多一跳(内网 LAN 可忽略);网关单点——lan-linux 宕则 gh/brainmd/gist 三面齐断(systemd Restart=on-failure 兜);#4652 停滞目标拖聚合(tools/list 等 backendRequestTimeout,三 target 全内网健康面风险低);mcp2cli 绑定仍指旧直连端点(org 型不变,gh/brainmd 绑定待下轮迁)。

**坑判例**:①认证字段 `policies.backendAuth.key` 非 `headers`(教程形错,实弹抓出)②admin/stats 端口(15000/15020)固定,多实例必撞③hc exec 超时杀子进程——大文件下载走 SSH+nohup(async skill 第 4 节正形)④MSYS curl 直连 GitHub 16KB 写断,反代 proxy.ohmygh.com 正常。

关联:[[agentgateway-context-gateway-deploy]](部署与切换预案)· [[github-reverse-proxy-download-path]](下载道)。