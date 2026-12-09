---
name: adr-0004-vault-three-pillars
title: ADR-0004 金库架构三支柱:age+SOPS+Vault 结合(owner 裁定)
status: accepted
date: 2026-12-10
tags: [adr, vault, sops, age, ccoe-agent, credentials]
---

# ADR-0004 金库架构三支柱:age+SOPS+Vault 结合

## 裁定(owner 原话,七连)

1. 「选择我们的金库是 age sops 和 Vault 结合」(附通用参考方案四段)
2. 「本地是 keys.txt 远程是 vault kv get -field=key secret/sops/age-key」(**分发拓扑终裁**)
3. 与 [[herdr-ccoe/decisions/decision-0032]] 宪法层同构
4. 「这样我们 agent 不接触明文密钥也能使用密钥和部署密钥」(**agent 面设计宪法**)
5. 「另外就是 环境变量注入密钥 sops exec-env」(**使用面终裁**)
6. 「export SOPS_AGE_KEY_FILE=~/.config/sops/age/keys.txt; sops exec-env secrets/app.enc.yaml 'your-app'」(**本地面标准形**)
7. 「还少了一个流程 如何通过herdr app gui交互让人类录入明文token」(**human-in-loop 录入面入档**)

## agent 面宪法(裁定 4,第一设计原则)

