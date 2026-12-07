---
title: 舰队资产清点基线 + 全机域名双层体系(2026-12-07)
tags: [runbook, fleet, assets, dns, tailnet, inventory]
---

# 舰队资产清点(2026-12-07 实勘基线)

用户指令:"先清点所有的机器资产、机器IP、机器域名" + "所有资产都要有域名" + immortalwrt 太长换 openwrt。

## 机器 13 台(ccoe host list,vault hosts 键真源)

| 机器 | 层/系统 | 公网/LAN IP | Tailnet IP | 域名 | 用户 |
|---|---|---|---|---|---|
| tc-hk | cloud/linux | 43.161.248.154 | 100.64.0.12 | tc-hk.d3fend.cn(公网) + tc-hk.ts(内) | ubuntu |
| tc-bj | cloud/linux | 62.234.186.128 | 100.64.0.8 | tc-bj.d3fend.cn + tc-bj.ts | **ubuntu**(ray 被 tailnet SSH ACL 拒——用户级非网络级) |
| ali-bj | cloud/linux | 39.97.231.168 | 100.64.0.13 | ali-bj.d3fend.cn + ali-bj.ts | root |
| pi-server | cloud/aws | 54.251.25.97 | 100.64.0.9 | pi-server.ts.d3fend.cn | ubuntu |
| oob-server | cloud/aws | 13.215.113.48 | 100.64.0.10 | oob-server.ts.d3fend.cn | ubuntu |
| lan-mac | lan/mac | 192.168.88.169 | 100.64.0.11 | lan-mac.ts.d3fend.cn | ray |
| lan-linux | lan/linux | 192.168.88.12 | 100.64.0.4 | lan-linux.ts.d3fend.cn | ray |
| lan-linux2 | lan/linux | 192.168.88.4 | 100.64.0.5 | lan-linux2.ts.d3fend.cn | ubuntu |
| lan-ubuntu | lan/linux | 192.168.88.7 | 100.64.0.6 | lan-ubuntu.ts.d3fend.cn | ray |
| lan-win | lan/win | 192.168.88.8 | 100.64.0.3 | lan-win.ts.d3fend.cn | ray |
| lan-pve | lan/linux | 192.168.88.88 | 100.64.0.2 | lan-pve.ts.d3fend.cn | root |
| glkvm | lan/linux | 192.168.88.99 | 100.64.0.7 | glkvm.ts.d3fend.cn(册内别名 glmkvm) | root |
| openwrt(册名 wrt) | lan/路由 | 192.168.88.2 | 100.64.0.1 | **openwrt.ts.d3fend.cn**(extra-records 新增) | root |

## 域名双层体系

- **机器层 = MagicDNS 自动**:`<设备自报名>.ts.d3fend.cn` 全 13 台自动有,ping 全通验证。设备名 ≠ 册名时跟设备名(glkvm/immortalwrt 是真名)。
- **服务层 = extra-records 手工**(tc-bj /opt/desk/hs-data/extra-records.json,13 条):gist/observe/gh-mcp/pve-mcp/quake-mcp/rdg-mcp/overcast/vuln-db/chdb → 100.64.0.4;brain/s3/rustfs → 100.64.0.5;**openwrt → 100.64.0.1(本次新增,设备名太长不跟 MagicDNS 名)**
- 公网域名:三云机 <name>.d3fend.cn + hs.d3fend.cn(控制面 → 62.234.186.128)

## 落地动作(本次)

1. vault hosts 键 13 台 domain 全补(3→13):LAN/aws 机补 MagicDNS 形——走 **saveVaultEntries 库封装**(tsx ESM .mts 脚本,loadVaultTree 安全校验 44 键无损后写)
2. 册名↔设备名对齐修正:wrt→openwrt 域名、glmkvm→glkvm 域名(名字字段不动,只对 domain)
3. openwrt A 记录入 extra-records + headscale restart 加载(热加载判例在 tracking 笔记,但本次 restart 形实测也通)

## 判例(本役新增)

- **vault 写入正道 = saveVaultEntries 库封装**(merge 语义/明文临时 0600/sops 官方加密重写/recipient leaf 保全)——**sops set CLI 的 index-value 形三种写法全拒**(Invalid --set value format),别跟它搏斗
- **loadVaultTree 读侧对非 string 值静默丢键**(代码注释实证:JSON 形/纯数字形两次踩坑)——整树重写前必须先验读出键数 == decrypt 键数,防写回丢键
- **MagicDNS 域名跟设备自报名**,册名是人记别名——domain 字段必须写设备真名,别名想短(extra-records 加一条)是正解
- **dig 公网 DNS 查 MagicDNS 域名必 NXDOMAIN**(MagicDNS 走 tailscaled 内部解析)——验证用 ping/curl,不用 dig
- vault 笔记的"三段形 <服务>.<类>.ts"是未落地设计稿,生产实际两段形 <服务>.ts——笔记超前记了标准
