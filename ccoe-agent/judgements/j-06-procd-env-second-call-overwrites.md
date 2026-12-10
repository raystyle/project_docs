---
name: j-06-procd-env-second-call-overwrites
title: 判例 J-06 procd 的 env 组是「整组覆盖」—— 两次 procd_set_param env 只保留最后一次
status: accepted
date: 2026-12-10
tags: [judgement, ccoe-agent, procd, openwrt, immortalwrt, env, ubus]
---

# 判例 J-06 procd 的 env 组是「整组覆盖」

> **一句话判据**:**判 procd 单元到底注进了什么 env,看 `ubus call service list '{"name":"<svc>"}'` 的 env 组,不看 init 脚本。**
> **事实来源**:仓内 `ccoe-agent/docs/judgements.md` **J-06**(commander 派单转述)。curator 本面**无仓访问、未复跑** ⇒ 机理与判据按派单原文,现场复跑请回仓内原文 + 真机;凡未复跑处按「转述」读。
> **零值纪律**:本档只出现**键名**(`PIER_AGENT_TOKEN` / `PIER_CORE_CACERT`),不记任何值、不记长度以外信息。

## 一、症状

ImmortalWrt 上 `pier-agent` 的失败形**不是一次报错,是一串**:

- 每 **5s** 一条 `PIER_AGENT_TOKEN is not set — refusing to start`;
- **6 次**后进 **crash loop**;
- `pidof` **空**(没有活进程);
- **端口不监听**(面板/观测面看不到该 agent);
- 而 init 脚本里 `. /etc/pier-agent/auth.env` **明明 source 过** —— 单读脚本,怎么读都「对」。

⇒ 关键提示:**失败面按时间重复、且每次都是同一个 `not set`,说明注入口在启动那一刻就已经不含该键**,不是「值错了」,是「键根本没进去」。

## 二、根因

**`procd_set_param env` 调两次 = 后者覆盖前者。**

- env 面**不是逐键累加**,是**整组替换**:第二次调用写入的那组键,把第一次那组**整组顶掉**,前面的键**静默丢**(不报错、不告警);
- **证据面**(派单原文):`ubus call service list '{"name":"pier-agent"}'` 的 env 里**只剩最后一次调用那组**(只剩 `PIER_CORE_CACERT`)⇒ `PIER_AGENT_TOKEN` 从未进入 procd 的 env;
- **两个面不是一回事**:`source` 过的变量只活在**发起 source 的那个 shell** 里;procd 的 env 组由 `procd_set_param env` 决定 —— **source 成功 ≠ 进了 procd env**。

## 三、做法

1. **一次调用写完所有 `K=V`**(单行、单次、全量):`procd_set_param env A=1 B=2 C=3 …`。
2. **排障看 ubus 不看脚本**(判据见顶部一句话):脚本证明「我打算注入什么」,ubus 证明「procd 真的拿到什么」。
3. **`set -a` 是无关紧要的干扰项**:它解决的是「source 的变量不被 export」,与本条(**整组覆盖**)不是同一个机制 —— 上一轮误判就栽在把注意力放在 `set -a` 上。既别把它当解法,也别把它当根因。
4. **与 J-03 的关系(同源,不重复立论)**:J-03 说 procd env 是**单参数 `K=V` 形**,其推论就是「**一次调用写全**」;J-06 是这条推论的事故实例 —— 错误形(调两次)= 后一组覆盖前一组,正确形 = J-03 那一句推出来的形。**J-03 的 vault 落地引用面在 ADR-0012 §四 坑 1,本档不另抄 J-03 原文。**

## 四、验收

- `ubus call service list '{"name":"pier-agent"}'` 的 env 组**同时含全部键名** —— 逐个键名点名核对(只点键名,不贴值);
- agent 不再打印 `refusing to start`;`pidof` 有值;监听面在(`ss -ltnp` 或该机等价面);
- **观察 ≥6 个原失败周期(约 30s)**:不复发才算过 —— 单次起来不算,原症状是 5s×6 的循环,短窗口绿是假绿。

## 五、边界

- **不改仓内原文**:`ccoe-agent/docs/judgements.md` 是 J-xx 编号与正文真源,本档只做 vault 面落档,不代仓内改主档。
- **不落凭据值**:只键名;与 custodian 的「值永不进对话」同款红线。
- **未复跑**:本面无仓访问,机理/证据串均为派单转述;引用前回仓内原文,真机复跑由执行面(sysops / operator)做。
- **不外推到 systemd**:本条是 procd 的语义,`systemd` 的 `Environment=` 多次书写是**追加**语义 —— 照抄方向反过来就是另一类错。

## 关联

- 索引:[[ccoe-agent/judgements/README]]
- J-03 落地面(procd env 单参数形):[[ccoe-agent/adr/adr-0012-openwrt-host-onboarding]] §四 坑 1 · 溯源见 [[ccoe-agent/devlog]] O5 三条判例
- 他域判例账同族:[[herdr-ccoe/reference/case-ledger]] **#95**(改的那份 ≠ 跑的那份)· **#128 / #134**(取错面族 —— 本条也是「读脚本面 vs 读运行面」)· **#48**(观测须带限定条件:本条限定的是「哪个面:脚本 / shell / procd env」)
- 仓内真源:`ccoe-agent/docs/judgements.md` **J-06**
