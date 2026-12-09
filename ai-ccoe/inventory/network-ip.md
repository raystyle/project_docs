# IP 与网络面登记

> 解耦自 asset-inventory §1/§3 与 credential-inventory §14。机器详情见 [[ai-ccoe/inventory/machines]]。

## tailnet 段(100.64.0.0/10,split-horizon)
100.64.0.1 immortalwrt · .2 lan-pve · .3 lan-win · .4 lan-linux(服务主力) · .5 lan-linux2(TLS 终点) · .6 lan-ubuntu · .8 tc-bj · .9 pi-server · .10 oob-server · .11 lan-mac · .12 tc-hk · .13 ali-bj · .14 glkvm
- 5 台云机(tc-bj/tc-hk/ali-bj/pi-server/oob-server)持续 **relay-only**(direct 未建立,UDP 41641/NAT)。

## LAN 段(192.168.88.0/24)
.1 immortalwrt(网关/DNS) · .2 immortalwrt(garage/s2) · .10 lan-mac(册记 .169 陈旧,报备后改) · .88 lan-pve · .99 glkvm · .12 = lan-linux 的 LAN 地址(openobserve/overcast 客户端 base_url 用)

## 公网 IP
- 62.234.186.128 → tc-bj(hs.d3fend.cn,LE 2027-01-13)
- 43.161.248.154 → tc-hk(proxy.ohmygh.com,LE 2027-03-08)
- 10.10.10.16 → dthack.io 15 条(私网 IP 挂公网权威,公网不可达)
- 123.54.208.173:443 → **未归因**(公网段,不推断)
- 20.205.243.168:443 → api.github.com(GITHUB_PAT 出网目标)

## 入口/暴露面(四个 Caddy + 原生)
- lan-linux2 fleet-proxy(host 网):**`*.ts.d3fend.cn` 唯一 TLS 终点**,:80+:443(+h3)
- lan-linux fleet-proxy::80 明文层(7 业务+5 兜底)——**停了它 5 个 MCP 域名 404**(ch/quake/context-gateway/gh-mcp/pve-mcp 的 0.5 层上游走 100.64.0.4:80)
- tc-bj registry-caddy:hs.d3fend.cn → headscale:8080
- tc-hk edge-caddy:proxy.ohmygh.com → ghproxy
- pi-server 原生 caddy:dthack.io 15 site(remote_ip 白名单)

## 高危裸面(待决策高①)
- chdb 8123(明文)/9440(native)绑 0.0.0.0,lan-linux 无主机 ACL ⇒ LAN 全可达
- rustfs 9000/9001 直连裸面(域名收口在边缘,本机无 ACL)
- immortalwrt garage 3900-3903 / sing-box 5330-5340 / goflow2 8080 绑 `::` 全接口
- lan-win 对外面:3389/445/139/5985/47001/1688
