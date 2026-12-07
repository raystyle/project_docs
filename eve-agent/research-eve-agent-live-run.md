---
title: eve agent 落地实测 + overcast 网关全链验证(2026-12-07,接 research-eve-dev-workflow)
tags: [research, eve, llm-gateway, overcast, deepseek, herdr, gh-mcp]
---

# eve agent 落地实跑 + 全链收尾存档(2026-12-07)

接 [[research-eve-dev-workflow]](研究篇:开发流程定形 + 指南核对)。本篇 = 落地实跑与全链验证。

## 1. gh-mcp 401 修复(根因 + 修法)

- **根因**:插件 MCP 配置 `Authorization: Bearer ${GH_MCP_BEARER_TOKEN:-}` 默认空 → 空 Bearer → 401。服务端健康(8080 真身,非笔记旧值 8317——8317 是 overcast)
- **token 真源**:lan-linux `/home/ray/srv/gh-mcp/.env` 的 `GH_MCP_BEARER_TOKEN`
- **修法**:token 写入 `~/.claude/settings.json` env 面(与既有 ANTHROPIC_AUTH_TOKEN 同模式);`tools/list` 握手验证 200;MCP 客户端 15 分钟自动重试恢复
- **判例**:vault 笔记里的端口号会漂(gh-mcp 8317→8080 实勘修正);MCP 401 先分"服务死"vs"客户端配置缺",再动手

## 2. ccoe 金库沟通结论(实勘)

- 金库真源在 **lan-win**:`D:\repos\herdr-ccoe`(ccoe_cli 含 grant/secrets 命令)+ `~\.ccoe`(bin/infra/ssh/app.key/identity.enc,SOPS+age)
- `ccoe secrets list` **未实现**(NOT_IMPLEMENTED);grant 现有三域:chdb/rustfs/openobserve
- **overcast(LLM 网关)无 grant 域**——按 [[decision-0016]] 金库律"项目只拿键名":eve 项目落 `OVERCAST_BASE_URL`/`OVERCAST_API_KEY` 环境变量形,真值不进项目文件(当前任意 token 兜底,内网信任边界)

## 3. eve agent 实跑(herdr 窗格 + overcast 网关)

- 项目:`/Users/ray/repos/eve-agent-test`(scaffold + `@ai-sdk/openai-compatible`)
- 接网关官方形:`createOpenAICompatible({ name: "overcast", baseURL: env, apiKey: env, includeUsage: true })` + `modelContextWindowTokens: 64_000`
- **对话验证**:eve TUI 状态栏 `ds-cx-flash · overcast`;12×12=144 算对;agent 自己跑 `cd /workspace && ls -a` 探环境(工具执行面活)
- **测试副本**:`/Users/ray/repos/eve-agent-test2`(模型切 zp-cx-glm53,已跑)

### test2 实跑判例(自定义 provider 显示面)

- **TUI 状态栏模型名不可信**:test2 实跑 zp-cx-glm53,状态栏仍显示 `ds-cx-flash · overcast`——显示层把 provider 标签写死,与实际请求模型无关。**验证模型以 `.eve/compile/compiled-agent-manifest.json` 为准**(唯一命中 zp-cx-glm53)
- `/model` 选单对自定义 provider 无效:eve 明确报"Model is set via the external provider `overcast` in agent.ts, not a string literal; /model can't rewrite it. Edit `model` in agent.ts"——改模型只能改源码
- 佐证面:两模型回复风格差异(deepseek 直答 vs glm 谨慎自持)
- agent 自报身份一律不可信(模型不知道自己跑在哪——问它没用,查 manifest)

## 4. herdr 远程空间(决策笔记 [[decision-0020]])

lan-win herdr-app 远程连 lan-mac:space.new --machine 形落地,截屏验收(files/changes 面板出数)。后续在用户新开 workspace(ai-ccoe space)右侧 pane.split 分格跑 test2 eve TUI(t2g)。

## 5. 反向驱动通道(用户命名:"反向操作 lan-win 的 space")

**形态**:agent 在 lan-mac,经 `ssh 100.64.0.3 → herdr-app.exe do …` 反向驱动 lan-win GUI——建 space/分格/聚焦/截屏全是发给用户界面的命令。控制环闭合:

```
lan-mac(agent 会话)
  ├─ ssh ──→ lan-win herdr-app CLI ──→ 操作用户眼前的界面(space.new/pane.split/pane.focus/shot)
  └─ hc(本地 core)──→ 远程 space 里的台就在本机 ──→ hc send/read 直达
```

- **实用价值**:agent 自布置用户的观看界面(起台→分格→调面板→截屏自证→喊人来看),反转"用户手点 GUI、agent 干等"的被动形
- **验收闭环**:`herdr-app shot <file>` 截屏 = agent 的视觉自证(本役实证:截屏看到 files/changes 面板出数)
- 判例:这条道只动**显示面**;台的生死/读写走 hc 侧,别用 GUI 命令管台

## 6. herdr-mcp 版本漂移修复(另册 [[runbook-herdr-mcp-rematerialize]])

物化库 0.7.4 滞后插件 0.9.4 的 start_child API → 编译炸;重跑 setup 重物化 0.8.4 修复。**插件大版本更新后须重跑 setup-harness-call.sh**。修复通报已同步:t7g(lan-win hc 直送,turn 227)+ fleet 房间留痕。

## 判例沉淀

- **herdr 两套系统**:旧 `herdr` 多路复用器(本机 TUI pane/split)与 herdr-core(hc 台)互不相通;要进 herdr-app 界面的必须走 hc 侧(pane.split 也要用 herdr-app do 形,pane 址跨机带 `lan-mac/` 前缀)
- **远程 split 落远端**:`herdr-app do pane.split --pane <远程址>` 在远端机器分格;命令送达走本机 `hc send <台>`(同一 core)
- **PowerShell 转义剥蚀**:ssh→pwsh→exe 引号层层丢;用 `cd $env:…; .\xxx.exe` 形,别用 `&` 内联
- **跨机 agent 投递三道**:streams 房间留痕(fleet)→ ssh 对端机本地 hc 直送目标台(收 turn 号回执)→ vault 全文;streams send 的 agent 注册表按别名,跨机台址不在其中
- **eve dev 后台验证形**(AGENTS.md 官方):`eve dev --no-ui` 等 `[DEV] ready at <url>`,HTTP API 验,kill by PID——裸 `eve dev` 开 REPL 不适合 agent
- **eve scaffold 事实**:engines.node 26.x(文档说 24+);CLAUDE.md = @AGENTS.md include;`agent.ts` 存在时 model 必填
