---
title: 资产总账(asset-inventory)· 机器 × 服务 × 域名 × 外部仓
date: 2026-12-09
tags: [inventory, fleet, assets, dns, services, mcp, github]
---

# 资产总账(2026-12-09 实勘)

> 取数窗:2026-12-09 18:2x–18:5x(本地)。**七面并行实取 + 主面归并裁定**,不引用任何自报结论。
> 数据源(逐节标):登记面 `ccoe_inventory(all/assets/services/data)` + `ccoe_service_health` + `ccoe_panel_snapshot`;尾网面 `tailscale status --json`(源机 lan-linux v1.106.3)+ `tailscale ping`;机器面 `ssh` 逐台 `ss -lntp`/`lsof`/`Get-NetTCPConnection`;服务面 `docker ps`/`compose ls`/`systemctl`/回环 curl;域名面 四份 Caddyfile + `dig @1.1.1.1`/`@dns19.hichina.com`/`@100.100.100.100` + `openssl x509` + `extra-records.json`;凭据面 `ccoe_vault_status` + Vault `/v1/sys/health` 与 metadata →list;外部面 `gh repo list`。
> 基线:[[runbook-fleet-inventory-2026-12-07]] / [[runbook-services-cleanup-2026-12-07]] / [[tracking-tailnet-domains]] / [[tracking-fleet-drift]]。本账是三者的**合并更新**,不另立第二口径。

## 0. 三类计数汇总(总账口径)

| 类别 | 计数 | 口径/交叉 |
| --- | --- | --- |
| **机器资产** | **13 台** | 登记在册 13 = tailnet 在网 13 = ssh 可达 13(**三面零差异**;online 为源机实取非兜底) |
| **常驻服务** | **71 条登记** | 62 ok + 4 skip + 5 retired,**fail 0**;另:在跑但未登记一族见 §3.3 |
| **域名** | **3 个注册域 / 53 条在用域名 / 37 个 HTTPS site** | d3fend.cn(服务层 23 + MagicDNS 13 + hs 1)+ dthack.io 15 + ohmygh.com 1 |
| **库表** | 3 表 / 2 库 | nsm(dns 29.1万 / flows 714.2万行)+ ops(metrics_host 7377万行) |
| **外部仓** | **138 个**(OWN 91 / FORK 47;public 92 / private 46;archived 4) | 个人账号 raystyle,**组织 0 个** |
| **凭据** | SOPS/age **87 键**;HC Vault **39 键**(⊂87);Infisical **已退役** | 零值投影:只报键名/计数/健康布尔 |

## 1. 机器资产(13 台)

> 登记面**无 note/用途字段**(`asset_has_note=false`)⇒ 「用途」列是按实况服务**推断**,已标 `(推断)`;这是登记面结构性缺口。

