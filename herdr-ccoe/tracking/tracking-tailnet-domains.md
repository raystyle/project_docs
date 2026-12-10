---
title: tailnet 域名路由(Headscale extra_records + Caddy 反代)
tags: [tracking, dns, fleet]
---

# tailnet 域名路由实施(fleet seq 追加)

## 目标

Tailnet 内服务独立域名(6 服务/2 host):gist/observe/gh-mcp/overcast.ts.d3fend.cn → lan-linux(100.64.0.4);brain/s3.ts.d3fend.cn → lan-linux2(100.64.0.5)。反代 Caddy :80 按 Host 分流(内网 http 直连,Tailnet 已加密,不开 TLS)。

## 实施步骤

1. ✅ headscale(tc-bj /opt/desk/hs)config 启用 `extra_records_path: /var/lib/headscale/extra-records.json`
2. ✅ extra-records.json 落位(6 条 A 记录)
3. ⚠️ headscale restart 命令已发 —— **tc-bj 主机级失联**(公网 ssh/443 超时、tailnet relay 无回包、DNSPod webblock 拦截)——待云控制台带外恢复,恢复后验证:容器状态 / records 生效 / MagicDNS 传播
4. ⬜ Caddy fleet-proxy 容器(lan-linux + lan-linux2 各一,:80 Host 分流到 127.0.0.1:{port})—— DNS 面全绿后落
5. ⬜ S3 域名仅只读浏览(SigV4 签名绑 Host,SDK 面不动——判例)

## 判例

- headscale 重启 = fleet DNS 中控动作,须前置快照 + 后置探活序列(ch deploy 同纪律)
- lan-win 显示 offline 但流量通 = UDP false 显示态(实际 relay 道 20ms 直达,不受影响)
- extra_records 热加载:改 json 即生效;改 config.yaml 内联需重启(此役踩的就是这条)

## 事故实勘(2026-12-07,API 带外道)

- **内核活着,用户态半死**:ping 62.234.186.128 100% 通(8ms);TAT agent Online(心跳 03:40 刚报);但 tailscaled rx 0 无回包、docker-proxy(80/443)TCP 握手后零应答——`docker restart headscale` 后主机进程挂死形态
- **公网防火墙 8 条规则健在**(8443/3478/21115-21119/443/80/ICMP):22 公网不通是设计(ssh 只走 tailnet)。早先"规则为空"是探针漏传 `InstanceId` 的假象——**报空先验参**
- **带外恢复道**:TAT(命令下发)或 RebootInstances——两道均被 CAM 拒(子账号只读面,无 tat:CreateCommand / lighthouse:RebootInstances 权限)。已备救援命令(dmesg | tail -80 留证 + reboot),待 CAM 授权或控制台直接重启
- **TAT API 判例**:版本 v20201028(非 2020-09-22);参数名 CommandName/CommandType(非 Name/Type);agent 状态动作 = DescribeAutomationAgentStatus

## t7g 问询(2026-12-07,同窗裁定)

