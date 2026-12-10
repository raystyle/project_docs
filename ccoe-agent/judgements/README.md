---
name: judgements-index
title: ccoe-agent 判例索引(vault 落档面;J-06 / J-07 已归档)
status: active
date: 2026-12-10
tags: [judgement, index, ccoe-agent]
---

# ccoe-agent 判例索引

> **编号与正文真源**:仓内 `ccoe-agent/docs/judgements.md`(J-xx)。
> **本页职责**:只做 **vault 落档索引** —— 哪条判例已在 brain.md 有档、档在哪、一句话判据是什么。
> **体例对齐** [[ccoe-agent/adr/README]]:索引行只写「编号 / 文件 / 标题 / 状态 / 一句判据 / 日期」;**判例详情回各档与本仓原文,不在索引页复述**;**不改历史行**(修订走该档自己的「补记 / 沿革」节)。
> **链接形**:表格内用裸 wikilink(不带 `\|` 别名)—— 别名形不会被图谱解析。

| # | 文件 | 标题 | 一句话判据 | 日期 |
| --- | --- | --- | --- | --- |
| J-06 | [[ccoe-agent/judgements/j-06-procd-env-second-call-overwrites]] | procd 的 env 组是「整组覆盖」—— 两次 `procd_set_param env` 只保留最后一次 | 看 `ubus call service list` 的 env 组,不看 init 脚本 | 2026-12-10 |
| J-07 | [[ccoe-agent/judgements/j-07-rustls-trust-anchor-needs-ca]] | rustls 不接受「裸自签 leaf」当 trust anchor —— 证书必须两级 PKI | 用客户端同款 TLS 栈(rustls/webpki)验证书,openssl OK 不作数 | 2026-12-10 |

## 未在 vault 单独落档的编号(不造假行)

- **J-01 / J-02**:仅仓内 `docs/judgements.md`;vault 面**无档、也无引用面**(curator 本面无仓访问,内容未取)。
- **J-03**:仓内原文是真源;vault 面已有**落地引用**而非独立档 —— [[ccoe-agent/adr/adr-0012-openwrt-host-onboarding]] §四 三坑(procd env 单参数形 / 自签必 v3+SAN / BusyBox 无 `install`)+ [[ccoe-agent/devlog]] O5 三条判例溯源。故**不另建独立档**:单一真源不分叉,ADR 已承载的就只留指针。
- **J-04 及以后的编号**:本面在 vault 全局检索**未见引用**(三组关键词已换);是否存在由仓内 `docs/judgements.md` 定,**本面不补号、不臆造**。需要时由 commander 派单补档。

## 维护口径

1. **加档同批加行**:新增 J-xx 落 vault 时**同批**在本表补一行 —— 索引不得说谎(加档不加行 = 索引失真)。
2. **索引不复述**:判例正文只在各档里;索引页出现第二条正文 = 分叉风险。
3. **判例 vs ADR 分工**:ADR = 裁定/架构(为什么这么建);判例 = 一次事故的**形状 + 判据**(下次怎么一秒认出)。两者**互链不互抄**。
4. **不重复建档的判据**:若某判例的结论**已被现有档/ADR 完整承载**,只补指针不新建文件;#J-06 与 J-03 即此关系(同源,新层是「两次调用整组覆盖」+ ubus 判据面,故单独立档并联到 J-03)。
5. **时点纪律**:新档写 `date`;内容变更走该档内「补记」段,不回改历史行。

## 关联

- ADR 索引(同目录体例母本):[[ccoe-agent/adr/README]]
- J-03 落地面:[[ccoe-agent/adr/adr-0012-openwrt-host-onboarding]](§四 四段坑表 / §八 实测·推断分栏)
- 他域判例账(不属本索引,只作同族指针):[[herdr-ccoe/reference/case-ledger]]
- 开发过程:[[ccoe-agent/devlog]](O5 节三条判例溯源)