| # | 机器 | tailnet IP | OS(实取) | 用途(推断) | 对外面(非回环 LISTEN) | 证据 |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | lan-mac | 100.64.0.11 | macOS 26.6.2 arm64 | 人机主工位 + herdr GUI/core | `*:22`、`*:36186/43098`(tailscaled);回环 8682/9598/58314/9222 | `sw_vers`+`lsof` |
| 2 | lan-win | 100.64.0.3 | Windows 11 企业版 LTSC 10.0.26100 | Windows 工位 + herdr mods/KMS | 22/135/139/445/1688/2179/**3389**/5040/5357/**5985**/7680/47001 | `Get-NetTCPConnection` |
| 3 | lan-ubuntu | 100.64.0.6 | Ubuntu 26.04.1 / 7.0.0-44 | Linux 开发工位 + herdr | `0.0.0.0:22` | `ss -lntp` |
| 4 | lan-linux | 100.64.0.4 | Ubuntu 26.04 / 7.0.0-44 | **服务主力**(18 compose 项目/22 容器) | 22,5080,8001,8080,8123,6157,3900,8317,8443,9440,8766,9201,9202,9203,9443,9444,`*:80`;100.64.0.4:8789/8791 | `docker ps`+`ss` |
| 5 | lan-linux2 | 100.64.0.5 | Ubuntu 22.04.5 / 5.15.0-204 | **域名入口 + 存储/知识库** | 22,3000,9000,9001,`*:80`,`*:443`(+h3),`*:9100`;100.64.0.5:15021/18200/18201 | 同上 |
| 6 | lan-pve | 100.64.0.2 | Debian 13 / pve 7.0.14-24 | 虚拟化宿主机 | `*:8006`,`*:3128`,22,9999,44609,8765,5355 | `ss` |
| 7 | glkvm | 100.64.0.14 | Buildroot rm10-1.10.1 / 6.1.141 aarch64 | 带外 KVM(无 systemd) | `0.0.0.0:22/80/443` | `ss`+`/etc/init.d` |
| 8 | immortalwrt(册名 wrt) | 100.64.0.1 | ImmortalWrt 25.12.0 / 6.12.87 | LAN 路由 + DNS + 代理 + garage | `:::53,3000,3900-3903,5330-5340,8080`;0.0.0.0:22,80,1688,8090;192.168.88.2:7681 | `netstat -lntp` |
| 9 | tc-hk | 100.64.0.12 | Ubuntu 22.04.5 / 5.15.0-181 | 公网边缘(edge-caddy + ghproxy + xray) | 0.0.0.0:22,80,443;`*:2053` | `ss`+`docker ps` |
| 10 | tc-bj | 100.64.0.8 | Ubuntu 24.04.4 / 6.8.0-124 | **tailnet 控制锚点**(headscale+DERP+rustdesk) | 0.0.0.0:22,80,443;`*:8080`;`*:21115-21119` | 同上 |
| 11 | ali-bj | 100.64.0.13 | Ubuntu 22.04.5 / 5.15.0-181 | 云面空载(docker 0 容器) | 0.0.0.0:22 | `ss` |
| 12 | pi-server | 100.64.0.9 | Ubuntu 24.04.4 / 7.0.0-1012-aws | 搜索/Airflow/incus 实验面 | 100.64.0.9:8090/8787;容器网内 :53;**无本机 :22 LISTEN** | `ss`+`systemctl` |
| 13 | oob-server | 100.64.0.10 | Ubuntu 24.04.4 / 7.0.0-1014-aws | 带外 canary(三腿已退役) | `*:443`,0.0.0.0:22 | `ss` |

**名层与别名**:MagicDNS 设备名 = glkvm / immortalwrt / Lan-Mac(大小写异);册名 = glkvm / immortalwrt / lan-mac;域名侧保留 `openwrt.ts.d3fend.cn` 作别名记录(extra_records)。基线判例「域名跟设备自报名、别名走 extra-record」**仍成立**。

**盘外线索(未取数,仅记)**:`routeos` / `hex-sw` / `vulhub-host` 非 tailnet 节点,不在 13 台内;若要完整资产面需另派。

## 2. 服务(71 条登记 + 未登记族)

> 全量条目以登记面为准(`ccoe_inventory kind=services`,71 条,探活 ok 62 / skip 4 / retired 5 / fail 0)。本处按**宿主机归并**,只列重点与暴露面判据。

### 2.1 分布

