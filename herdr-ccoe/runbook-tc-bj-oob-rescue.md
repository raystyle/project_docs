---
title: tc-bj-tencent-lighthouse-oob-rescue
tags: [runbook, tailnet, headscale, tencent-cloud, oob]
---

# tc-bj 腾讯云 Lighthouse 带外救援运行手册

**触发**:tc-bj(headscale 中控,实例 lhins-a4h9r36u,公网 62.234.186.128)ssh/tailnet 全失联且 `ping 公网 IP` 仍 100% 通(内核活、用户态死)——2026-12-07 事故实证形态。

**判死先验尸**(免误伤正常态):

- 公网 80/443 TCP 假开(docker-proxy 残壳)≠ 服务正常;8443 ConnectionRefused = 内核 RST 活
- `tailscale ping 100.64.0.8` 超时 + 本机 tailscale 报 coordination server 502 = 中控宕实锤
- **Lighthouse 公网防火墙本就无 22 口**(ssh 只走 tailnet)——22 公网超时是常态不是事故信号
- TAT agent 心跳 Online 不等于可执行:心跳线程活着但执行引擎可能死(见下)

## 带外道三件套(全走金库凭据)

金库凭据分级(此役踩坑实证):

| 金库键 | 面 | 用途 |
|---|---|---|
| `tencent_secret_*` | 只读 | DescribeInstances / DescribeFirewallRules / DescribeAutomationAgentStatus |
| `tencent_write_secret_*` | 写 | RebootInstances / TAT CreateCommand+InvokeCommand |
| `tencent_master_secret_*` | 主 | 备而未用 |

**云侧写动作前先换 `tencent_write_*`**,别在只读 key 上反复试授权(报 UnauthorizedOperation 不是没配,是 key 没这权限)。

### 1. 探活:DescribeAutomationAgentStatus(TAT)

```
service=tat version=2020-10-28 region=ap-beijing
{ InstanceIds: ["lhins-a4h9r36u"] }
→ AgentStatus Online + LastHeartbeatTime 新鲜 = agent 心跳活
```

### 2. 强启:RebootInstances(Lighthouse)

```
service=lighthouse version=2020-03-24 region=ap-beijing
{ InstanceIds: ["lhins-a4h9r36u"] }
```

挂死系统 ACPI 关机阶段慢(云侧最终硬切,此役约 2 分钟);DescribeInstances 看 `State: REBOOTING → RUNNING`,`LatestOperation: RebootInstances SUCCESS`。

### 3. 修配置:TAT 下发命令

```
CreateCommand { CommandName, Content: base64(script), CommandType: "SHELL" }
InvokeCommand { CommandId, InstanceIds }
DescribeInvocations { InvocationIds } → InvocationTaskBasicInfoSet[].InvocationTaskId
DescribeInvocationTasks { InvocationTaskIds } → TaskResult.Output(base64)
```

**TAT 僵尸态识别**:回执 SUCCESS 但 `StartTime==EndTime` 同秒 + `TaskResult.Output` 空 = 命令没真执行(执行引擎死,心跳线程活)。此时别信回执,直接 RebootInstances 强启后再发命令。

## TAT API 判例(踩坑全录)

- 版本 **v20201028**(不是 2020-09-22/2021-06-24)
- 参数名 `CommandName`/`CommandType`(不是 Name/Type)
- agent 状态动作 = `DescribeAutomationAgentStatus`(不是 DescribeAutomationAgents/DescribeAgents)
- 查询命令列表 = `DescribeCommands`;查执行 = `DescribeInvocations`(输入 InvocationIds)→ 任务详情 = `DescribeInvocationTasks`(输入 InvocationTaskIds,不是 InvocationId)
- Lighthouse `DescribeFirewallRules` **必传 InstanceId**,漏传不报错只回空集(此役"防火墙规则为空"假象根源——报空先验参)

## 恢复后验证链

1. ssh `root@tc-bj`(tailnet 100.64.0.8)通
2. headscale 容器 `Up` 且 `docker logs` 无 FTL
3. 节点面 online(headscale nodes list)
4. MagicDNS 六域名解析正确(gist/observe/gh-mcp/overcast.ts.d3fend.cn→100.64.0.4;brain/s3→100.64.0.5)
5. fleet-proxy :80 六域名应用层(302/308 应用自身跳转不算红)

相关:[[tracking-tailnet-domains]](事故全案)· [[decision-0020]](hc-mcp 决策中的带外行动项)