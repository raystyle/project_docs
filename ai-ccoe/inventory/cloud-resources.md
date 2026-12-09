# 云资源登记(账号 × 订阅 × 计算 × 非计算 × 计费)

> 2026-12-09 建账。数据源:[[ai-ccoe/inventory/machines]](机器面已实勘)+ 金库云 API 键面(ali_*/aws_*/tencent_*/cloudflare_*)。**本账当前状态 = 已知面登记 + 真空缺标注**;计费/账号/到期字段须专项取数(云 API 控制台面,非 tailnet 可达),标 ☐。

## 1. 云账号面(☐ 未取数)
| 云 | 账号 | 计费模式 | 到期 | 证据 |
| --- | --- | --- | --- | --- |
| 腾讯云 | ☐(至少 1;tc-hk/tc-bj 两台 Lighthouse/CVM) | ☐ | ☐ | tracking-fleet-drift 提及「腾讯云 Lighthouse 无 R…(TAT RunCommand)」⇒ Lighthouse 形 |
| 阿里云 | ☐(至少 1;ali-bj) | ☐ | ☐ | 金库 ali_* 6 键;DNS 权威 dns19.hichina.com ⇒ d3fend.cn 托管在阿里(万网/hichina 同系) |
| AWS | ☐(至少 1;pi-server/oob-server) | ☐ | ☐ | 内核 7.0.0-1012-aws/1014-aws 实证 EC2;金库 aws_* 3 键 |
| Cloudflare | ☐(面板记 4 zones,实测 DNS 3,**差 1 待核**) | 免费/付费 ☐ | — | 金库 cloudflare_master_token + cf_r2_registryci_* ⇒ R2 面在用 |

## 2. 计算资源(✅ 机器面已实勘,细节见 machines.md)
| 机 | 云 | 公网 IP | 用途 | 月成本 ☐ |
| --- | --- | --- | --- | --- |
| tc-bj | 腾讯 | 62.234.186.128 | tailnet 控制锚(headscale/DERP/rustdesk) | ☐ |
| tc-hk | 腾讯 | 43.161.248.154 | 公网边缘(edge-caddy/ghproxy/xray) | ☐ |
| ali-bj | 阿里 | ☐ | 空载(0 容器)——**闲置候选** | ☐ |
| pi-server | AWS | ☐(全走 Tailscale SSH) | 搜索/Airflow/incus;/ 76% | ☐ |
| oob-server | AWS | ☐ | 带外 canary(三腿已退役) | ☐ |
| (未归因) | ☐ | **123.54.208.173** | **待归因**——可能是未入账云资源 | ☐ |

## 3. 非计算资源
| 类 | 资源 | 状态 |
| --- | --- | --- |
| DNS | d3fend.cn(阿里权威 dns19.hichina.com)· dthack.io ☐ · ohmygh.com ☐ | 权威已实证;费用 ☐ |
| 对象存储 | **R2**(cloudflare;registry CI 用 cf_r2_registryci_*)· 自建 rustfs 11 桶(非云)· 无 OSS/COS/S3 云桶实证 | R2 在用,桶清单/费用 ☐ |
| 证书 | LE 免费(通配 2027-03-08 + hs 2027-01-13 + phptest 2027-01-21)· 钉内 CA(pikvm/pve) | 零成本;三枚到期日已记 |
| 备份/快照 | 云盘快照策略 ☐ · restic→rustfs(opengist-backup)· vault 备份 20 份 ~/.ccoe(债) | 云快照是否在计费 ☐ |
| 流量 | 公网入/出流量计费模式 ☐(tc-hk 边缘机流量大户候选) | ☐ |

## 4. 云 API 键面(✅ 金库实勘)
外网/云域键(必轮清单成员,见 [[ai-ccoe/inventory/tokens]]):cloudflare_master_token · cf_r2_registryci_{keyid,secret} · ali_*(6) · aws_*(3) · tencent_*(6) · 部署位 ALIYUN_ACCESS_KEY_*(fleet-proxy ACME DNS-01)。**GITHUB_PAT 仅部署位,金库无此键——缺口**。

## 5. 待办(专项取数单)
1. 逐云登账号面:账号数/计费模式/到期日(包年断供风险)/月成本——云控制台 API(键在金库,零值投影)
2. 归因 123.54.208.173
3. Cloudflare 4v3 zone 差异核销
4. R2 桶清单+费用
5. ali-bj 空载机处置决策(闲置=白付)
6. 云盘快照/镜像留存盘点
7. 出账后并回本账消 ☐
