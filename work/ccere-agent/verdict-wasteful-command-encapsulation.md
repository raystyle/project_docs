# 判例:无意义命令应封装成工具调用(ssh 面效率)

- 日期:2026-12-10;owner 裁定:ops 执行效率分析入 debugman 日常巡检建议项
- 证据:当日 ssh-audit 审计日志 494 条中裸 ls/pwd 探路 100 次;tcops 曾 find / 全盘扫(失控探查)
- 规则:单岗单日同类无意义模式 >20 次 → debugman 建议「封装成工具调用」报 commander,附 top 样例+建议工具名
- 模式清单:裸 ls/pwd 探路、find / 全盘扫、cat/head 读该用 read_file 的文件、echo|base64 编码流、sleep 等待流
- 原理:工具一次调用收回结构化结果,省 N 次探路 bash;bash 探路还会在 sandbox 里迷路(find / 找 assets.json 那类)
- 落点:agent/subagents/debugman/instructions.md 巡检流程第 7 步;审计日志真源 agent/memory/ssh-audit/<日>.jsonl
- 关联:[[research-pier-paas]](同日;tcops find / 失控正是本判例触发器)
