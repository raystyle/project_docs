---
name: adr-0004-vault-three-pillars
title: ADR-0004 金库架构三支柱:age+SOPS+Vault 结合(owner 裁定)
status: accepted
date: 2026-12-10
tags: [adr, vault, sops, age, ccoe-agent, credentials]
---

# ADR-0004 金库架构三支柱:age+SOPS+Vault 结合

## 裁定(owner 原话,六连)

1. 「选择我们的金库是 age sops 和 Vault 结合」(附通用参考方案「个人多机完整方案」四段)
2. 「本地是 keys.txt 远程是 vault kv get -field=key secret/sops/age-key」(**分发拓扑终裁**)
3. 与 [[herdr-ccoe/decisions/decision-0032]] 宪法层同构:「核心仍是 SOPS + Age,用本地 Docker Vault 做中心分发,配合 Tailscale。」
4. 「这样我们 agent 不接触明文密钥也能使用密钥和部署密钥」(**agent 面设计宪法**)
5. 「另外就是 环境变量注入密钥 sops exec-env」(**使用面终裁:值消费走 exec-env 环境注入**)
6. 「export SOPS_AGE_KEY_FILE=~/.config/sops/age/keys.txt; sops exec-env secrets/app.enc.yaml 'your-app'」(**本地面标准形,与远程形配对**)

## agent 面宪法(裁定 4,第一设计原则)

**明文值永不过 agent 上下文**。agent 只见键名/路径/长度,不见值:

| 动作 | agent 做什么 | 值在哪流 |
|---|---|---|
| 部署密钥到远程机 | 发起部署(私钥入 KV + sync + 配置件分发),验「键到位+行为绿」 | Vault KV → 远程机,agent 面只有键名回执 |
| 使用密钥跑服务 | 发起 exec-env 启动,验 banner/探针 | 加密文件 → 官方 CLI 解密 → 进程 env,不落盘 |
| 验证 | 键名+len+行为验(401→200/探针两段) | 全程零值投影 |

