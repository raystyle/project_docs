---
project: herdr-ccoe
type: prd
status: partially-delivered
title: 统一运维管理中心
created: 2026-11-30
updated: 2026-12-04
---

# 统一运维管理中心(REQ-unified-infra-center)

主轴(2026-11-30 用户钦定,三次重写定稿):**所有服务、资产和数据的清单 + 运维管理 + 监测**。目标形态 = 集中的零信任网络与服务运维安全管理中心。

## 结构

- 三清单:`assets[]`(10 类资产)/ `services[]`(49+ 条带探活)/ `data[]`(每条数据有采集器/TTL/消费者,没消费者的要被看见)
- 两能力:运维管理(inventory/probe/reconcile)、监测(遥测四道 → CH 单湖 → 面板 + MCP)
- 三面消费:ccoe CLI(--json 契约真源)→ ccoe mcp serve(薄封装,全只读)→ herdr mods(exec CLI)

## 需求树(11 条域,用户逐条收敛)

dctl 淘汰(CH/PG/FalkorDB 并入 ccoe-core)、falco 延后(pve 面,数据不动)、AdGuard DNS 先行 + RouterOS netflow 后补(nsm 库在 ops-ch 重建)、SSH 主备(tailscale 主 192.168.x.x 备)、资产分类(lan-*/阿里云/腾讯云/AWS/Cloudflare;零信任 = tailscale)、远程桌面 = rustdesk、LLM 网关 = overcast(lan-linux:8317,核心服务)、MCP 三先例(tessctl 薄封装/canopy 只读/mcp-clickhouse readonly=2)、金库/CH 管理、云费用监测(四云+R2)、域/证书监测(d3fend.cn 统一 + 三 ACME 位 + mTLS 收编)。

## 已交付(2026-12-04 回看)

- CH 运维面([[herdr-ccoe/decisions/decision-0012]] 三道认证、deploy 原生化、app 接入、query HTTP 道)
- OpenObserve 运维接管([[herdr-ccoe/decisions/decision-0015]] 拆栈 ccoe-oo、四动词、retention 30d)
- RustFS S3 对象存储(a51dc73;agentgateway 9100 HTTP 联邦)
- 凭据分发统一标准([[herdr-ccoe/decisions/decision-0016]])
- grant 资源分发体系([[herdr-ccoe/decisions/decision-0017]] 一条指令全链 + 自助面 + rotate-identity)
- tailscale 舰队升级(headscale 0.29.8 + 客户端 9 端 1.106.3;CGNAT 迁移完成)

## 未交付/挂账

- P3 面板(负载监测 tab):views 形态定格不动,只换数据([[herdr-ccoe/decisions/decision-0002]] 两次同型返工教训)
- ccoe-mcp 面挂账(ccoe mcp serve 薄封装;OpenObserve 查询道裁定实例内置 openobserve-mcp)
- AdGuard DNS 先行(未动)、netflow 后补(未动)、云费用监测(未动)、域/证书监测(未动)
- glkvm 1.102.3 挂账(Buildroot 固件内嵌)
- 面板负载 tab 的 wrt 遥测(wrt 无 vector;可容器化补)

## 面板形态裁定

- views 卡片网格 UI 不重写只换数据(90aea48 撤 Notion 化 + 撤整仓重写,两次同型返工)
- 增量 = 新 tab / 新卡种沿用旧卡片语言;数据道刷新 = panel --json / inventory --json
- wrt 无 24h 遥测(可容器化 vector,mTLS 三件套复用 chdb:vector_user)

## 主机注记

- lan-ubuntu 2026-12-01 用户主动关机升级(非故障)
- lan-linux2 不装 agent 不进机册(2026-12-04 裁定,ssh config 道即可)
