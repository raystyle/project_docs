# Token 登记(服务 token/派生键/同值组/外网域审计)

> 解耦自 credential-inventory §4/§8.1/§14。密钥/账号见 [[ai-ccoe/inventory/secrets]]。零值投影。

## 五面管道真形
①SOPS 金库(87 键)→②渲染面(~/.config/ccoe/env/*.env,0600)→③ccoe env CLI 硬拦门→④服务端消费面(compose env_file)→**⑤客户端会话面(settings.json env / MCP client 头)**。前四面有渲染链,**⑤面没有**——每新增客户端消费面必须进轮换交付清单,漏了不报错只 401。⑤面 reload=进程重启,无热生效,重启前必须先行为验。

## 键账
| 键 | 一致性 | 备注 |
| --- | --- | --- |
| CONTEXT_GATEWAY_BEARER | 五面一致 64/a2a0d2 | 无陈旧 |
| OPENOBSERVE_AUTH_TOKEN | **一名三义** | mac settings=Basic 派生(88→修后 94/87066f)· claude.env=passcode_cc(37)· gh-mcp 部署位陈旧(86/f1f251);服务端**只认 Basic(email:password)**,Bearer 一律 401 |
| GH_MCP_BEARER_TOKEN | 五处一致 48/885a4b | 名不符:真源=context_gateway_gh_bearer |
| GIST_MCP_API_KEY=SERVO_MCP_BEARER | 48/2d3588 | **一把秘密三名**(兼 gist bridge SUPERGATEWAY_API_KEY) |
| RDG_API_KEY/RDG_MCP_BEARER | 64/1f659f | keys.yaml 登记陈旧 |
| CH_MCP_AUTH_TOKEN | 48/3fcf3a | 容器侧名 CLICKHOUSE_MCP_AUTH_TOKEN |
| OPENGIST_TOKEN | 67/d80ef1 | admin 无到期 |
| OVERCAST_API_KEY | 64/9145ba | settings.json 按 design retired |
| OTEL_EXPORTER_OTLP_HEADERS | **六落点四种派生** | 金库面反而最旧(内层 86/1c1dd9);唯一"陈旧面"是金库 |
| VULN_DB_API_TOKEN | 48/f2ba0a | 4 落点;/tmp/vdb-air.env 644 |

## 同值组(轮换爆炸半径)
gist/servo/SUPERGATEWAY(2d3588)· lan_ssh_password=pve_root_password(039660)· CLICKHOUSE_PASSWORD=CHDB_MCP_ADMIN(632bb→e632bb)· VULN_DB_API_TOKEN(f2ba0a)。

## 派生键声明(否则轮换后静默漂移)
`OPENOBSERVE_AUTH_TOKEN = "Basic " + base64(root_email:root_password)`——root 轮换后必须重派生+重刷⑤面。profile 须标 derived_from: openobserve_root_password。

## 泄露分级判例(#110)
暴露域**不看键住哪,看消费者是否出公网**(证据三件:容器 netns established/上游 base-url/域名公网解析)。内网域=记录+可选轮换;**外网/云域=必轮换+逐端行为验**。2026-12-09 实测:泄露面 10 组全内网域,**必轮=0**。

## 外网/云域键(未进泄露面,「一旦进入外网面即轮换」清单)
GITHUB_PAT(**仅部署位,金库无此键——缺口**;→api.github.com:443)· overcast config.yaml 3 组 provider api-key(bigmodel/zyuncs/deepseek,部署位明文)· cloudflare_master_token · cf_r2_registryci_* · ali_*(6)· aws_*(3)· tencent_*(6)· ALIYUN_ACCESS_KEY_*(fleet-proxy ACME DNS-01)。

## 机器×⑤面状态(2026-12-09 夜)
| 机 | 状态 |
| --- | --- |
| lan-mac | 8 键全同步(Basic 派生 87066f),行为验 200/401 |
| lan-win | 已补发(渲染道 stdin 管道,content h6=87066f),域名探针 200 |
| lan-linux/lan-ubuntu | zero-key 收档(构建/部署面,遥测走 mcp2cli 程序化面) |

## 轮换消费面清单(C1-C5)
C1 CC 进程 settings.json(进程重启)· C2 插件 otel.env(新会话 source)· C3 eve 进程 eve.env(重启 eve)· C3' 派生客户端 claude.env(会话重启)· C4 服务容器 env_file(容器重启)· C5 服务端账号(热更/重启)。判据 D1:任一面 state≠verified ⇒ 轮换未完成。
