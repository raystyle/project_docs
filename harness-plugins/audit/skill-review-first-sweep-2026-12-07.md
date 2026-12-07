---
title: skill-review 首役全量审查(28 SKILL)与修复留痕
tags: [audit, skill-review, overfitting, noise-trail, harness-plugins]
---

# skill-review 首役:28 SKILL 全量审查(2026-12-07)

## 战役形态

skill-review(evo 0.5.8)落地当天首役即审全家:28 SKILL,fork ×6 并发(≤5 上限纪律下分两波补发),四面判据,findings 四件套。修复分红/黄两档,同轮 6 插件升版推 b0cf1d6。

## 红修(死链/过期,3 件)

1. **herdr dev skill 死引用(最重)**:4da1ffd 三 skill 重组删了 views_check.py/views_sync.py 却把 SKILL.md 的 9 处引用搬进新 skill——0.2.7 起 6 个版本部署/调试/安装三链断,无人发现(无门覆盖 skill→捆绑脚本的存在性)。修复:脚本从 git 历史恢复;views_sync 用户裁定改 bash 形(零解释器依赖),check 留 python(shared.json 心跳解析)。**判例:死引用是"重灾区最能藏"的病——lint 的 markdown_links 门只验 md 链接,不验 SKILL 引用的脚本文件**;后续可考虑 relations 门补 skill→scripts 边。
2. **ship gitleaks 死路径**:部署指 `/d/ohmyenv/`(已不存在)→ cargo install 形。
3. **runtime dotnet 8.0 指引过期**:与三仓统一标准冲突(t79/t7x 裁定链:dotnet 上当代稳定 + SDK 用户级 tarball 官方例外 + npm 用户级 prefix + AppleEvent 硬边界)。

## 黄修(锚清理,约 25 条)

工位锚(t79/t6f/t7x/lan-ubuntu)、单例源锚(mintlify/tracking/demo-views/445=445/commit 哈希)、计数锚(18 个/105/91/15 行/N=27)、版本日期锚(v0.9.0/2026-12-03)、票据锚(ADR-001/002)、本机路径锚。修法全走"属性化 > 判例外移 > 删除"次序,出处归 vault/提交。

超线收敛:dev 136→85、runtime 113→64、tlm 96→80、chat 96→90、spec 92→90(外移 references 六件:audit-faces/analysis-recipes/引擎速查/layout/gallery/hc-manual 翻台节)。

## 审查器自反命中(高价值)

- checklist 面 3"对照实际调用点"在只读一遍内不可执行 → 改语义级对照,实际调用核验归 tlm 定期跑
- 上游公开 issue 锚(uv #15156)与内部票据锚要区分 → 补豁免条款

## 过程事故(门的价值实证)

批量 python 编辑脚本变量错行(s2 = s.replace...),把 brain-md/SKILL.md 整个覆写成 search-fetch 内容——**lint 的 plugin_dir_complete + markdown_links 门当场红**,git checkout 恢复重落。判例:批量脚本改 skill 危险,单文件 Edit 替代;门在,事故过不了发布。

## 残留(不修,记边界)

- officecli 417 行:上游 vendor 整编形,非本仓惯例可控——豁免记档
- herdr chat description 触发语窄(弱命中):留待实际使用第二次命中验证
- stream L44 "rooms/tasks 已废弃"需上游确认:范围外不动

关联:[[decision-0023-skill-review-two-defects]](本役的 skill 出生档)。