**明文值永不过 agent 上下文**。agent 只见键名/路径/长度,不见值。**不是纪律要求,是结构保证**(#110/cred_env_dump/#108 的架构级升格)。

## 完整生命周期(七裁定合成的四段链)

```
[录入] herdr app GUI 弹窗(人粘值,零 argv 零回显零消息面)
   ↓ 0600 文件回传
[真源] ccoe secrets set → SOPS 金库(官方 CLI 写)
   ↓ sync
[分发] Vault KV(值副本+age 私钥 secret/sops/age-key)
   ↓ AppRole per machine(/32)
[消费] 本地: SOPS_AGE_KEY_FILE + exec-env | 远程: KV 拉 SOPS_AGE_KEY + exec-env | compose: env_file 渲染产物
```

**录入→消费全链明文只在三个面流转:人的剪贴板→herdr 弹窗 0600 文件→金库加密→Vault KV→远程进程 env。agent 全程只见键名。**

## 录入面(裁定 7,实现现状盘点)

**已有四级梯队**(ccoe_cli secrets set,src/commands/secrets.ts:185-197):

| 优先级 | 形 | 触发条件 | 实现 |
|---|---|---|---|
| 1 | TTY 隐藏录入(promptHidden,回显掩码) | 本机有 TTY | ✅ 在 |
| 2 | **herdr 弹层密录**(socket→plugin.pane.open→actl-prompt 插件→--helper-env) | HERDR_ENV=1+socket 在位 | ⚠️ **CLI 侧在,插件侧缺** |
| 3 | WT/conhost/xterm 独立终端窗弹 | 非 herdr 无头环境 | ✅ 在(spawnPromptWindow) |
| 4 | stdin 管道(--value-stdin) | 脚本化供给 | ✅ 在 |

**级 2 断点实证**(2026-12-10):`herdrSpawnSecretPopup` 调 `plugin.pane.open` + `plugin_id: 'actl-prompt'`,但 actl-prompt 插件**不在**(仓内 grep 只命中 getpass.ts 调用点,harness-plugins/herdr/0.9.8 无此 id)——级 2 会走调用但弹层无落点。decision-0032 §H 标准形(herdr core 在 lan-win 人面弹窗)对应的就是这一级。

**级 2 完整协议(代码实证)**:socket 裸行 JSON(plugin.pane.open,96×14 popup,env 注 ACTL_PROMPT_KEY/ACTL_PROMPT_FILE)→插件 secret-prompt 入口跑 `ccoe secrets set --helper-env`→TTY 隐藏录入→0600 文件回传→waitForFile 读后即焚(500ms 轮询,180s/300s 超时,绝不悬等)。

**安全性质**:值零 argv(agent 面看不到)、零回显(promptHidden 掩码)、零消息面(文件回传不经对话)、零半写(超时即焚不留半写)——与 decision-0032 §H 三条边界(无人应答超时取消/不取消任何红线/不是可编排依赖)逐条对齐。

## 标准链(本地+远程双面)

**本地(裁定 6)**:
```bash
export SOPS_AGE_KEY_FILE=~/.config/sops/age/keys.txt
sops exec-env secrets/app.enc.yaml 'your-app'
```

**远程(裁定 2+5)**:
```bash
SOPS_AGE_KEY=$(vault kv get -field=key secret/sops/age-key) \
  sops exec-env secrets/app.enc.yaml './start.sh'
```

解密消费统一官方 sops CLI——MAC 在链;值只进子进程 env 退出即消。

## 三支柱与分工

| 支柱 | 角色 | 我方实况 |
|---|---|---|
| **age** | 密码学身份 | 中心面本地 keys.txt;远程机 KV 动态拉;单主钥 |
| **SOPS** | 静态加密真源+传输格式 | 金库 ~/.ccoe 87 键(读走 sops-age);项目加密配置(消费走官方 CLI) |
| **Vault** | 中心分发副本 | lan-linux2 18200,raft 案 A,AppRole per machine + CIDR /32;分发值副本+age 私钥 |

## 分发拓扑

| 机器 | age 身份 | 消费形 |
|---|---|---|
| 中心面/Vault 宿主(lan-mac, lan-linux2) | 本地 keys.txt(自举链铁律) | exec-env/金库工具面 |
| 远程机 | KV 拉,env 内存持有 | exec-env;compose 栈 env_file |

两值流:流 1 exec-env(主形,官方 CLI 验 MAC,零落盘)/流 2 渲染道(compose/多进程,eve-dev-env.mjs 启动链)。等价关系:读 KV `sops/age-key` 权限=金库解密权,按私钥面治理;单主钥取代多接收者。

## 与参考方案的偏离(九条,均既有裁定背书)

| # | 参考方案 | 我们 | 依据 |
|---|---|---|---|
| 1 | Vault 为中心,SOPS 进 Git | 主从反转:金库不进 Git,项目加密配置进 Git | decision-0032 §1.3 |
| 2 | dev-mode root token | raft+5 unseal+AppRole;root 已吊销 | 案 A |
| 3 | Vault Transit | 不引(断网硬失败) | decision-0032 §D1 |
| 4 | 私钥入 KV | 采纳限远程;宿主本地(自举链) | 裁定 2 |
| 5 | AppRole 两文件+login | 同形已定(/32;内域无 TTL) | decision-0032 §2-A |
| 6 | 开发机 root token | 中心面本地 keys.txt | 案 A |
| 7 | file storage+手动 init | raft 案 A+分片入金库 | 案 A |
| 8 | dev/prod 双规则 | 单 age 规则,分发差异在拉取端 | 本 ADR #3 |
| 9 | compose 塞 exec-env | env_file 渲染产物 | decision-0032 §D2 |

## Windows 面

exec-env=cmd.exe /C;--same-process/fifo 不支持;env 只收扁平标量;Git-Bash unverified;必测三项未做。keys.txt=%APPDATA%\sops\age\keys.txt。

## ccoe-agent 落点

1. 金库门两形:值分发(Vault→渲染 0600)+私钥拉取(KV→SOPS_AGE_KEY→exec-env)
2. agent 面宪法执行:金库门工具只出键名/len/回执;sandbox 剥离面维持
3. 进程内解密复用 sops-age(secretKey 显式传)
4. MAC 双面账:exec-env 流 MAC 在链;渲染流不校验——完整性证据只出自流 1
5. **录入面接线**:ccoe-agent 金库门需要人录值时,派单走 operator(hc 面)在 herdr 台跑 `ccoe secrets set <key>`(级 1/2/3 自动梯次);agent 不碰值,弹窗回执只报键名+chars

## 落地现状实证(2026-12-10)

- KV 面 43 键无 age-key——`secret/sops/age-key` 缺位(第一待办)
- secrets sync plan/apply+AppRole face 全在——零新代码
- **actl-prompt herdr 插件缺位**——级 2 弹层调用会无处落地(第二待办;协议已在 getpass.ts 定形,插件本体待建或确认已废弃)
- exec-env 实跑未验证(第三待办,标准链验收)

## 风险承接

- Vault 单机 raft 容错 0:灾备兜底=中心 keys.txt 本地
- KV age-key 路径=解密权面:审计 read 是高危信号
- 远程机在线依赖:Vault 不可达=新进程解不了密
- sops-age 9 星小库在热路径,升级过 64 测试基线
- Windows exec-env 三限制
- 录入面级 2 断点:actl-prompt 插件缺位(见落地现状)

## 修订

- 初版:三支柱+「age 私钥永不入 Vault」(泛化过度)
- 修订 1:裁定 2——循环只在宿主 boot 链
- 修订 2:裁定 4(agent 面宪法);KV 实证
- 修订 3:裁定 5(exec-env 终裁);MAC 双面账;Windows 专节
- 修订 4:裁定 6(本地标准形);标准链双面
- 修订 5:裁定 7(herdr GUI 录入面)——四级梯队盘点;actl-prompt 插件缺位实证;四段完整生命周期链;三待办定序(age-key 入 KV/插件补/标准链实跑)

## 关联

- [[herdr-ccoe/decisions/decision-0032]](§H 人机通道) · [[herdr-ccoe/decisions/decision-0006]] · [[ai-ccoe/reference/standard-alignment]] · [[ccoe-agent/research/sops-age-precedent]]
