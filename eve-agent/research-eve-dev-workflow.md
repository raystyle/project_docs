---
title: eve agent 开发流程研究 + overcast deepseek flash 网关实测(2026-12-07)
tags: [research, eve, llm-gateway, overcast, deepseek]
---

# eve(Vercel)开发流程研究 + deepseek flash 网关测试

研究动因:用户带来一份 Mac 开发 Eve Agent(eve) 指南(粘贴材料),按 /evo:adr 验证;gh-mcp 401 降级 gh CLI + 包内 docs + 本机实跑三道取证。

## 一手来源(npm pack eve@1.9.0 实证)

- `vercel/eve`:6.2k stars,Apache-2.0,创建 2026-06-16,当日仍在推送——官方第一方活跃框架
- README + `docs/`(tarball 自带 version-matched docs,即 `node_modules/eve/docs/` 同一套)+ `eve init --non-interactive` 实跑 scaffold 三面交叉验证

## 开发流程(验证后定形)

1. `npx eve@latest init my-agent`(agent 场景加 `--non-interactive`,返回 setup 指引不开 TUI;commit #7034 专为 coding agent 适配)
2. scaffold 落:`package.json`(scripts: dev/build/start/eval/typecheck)+ `tsconfig.json` + `agent/{agent.ts,instructions.md,channels/eve.ts}` + `AGENTS.md`(57 行,项目内权威开发规范)+ `CLAUDE.md`(=@AGENTS.md include)+ git init
3. `npm run dev`(`eve dev`)开 TUI REPL;HMR 自动重载
4. 挂能力:`agent/tools/*.ts`(defineTool+zod)/ `skills/` / `connections/`(MCP/OpenAPI)/ `channels/` / `schedules/`(cron)——指南漏了 `hooks/`、`sandbox/`、`workspace/`、`subagents/`、`lib/`、`evals/` 六个目录
5. Web 界面:`npx eve link` → `npx eve add channel/web`(Sign in with Vercel)
6. `npx eve deploy` 上线(Nitro + Workflows, durable)

## 指南核对(证实/证伪)

- ✅ 命令全部实在:init/dev/info/build/start/add/link/deploy;另有指南没提的:set/registry/eval/traces/logs/remote/acp/extension
- ✅ 示例模型 `openai/gpt-6-luna-fast` + `reasoning:"high"` 合法——恰是 1.9.0 scaffold 默认值(agent.ts 省略时的默认)
- ✅ get_time 工具示例与官方 Tiny Example 同构
- ⚠️ Node 版本:docs 说 24+,scaffold 实落 `engines.node: "26.x"` + `@types/node` 26.x
- ⚠️ `agent.ts` 存在时 `model` 必填;省略 agent.ts 才用默认模型

## 坑清单(坑史/演进线)

| 坑 | 来源 | 避法 |
|---|---|---|
| `eve dev` 在 Bun 下起不来(Next dev under Bun 失败) | issue #101 | Mac 开发用 node 24+,别用 bun run |
| dev-runtime 快照切换泄漏 nitro watcher,孤儿进程 ~250% CPU | issue #570(闭) | dev 异常后查孤儿进程 |
| 升级 0.51.0 后 Memory capture 静默停跑 | issue #3223(闭) | 升级跨版本逐版读 CHANGELOG(升级纪律官方背书) |
| Vercel preview ~11+ agents 部署 unexpected_failure(生产正常) | issue #6103 | 多 agent 上 preview 先知此坑 |
| Windows dev-host 包解析回归 | issue #948(闭) | Mac 不涉 |
| coding agent 裸跑 `eve dev` 当后台验证 = 错(它开 REPL) | AGENTS.md 明文 | 后台验证用 `eve dev --no-ui` 等 `[DEV] ready at <url>` 行,HTTP API `/eve/v1/session` 验,kill by PID |
| 自造集成前不查 registry | AGENTS.md 明文 | `eve registry search <query>` 先行,优先 native 实现 |
| 本地模型不报 context window | agent-config.md | `modelContextWindowTokens` 必配(否则误判 compaction) |
| 部署态够不到本机 localhost server | agent-config.md | 部署用 Gateway/托管模型 |

## overcast 网关接 eve(本机实测)

官方形:`createOpenAICompatible`(`@ai-sdk/openai-compatible`)+ `baseURL` + `apiKey` + `modelContextWindowTokens` + `includeUsage: true`:

```ts
import { createOpenAICompatible } from "@ai-sdk/openai-compatible";
import { defineAgent } from "eve";

const overcast = createOpenAICompatible({
  name: "overcast",
  baseURL: "http://100.64.0.4:8317/v1",
  apiKey: "test",
  includeUsage: true,
});

export default defineAgent({
  model: overcast("ds-cx-flash"),
  modelContextWindowTokens: 64_000,
});
```

前提:模型须有原生 tool-calling(eve agent 每轮调工具)。

## deepseek flash 网关实测(2026-12-07)

网关 overcast(lan-linux 100.64.0.4:8317,任意 token):

- 模型清单 19 个;deepseek flash 两条:`ds-cc-flash`(Anthropic /v1/messages 形)、`ds-cx-flash`(OpenAI /v1/chat/completions 形),真身 `deepseek-flash`
- **非流式**:双端 200,17×23=391 算对,thinking/reasoning_content 均有;cc-flash 延迟 0.6~1.0s
- **流式**:双端 SSE 正常(thinking_delta / reasoning_content 增量)
- **坑:身份自报不可信**——ds-cc-flash 自称"OpenAI 开发的 ChatGPT"(thinking 内部同样混淆);ds-cx-flash 自称 DeepSeek。模型输出身份不可当鉴权依据
- **坑:lan-mac 解析不了 `*.ts.d3fend.cn` 域名**(http_code=000,瞬时失败)——MagicDNS/split DNS 未覆盖本机,Mac 侧用直连 100.64.0.4:8317
