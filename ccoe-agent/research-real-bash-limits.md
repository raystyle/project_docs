---
title: 真bash工具限制与坑研究(R1 研究底稿)
date: 2026-12-09
tags: [research, bash, sandbox, eve]
---

# 真 bash 工具限制与坑研究

> 需求 R1 的研究面:owner 令「研究真bash工具的限制和坑」。决策面见 [[ccoe-agent/adr/adr-0001-builtin-tools-and-real-bash]];本页是证据底稿(框架文档三页+eve-ccoe 实仓对拍)。

## 一、两种 bash 的真相

| | just-bash(默认,不写 sandbox.ts) | HostSandbox(显式声明) |
| --- | --- | --- |
| 本体 | JavaScript 解释器 + 内存虚拟 FS(eve 进程内) | 真 shell 真文件系统 |
| `ls ~/repos` | 路径不存在(虚拟 FS 只有它造的) | 真目录 |
| `cat ~/.zshrc` | 空/不存在 | 真文件 |
| `npm install`/git/docker | 假 shell 解释不了,结果假 | 真执行 |
| 网络 | 进程内 fetch,无隔离 | 真机网络 |
| 定位 | 演示/教学模板 | 开发/运维 agent 干真活 |

**最大坑:不写 sandbox.ts 不是报错,是静默假绿**——工具"成功"响应但结果全空,模型和你都不易察觉。

## 二、限制(真 bash 的边界,框架 built-in-tools.md 实测口径)

| 维度 | 值 | 细节 |
| --- | --- | --- |
| **超时** | 默认 120s;**显式传更高也被钳到 120** | 到期 exit 124+部分输出;不传/超 120 的命令 120s 后**自动晋升后台任务**(自有进程组,`/tmp/.eve/jobs/`,上限 30 分钟,可 task_cancel),完成后 `<task_result>` 回投 |
| **输出** | 每流末 **2000 行/50KB**(stdout/stderr 各自) | 单行 >2000 字符:保头截尾加 `[truncated]`;被截流首行给 jobs 文件路径指引 |
| **退出码** | 非零=error result,尾行 `[exit code: N]` | 语义分明 |
| **等待** | bash 等待期到达的消息在返回后才进模型 | — |
| **job 文件** | 存活至 sandbox 停止 | just-bash 无后台(直接掐) |

## 三、坑七条(每条含出处)

1. **不写 sandbox.ts = 假 bash**(security-model.md)——见上表。
2. **inheritEnv 剥离是精确名单匹配**(非正则):框架 `DEFAULT_STRIPPED_ENV_KEYS` Set + `EVE_DEV_` 前缀;名单外凭据形变量(如 `AWS_SECRET_ACCESS_KEY`)原样继承给子进程 ⇒ 自有凭据必须在 `env` 里显式自剥(`undefined=delete` 语义,host 的 applyEnvOverrides)。
3. **cwd 不钉死就漂**:dev 进程 cwd 实测在仓内子层(eve-ccoe 实证),不显式 cwd 则 `pwd` 落点骗人;目录必须已存在(open 时校验)。
4. **loginShell:true 双坑**:`/etc/profile` 重置继承的 PATH + 登录 banner 混进 stdout 污染解析(eve-ccoe 实仓注释实证)。
5. **长任务不自己包 timeout**:内置 120s 晋升机制=agent 版 run_in_background;显式包 120+ 同样被晋升,白费。
6. **wrapper 展开序**(定制 bash 时):`...bash` 展开保留 timeout/toModelOutput;自带 execute 要么转发 `bash.execute(input, ctx)`、要么从 schema 删 timeout;乱返回字符串破坏后台晋升(turn 内可能返回内部 task handoff)。
7. **外围配套**:消息端点 POST `/eve/v1/session`(建会话带首消息)→ GET `/eve/v1/session/:id/stream` NDJSON;`/eve/v1/messages` 不存在(404)。

## 四、sandbox.ts 正形(与错误形对照)

```ts
// ❌ 错:new HostSandbox({...}) 不可构造(TS2351)
// ✅ 正:
import { defineSandbox } from "eve/sandbox";
import { HostSandbox } from "eve/sandbox/host";
export const environment = HostSandbox.environment({
  cwd: "/abs/repo/root",     // 必须已存在
  inheritEnv: true,
  loginShell: false,
  env: { OVERCAST_API_KEY: undefined },  // 凭据自剥,唯一来源名单
});
export default defineSandbox(() => environment.open());
```

装载面=**启动期定型**:文件改动需重启 eve(dev/build),热重载不生效。

## 引用

- `node_modules/eve/docs/concepts/built-in-tools.md`(bash 超时/输出/晋升全口径)
- `node_modules/eve/docs/concepts/security-model.md`(just-bash vs host 边界)
- `node_modules/eve/docs/sandbox/host`(applyEnvOverrides/undefined=delete)
- eve-ccoe `agent/sandbox.ts`(实仓对拍:cwd/loginShell/env 三项注释全带实测依据)
