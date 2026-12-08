---
title: DERP 单点风险立项(只立项,不施工)
status: open
date: 2026-12-08
tags: [tracking, tailnet, risk]
---

# DERP 单点风险立项(2026-12-08,owner 批)

## 立项结论

lan 面与云面之间的 tailnet 连通性**完全依赖单一 DERP 节点**;owner 已批准立项评估,方案细节与 Infisical 试验(见 [[decision-0027]])结论一并报,**本轮不施工**。

## 实测事实(2026-12-08,lan-linux 侧只读实测)

- 13/13 节点在线:7 direct / 5 relay。
- relay 的 5 台全是云机:tc-bj(.8)、pi-server(.9)、oob-server(.10)、tc-hk(.12)、ali-bj(.13)。
- relay 全部经 region `d3fend` = D3FEND Beijing,`hs.d3fend.cn`:443(DERP over 443 / STUN 3478),**该 region 仅一个 DERP 节点(100a)**;region 999 "Headscale Embedded DERP" 未启用/未测到延迟。
- lan 侧 6 台(wrt/lan-pve/lan-win/lan-linux2/lan-ubuntu/glkvm/lan-mac)均 direct,当前不受影响。

## 单点故障后果

`hs.d3fend.cn:443` 一挂 → 5 台云机与 lan 面互相不可达;控制面(headscale 本体)与中继面同机同域,两个面同时失效,无降级路径。

## 待评两条路(不选,只列)

1. 加第二 DERP 节点(异云商/异区域,避免同机房共死),验证 region 自动选择与切换行为。
2. 启用 region 999 embedded DERP 并实测定延迟/带宽;若延迟可接受则可作降级道,否则仅作控制面冗余。

## 旁证:lan-linux 无法端口映射

netcheck `PortMapping` 为空是云机↔lan 只能 relay 的原因之一;是否评估 LAN 侧 UDP 打洞策略,待方案轮一并看。

## 收口条件

给出"第二 DERP vs embedded 999"的成本/收益对比 + 至少一次真断(DERP 不可达)演练的降级效果实测;在此之前现网零改动。

## 修订(2026-12-08,方案评估前置事实)

`tailscale debug derp-map` 实测:region 999 的 embedded 节点 `999` 也落在 **`hs.d3fend.cn:443 / 3478`** —— 与 region 100 的 `100a` **同一台 tc-bj、同一域名**。

因此「启用 region 999」与「加第二 DERP 节点」**不是等价选项**:若不同时换宿主,启用 999 后单点属性依旧存在。两条路真正要回答的是同一个问题——

> 第二个 DERP 落哪台机、走哪个域名,以及它与 tc-bj 是否共死(异云商/异区域优先,control plane 与 relay 面是否分开)。

上节「待评两条路」按此修订后再评,原文保留作事实存档。
