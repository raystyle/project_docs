---
name: adr-0009-cloudops-aliyun
title: ADR-0009 阿里云子 agent(cloudops)——ccoe_cli 阿里面拆解集成
status: accepted
date: 2026-12-10
tags: [adr, ccoe-agent, cloudops, aliyun, dns, dokploy, https]
---

# ADR-0009 阿里云子 agent(cloudops)

## 裁定链(2026-12-10)

- 「用这个方案(Dokploy+阿里 DNS-01 内网 HTTPS)我们的 ccoe cli 实现了,正好我们需要写一个阿里云子 agent,拆解 ccoe cli 来集成操作阿里云 api 封装工具来做这个事」

## ccoe_cli 拆解账(源码级)

| 资产 | 位置 | 说明 |
|---|---|---|
| **aliRpc 签名核心** | core/costs.ts:38 + core/services.ts:182(双份) | RPC 签名(HMAC-SHA1/percent-encode 严格形/nonce/ISO 时间)零 SDK 纯 fetch——直接抽 |
| alidns 只读实证 | core/services.ts:242-248 | DescribeDomains→DescribeDomainRecords 链,A/AAAA/CNAME 过滤,分页 |
| 凭据三套 | 金库 ali_access_key_{id,secret}/ali_write_/ali_master_ | 只读/写/master 档位齐(ADR-0004 同源分发) |
| 云成本面 | core/costs.ts aliCosts | DescribeInstanceBill(BillingCycle/Granularity) |

**缺口**:DNS 写面(AddDomainRecord/UpdateDomainRecord/DeleteDomainRecord)+子 agent 工具封装。

## cloudops 子 agent(第六岗,运维工程师-云)

```
agent/subagents/cloudops/
├── agent.ts          # 云操作员:阿里云 API 封装(DNS 记录 CRUD/账单/域名)…
├── instructions.md   # 宪法:master 键不碰;写面先报;泄漏键即停
└── tools/
    ├── ali_dns_records.ts   # 列 DNS 记录(DescribeDomains→Records;zone 可选过滤)
    ├── ali_dns_set.ts       # DNS 写:Add/Update/Delete(workflow?先普通+报 owner)
    └── ali_costs.ts        # 账单查询(月度,DescribeInstanceBill)
```

lib:agent/lib/ali-rpc.ts(抽 ccoe_cli aliRpc 唯一形+alidns 封装)。

## 首个任务链(Dokploy 内网 HTTPS)

1. owner 建阿里云 RAM 子账号(仅 alidns 权限)→ 键入金库(custodian vault_set)
2. cloudops 验证:DescribeDomains 列 d3fend.cn → DescribeDomainRecords 对拍现记录
3. DNS 写面首用:按 Dokploy 部署方案补记录(deploy.ts.d3fend.cn 等)
4. 后续:Dokploy traefik DNS-01 用同键(值由 custodian 分发进 traefik env,不过 cloudops 对话)

## 边界

- ccoe_cli 原件不动(抽离复制,ADR-0005 同款纪律)
- 写面(Add/Update/Delete)动作先报 owner;master 键永不在工具面
- 只封装阿里云(腾讯/AWS 的云面按需后续,同形可扩)

## 关联

[[ccoe-agent/adr/adr-0004-vault-three-pillars]] · [[ccoe-agent/adr/adr-0005-keeper-subagent]] · [[ccoe-agent/research/dokploy-deploy]]
