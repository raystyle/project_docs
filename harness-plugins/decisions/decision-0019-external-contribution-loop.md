---
project: harness-plugins
tags: [decision, cross-repo-contribution, gov, telemetry, herdr-chat]
---
# decision-0019: 外部仓工位直改插件仓的收编闭环(vuln-db-server 双修判例)

**status**: accepted
**date**: 2026-12-06

## 背景

vuln-db-server 工位(本机 herdr 窗口,分支 feat/loco)做 gov 役对拍时,按"不一致 = 插件 bug 优先修插件,不回退"纪律,直接向本仓提交两个引擎修复(3ce8e30 graph 时间源 / 99294c5 flow 卡死解锁)。用户令:配合遥测和 herdr chat 继续封装优化。

## 决策

外部工位贡献的收编闭环定型五步:

1. **验讫**(裁判选手分离:作者回报 = untrusted,门出数才算):cargo test 35 过、lint 五面、graph 实跑、git show 逐 diff 读
2. **收编暴露的真问题同轮修**:新时间语义暴露 evo.json 里 plugin.json→marketplace 永久假 STALE 边(版本单源化后 bump 顺序必然 src 新于 dst)→ 删边,对账主门归 plugin_parity lint
3. **release 封装**:config 0.5.4 三面同步 + scripts/bin 预投放同步 + 本机部署
4. **hc 回执**(herdr chat 面):发到贡献工位(t7h),内容 = 验讫结论 + 收编动作 + 新判例
5. **vault 留档**:本笔记

## 判例

- **graph 时间边只配真"事实源→派生物"对**:lint 门(plugin_parity/version_documented)已覆盖的对账不再挂时间边——时间边对"版本单源+派生物版本剥离"结构必然假 STALE
- **外部工位改本仓不是越权,是 gov 对拍纪律的正道**——但收编必走五步闭环,跳步 = 未验采纳
- **遥测配合面**:贡献工位会话的事件流在 cc_telemetry 可查(skill_activated/工具计数),skill_hints 上线后"该走 skill 没走"场景会被 hook 被动提示——回喂闭环覆盖外部工位

## 后果

- 正:三役(herdr-ccoe/pve-mcp/vuln-db-server)证明 gov 对拍是插件质量的第二数据源,且贡献通道双向化
- 负:外部直改需要收编人验讫,本轮是我;量大时可派 evo:verify 只读子 agent 验