| 宿主机 | 登记条数 | 代表服务 |
| --- | --- | --- |
| lan-linux | 17 | overcast 8317 / openobserve 5080 / gh-mcp 8080 / **context-gateway 3900** / chdb 8123·8443·9440 / ch-gateway 9443-9444 / opengist 6157 / pve-mcp 8766 / ch-mcp 9201 / gist-mcp 9202 / servo-mcp 9203 / quake-mcp 3000(loopback) / vuln-db 8001 / rdg-mcp 8791(+beta 8789,dev retired) / fleet-proxy :80 |
| lan-linux2 | 9 | brain 3000 / **vault 18200** / agentgateway 15021 / rustfs 9000·9001 / fleet-proxy :80·:443 |
| immortalwrt | 16 | AdGuardHome 53 / dnsmasq 5335 / garage 3900-3903 / sing-box 5330·5331·5332·5333·5340 / goflow2 8080·4739udp / LuCI 80 / s2 8090 / KMS 1688 |
| tc-bj | 9 | headscale 8080(+3478udp) / registry-caddy 80·443 / rustdesk hbbs 21115-21119 / hbbr 21117 |
| tc-hk | 4 | edge-caddy 80·443 / xray 2053 |
| lan-pve | 5 | PVE 8006 / spice 3128 / falco 8765 / oob-serve 9999 |
| glkvm | 3 | PiKVM 443·80 + tailnet 探活 |
| oob-server | 4 | xray 443(**dns-oob/poc-web 三腿 retired**) |
| ali-bj / lan-win | 2 / 1 | vector loopback(skip) / KMS 1688 |
| pi-server | 1 | search-harness 8787 |

### 2.2 起法与镜像(实况 vs 登记,差异见 §7)

| 服务 | 宿主机 | 起法 | 监听(暴露面) | 健康 |
| --- | --- | --- | --- | --- |
| rustfs | lan-linux2 | compose `ccoe-rs`(`/opt/rustfs`) | 0.0.0.0:9000/9001 | `/health/ready` 200(ready:true) |
| openobserve | lan-linux | compose `ccoe-oo` | 0.0.0.0:5080 | `/` 308 |
| chdb | lan-linux | compose `chdb` | 0.0.0.0:8123/8443(mTLS)/9440 | ping 200;8443 无客户端证书=000(mTLS 预期) |
| opengist | lan-linux | compose(+restic 侧车) | 0.0.0.0:6157 | 302→登录 |
| headscale | tc-bj | docker host 网络 `/opt/desk` | `*:8080` + `*:3478/udp` + 127.0.0.1:9090 | `/health` 200;`hs.d3fend.cn` 302 |
| caddy ×4 | lan-linux / lan-linux2 / tc-bj / tc-hk | 各 compose | :80 / :80+:443(+h3) / 0.0.0.0:80·443 / 同 | 全部 404/308/302/200 正常语义,**零 5xx** |
| context-gateway | lan-linux | compose(`/home/ray/srv/context-gateway`) | 0.0.0.0:3900 | `/` 与 `/mcp/` 均 **401**(= 设计,见 §7.1) |
| brain-md | lan-linux2 | compose `ccoe-brain` | 0.0.0.0:3000 | 200 |
| gh-mcp | lan-linux | compose | 0.0.0.0:8080 | 401 |
| servo | lan-linux | compose 2 容器(+auth 壳 :9303) | 0.0.0.0:9203→9303 | 401 |
| herdr 一族 | lan-mac / lan-linux / lan-ubuntu / lan-linux2 | 裸进程 + systemd `herdr-server.service` | **unix socket,无 TCP** | active;登记表零条目 |

### 2.3 MCP 服务器单列(哪些已域名化)

| MCP | 端口 | 域名形 | 状态 |
| --- | --- | --- | --- |
| gh-mcp | 8080 | `gh-mcp.ts.d3fend.cn` | ✅ 已域名化(401 认证面) |
| pve-mcp | 8766 | `pve-mcp.ts.d3fend.cn` | ✅ |
| quake-mcp | 127.0.0.1:3000 | `quake-mcp.ts.d3fend.cn` | ✅(仅 loopback 发布,只能经 0.4 反代) |
| rdg-mcp(prod) | 100.64.0.4:8791 | `rdg.ts.d3fend.cn` | ✅ |
| **rdg-mcp(beta)** | 100.64.0.4:**8789** | **无** | ⚠ **裸 tailnet IP:port 残留**(MCP 面唯一) |
| rdg-mcp(dev) | 8790 | — | retired(容器已删) |
| ch-mcp | 9201 | `ch-mcp.ts.d3fend.cn` | ✅(0.5→0.4 两层,Host 改写只在 0.4) |
| gist-mcp | 9202 | `gist-mcp.ts.d3fend.cn` | ✅ |
| servo-mcp | 9203 | `servo-mcp.ts.d3fend.cn` | ✅(认证壳 :9303 无域名) |
| brain.md MCP | 3000 | `brain.ts.d3fend.cn` | ✅(web 同口) |
| context-gateway(聚合网关) | 3900 | `context-gateway.ts.d3fend.cn` | ✅(四上游 brainmd/gh/gist/rdg 聚合) |
| ccoe-mcp / herdr-mcp | — | 非网络面(cli 内嵌 / unix stdio) | — |
| vuln-db / search-harness | 8001 / 8787 | 域名只到 HTTP API;MCP 形态未证 | ⚠ 待核 |