MCP server skills 在网关认证(ANTHROPIC_BASE_URL+AUTH_TOKEN)下不加载 = CC 客户端侧限制(官方 docs mcp 页明确列不支持形,anthropics/claude-code#113782 已定性),overcast 网关无责;过渡道 = skill 落本地 .claude/skills(不走 skills/list)。

- **金库凭据分级判例(此役踩坑)**:金库存三副腾讯凭据——`tencent_secret_*`(只读面,无 tat:CreateCommand / lighthouse:RebootInstances 权限,之前 costs.ts 只用读面所以从未暴露)、`tencent_write_secret_*`(写面,救援此役用这副成功)、`tencent_master_secret_*`(主凭据,备而未用)。云侧写动作前先换 `tencent_write_*`,别在只读 key 上反复试授权。

## 事故闭环(2026-12-07 12:20)

**根因链**:`docker restart headscale` 时 config.yaml 同时存在 `dns.extra_records: []`(空内联块)与 `dns.extra_records_path`——headscale 判互斥不管空值,容器进入 exit-1 restart loop;中控宕导致全 tailnet 节点 logged out(502)。早前"主机挂死"实为 headscale 中控死 + TAT agent 僵尸态(SUCCESS 假回执,start==end 同秒零输出)叠加的误判。

**恢复动作**(TAT 带外道 + Lighthouse API,全走 `tencent_write_*` 凭据):
1. RebootInstances 强制重启(ACPI 阶段慢,云侧最终硬切,boot 12:09:09)
2. TAT 下发修复:`cp config.yaml config.yaml.bak-1207 && sed -i "346d"`(删内联空块)+ `docker restart headscale`
3. 容器起(8080/3478/9090 监听),节点面 reconnect(lan-pve/lan-win online)

**验证全绿**:ssh/uptime ✓;MagicDNS 六域名全解析(gist/observe/gh-mcp/overcast→100.64.0.4,brain/s3→100.64.0.5)✓;四服务端口全通(opengist 6157/openobserve 5080/gh-mcp 8317/brain 3000)✓。

**判例沉淀**:
- headscale config 判互斥不看空值:`extra_records: []` + `extra_records_path` 共存即 fatal——改 path 形须删净内联键
- TAT agent 僵尸态:心跳照报 Online 但命令零执行,回执 SUCCESS + start==end 同秒 + 无 Output = 假回执,须先强重启再说
- Lighthouse API 带外三件套:DescribeAutomationAgentStatus(探活)/ RebootInstances(强启)/ TAT CreateCommand+InvokeCommand(修配置);凭据走金库 `tencent_write_*`
- Lighthouse 防火墙 DescribeFirewallRules 必传 InstanceId,漏传不是报错而是空集——报空先验参

**剩余步骤**(原计划续走):Caddy fleet-proxy 反代落地(lan-linux + lan-linux2 各一,:80 Host 分流)→ S3 域名只读浏览确认。

dmesg 证据文件在 tc-bj:/root/ccoe-hang-evidence.txt(挂死现场,留存备查);config 备份在 /opt/desk/hs/config.yaml.bak-1207。

## fleet-proxy 落地完成(2026-12-07 12:40)

- **部署**:lan-linux(4 域名:gist:6157 / observe:5080 / gh-mcp:8317 / overcast:8317)+ lan-linux2(2 域名:brain:3000 / s3:9000);caddy:2-alpine,`network_mode: host`,:80 Host 分流,`http://` 前缀强制明文(Tailnet 已加密)
- **仓内真源**:`ccoe_cli/infra/fleet-proxy/`(compose + {$VAR} 模板);域名真值只在部署位 Caddyfile(sensitive-scan 红线)
- **验证**:六域名 http 应用层全绿(gist 302 登录跳 / observe 308→/web/ 自身跳 / gh-mcp·overcast·brain·s3 200)

判例:
- **Caddy 域名形站点默认自动 HTTPS(308 跳转+证书申请)**,内网明文须 `http://` 前缀站点块——首版漏此前缀
- **brain.md HOST 白名单**:域名接入须在容器 env `ALLOWED_HOSTS` 追加;`docker compose -p ccoe-brain`(项目名≠目录名时按 label 对齐,不然容器名冲突)
- registry 已加 fleet-proxy 两机条目(13→15 栈)

剩余:s3.ts.d3fend.cn 仅只读浏览面确认(rustfs 9000 /minio/health/live 200 已通);(可选)TAT 救援流程沉淀为 runbook。


## 后续沉淀(2026-12-07 12:50)

- 带外救援道已成册:[[runbook-tc-bj-oob-rescue]](herdr-ccoe/ 顶层)——判死先验尸三信号、金库凭据分级表、TAT API 判例全录、恢复验证链五步
- 全案状态:**闭环**(事故恢复 + 域名路由落地 + runbook 归档)


## 域名结构标准化(2026-12-07 13:05)

**标准定形**:`<服务名>.<类>.ts.d3fend.cn`,web 类省段:
- **web**(浏览器 UI):gist / observe / brain
- **mcp**(MCP HTTP 端点):gh-mcp / pve-mcp / quake-mcp / rdg-mcp
- **gw**(LLM 网关):overcast
- **api**(纯后端):vuln-db / s3 / rustfs / chdb
- 不入反代:ch-gateway(mTLS 证书面,L7 反代破 mTLS,保持 9443 直连)

**落地**:extra-records.json 6→12 域名(热加载零重启生效);两机 Caddyfile 重写按类分块;11 域名应用层全验(401/404/403 均为应用自身认证/路由行为,链路全通);仓内模板 12 服务同步(commit 32b7a91);registry 注域名标准注记。

**修正**:前版 gh-mcp.ts 错配 8317(overcast 口,curl 200 实为 overcast 应答)——标准化轮修正至 8080 真身(401 token 认证面正常)。

**流量结论**:域名体系零公网流量——DNS 查询字节级到 tc-bj;服务流量全走 tailnet 内网(100.64.0.4/5 直连),tc-bj 只出控制信令;内嵌 DERP(region 999)仅打洞失败时中继,LAN 内设备全 direct。


## 余账清偿收轮(2026-12-07 13:40)

用户令"不要余账",可自主动项全清:
- **qh latest 例外形收编**:重建镜像 + `quake-mcp:0.2.4` pin 进 compose(registry latest 红线注记解除)
- **ccoe-mcp `oo_query` 工具**(870e0a8):openobserve SELECT-only 查询动词(org+stream_type 全参;traces 检索正道,openobserve-mcp 吞 stream_type 判例的补偿面);实弹 harness_call 24h traces 426 spans
- **opengist RESTIC_PASSWORD 字面值收口**(6a159b7):部署位 compose → `${RESTIC_PASSWORD:?from .env}` + .env 600 真值(金库轮换真源);restic 快照链复验 2 snapshots 健康
- tc-bj 修后稳定 47min;config 临时备份清,dmesg 证据留 /root/ccoe-hang-evidence.txt

**条件触发型待办(非挂账,记档封轮)**:
- rustfs root 凭据重种——破坏性单独一轮,触发 = 用户点头;runbook 在 gh-mcp/runbook-rustfs-root-reseed.md
- openobserve 升级清空壳 org(harness_plugins/herdr_telemetry)——触发 = 上游发版带 org deletion(main #17648)


## lan-ubuntu runtime 修复(2026-12-07 14:10,t7x SplashShell 报障)

- **fnm 全退役(用户裁定:生态 runtime 已无 fnm)**:二进制丢→不补,fnm 数据面全清(share/fnm + state/fnm_multishells + cache,含 root 属主 pi/kimi npm 残留 18668 文件);.profile fnm 两行删(备份 .profile.bak-fnm)
- **node 转系统包形**:apt nodejs v22.22.1 + npm 9.2.0(lan-linux /usr/bin/node 同形,舰队统一);kimi 为独立 ELF 不受影响
- **PEP 668 不修系统 pip**:uv 0.12.22 在位即正解(uv 自管 python/venv)
- 判例:lan-ubuntu 出 GitHub TLS reset(GFW 形)——远程装二进制先在本机下再 scp;fnm 遗留 root 属主 node_modules 需 root 面清


## runtime 统一标准裁定(2026-12-07 14:30,t7g 发起三仓对齐)

**fleet 实勘终态**(八机):lan-linux/lan-ubuntu apt node 22.x(正形)· lan-mac brew node 26.14 · lan-win node 26.14 · **lan-pve fnm 残留已清**(bashrc fnm 行 + 数据面全清,ps 面无 node 消费者零风险)· lan-linux2/tc-bj 无 node(无需求)。fnm 生态退役完毕(lan-ubuntu 上一节 + pve 本轮 = 最后两处)。

**统一标准(三仓一致)**:官方包管理器源 + 最新稳定 LTS + 无版本管理器;python 例外形 = uv 为正门(自管 python/venv/PEP723,比 standalone 旁路更标准);特殊版本需求走用户级 tarball 旁路(同 PEP 668 形),不回版本管理器。


## vuln-db Airflow 迁 pi-server(2026-12-08,t7h 派单,回执确认闭环)

- **栈**:/opt/vuln-db-airflow 四容器(postgres/init/webserver/scheduler);iron 4.6G rsync 随迁;compose 真源 ccoe_cli/infra/vuln-db-airflow/(commit 19c2c81);registry 拆 vuln-db(服务面 @lan-linux)/vuln-db-airflow(@pi-server)两条目
- **tailnet-only(用户裁定)**:webserver 绑 100.64.0.9:8090(docker port 绑 tailnet IP 物理收敛,LAN 面实证 ConnectionRefused)——headscale 全互通无 ACL,绑定形即最硬实现
- **判例三则**:①pi-server→88 LAN 单向玻璃不可达,容器 endpoint 走 tailnet IP(rustfs 100.64.0.5 / API 100.64.0.4);②Dockerfile ENV PIP_INDEX_URL 恒赢构建环境变量——镜像源切换须改 Dockerfile(t7h 已上游化 ARG PYPI_INDEX 形,vuln-db d5be0e3);③清华 tuna 源在 pi-server 线路不可达(pypi.org 反而通)——tuna 非全网可达,pin 哪个镜像源要按线路实测
- **后续**:S3 队列第二小步(RustFS 条件写实弹)跑 pi-server 容器,t7h 届时再派单


## eve-ccoe 接管对齐(2026-12-08 启动,进行中)

**定位**:eve = 本智能体(eve 框架 agent 总称),此处指 t79 进化版,工位 lan-mac/t32(app: eve 自研 agent,ai-ccoe 仓,node :9300);用户令用 herdr-mcp 交流,配平其接管 ccoe 所需资源(docker 配置运维与服务全量)。

**eve 现状实勘**:ccoe CLI 可用(ai-ccoe 仓 dist,fleet status 实弹通)· registry 副本 15 条(已漂移:缺 pi-server vuln-db-airflow)· openobserve-mcp 在手(自验过)· 金库部分键(mac 侧 ~/.ccoe 有 app.key/identity.enc)。

**差距(我侧判)**:①registry 双副本漂移(win/mac 各一份,真源需统一——入 git or 单点持)②pi-server 不在 eve ssh 探测面 ③eve/t29 新起容器(context-gateway/servo-mcp×2/gist-mcp)未入 registry。

**已支援**:eve 建议的 observe health 流计数修已落(commit 9c180d3,七 org 汇总 61 流,streams:0 误导根除)。

**待**:eve 回差距清单自评(派单已发,它在忙自走修 hc_exec --json 追尾 bug 与 oo_query 流名校验)。

**eve 侧判例(它屏上实勘,值得共库)**:oo_query 只吃 SELECT ... FROM "<流名>" 形,SHOW STREAMS 被当全文检索报流不存在;流清单走 openobserve-mcp StreamList;hc exec 裸数组调用的 --json 追尾是它工具壳 bug(13/13 失败同因),它自走修。

## 变更 runbook 成册(2026-12-10)

- 本笔记的 `extra_records` 互斥事故(2026-12-07)已升为可复用的标准动作:[[runbook-headscale-change]](herdr-ccoe/ 顶层)—— 先验容器 + 四关 + SIGHUP 轻载 + 记录落点边界。
- 本轮判例入账:[[case-ledger]] #120(先验容器)、#121(tagged 设备不受 autogroup:self 覆盖)、#122(nodeAttrs attr 名靠客户端实证)。
- 注意区分两形:本笔记 2026-12-07 那次是「**容器已经起不来**才发现的互斥」;新 runbook 那一次是「**容器验提前拦住**的互斥」—— 同一条互斥约束,一个是事故、一个是拦截。
