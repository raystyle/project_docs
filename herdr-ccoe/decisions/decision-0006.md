---
adr: ADR-0006 → [[decision-0006]]
title: 金库形态维持 SOPS+age
status: accepted
date: 2026-12-03
tags: [decision, adr]
---

# 金库形态维持 SOPS+age

(原 harness-call adr.db;2026-12-04 迁入 vault,内容零改动)

状态: accepted
日期: 2026-12-03

## 背景

金库(457 行 `vault.ts`)承载舰队凭据:25 组云账号 token、SSH key、R2 密钥。架构 = `app.key → identity.enc(age 身份 AES-256-GCM 二次加密)→ SOPS age 身份 → vault.yaml`;写入走 sops 官方二进制(官方工具不自造判例),读取走 sops-age 纯 TS 内存解密(热路径零子进程),身份源与 ohmypwsh 同 SOPS 钥匙链互通(S006 实证)。2026-12-03 研究了两轮替代:①dmno-dev/varlock(★5.2k);②全谱方案(OpenBao / Infisical / pass-age / 1Password Connect)。

## 决策

1. **金库不动**。SOPS+age 即单操盘手舰队凭据的行业标准形态;两次研究均未找到值得迁移的净收益。
2. **varlock 定位错位,不替换**:它解决"env 文件怎么安全给 AI 看"(`@sensitive` schema + `varlock scan` 泄漏扫描 + 日志脱敏),秘密本体靠 plugin 从 1Password 等后端拉——是配置编排器,不是凭据库。我们金库是秘密本体的库 + 程序化 API 消费(非 env 注入),不同问题。加密面为自研 ECIES(P-256+HKDF+AES-GCM,对齐 Swift Secure Enclave),无第三方互通生态位。
3. **服务器型方案(OpenBao/Infisical/Vault)现不引入**:单操盘手无多租户/动态凭据/按路径 ACL 需求;git 历史即审计。OpenBao 运维代价有真实判例(VizzleTF/homelab:Raft 快照管道 + DR 包仪式 + 定时备份);Infisical 要自托管 Postgres+Mongo 栈。HashiCorp Vault 本体 BUSL 许可,一票否决(分叉选 OpenBao)。
4. **留迁移触发器**(满足任一再评估,模式 = bklo94 分层正形:OpenBao 种子从 vault.yaml 导入):
   - 需要短期动态凭据(TTL token、按会话发云密钥)
   - 需要按路径 ACL(agent 只能取某几组)
   - 出现第二个操作者
5. **吸收 varlock scan 理念**(不装 varlock):秘密泄漏主动扫描进 dev 工具链 lint/hook 面,补 REVIEW.md 静态规则之外的运行时扫描缺口——另立小需求,不属本 ADR 实施面。

## 备选方案

- **varlock**(★5.2k,MIT,活跃):否决——存值形态(指针 vs 本体)、消费面(env 注入 vs API 取)、信任链(自研 ECIES vs SOPS/age 生态)三面全错位。可借:scan 理念(已入决策 5)。
- **OpenBao**(★9.4k,Vault 的 LF 分叉,MPL-2.0):否决于当下——又一 7×24 服务,与"运维面收敛"(dctl 淘汰、统一运维中心主轴)相逆。触发器满足再上。
- **Infisical**(★31k,MIT):否决——单操盘手用不上团队功能,自托管数据库栈过重。
- **pass/age(passage)**:否决——结构化 vault.yaml 会散成一密一文件目录树;读路径从内存 TS 解密退化为子进程;优点(离线/git/age)我们已全有。
- **1Password Connect / Doppler 等 SaaS**:否决——出网依赖,离线舰队不可用,信任模型不符。

## 后果

- 金库维持现架构,零迁移成本;eilst/runner-mesh 判例证实同构 fleet(secret zero 一行 age 钥分机拷贝)是社区共识形态,不是孤例。
- 短板照单认领,小改不架构:①轮换节奏缺位——vaultStatus 可加 lastRotated 元数据,超期面板飘黄;②泄漏主动扫描待立需求(决策 5)。
- 触发器(决策 4)出现时,本 ADR 重新打开;在此之前替代方案讨论免重考。

## 修订

- 2026-12-03:两轮先例研究(varlock 专项 + 全谱扫描)当日完成,结论归档于此。