## 3. 域名(3 注册域 / 53 条目 / 37 site)

### 3.1 结构(已确认)

- **反代不是一台,是 4 个 Caddy**:lan-linux2 `fleet-proxy`(host 网,**`*.ts.d3fend.cn` 唯一 TLS 终点**,22 site,LE 通配 notAfter **2027-03-08**)/ lan-linux `fleet-proxy`(:80 明文层,7 业务 + 5 兜底)/ tc-bj `registry-caddy`(hs.d3fend.cn→headscale)/ tc-hk `edge-caddy-1`(proxy.ohmygh.com→ghproxy)+ pi-server 原生 caddy(dthack.io 15 site,显式证书 + remote_ip 白名单)。
- **双层域名**:机器层 MagicDNS 自动 13 条;服务层 extra_records **23 条**(18→100.64.0.5、openwrt→100.64.0.1 等)。
- **公网 dig 对 `*.ts.d3fend.cn` 一律 NXDOMAIN 属设计**(split-horizon,tailscaled 内部解析)。已用 `hs.d3fend.cn=NOERROR` 作正反对照,排除解析故障。

### 3.2 服务层 23 条(`*.ts.d3fend.cn`,全部 TLS)

| 域名 | upstream | 暴露面 | 备注 |
| --- | --- | --- | --- |
| vault.ts | 100.64.0.5:18200 | tailnet+LAN | 307→/ui/ |
| brain.ts | 127.0.0.1:3000 | 同 | 200 |
| s3.ts / rustfs.ts | 127.0.0.1:9000 | 同 | 403(S3 正常) |
| rustfs-console.ts | 127.0.0.1:9001 | 同 | 403 |
| pikvm.ts | 192.168.88.99:443(钉内 CA) | 同 | 200 |
| pve.ts | 192.168.88.88:8006(钉 CA) | 同 | 200 |
| falco.ts | 192.168.88.88:8765 | 同 | 404(应用无根 handler) |
| garage-admin.ts / garage-s3-api.ts | 192.168.88.2:3903 / :3900 | 同 | 400 / 403 |
| gist.ts | →100.64.0.4:6157 | 同 | 302 |
| observe.ts | →100.64.0.4:5080 | 同 | 308 |
| overcast.ts | →100.64.0.4:8317 | 同 | 200 |
| vuln-db.ts | →100.64.0.4:8001 | 同 | 404 |
| gist-mcp / servo-mcp / context-gateway / gh-mcp / quake-mcp .ts | →100.64.0.4:9202/9203/3900/8080/3000 | 同 | 401 ×5(认证面) |
| rdg.ts | →100.64.0.4:8791 | 同 | 200 |
| ch-mcp.ts | 0.5→100.64.0.4:80→0.4:9201 | 同 | 404 |
| pve-mcp.ts | →100.64.0.4:8766 | 同 | 404 |
| openwrt.ts | 100.64.0.1(设备自身 UI) | tailnet | **无 site(设计)** |

> **故障域耦合(重要)**:ch-mcp / quake-mcp / context-gateway / gh-mcp / pve-mcp 五个域名的 0.5 层上游写的是 `100.64.0.4:80`(靠 0.4 层 Host 透传)⇒ **lan-linux 的 fleet-proxy 一停,这 5 个域名全 404,其余 10 个仍 200**。

