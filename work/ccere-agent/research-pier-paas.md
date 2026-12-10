# Research: Pier 轻量 PaaS(lan-linux devops 平台中心,换 Coolify)

- 源:https://pier.team/llms-full.txt(全量文档 dump 138KB)+ repo joveptesg/pier
- 日期:2026-12-10(owner 裁定:Coolify 不用了,换研究 Pier)

## 是什么

单二进制 Rust PaaS(AGPL-3.0):Axum+Bollard+rusqlite(SQLite WAL)+内嵌 Traefik。
~15MB 二进制,idle 20–40MB RAM;Coolify 对照 6+ 容器 750MB–1.2GB。
面板 HTMX+Alpine(~30KB JS),默认口 8443(自签起步,https://IP:8443/setup 建号)。

## 成熟度(2026-12-10 实测)

- 47 stars/4 forks/2 open issues;单贡献者 Alexlisg(570 commits);repo 建 2026-03,最后 push 2026-12-05(日更活跃)
- 版本线:llms.txt 写 1.0.0(陈旧),README 已到 1.4.3+(带 pier-updater 自更新链)
- 风险:单维护者+年轻项目;内网自用可接受,不承载对外商业面

## 与我们需求的咬合

1. 资源:lan-linux 62GB RAM/754G 空盘,远超 512MB 门槛;Railpack auto-build 要 4GB+40G 也无压力
2. npm registry 内置(私有+代理镜像 npmjs.org,LRU 缓存,TTL 304 短路)——对我们的 node 工具链是实增益
3. 多服务器:pier-agent 轻量无状态守护(core 经 pinned TLS 指纹的 HTTPS 驱动),可纳管 lan-linux2/lan-ubuntu/pve;agent 可 promote 成 core(联邦 peer_cores)
4. 内置 WireGuard mesh(pier-net-helper root 守护,经 Unix socket)——与 Tailscale 重叠,可不开
5. 备份:cron pg_dump/mysqldump/mongodump/redis BGSAVE → S3 兼容桶
6. 告警:10 预置规则(CPU/RAM/盘/容器崩/deploy 失败/agent 离线/SSL 到期)→ TG/Discord/Slack/email

## lan-linux 落位冲突清单(2026-12-10 实测,sudo census)

- **80=caddy(pid 19961277,root)**:DERP 单点链的 caddy(hs:443→caddy→headscale 判例同族);Pier 的 Traefik 要 80 须 caddy 让位或改绑定
- **443 空闲**:Pier 的 Traefik 可直取
- 8443 被 coolify 占;Pier 面板默认也是 8443 → 拆 coolify 即让位
- 8000=coolify 面板(将废);9080/18443=dokploy-traefik(单机形,28+4 路由,继续并行)
- 安装形:官方一行 `curl -fsSL https://pier.team/install | sudo bash`(装 Docker 若缺;binary 从 GitHub release 拉,sha256 校验;建 pier 系统用户+systemd)。我们 Docker 已在,二进制直走 Option C 手动形亦可
- 数据/密钥布局:/opt/pier/{bin,.env(PIER_SECRET AES-256-GCM),data/pier.db+backups+traefik/};密钥与库分离,泄库不泄密
- sudo NOPASSWD 在(sudo-ok),sysops 可全程自动装

## 拓扑裁定建议

- 443 归 Pier 的 Traefik(空闲直取);80 caddy 让位=DERP 链改动,牵 headscale,须 owner 批,建议首期只上 443+8443 面板,80 后置
- 域名:pier.ts.d3fend.cn(A→100.64.0.4,aliops 加;与 dns-cert TXT 同窗)
- Coolify 退场:4 容器 stop+rm,/data/coolify 先留到 Pier 验收过再清(敏感写须 owner 批)

## 判词

Coolify(4 容器/重)→ Pier(单二进制/轻)与 owner「轻」取向一致;风险=年轻单维护者,缓解=内网自用+数据易迁(SQLite 单文件+.env)。可作为 devops 平台中心落地,coolify 即拆。

- 关联:[[decision-dokploy-deploy]](前任战役)、[[research-dokploy-https]]、[[derp-singlepoint-caddy-upstream 判例:caddy 是 DERP 链一环]]
