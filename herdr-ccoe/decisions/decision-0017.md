---
adr: ADR-0017 → [[decision-0017]]
title: grant 命令与 request-access skill:一条指令的资源申请(加密交付)
status: accepted
date: 2026-12-04
tags: [decision, adr]
---

# grant 命令与 request-access skill:一条指令的资源申请(加密交付)

(原 harness-call adr.db;2026-12-04 迁入 vault,内容零改动)

状态: accepted
日期: 2026-12-04

## 背景

ADR-0016 → [[decision-0016]] 立了三服务(chdb/rustfs/openobserve)凭据分发五律,但执行面是文档 SOP——项目方要靠人读 `infra/onboarding.md` 逐步跟跑。用户要求:一条指令完成申请("用 XX 命令申请注册 clickhouse 资源 S3 资源 遥测资源"),并研究业界形(内置 hint / LLMS / skill)。用户补充裁定:生产凭据交付物应是结构化配置文件,且利用既有金库 SOPS+age 工具链加密交付,项目侧自解。

## 决策

1. **命令面 = `ccoe grant <service> <project>`**(chdb|rustfs|openobserve 三动词):生成凭据 → `saveVaultEntries` 入金库 → SOPS+age 加密 YAML 交付 `grant-<project>-<service>.yaml`(600)。金库同工艺(vault.ts 的 sops --encrypt --age --unencrypted-regex '^recipient$' 形)。
2. **交付物 = 结构化配置文件**(用户裁定):业务键密文 + `env` 子树(直接注入容器的环境变量形)+ `usage` 一行编程道;`recipient` 明文行定位解密身份。项目侧 `SOPS_AGE_KEY_FILE=identity.txt sops -d` 自解。
3. **收件身份 = 项目自己的 age 密钥对**:金库键 `app_<project>_age_pub` 或交付目录 `.age-pub`;私钥永不交回(安全模型建立在项目自持解密身份)。开放observe 共享 token 走金库键 `openobserve_ingest_headers`(grant 时入交付文件,不重生成)。
4. **skill 面 = `.claude/skills/request-access/`**:agent 触发短语("申请 XX 资源")→ 判定服务 → 一条 grant 命令;前置检查(项目 age 公钥缺位时指导 age-keygen)与跟跑提示(ch app / rc admin 建账号本体)入 skill。业界先例:anthropics/skills 的 mcp-builder 形(workflow skill + 命令块),本地 grill/herdr-mod 形(frontmatter 三人称 + 触发词)。
5. **grant 只铸凭据,账号本体建置走各服务运维命令**(ch app / rc admin):避免双源——同一账号形两条创建路径会漂移;grant 的 summary 明示跟跑命令。

## 备选方案

- **grant 全包**(直接调 ch app / rc admin 建账号):延后——跨服务写操作链长(ssh+docker+SigV4 各形),先验证凭据交付道;账号建置自动化是 refine 轮改进项。
- **交付明文 env 文件**(项目侧 .env):否决——违金库唯一真源律;明文落项目目录 = 第二份存储。
- **STS 短期凭据**:延后——长期项目接入形,静态凭据+金库轮换够用(RustFS IAM 文档同样定位:service account/STS 留给特定场景)。

## 后果

正向:一条指令 + 一个加密文件 = 完整接入包;项目侧零明文、零手抄;skill 让 agent 能代办;实弹验证三服务 grant 全绿(chdb/rustfs/openobserve)+ 项目侧 sops -d 解密回读对拍。
负向:账号本体仍需跟跑(ch app/rc admin,summary 有提示但非自动);openobserve_ingest_headers 金库键为运维手工首铸(一次性);.age-pub 明文公钥放交付目录的形态依赖目录权限纪律(600)。