### 3.3 机器层 / 其它 zone

- **MagicDNS 13 条**:immortalwrt / lan-pve / lan-win / lan-linux / lan-linux2 / lan-ubuntu / tc-bj / pi-server / oob-server / Lan-Mac / tc-hk / ali-bj / glkvm (`*.ts.d3fend.cn`)。
- **公网**:`hs.d3fend.cn`(62.234.186.128,LE notAfter 2027-01-13,302)⚠ **site 不在已取 4 份 Caddyfile 内,配置位未定位**;`proxy.ohmygh.com`(43.161.248.154→ghproxy,200,notAfter 2027-03-08)。
- **dthack.io 15 条**(pi-server 原生 caddy,`*.phptest` 通配证书 notAfter 2027-01-21,remote_ip 白名单):phptest / 84·83·82.phptest / phptest1·2 / joomla·drupal·mediawiki·laravel·symfony·wp·nextcloud·moodle.phptest + `haoxuan`(site 已注释)。**DNS 全指 10.10.10.16(私网 IP 挂在公网权威)⇒ 公网不可达**。另 `pi.dthack.io`→10.10.10.16(ssh 别名面,不在 caddy)。

## 4. 外部资产

- **GitHub**:账号 `raystyle`(name rayh4c,**User,组织 0**);**138 仓** = OWN 91 / FORK 47;public 92 / private 46;archived 4(`ai-cloud` / `pi-rs` / `pi-rs-profiles` / `oh-my-winclaude`)。活跃度:`≤7d 18` / `8-30d 15` / `31-90d 48` / `91-180d 33` / `>180d 24`(其中 20 个是 fork)。
- **本地 clone**:`~/repos` 4 个目录 / 3 个 git 仓;唯一能对上远端的 = `actshell`(raystyle/ActShell)。
- ⚠ **`~/repos/ai-ccoe/eve-ccoe` 无任何 git remote**(`git remote -v` 空)⇒ 主仓不在 138 之内,「push 到远端」这一动作目前**没有落点**。
- **云侧**:腾讯 2(tc-hk / tc-bj)、阿里 1(ali-bj)、AWS 2(pi-server / oob-server);面板记 Cloudflare **4 zones**(实测 DNS 只探到 3 个 zone,差 1 待核)。
- **库表**:3 表(见 §0);`nsm.flows` 登记 collector 写「R7.2 RouterOS flow(待建)」**与实况矛盾**(714 万行、6 分钟前新鲜)。

## 5. 凭据面(零值投影)

| 面 | 计数 | 健康 | 备注 |
| --- | --- | --- | --- |
| SOPS/age(真源) | **87 键**(单层扁平,0 子 path) | ✅ identity 链在位 | `/Users/ray/.ccoe/vault.yaml`;`~/.ccoe` 另有 **17 个备份残留** |
| HashiCorp Vault | **39 键**(mount `secret`,KV v2) | ✅ initialized / unsealed / 1.21.4 | 39 键 **全 ∈ 本地 87**(hcOnly=0);48 个本地键未上 Vault |
| Infisical | **面已下线** | — | 2026-12-08 彻底删除(无备份);本地仍有 **6 个 `infisical_*` 孤儿键候选** |
| 仓内 sops 文件 | 0 | — | 全仓无 `^sops:` 头文件(不把金库放仓) |

## 6. 对拍裁定(三处任务面冲突,由主面判)

