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
