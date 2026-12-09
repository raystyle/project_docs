# 服务登记(71 条 + MCP 单列)

> 解耦自 asset-inventory §2。域名映射见 [[ai-ccoe/inventory/domains]];账号/凭据见 [[ai-ccoe/inventory/secrets]] 与 [[ai-ccoe/inventory/tokens]]。

## 分布(按宿主机)
| 宿主机 | 条数 | 代表服务(端口) |
| --- | --- | --- |
| lan-linux | 17 | overcast 8317 · openobserve 5080 · gh-mcp 8080 · **context-gateway 3900** · chdb 8123/8443/9440 · opengist 6157 · pve-mcp 8766 · ch-mcp 9201 · gist-mcp 9202 · servo-mcp 9203 · quake-mcp 3000 · vuln-db 8001 · rdg-mcp 8791 · fleet-proxy :80 |
| lan-linux2 | 9 | brain 3000 · **vault 18200** · agentgateway 15021 · rustfs 9000/9001 · fleet-proxy :80/:443 |
| immortalwrt | 16 | AdGuardHome 53 · garage 3900-3903 · sing-box 5330-5340 · goflow2 · LuCI 80 · s2 8090 · KMS 1688 |
| tc-bj | 9 | headscale 8080 · registry-caddy 80/443 · rustdesk hbbs 21115-21119 |
| tc-hk | 4 | edge-caddy 80/443 · xray 2053 |
| lan-pve | 5 | PVE 8006 · spice 3128 · falco 8765 |
| glkvm / oob-server / pi-server / ali-bj / lan-win | 3/4/1/2/1 | PiKVM · xray 443 · search-harness 8787 · vector(skip) · KMS 1688 |

健康:62 ok + 4 skip + 5 retired,**fail 0**。在跑未登记:herdr 族(4 机,unix socket)、opengist-restic、servo-mcp-auth、vuln-db-postgres、tc-hk gh-proxy。

## MCP 服务器(域名化 12/13)
已域名化:gh-mcp · pve-mcp · quake-mcp · rdg-mcp(prod) · ch-mcp · gist-mcp · servo-mcp(认证壳 :9303 无域名) · brain.md · context-gateway(聚合,四 target:gh/brainmd/gist/rdg) · observe(=openobserve) · rustfs-console · s3。
**唯一裸残留**:rdg-mcp-beta `100.64.0.4:8789`。非网络面:ccoe-mcp(cli 内嵌)/herdr-mcp(stdio)/actshell(stdio)/servo-fetch(stdio)。
CC 侧注册(harness-plugins mcps 0.4.4):openobserve 缺省已改 `https://observe.ts.d3fend.cn`,IP 负控零命中。

## 关键服务起法
rustfs=compose `ccoe-rs`(/opt/rustfs)· openobserve=`ccoe-oo` · chdb=8443 mTLS · headscale=host 网 /opt/desk · brain-md=`ccoe-brain` · context-gateway=agentgateway 1.8.1 本地构建(lan-linux ~/srv/context-gateway/,config.yaml+env 0600)· 4×Caddy 各 compose。
登记面三处待修(fleet-proxy 镜像本地构建非 caddy:2-alpine;registry-caddy 实为 bridge;caddy 2.11.4/2.11.9 并存——全属 pin 系,升级前须回报)。
