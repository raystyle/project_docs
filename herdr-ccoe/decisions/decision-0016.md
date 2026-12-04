---
adr: ADR-0016 → [[decision-0016]]
title: 三服务凭据分发统一标准:金库唯一真源 + 每项目最小权限账号
status: accepted
date: 2026-12-04
tags: [decision, adr]
---

# 三服务凭据分发统一标准:金库唯一真源 + 每项目最小权限账号

(原 harness-call adr.db;2026-12-04 迁入 vault,内容零改动)

状态: accepted
日期: 2026-12-04

## 背景

三服务(chdb / openobserve / rustfs)已成 ccoe 统一运维面,其他项目要接入使用。凭据分发此前各服务各形(ch:ch app 自动入金库;oo:otlp.env 单 token;rs:root 凭据 + 无 IAM 分发面),无统一标准。用户裁定:分发标准要统一成文。先例研究:RustFS IAM 模型(官方 iam.md:root/IAM user/service account/STS/OIDC 五类身份 + AWS IAM policy 语义),rc CLI v0.1.38 管理面实弹。

## 决策

1. **金库唯一分发真源**(ADR-0006 → [[decision-0006]] 形延伸):三服务凭据统一走 `~/.ccoe` 金库,接入命令生成即入金库(`saveVaultEntries`),项目侧只拿键名;凭据不进聊天/git/邮件。
2. **每项目独立账号 + 最小权限**:chdb = `app_<name>` INSERT-only + 配额(ADR-0013 → [[decision-0013]] 已立);rustfs = IAM user `app_<name>` + canned policy(readwrite/readonly)或单 bucket 自定义 policy(**本轮新增**——此前只有 root 一套凭据);openobserve = 共享 ingest token 维持(per-service 面按规模触发挂账,当前 4 工位不够拆分阈值)。
3. **端点 MagicDNS 短名**(混形裁定延伸):项目配置 `lan-linux` / `lan-linux2` 短名或 FQDN,IP 永不写死。
4. **标准成文 = `ccoe_cli/infra/onboarding.md`**:五律 + 三服务速查表 + rustfs SOP 全形(申请→授权→入金库→取用→往返验证→注销)。
5. **轮换**:金库重铸为通用道;rustfs 另有 IAM disable/enable 渐进轮换(rc admin user set-status)。

## 备选方案

- **openobserve 也拆 per-service token**:否决——4 消费端共享单 token 运转良好,拆分增加管理面而无实际隔离收益;规模触发再拆(写入挂账)。
- **service account(STS 派生键)作为 rustfs 分发形**:延后——STS 适合短期/临时凭据场景,长期项目接入 IAM user 更直白;service account 留给"单用户多端点"场景按需用。
- **分发走邮件/聊天明文**:否决——违金库唯一真源律;shared channel 只传键名不传值。

## 后果

正向:接入方一条 SOP 走完,零口头约定;rustfs 获得真正的多租户 IAM 面(此前单 root);三服务接入形对齐(ch 已是标准形,rs 补齐,oo 记挂账)。
负向:rustfs IAM 面新上(uncured 期)——policy JSON 自定义面未自动化(rc 手工);oo per-service 拆分挂账需有人盯规模;onboarding.md 是 docs 面(违 ADR-0009 → [[decision-0009]] docs 退役裁定?不——它进 infra/ 且是操作 SOP 非决策记录,ADR 本体在 SQLite)。

