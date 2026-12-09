---
adr: true
title: eve-ccoe-rsi-self-evolution-architecture
status: accepted
date: 2026-12-08
tags: [decision, adr, rsi, self-evolution, telemetry, eve, skill]
rename_note: "原名 eve-ops,2026-12-09 改名批 4 更名(eve-ops → eve-ccoe);历史引用见此"
---

# eve-ccoe 完美自进化架构(2026-12-08,遥测四件 + RSI 双 skill + 两圈实证)

## 背景

用户终局指令:"我们的基础设施和服务完备,你和 eve 一起 RSI 改进到可以完美自进化的状态" + 前置裁定四连件(遥测查询/自发遥测/MCP 面/自进化)+ "定制 skill 不要过拟合和冗余,参考业界先例的 rsi skill" + "结合 eve 的开发方法实践研究,特别是 agent 自修改热加载"。

## 决策(四层)

### 观察之眼(遥测)
oo_query 原生工具(SELECT-only 守卫,跨 org)/ **自发遥测**:零依赖手搓 OTLP(eve lifecycle instrumentation 统一出口,recordInputs/Outputs:false 防参数外泄;stream-name header 分流——实测唯一有效形)/ openobserve-mcp 连接(唯一 MCP 例外,headers Basic 形)。认证一律 env-only(金库兜底会拖 ccoe-cli 桶→原生链炸 bundle,两轮实证后删)。commits:7f57b16/0fc45f3/5013e0e。

### 改进之法(双 skill,先例合成)
- **telemetry-query**(JetBrains sentry 形):env 凭据/只读声明/判读纪律(单点异常是噪声/对拍两独立面/先归因设计)
- **self-evolve**(fainir learn 骨干 + DGM archive + verification-before-completion):单根因(复现≥2)→git 基线→self__modify 改→验证门(typecheck/Diagnostics/活体/遥测 ok)→**两轮 verdict(keep/revert/pending)**→沉淀原则。**三硬纪律**:单目击是噪声/先删后加/裁判与选手分离(评判指标不与被改项同轮变更)。禁改红线:金库/approval 语义/skill 自身的循环结构/评判指标。commit:9d8c9b4。

### 自改之手
eve 官方 self-modification 扩展(`eve dev` 默认挂 self__modify,HostSandbox+localDev 边界,热重载)——**实证可用**;remote 形(沙盒 checkout→draft PR)为部署态预留。skill 引导用 self__modify 而非 bash 裸改。

### 两圈真 RSI(非演练)
| 圈 | 根因 | 自改 | commit |
|---|---|---|---|
| 1 | agent 侧 import ccoe-cli 根桶炸 bundle(复现×2) | instructions 代码边界原则(eve 经 self__modify) | b842fc9 |
| 2 | 同根因结构面 | **ccoe-cli/data 纯数据子路径**+两文件改走+data-face 纯度门测试(模块图禁原生链,58→64 tests) | 4d8401b+42dc136 |

两圈 verdict 均 pending(按纪律等下次同类场景)。护栏全程生效:eve 拒越界("不擅自动手")/单圈单改/不凭感觉 keep/发现现存触发点主动报告等 owner 放行。

## 业界先例(研究 fork 实读,定制依据)

- fainir/agent-harness learn(896★):零摩擦捕获/单根因/A-B 盲测/两轮 verdict/size 预算先删后加/裁判选手分离/owner 点击 merge
- jennyzzt/dgm Darwin Gödel Machine(2579★):archive 谱系全保留/noise_leverage 噪声容忍
- obra/superpowers:verification-before-completion(无新鲜证据不称完成)/writing-skills(skill 即 TDD)
- JetBrains/skills sentry:遥测 skill 标准形
- anthropics/skill-creator 防过拟合:Generalize from feedback/keep prompt lean/explain why/重复劳动进 script
- **eve 官方对照缺口**:self__modify 有沙盒认证但**无回滚**——git 基线前置是我们补的壳;remote 形天然 PR 人审,local 形靠 skill 纪律

## 后果

正向:自进化闭环物理打通(观察 106 条记录→诊断→self__modify 自改→热重载→验证门→沉淀);两圈改进真实生效(根桶原生链被结构切断+测试钉死);patrol 每小时喂异常+遥测积累,循环可自转。
负向/挂账:①verdict 两轮制需时间窗(下轮同类场景判);②self-evolve 频率无上限参数(靠单根因纪律自然节流);③RSI 第三圈候选(tailnet 探针 no-reply)排队中。

## 循环启动

RSI 循环已成体系:下圈候选(tailnet 探针根因/工具慢查询遥测模式)→ eve 自走循环 → 沉淀入 skill → spec 查漏覆盖新文件(data.ts/data-face.test)。


## 补注 2026-12-08 下午:命名升级 + Durable 落地 + 第四圈 keep

### eve-ccoe 命名(用户裁定)

用户纠正:"不是eve-ops 是eve-ccoe"——CCoE = 云计算卓越中心(Cloud Center of Excellence,云卓越中心):统筹基础设施规划/安全治理/成本优化/技术推广的跨职能中枢,运维是执行面。eve 经 self__modify 自改身份+包名+全仓字样(b150beb,第三圈自走)。

### 会话压缩与 Durable 持久运行(官方文档实读要点)

- **压缩**:threshold 默认 0.9(agent.ts compaction.threshold 可调);总结旧轮+保留最近消息逐字(≤20k tokens 或阈值一半,工具结果截 2000 字符);system-role 指令在历史外**永不压**;换模型按该模型最近上报数取大者防低估;压缩后 session 移交新 workflow run(run 历史有界)
- **Durable**:session=Workflow SDK run(本地 .eve/.workflow-data 落盘 checkpoint);turn 内 step 级 checkpoint——进程重启/重部署续活;parked work(等审批/等 webhook)零计算挂起;`--resume` 恢复保留 run;跨部署移交 checkpoint 兼容性门(旧读不了新则不迁)
- **判例**:改 agent 身份文件热重载窗口内 in-flight turn 失败一次(WORKFLOW_EXECUTION_FAILED)——重试即愈,值守设计要容忍

### 常驻形落地(t2z,用户裁:launchd 不做)

```
hc 常驻台 t2z → node scripts/eve-dev-env.mjs --port 9300 --resume
  ├─ env 壳:settings.json env 面注入(42 键,oo=ready)——argv 重放带得齐
  ├─ 固定端口 9300(外部面稳定)
  └─ --resume:checkpoint 复活
```

### 第四圈 RSI(env 缺口)——首个 verdict=keep

根因:遥测认证只吃进程 env,hc 台 argv 重放不跟随发起会话 env → 自发遥测静默跳过。eve 自走全圈:诊断 → 写 eve-dev-env.mjs 启动壳(settings.json 唯一源/零值回显/降级不阻断)→ 自验证(--print-env-keys 41 键+降级路径)→ commit f9b6d5c → 圈报 → 重启实测 [eve-dev-env] keys=42 oo=ready → **keep**。附注两工具面坑(bash 沙盒无 node/git 须走 hc_exec;hc_exec 追加 --json 尾缀须 sh -c 包裹)。