**不是纪律要求 agent 不看值,是结构上值根本不经过 agent**(散判例 #110/cred_env_dump/#108 的架构级升格)。

## 标准链(本地+远程双面,消费动词统一 exec-env)

**本地/开发机(裁定 6)**:
```bash
export SOPS_AGE_KEY_FILE=~/.config/sops/age/keys.txt
sops exec-env secrets/app.enc.yaml 'your-app'
```

**远程机(裁定 2+5)**:
```bash
SOPS_AGE_KEY=$(vault kv get -field=key secret/sops/age-key) \
  sops exec-env secrets/app.enc.yaml './start.sh'
```

双面同构差异只在**身份来源**:本地=keys.txt 文件(SOPS_AGE_KEY_FILE,macOS 平台链已在:identityCandidates SOPS_AGE_KEY_FILE→平台缺省→~/.config/age);远程=KV 值(SOPS_AGE_KEY,内存不落盘)。解密消费统一官方 sops CLI——**MAC 校验在链**(与 sops-age 库流的差异面);值只进子进程 env,退出即消,不经过 agent 上下文。

**加密文件来源**:项目加密配置(registry/服务定义/编排配置)进 Git → clone 获得;金库本体不进 Git(decision-0032 §1.3 判据不变)。

## 三支柱与分工

| 支柱 | 角色 | 我方实况 |
|---|---|---|
| **age** | 密码学身份 | 中心面本地 keys.txt;远程机 KV 动态拉(裁定 2);单主钥 |
| **SOPS** | 静态加密真源+传输格式 | 金库 ~/.ccoe 87 键(读走 sops-age);项目加密配置(消费走官方 CLI) |
| **Vault** | 中心分发副本 | lan-linux2 18200,raft 案 A,AppRole per machine + CIDR /32;分发值副本+age 私钥 |

## 分发拓扑

| 机器 | age 身份 | 消费形 |
|---|---|---|
| **中心面/Vault 宿主**(lan-mac, lan-linux2) | 本地 keys.txt(自举链铁律:宿主身份在 Vault=死锁) | exec-env(裁定 6)/金库工具面(sops-age 进程内) |
| **远程机**(LAN 其余/云/agent 部署机) | KV 拉,env 内存持有 | exec-env(裁定 5);compose 栈用 env_file 消费渲染产物(既有裁定不变) |

**两条值流并存(各归其位)**:
- **流 1 exec-env(裁定 5/6 主形)**:加密文件→官方 CLI(验 MAC)→进程 env。单进程/启动脚本/agent 发起。零落盘、完整性在链
- **流 2 渲染道(保留面)**:金库→sops-age→Vault KV→AppRole 拉取→渲染 0600→compose env_file/多进程读(eve-dev-env.mjs 启动链)

**等价关系**:读 KV `sops/age-key` 权限=金库解密权,按私钥面治理;单主钥取代多接收者,updatekeys 退役。

## 与参考方案的偏离

| # | 参考方案说 | 我们做 | 依据 |
|---|---|---|---|
| 1 | Vault 为中心,SOPS 配置进 Git | 主从反转:金库不进 Git;项目加密配置进 Git | decision-0032 §1.3 |
| 2 | dev-mode root token | raft+5 unseal+AppRole;root 已吊销 | 案 A |
| 3 | 生产用 Vault Transit | 不引(断网硬失败) | decision-0032 §D1 |
| 4 | 做法 B 私钥入 KV | 采纳限远程机;宿主本地(自举链) | 裁定 2+自举论证 |
| 5 | AppRole 两文件 0600+login | 同形已定(per-machine+/32;内域无 TTL) | decision-0032 §2-A |
| 6 | 开发机 root token 直连 | 中心面本地 keys.txt | 案 A |
| 7 | vault.hcl file storage+手动 init | raft 案 A+分片入金库 | 案 A |
| 8 | .sops.yaml dev(age)/prod(transit) 双规则 | 单 age 规则;分发差异在拉取端 | 本 ADR #3 |
| 9 | compose 里 `command: sh -c "sops exec-env ..."` | compose 走 env_file 消费渲染产物;exec-env 留给容器外启动 | decision-0032 §D2 |

## Windows 面(承接 decision-0032 §D2,exec-env 主形后更关键)

- exec-env 在 Windows=cmd.exe /C;--same-process/fifo 不支持;env 只收扁平标量(复杂值报错)
- Git-Bash(MSYS)支持性 unverified——不得当前置假设排期
- Windows 端 exec-env 失败时退化形:exec-file→0600 临时文件,或分发端渲染落地
- 必测三项(sops -d 路径形/icacls 权限/缺键 fail-loud)未做,exec-env 铺 Windows 前必须过
- keys.txt 路径 Windows=%APPDATA%\sops\age\keys.txt(SOPS_AGE_KEY_FILE 显式指)

## ccoe-agent 落点

1. **金库门两形**:值分发(Vault→渲染 0600→compose/多进程)+ 私钥拉取形(KV→SOPS_AGE_KEY→exec-env 单进程)
2. **agent 面宪法执行**:金库门工具只出键名/len/回执;sandbox 剥离面(OVERCAST_API_KEY/ANTHROPIC_*)维持
3. **进程内解密复用 sops-age**:同 ccoe_cli 热路径形(secretKey 显式传)
4. **MAC 双面账**:exec-env 流(官方 CLI)MAC 在链;渲染流(sops-age)MAC 不校验——完整性证据只出自流 1

## 落地现状实证(2026-12-10)

- KV 面 43 键无 age-key——`secret/sops/age-key` 缺位,金库门第一待办
- 实现件全在:secrets sync plan/apply(幂等)+AppRole face——零新代码只差一键
- exec-env 面:官方 sops CLI 在 13 机部署面,本地/远程实跑未在本轮验证

## 风险承接

- Vault 单机 raft 容错 0:金库失=Vault 失=远程私钥拉不到;灾备兜底=中心 keys.txt 本地
- KV age-key 路径=解密权面:审计该路径 read 是高危信号
- 远程机在线依赖:Vault 不可达=新进程解不了密(运行中进程与已落 0600 不受影响)
- sops-age 9 星小库在热路径,升级过 64 测试基线+活体验收
- Windows exec-env 三限制(见专节)

## 修订

- 2026-12-10 初版:三支柱+「age 私钥永不入 Vault」(泛化过度)
- 2026-12-10 修订 1:裁定 2——循环只在宿主 boot 链;远程 KV 拉私钥为正形
- 2026-12-10 修订 2:裁定 4(agent 面宪法)入档;KV 实证 43 键无 age-key
- 2026-12-10 修订 3:裁定 5——使用面终裁 exec-env;两值流分位;MAC 双面账;Windows 限制专节
- 2026-12-10 修订 4:裁定 6——本地面标准形(SOPS_AGE_KEY_FILE+exec-env)入档;标准链节改双面;补 Windows keys.txt 路径

## 关联

- [[herdr-ccoe/decisions/decision-0032]] · [[herdr-ccoe/decisions/decision-0006]] · [[ai-ccoe/reference/standard-alignment]] · [[ccoe-agent/research/sops-age-precedent]]
