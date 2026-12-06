---
project: harness-plugins
tags: [audit, telemetry, plugin-quality, cc_telemetry]
---
# 全舰队遥测面插件质量审计(2026-12-05 晚,cc_telemetry 24h 窗)

用户指令:用其他项目使用我们插件/skill 的遥测数据,看插件还有什么不足和 bug。

## 数据面(cc_telemetry org,24h,15 事件类 ~15.5k 条)

**零 hook 执行错误**:hook_execution_complete 3196 = hook_execution_start 3196,零 error 事件——八 hook 全舰队稳定。

**插件装载(9 个会话)**:evo/dev/share/config/office/herdr/context/mcps 各 9 装载(全量);第三方 cc-plugin-*(privacy/diff/plugin-authoring/agents-md)同会话共存——生态环境正常。

**skill 实际使用(24h 仅 10 次激活)**:evo:gov ×2 / evo:adr ×2 / herdr:herdr-chat ×3 / evo:spec ×1 / context:gh-research ×1 / context:brain-md ×1。
⚠ 发现 ①:herdr-chat 已退役(0.4.0 并入 herdr-core)但遥测里仍出现 3 次激活——**旧会话未重启仍用 0.3.x 缓存**(LAN 各机已 update 但会话长驻,`Restart to apply` 未发生);非 bug,是滚动发布的滞后面,下次各会话自然收敛。
⚠ 发现 ②:skill 激活率极低(10 次/24h vs 2730 次工具决策)——大注意力的流程 skill(adr/spec/gov)有真实使用,但 lint/ship/audit/tlm 零激活。判断:这些 skill 主要在本仓用(本机遥测进同一 org,本会话密集用 lint/ship),跨项目使用面还浅,暂不动作,观察一周再判。

**hook 面**:Bash 前后置占大头(1243/1206),PostToolUseFailure:Bash 35 次(1.4% 失败率,正常);Edit 298 对称;Write 51 对称;Monitor 13;SessionStart 9。

## 同轮发现并已修的三 bug(overcast gov 役外部反馈,commit 582333a,config 0.5.2)

1. **markdown_links include 目录形静默空**:collect_globs 只认 `**/*.md` 后缀形与显式文件——其他形(目录裸形等)声明了门却不触发 = 假绿。修:目录形兜底收集。
2. **term_rules 只认 pattern/term 键**:overcast 用 banned/correct 键名,整门 no-op。修:别名同判。
3. **version_documented 在无 plugins/ 仓静默 no-op**:walk_plugins Err 即吞,非插件仓看不到任何版本对账。修:回退扫 .claude/evo.json manifest 键值形。

## 判例

- gov 对拍 = 插件质量第二数据源,又一役实证(overcast 三 bug → 本仓 lint 引擎修)
- 遥测看插件健康的三查询形:hook start/complete 对账(错配 = hook bug)、skill_activated 按 skill 计数(零激活 skill 观察名单)、plugin_loaded 计数(舰队覆盖面)
- openobserve-mcp org 配置面:~/.claude/settings.json `OPENOBSERVE_ORG` 从 default 改 cc_telemetry(会话内 MCP 连接串在启动时物化,改 env 需重启会话才生效——本轮 REST 直查绕过)



## 追记:空壳 org 清理尝试与留置裁定(2026-12-06 晚,t79)

- harness_plugins / herdr_telemetry 两个空壳 org 尝试 API 清理失败:OpenObserve v1.2.0 OSS 面**无 org delete 端点**(DELETE /api/organizations/{id} 恒 'Organization not found';上游 #17648 讨论形也是 main 分支才有的 org deletion with grace period)
- **裁定:留置不改**——零数据零流量不占配额(retention 0 永久是流级不是 org 级),org 列表多两行无实害;真要清等 OO 升级到带 org deletion 的版本
- 判例:别再试 OSS v1.2.0 清 org,直接留置;遥测资源面终态 = 零配置变更(retention/配额/org 全不动)
