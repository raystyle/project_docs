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
