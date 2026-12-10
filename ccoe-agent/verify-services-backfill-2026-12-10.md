---
name: verify-services-backfill-2026-12-10
title: 服务登记补登取证(services.yaml 追加 21 条 · asset_map 口径)
status: closed
date: 2026-12-10
tags: [verify, services, registry, asset-map, ccoe-agent, probe]
---

# 服务登记补登取证(2026-12-10 · curator)

> 源单:commander「服务登记补登 —— 14 条 services.yaml」。基准面 = `http://map.ts.d3fend.cn/asset-map.json`(schema `ccoe.asset-map/v1`,generated 2026-12-10T11:40:00Z by `ccoe-agent/sysops (DAG domain-alignment / pier-map-service)`,源 `hosts.yaml(13) + services.yaml(49)`)。
> 口径:域名一律取**实测状态码**或 asset_map 记录,不推测;探不到标「未探活」。

## 一、裁定(写面)

| 项 | 结论 |
| --- | --- |
| 能否直写 `agent/memory/services.yaml` | **不能**。本岗沙箱 cwd `/workspace` 为空(无仓、无 git/node);网关 brainmd 只收 `.md` 路径,`agent/memory/services.yaml` 被 `NOT_MARKDOWN` 拒 |
| 交付形 | 产出**可直接粘贴的 YAML 片段**回报 commander 合并(不绕仓) |

## 二、落地(补登 21 条,按 node 分组)

新增 21 条 = 派单 19 个名字按**同端口多服务拆条**(fleet-proxy 80/443/2019 = 3;edge-traefik 80/443 = 2;rustfs 9000/9001 = 2;vault 18200/18201 = 2;rdg prod/beta = 2),再扣去重 5 条旧条目。

**去重命中 5 条旧条目(一字不动)**:`brain`(lan-linux2:3000)、`chdb-http`(8123)、`chdb-mtls`(8443)、`chdb-native`(9440)、`openobserve`(lan-linux:5080) ⇒ 派单里的 `ccoe-brain` / `chdb` / `openobserve` 三个名字**已在册**。

## 三、验收(实测证据,2026-12-10T16:0x–16:1xZ)

| 服务 | 域名面实测 | 直连 IP:port 实测 |
| --- | --- | --- |
| ccoe-brain | `brain.ts` **200**(https+http 双平面) | .5:3000 **400** `invalid host`(活着) |
| rustfs-s3 | `s3.ts` / `rustfs.ts` **403** AccessDenied(正常) | .5:9000 **403** |
| rustfs-console | `rustfs-console.ts` **403** | .5:9001 **403** |
| vault | `vault.ts` **200**(UI) | .5:18200 **200**;18201 无 HTTP 应答 |
| pier-map-l2 | 无域名可验 | .5:8098 **403**(`/` 403、试路径全 404) |
| pier | `pier.ts` **200** 面板 / `/api/v1/stacks` **401** | .4:8000 **无 HTTP 应答** |
| edge-traefik | 14 条 `*.ts` 域名 **plain(http)面全通** | .4:80 **418**(裸 Host 无匹配) |
| pier-map | `map.ts` **200**;`/asset-map.json` **200** | .4:8099 **200** |
| rdg-mcp-prod | `rdg.ts` **200**(「rdg 资料库」) | .4:8791 **200** |
| rdg-mcp-beta | 无域名(裸残留) | .4:8789 **200** |
| gh-mcp | `gh-mcp.ts` **401** | .4:8080 **401** |
| pve-mcp | `pve-mcp.ts` **404**(根无路由) | .4:8766 **404** |
| context-gateway | `context-gateway.ts` **401** | .4:3900 **401** |
| servo-mcp | `servo-mcp.ts` **401** | .4:9203 **401** |
| ch-mcp | `ch-mcp.ts` **404** | .4:9201 **404** |
| quake-mcp | **`quake-mcp.ts` 401**;派单给的 `quake.ts` **不通** | .4:3001 **401** |
| opengist | `gist.ts` **200** | .4:6157 **200** |
| (旧)chdb | `chdb.ts` **当前无应答** | .4:8123 `/ping` **200** |

**探针边界**:本沙箱只有受限 curl(无 `-k` / `--resolve` / `-D` / `%{remote_ip}`),**https 打裸 IP 一律 `fetch failed`** ⇒「`*.ts` TLS 面由 .5 fleet-proxy 还是 .4 edge-traefik 终结」**未能直连核实**,只有域名面 + plain 面证据;与 [[ccoe-agent/research/pier-vault-index]] 记的「自签 TLS 须 `--resolve`/`-k`」同源缺口。

## 四、边界

- **不写仓**:`agent/memory/services.yaml` 本岗无写面,片段交 commander 合并;旧 49 条零改动。
- **不猜域名**:pier-map-l2(8098)、rdg-mcp-beta(8789)留空注「域名待核/无域名」;`quake.ts.d3fend.cn` 系派单误猜,实测正名 `quake-mcp.ts.d3fend.cn`。
- **不动旧条目**:`chdb-http` 的 `chdb.ts` 现况不通 —— 属旧条目漂移,交 commander 定是否改注。
- **清单外旁证(未登,下一批候选)**:`gist-mcp` 9202(**401** JSON-RPC,活)/ `vuln-db` 8001(`vuln-db.ts` **404**,活)/ `agentgateway` .5:15021(brain.md [[ai-ccoe/inventory/services]] 有记)—— asset_map 49 条均无。
- 零凭据值:全程只状态码与端口。
