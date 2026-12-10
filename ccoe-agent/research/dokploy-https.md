---
name: research-dokploy-https
title: Dokploy 内网 HTTPS 终形研究(tailnet 专属 + 泛证书兼容)
status: done
date: 2026-12-10
tags: [research, dokploy, https, tailnet, wildcard-cert]
---

# Dokploy HTTPS 终形(tailnet-only + HTTPS 兼容)

owner 裁定链:「服务域名不对外,tailnet 内可达即可」→「继续,关键是我想要 https 也兼容生效」。

## 现状(实勘 + 档案)

- `*.ts.d3fend.cn` 由 headscale extra_records(热加载)解析——**tailnet-only 已实现**(零公网流量,实勘到 tc-bj DNS 字节级,流量全 100.64.x 内网)
- fleet-proxy(caddy)全 `http://` 前缀明文,判定基础 = "Tailnet 已加密不需要 TLS"——**但 owner 现在要 HTTPS**
- dokploy-traefik 跑 **bridge 网络**(dokploy-network),非 host——**11 条回环上游必须改宿主内网 IP**(172.17.64.246),否则 502
- entryPoints 定名 `web`/`websecure`(dokploy 源码实证);swarm+docker 双 provider network=dokploy-network;外部服务(旧 11 条)走 **file provider**(dynamic 目录)
- dokploy 默认 ACME: production 模式给 websecure 挂 letsencrypt resolver(http-01)——**http-01 要求 80 可公网回源,内网不可行**

## HTTPS 三案(内网限定)

| 案 | 形 | 评 |
|---|---|---|
| A. 阿里云 DNS-01 泛证书 | d3fend.cn 在阿里云(hichina NS)→ traefik 加 DNSChallenge(阿里 provider),一次签 `*.ts.d3fend.cn` | **真证书全自动续期;须阿里 RAM 子账号(仅 alidns);traefik 版本支持 alidns** |
| B. 自建 CA + traefik tls.certificates | dynamic file 挂 crt/key(smallstep 或 mkcert) | 零外部依赖;每客户端要装根;轮换自管 |
| C. 混合(推荐) | **web(80)+websecure(443) 双开**:HTTP 明文继续通(旧兼容),HTTPS 由 A 或 B 提供;http→https 302 可选 | 过渡期两道并行,零破坏 |

## 推荐终形(C+A)

1. entryPoints web+websecure 双开(80/443 都绑)
2. **HTTP/HTTPS 双协议兼容**:旧客户端走 http:// 不破坏;新客户端走 https://
3. A 案上证书:traefik certificatesResolvers 加 alidns DNS-01(`*.ts.d3fend.cn`)——RAM 子账号(仅 AliyunDNSFullAccess)由 custodian 入金库分发
4. 迁移稿 11 条上游 127.0.0.1→172.17.64.246;ch-mcp Host 重写同步
5. deploy 面板域名 deploy.ts.d3fend.cn(extra_records 加一条 100.64.0.4,热加载零重启)

## 风险清零表(更新)

- bridge 502 → 宿主 IP 改写解
- http-01 不可行(内网) → 用 DNS-01(阿里云 API,零公网暴露)
- entrypoint 名 → web/websecure(源码实证)
- rdg tailnet 可达 → traefik 在 lan-linux,tailnet 直连 100.64.0.4:8791 ✅
- ACME 续期依赖阿里 API → RAM 子账号最小权限;备 B 案(CA 本地)

## 待 owner 批

1. 阿里 RAM 子账号(仅 alidns 权限)——控制台建,键入金库
2. headscale extra_records 加 deploy.ts.d3fend.cn → 100.64.0.4
3. 迁移稿按终形更新(11 条宿主 IP + 双协议)后走装机

## 关联

[[ccoe-agent/research/dokploy-deploy]] · [[herdr-ccoe/tracking/tracking-tailnet-domains]](tailnet DNS 档案:extra_records 热加载判例/域名结构标准)
