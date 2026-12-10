---
name: j-07-rustls-trust-anchor-needs-ca
title: 判例 J-07 rustls 不接受「裸自签 leaf」当 trust anchor —— 证书必须两级 PKI
status: accepted
date: 2026-12-10
tags: [judgement, ccoe-agent, tls, rustls, webpki, openssl, pki, certificate]
---

# 判例 J-07 rustls 不接受「裸自签 leaf」当 trust anchor

> **一句话判据**:**判「这个证书能不能当信任锚」必用客户端同款 TLS 栈(rustls/webpki)验;`openssl s_client` 的 `Verification OK` 不作数。**
> **事实来源**:仓内 `ccoe-agent/docs/judgements.md` **J-07**(commander 派单转述)。curator 本面**无仓访问、未复跑** ⇒ 下文的命令形/证据串均为转述,引用前回仓内原文与真机。
> **零值纪律**:证书面只写**判据与命令形**,不贴证书正文、不贴私钥、不贴任何 `*_CACERT` 的值。

## 一、症状

- agent(**reqwest + rustls**)设上 `*_CACERT` 后,**每 30s** 一条 `error sending request for url` —— 功能整段不可用,且报错**只有外层一行**,看不出是证书面;
- **同机对照两面都说「证书没问题」**:`openssl s_client -verify_return_error` = **Verification OK**;`curl --cacert` = **200**;
- **摘掉 CACERT 立刻通** ⇒ 症状与「加了信任反而坏」强绑定 —— 这是最强的指向:失败发生在**信任锚判定**这一步。

## 二、根因

**core 证书是自签 leaf:san 齐全但零扩展 —— 它不合格当信任锚。**

- `openssl x509 -ext basicConstraints` 回 **`No extensions in certificate`**;
- 缺 `basicConstraints CA:TRUE` ⇒ 它不是 CA 证书 ⇒ **webpki(rustls 的验证内核)按规范拒绝把它当 anchor**;
- **OpenSSL 则宽松地肯收** ⇒ **两栈判读分叉**:同一张证书,OpenSSL 说 OK、webpki 说不行;
- ⇒ 不是「SAN 没写全」也不是「证书版本旧」—— 那是另一支(ADR-0012 §四 坑 2 / J-03:必 X.509 v3 + SAN,否则 `UnsupportedCertVersion`)。本条错的是**证书角色**(leaf vs CA / 能不能当锚)。

## 三、做法

1. **两级 PKI**:
   - **CA**:`basicConstraints CA:TRUE`(单独一张,只当锚);
   - **leaf**:由该 CA 签发、`CA:FALSE`、`EKU=serverAuth`、**SAN 写全**(域名 + IP 全进)。
2. **同一文件既当 leaf 又当 CA 是隐患**:这种「一张自签证书自己给自己当信任锚」的形,必须用**客户端同款 TLS 栈**验 —— 拿 `openssl` / `curl` 验就是本条事故的重现路径。
3. **失败日志带 source**:写成 `{e}; cause: {cause}` —— 只打 `error sending request for url` 会把「证书校验失败 / 超时 / DNS / 拒连」全混成一团,排障得从零重来。
4. **换 CA 后四连验收**(缺一不算过):
   1. 新 CA 下请求 **200**;
   2. **旧 CA 必失败**(负控:证明新配置真在起作用,不是碰巧通);
   3. **`--resolve` 指域名**的请求 **200**(SNI / 域名路径通,不是只有 IP 直连能走);
   4. `openssl s_client` 仍 **Verification OK**(兼容面不回归 —— 注意这一条**只是兼容面**,不能当主判据)。
5. **与既有坑的分工**:ADR-0012 §四 坑 2 管**版本 / SAN**(rustls 报 `UnsupportedCertVersion`);本条管**扩展 / 角色(能不能当锚)**。两条都要过,不是二选一。

## 四、验收

验收形就是上面的**四连**:新 CA 200 / 旧 CA 必失败 / `--resolve` 域名 200 / `s_client` Verification OK。

读数纪律:

- 第 2 条是**负控**,不能省 —— 只有新 CA 通,证明不了「刚才那条路被挡住了」(他域判例 `#82` 负控须自证敏感、`#66` 失败路径零副作用);
- 第 1、3 条必须**分别报**,不得合并成「都通了」—— 一个是直连面、一个是 SNI/域名面(`#48` 四元限定);
- 观察窗口要覆盖原故障周期(**每 30s** 那个);单次 200 不抵一条 crash-loop 型症状。

## 五、边界

- **不改仓内原文**:`docs/judgements.md` 是 J-xx 真源;本档只做 vault 面落档。
- **不落值**:不贴证书正文/指纹以外的变体、不贴私钥、不贴 `*_CACERT` 的值。
- **不用 openssl 侧结论代替客户端栈验证** —— 那正是本条要防的错;此条对「自己将来重验」同样生效。
- **未复跑**:本面无仓访问;四连验收的执行面在真机(执行面 = sysops / operator)。

## 关联

- 索引:[[ccoe-agent/judgements/README]]
- 同批上一坑(版本/SAN 支):[[ccoe-agent/adr/adr-0012-openwrt-host-onboarding]] §四 坑 2 · [[ccoe-agent/devlog]] O5
- 他域判例账同族:[[herdr-ccoe/reference/case-ledger]] **#48**(四元限定:本条限定「哪个 TLS 栈」)· **#82**(负控须自证敏感 —— 旧 CA 必失败)· **#123**(单点绿不算证,须补内容判据 + 反例)· **#113**(探活必带 SNI)· **#73**(官方/规范边界是第一道闸:webpki 按规范拒,不是 bug)
- 仓内真源:`ccoe-agent/docs/judgements.md` **J-07**