1. **`immortalwrt` 域名字段「写形错误」不成立**。尾网面报「册记 openwrt、实取 DNSName=immortalwrt.ts」判写错;域名面证据显示 `openwrt.ts.d3fend.cn` 是 extra_records 的**别名记录**(→100.64.0.1),两形并存且都通。⇒ **册记别名正确**,与基线判例一致;不列入待改项(仅建议 note 补一句「设备名 immortalwrt、别名 openwrt」)。
2. **context-gateway 401 是设计,不是漂移**。服务面报「登记 406/400、现态 401,疑似新加认证」;按本 agent 部署口径,该网关入站 apiKey **严格模式:无 token 一律 401** ⇒ 401 即预期。⇒ **改登记 note**,不改服务。
3. **登记面 vs 实况三处不一致(登记错、实况对)**:① lan-linux2 fleet-proxy 镜像实为本地构建 `fleet-proxy-caddy:2.11.9-alidns`(登记写 `caddy:2-alpine`);② registry-caddy 网络模式登记 host、实为 bridge+docker-proxy 发布;③ caddy 版本 2.11.4 与 2.11.9 并存。⇒ 全部属 pin 系,任何升级动作前须回报确认。

## 7. 待决策(只记录,本账未动任何配置)

| # | 项 | 判据/证据 | 严重度 | 需谁批 |
| --- | --- | --- | --- | --- |
| 1 | **chdb 8123(明文)/9440(native) 绑 0.0.0.0 且主机无 ACL**(lan-linux `-P INPUT ACCEPT` + 仅 ts-input)⇒ LAN 段全可达,门禁只在 CH 用户态 | `ss -lntp` + `iptables -S INPUT` | **高** | 人批(收窄绑定或补主机 ACL) |
| 2 | **rustfs 9000/9001 直连裸面**(域名收口在 tc-hk 边缘,本机 0.0.0.0 无 ACL) | 同上 | 中高 | 人批 |
| 3 | **immortalwrt garage 3900-3903 / sing-box 5330-5340 / goflow2 8080 绑 `::`(双栈全接口)** | `netstat -lntp` | 中 | 人批 |
| 4 | **`haoxuan.dthack.io` 孤儿公网 A 记录**:site 已于 2026-10-19 关闭,公网权威仍留记录 | 域名面 C-1 | 中 | 人批(回收 DNS) |
| 5 | **`ops-ch.ts.d3fend.cn` 半成品**:只存在于 ch-gateway 证书 SAN,无解析无 site | 同上 | 低 | 人批(补全或摘 SAN) |
| 6 | **5 个 MCP 域名经 lan-linux :80 中转**(0.4 停 → 5 域 404) | 两份 Caddyfile sha 对照 | 中(故障域) | 记入 runbook,无需批 |
| 7 | **rdg-mcp-beta 裸 100.64.0.4:8789**(MCP 面唯一未域名化) | `ss` + Caddyfile 无对应块 | 中 | 人批 |
| 8 | **lan-win 对外面**:3389/445/139/5985/47001/1688 是否均属预期 | `Get-NetTCPConnection` | 中 | 人批 |
| 9 | **oob-server 本机零 ACL**(基线挂账,本轮未变) | 基线 + 本轮不可读 docker | 中 | 人批(同 tc-bj 方案可复制) |
| 10 | **5 台云机持续 relay-only**(tc-bj/tc-hk/ali-bj/pi-server/oob-server):`direct connection not established`,UDP 41641 或 NAT 未打洞 | `tailscale ping` 逐台 | 中 | 人批(SG 变更) |
| 11 | **herdr 一族未登记**(lan-mac/lan-linux/lan-ubuntu/lan-linux2,unix socket 无 TCP) | `ps` + `systemctl` + `lsof -U` | 低(登记面) | 人批(补登) |
| 12 | **lan-mac 地址陈旧**:册 `192.168.88.169`,实 `192.168.88.10`(面板 DNS topClient 首位同证 .10) | `tailscale ping` 直连端点 + 面板 | 低(标识字段,须报备) | 报备后改 |
| 13 | **Infisical 6 个孤儿键** + `~/.ccoe` 17 个 vault 备份残留 | 凭据面 | 低 | 人批(清理属写面) |
| 14 | **`eve-ccoe` 主仓无 remote** ⇒ 「push」无落点 | `git remote -v` 空 | 中(流程) | owner 定(补 remote 或改流程) |
| 15 | 面板 `gw.healthy=false / models=0` 而 overcast 探活 ok、req24h=16135 | 面板 vs 登记面 | 中(观测面矛盾) | 需代看台面原件 |
| 16 | `nsm.flows` collector 登记「待建」与 714 万行在收矛盾 | data 面 | 低(登记) | 人批(登记修正) |
| 17 | 面板 Cloudflare 记 **4 zones**,实测只 3 zone | 面板 vs dig | 低 | 待核 |

