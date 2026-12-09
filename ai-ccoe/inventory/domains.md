# 域名登记(3 注册域 / 53 条 / 37 HTTPS site)

> 解耦自 asset-inventory §3。2026-12-09 实勘。网络面见 [[ai-ccoe/inventory/network-ip]];服务映射见 [[ai-ccoe/inventory/services]]。

## 注册域
- **d3fend.cn**:服务层 23 + MagicDNS 13 + hs 1(公网 302)
- **dthack.io**:15 site(pi-server 原生 caddy,remote_ip 白名单,全部私网 IP 挂公网权威 ⇒ 公网不可达)
- **ohmygh.com**:1(proxy.ohmygh.com → tc-hk ghproxy)

## *.ts.d3fend.cn 服务层 24 site(lan-linux2 fleet-proxy,唯一 TLS 终点,LE 通配 2027-03-08)
| 域名 | upstream | 状态 |
| --- | --- | --- |
| vault.ts | 100.64.0.5:18200 | 307→/ui/ |
| brain.ts | 127.0.0.1:3000 | 200 |
| s3.ts / rustfs.ts | 127.0.0.1:9000 | 403(S3 正常) |
| rustfs-console.ts | 127.0.0.1:9001 | 403 |
| pikvm.ts / pve.ts / falco.ts | 192.168.88.99:443 / .88:8006 / .88:8765 | 200/200/404 |
| garage-admin.ts / garage-s3-api.ts | 192.168.88.2:3903/:3900 | 400/403 |
| gist.ts | 100.64.0.4:6157 | 302 |
| **observe.ts** | 100.64.0.4:5080 | 308;**openobserve 正名域名**(L115-117) |
| overcast.ts | 100.64.0.4:8317 | 200 |
| vuln-db.ts | 100.64.0.4:8001 | 404 |
| gh-mcp / gist-mcp / servo-mcp / context-gateway / quake-mcp .ts | 100.64.0.4:8080/9202/9203/3900/3000 | 401 ×5(认证面) |
| rdg.ts | 100.64.0.4:8791 | 200 |
| ch-mcp.ts / pve-mcp.ts | 0.5→100.64.0.4:80→9201/8766 | 404 |
| openwrt.ts | 100.64.0.1 | 无 site(设计) |
| **infisical.ts** | 死 upstream | ⚠ 孤儿站点(2026-12-08 面已删)待清理 |

## 孤儿/半成品(明日清理批)
1. `haoxuan.dthack.io` 公网 A 记录(site 2026-10-19 已关)
2. `infisical.ts.d3fend.cn` 孤儿站点(上游已删)
3. `ops-ch.ts.d3fend.cn` 半成品(只在 ch-gateway 证书 SAN,无解析无 site)

## 未定位
- `hs.d3fend.cn` 反代/证书配置位(不在 4 份 Caddyfile;只证 302+证书有效)
- 面板记 Cloudflare 4 zones,实测 3(差 1 待核)

## 已知限制
`*.ts.d3fend.cn` 是 tailnet 内部解析(公网 NXDOMAIN 属设计 split-horizon);脱离 tailnet 的会话解析失败——常驻 tailnet 的工作机是纯升级。
