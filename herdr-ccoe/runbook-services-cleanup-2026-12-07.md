---
title: 服务清点(我们开发部署口径)+ services.yaml 清理(2026-12-07)
tags: [runbook, fleet, services, cleanup, inventory, mcp]
---

# 服务清点与清理(2026-12-07,接 [[runbook-fleet-inventory-2026-12-07]])

用户口径三连收紧:系统口不算服务 → 只收我们开发部署的服务 → 没在的清掉。

## 我们开发部署的服务(终版清点,17 个)

**MCP(6,全自建)**:gh-mcp(ghcr:0.6,十一工具)/ pve-mcp(ghcr:0.2)/ quake-mcp(0.2.4 本地构建)/ rdg-mcp(prod+dev 双容器)/ ccoe mcp(cli 内嵌,本轮 Node 化)/ brain.md MCP(fork 二开,ccoe-brain 镜像)

**Web/API(5,自建)**:overcast(LLM 网关,本地构建 cli-proxy-api)/ brain.md web(同容器 3000)/ vuln-db(SOC CVE 分诊,4 容器栈本地构建)/ prs-oob(带外 canary 三腿,.pi-rs 物化)/ herdr mods(ccoe-* 面板系列,lan-win)

**基础设施(6,第三方镜像+我们编排)**:chdb 栈(CH 26.8 + ch-gateway mTLS)/ ccoe-oo(OpenObserve pin v1.2.0)/ ccoe-rs(RustFS,gh-mcp 持久层)/ fleet-proxy(两机 Caddy)/ ccoe-brain(自建镜像)/ headscale(控制面)

**剔除判据**:openwrt LuCI/PiKVM/PVE web/opengist/edge-caddy/xray/sing-box/garage/KMS/rustdesk = 第三方开箱或系统面,非我们开发;第三方镜像容器以"自建编排+配置真源在金库/仓"入基础设施。

## services.yaml 清理(48 → 43 条,fail 1 → 0)

剔 6 条(全部实勘判定):
- llmnr ×2(lan-ubuntu + lan-pve)——系统口,且 lan-ubuntu 探测 fail(总账里唯一 ✗)
- rpcbind(lan-pve:111)、pve-ephemeral(44609 临时口)——系统口
- garage-3900——登记即"归属待确认"的预留口
- ttyd(openwrt:7681)——实勘 DEAD(nc 不通)
- 停服注释行收紧为单行判例注记(zacp/lighttpd 2026-11-20 停裁)

顺手正形:brain 末行管道格式(非标准 name 块)→ 标准 yaml 条目,补 domain: brain.ts.d3fend.cn。

## 探活判定判例

- **`·` 未通 ≠ 死**:vector-api/prom(ali-bj 8682/9598)绑 **127.0.0.1 loopback**(设计内,登记表有注记)——探活从 lan-linux nc 测才准,主探活器走 tailnet 面天然不通
- openwrt 服务全活(80/53/1688/8090/3900-3903/5330),仅 ttyd(7681)真死
- ali-bj SSH 用户是 **root**(ubuntu 被 tailnet ACL 拒,同 tc-bj 形:每机有自己的白名单用户)

## 终态

- 资产 13(在线 12,lan-mac 探活显示 `·` 是自身不可探)
- 服务 43(通 30 · fail 0)· 数据 3(断 0)
- 每服务有域名(tailnet 12+1 条 extra-records + 三云机公网域名)