## 8. 缺口(取不到,不估)

1. **tc-bj / ali-bj / lan-ubuntu / oob-server 的 docker 面不可读**(socket permission denied)⇒ 这些机的容器清单是**未探到**,不等于没有。
2. **`hs.d3fend.cn` 的反代/证书配置位未定位**(不在 4 份 Caddyfile 内);只证「302 + 证书链有效」。
3. **phptest-ab 证书 notAfter 未读**(root-only 路径,`sudo -n` 未覆盖)。
4. **dthack.io / ohmygh.com 的权威 NS 未逐条点名**(只经 1.1.1.1 直查;d3fend.cn 组已双检)。
5. **仓内无 `.env` / `.env.example`**(客户端 env 形态靠代码缺省字面反推)。
6. **pi-server 无本机 sshd**,入口全由 Tailscale SSH 承载(`RunSSH=true`)⇒ 属事实记录,是否预期单点待 owner 判。
7. **各仓 commit 数 / open PR / fork 落后度未取**(外部仓只到仓级)。

## 9. 与 2026-12-07 基线的变化

- 服务登记 **43 → 71 条**(新增 vault / agentgateway / context-gateway / ch-mcp / gist-mcp / servo-mcp / rdg 三态 / garage 多条 等);基线未决的「6 服务 + 2 sidecar 未入册」**大部分已收口**,残留 `opengist-restic` / `servo-mcp-auth` / `vuln-db-postgres` / tc-hk `gh-proxy` 仍只在 note 里。
- glkvm `tsaddr` **已从 0.7 校正为 0.14**(与实况一致,该 drift 收口)。
- 域名面扩到 **3 zone / 53 条目**(基线只有 d3fend.cn 双向层),dthack.io 15 site 与 ohmygh.com 为新增面。
- 凭据面新增 **HC Vault 39 键**面(基线只有 SOPS);Infisical 面**已下线**。

## 关联

- 基线:[[runbook-fleet-inventory-2026-12-07]] / [[runbook-services-cleanup-2026-12-07]]
- 域名与 drift:[[tracking-tailnet-domains]] / [[tracking-fleet-drift]]
- 遥测面:[[telemetry-inventory]]
- 判例支撑:`probe/anchor_must_exist`、`resolver/fake_soa`、`bind_change/upstream_enum`、`port_rule/proto_enum`、判例 #91(暴露面按监听地址与按域名两份对拍)


## 补记·2026-12-09 夜（openobserve 域名线闭合 + 两条新发现）

### 1. `observe.ts.d3fend.cn` 就是 openobserve 的域名（本账 §2.3 / §3.2 的口径澄清）
- 昨夜 MCP 表单列了 `observe.ts`，但未把 openobserve 的 MCP 面与域名显式挂在一起 ⇒ 易被读成"openobserve 没域名"。**本补记钉死**：openobserve 面域名 = **(observe.ts.d3fend.cn)**（标准形 `<服务>.<类>.ts`，web 类省段）。
- 三源证据：①tailnet 权威 `dig @100.100.100.100` → 100.64.0.5（NOERROR）②**负控** `openobserve-mcp.ts.d3fend.cn` → **NXDOMAIN**，且两机 `grep -rn openobserve-mcp /opt/fleet-proxy/` **零命中**（该名字从未存在，只出现在 `/opt/brain/vault/**.md` 文档里）③配置位：lan-linux2 L115-117 `@observe host observe.ts.d3fend.cn → reverse_proxy 100.64.0.4:5080`（在 L22 `*.ts.d3fend.cn {}` TLS 块内）；lan-linux L8-9 `http://observe.ts.d3fend.cn → 127.0.0.1:5080`。
- **闭合**：owner 侧带凭据做 `POST initialize`（域名/IP 双形）均 **HTTP 200** ⇒ MCP handler 在域名路径下可用。

