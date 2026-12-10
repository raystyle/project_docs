---
name: research-ssh-mcp-precedent
title: ssh-mcp(tufantunc)先例研究 + eve workflow API 实证
status: done
date: 2026-12-10
tags: [research, ccoe-agent, ssh, workflow, precedent]
---

# ssh-mcp 先例研究 + eve workflow API 实证(2026-12-10)

线索:owner 指令「给 ccoe-agent 的主 agent 加 ssh workflow 工具,参考 https://github.com/tufantunc/ssh-mcp」+完整粘贴方案(两层:基础工具 defineTool + Workflow 工具 defineWorkflowTool)。

## ssh-mcp 仓库基本面(源码级验证)

- tufantunc/ssh-mcp v2.32.0,MIT,ssh2 底层,zod4;安全立场明确(lethal trifecta 威胁模型,SECURITY.md 全文)
- **16 工具**:list-connections/list-sessions/open-session/close-session/read-session-output/read-command/run-command/destructive-command/privileged-command/sftp-upload/sftp-download/sftp-list/sftp-upload-file/sftp-download-file/signal-process/reload-config
- **设计亮点可借**:
  1. **命令分类器**(policy/classifier.ts):read-only/safe/destructive/privileged 四级;**拒绝一切 shell 控制字符** `[;&|<>`$(){}\n\r]`(GHSA-r8hm-vpm8-cfh6 教训:`ls $(touch /tmp/x)` 曾穿防);glob 与方言(POSIX/Windows)双读取严
  2. **审批模式**:auto/ask-destructive/ask-all/deny/client-tool 五档;审批字符串带 sha256+bytes(同路径两次上传不共享一次批准)
  3. **流式传输**:sftp-*-file 走本地盘不进模型上下文;transferRoot 0700 沙箱+idle 超时
  4. 会话(interactive POSIX-only/Windows 不支持)/连接池 idle 回收/AI_AGENT 环境变量自报身份
  5. 配置 TOML + profile(role×group 策略矩阵)+热重载;审计结构化
- **不可直接 import**:package.json 无 exports 字段(bin-only MCP server 形),库面是 build/ 私有结构——**借设计,不引依赖**

## eve workflow API 实证(node_modules/eve/dist 源码级)

- **defineWorkflowTool 存在**(tools/workflow-definition.js):必须恰好一个入口 execute(input,ctx)/task(input,ctx)/serve(receive,ctx);`execution` 字段已废除
- **ctx.ask 真实存在**(WorkflowSharedContext):ask(request: ToolQuestion, options?): PromiseLike<ToolAnswer>;answer 形 {status:"answered",optionId?}|{status:"cancelled"}|{status:"unavailable"}(scheduled run 无人面时立即返回)
- **ctx.agent(name)**:workflow 可开子 agent 会话(workflow 独有,普通 tool 无)
- **abortSignal**:steering 消息到达即中断 execute
- **无 ctx.sleep**(粘贴方案里 ssh_background_job 的 ctx.sleep 不存在)——轮询用普通 await setTimeout 或改 serve 形
- 持久性:workflow run 是 durable 的,ask 挂起可跨进程恢复

## 粘贴方案判定

| 粘贴说 | 实证 | 判 |
|---|---|---|
| defineWorkflowTool + ctx.ask 形 | 真实 API,签名一致 | ✅ |
| 两层(基础 defineTool+workflow) | 与 eve 能力对齐 | ✅ |
| ctx.sleep 轮询(4.4) | **无此 API** | ✗ 须改 |
| ssh-mcp 作 lib import | bin-only 无 exports | ✗ 借设计不引依赖 |
| lib 五件(pool/session/policy/config/audit) | ssh-mcp 源码对应结构全在,值得借形 | ✅ 自建 |

## 架构裁定(owner 问:主 agent 还是子 agent?)

**建议:独立 ssh 子 agent(建议名 operator 已占,取名 remote/farrier)**,理由:

1. **工具数量**:13+ 工具(8 基础+5 workflow)塞根 agent 会稀释根的编排面;根现在只有 gui_host 一枚自有工具,operator/keeper 各自成域的先例刚立
2. **上下文隔离**:ssh 输出(stdout 动辄 100KB 级)不该灌根的上下文;子 agent 摘要回报
3. **与 operator 的关系要切开**:operator 是 **herdr 通道**(hc 生态,终端编排/跨机/窗口);ssh 域是**直连 SSH 通道**(ssh2 库,不依赖 hc/tailnet agent 面)——两套通道,两个 agent,不混
4. **与 keeper 的协同**:ssh 子 agent 的 profile 配置可走 keeper 分发(键从金库来)
5. workflow 的 ctx.ask 天然升到根/owner 面:子 agent 内 ask 会在子 agent 的 channel 上弹,owner 在 herdr GUI 看到——正好复用裁定 7 的人面交互

## 借鉴清单(从 ssh-mcp 移植的硬设计)

1. SHELL_CONTROL_CHARS 全拒字符集(带 GHSA 教训)
2. 四级命令分类 + never-allowed-writes(authorized_keys 等路径永不写)
3. 审批字符串带 sha256(同路径不同内容不共享批准)
4. AI_AGENT 环境变量自报身份
5. Windows 交互会话不可用(cmd.exe 无 POSIX trailer)→ 我们 fleet 里 lan-win 只用 one-shot

## 引用

- README(1339 行)/src/policy/classifier.ts/package.json 源码级(2026-12-10)
- eve node_modules/dist workflow-definition.{js,d.ts} 实证
