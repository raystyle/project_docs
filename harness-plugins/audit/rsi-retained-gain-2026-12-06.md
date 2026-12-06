---
project: harness-plugins
tags: [audit, rsi, retained-gain, telemetry, ab]
---
# RSI retained gain B 侧实测(2026-12-06,锚日 2026-12-05)

同形查询 24h 窗对照(cc_telemetry org,RSI 三级证据的 retained 面——留存改进:隔日同查询,数字说话)。

## A/B 对照表

| 指标 | A 侧(12-05 锚日) | B 侧(12-06) | 变化 | 判定 |
|---|---|---|---|---|
| api_request | 141 | **3141** | ×22.3 | 流量面:舰队全面启用(本会话 + overcast 等),非"改进"指标,是采用率 |
| hook 执行(start=complete) | 212 全成功 | **4061=4061 全成功** | ×19.2 | 零错误保持——hook 面在大流量下稳定(retained ✓) |
| hook 错误 | 0 | **0** | 持平 | **留存质量:零错误跨日保持** |
| skill_activated | 10 | **14** | +40% | 采用面扩大:gov 2→4,spec 1→3;lint/ship/audit/tlm 仍零激活(观察名单不变) |
| user_prompt | 164 | 197 | +20% | 使用强度自然增长 |
| subagent_completed | 21 | 21 | 持平 | 子 agent 面在役 |

⚠ 幽灵信号仍在:herdr-chat(已退役 skill)今日仍 3 次激活——某个长驻会话仍未重启,滚动发布滞后第三天;LAN 侧确认一下哪台机器的会话还挂着 0.3.x。

## RSI 判定(retained gain 面)

- **留存成立的**:hook 零错误(大流量 ×19 下保持)、flow/lint 门纪律持续在役(本日 overcast gov 役产三 bug 修,582333a)
- **机制改进链(improver 面)本轮实体**:遥测→审计→skill_hints 配置→hook 被动提示,闭环在 12-05 晚建成并当日生效(实弹 gh search 命中)
- **下一轮锚点**:12-07 同查询;观察名单(lint/ship/audit/tlm 零激活)若持续,考虑 skill_hints 规则补条目或触发语再打磨

## 附:B 侧快照明细

4061 hook start=complete / 3231 tool_decision / 3141 api_request / 834 assistant_response / 197 user_prompt / 154 plugin_loaded / 98 mcp_server_connection / 21 subagent_completed / 14 skill_activated(gov 4+spec 3+chat 3+adr 2+gh-research 1+brain-md 1)