### 2. 方法学（重要）：401 不能证明 handler 存在
- 该命名空间是 **catch-all 前置鉴权**：`/api/__nope__`、`/__nope__` 同样 401，`OPTIONS` 对存在/不存在路径均 200。
- 能证与不能证：响应体 sha256 逐字节相同（44B）+ `via: 1.1 Caddy` **只证**"域名反代到同一应用进程"；**不证**"该 handler 存在"。
- 已入判例账（librarian：#112 `http/401_not_handler_proof`）。

### 3. 两处配置位口径纠正
- `/opt/fleet-proxy/Caddyfile` = lan-linux2(187 行, sha 5ef88e73…) 与 lan-linux(75 行, sha 67c5d62a…) 的真源；**root:root 0644、世界可读**，只是不在 home 树 ⇒ 在 home 里 `find` 必然空，**不是权限问题**。
- **`/opt/edge/` 只在 tc-hk 存在**；lan 两台无此目录 ⇒ 派单里带 `/opt/edge` 会静默得空（`grep` rc=2 是路径缺失，不是无命中）。

### 4. 新增待决策：孤儿站点 `infisical.ts.d3fend.cn`
- 该站点仍在 lan-linux2 的 Caddyfile 在册 24 条之内，而 **Infisical 面 2026-12-08 已彻底删除** ⇒ 反代指向死 upstream。
- 处置：并入明日「孤儿站点清理」批（同批：`haoxuan.dthack.io` 公网 A 记录、`ops-ch.ts.d3fend.cn` 半成品）。`openwrt.ts` 无 site 属设计内，**不动**。

### 5. 客户端缺省值与取舍（已知限制）
- CC 侧 `.mcp.json` 的 openobserve 缺省原本是裸 IP；`OPENOBSERVE_URL=https://observe.ts.d3fend.cn` 已灌入 settings.json（备份 `.bak-oourl-*`），重启会话生效。
- 取舍：`*.ts.d3fend.cn` 是 **tailnet 内部解析**，脱离 tailnet 的会话会解析失败（IP 形反而"总能连"）⇒ 常驻 tailnet 的工作机是纯升级；离网场景记为**已知限制**，不是缺陷。

## 补记·2026-12-12（commander 裁定：`lan-mac` 与宿主 Mac 同实体）

> 本补记**只注记** —— §1 #1 与 §7 #12 的**记录地址 `.169` 保持原样不改**(地址更新待**下批**);零值纪律不变,只出**键名 / 路径 / 资产标识**。

### 1. 裁定内容

- **`lan-mac` 与宿主 Mac 为同实体,`192.168.88.10` 为现用地址。**
- **三证**:①LAN 现用地址 `.10`(sysops / threatman 实取)②MAC **`d0:11:e5:b4:13:f1`**(**Apple OUI**)③本账 §1 #1 `lan-mac`(macOS 26.6.2 arm64,人机主工位 + herdr GUI/core)。
- §7 #12 所记 **`192.168.88.169` = 过期空条目**(不是第二台机、也不是并存第二地址)。

### 2. 下批落地建议(本次不动正文)

1. §7 #12 判据列由「册 `.169` / 实 `.10`」改为「**地址已核:`.10` 现用**」,并在 §1 #1 备注补同一注记句。
2. 交叉引用:[[ccoe-agent/threat-fingerprints]] §17.2(规则 27 的**主机层**即此实体)。
3. 本裁定**不改任何配置、不触发网络变更**;`.169` 的去留(空条目清理)与地址更新同批处理。
