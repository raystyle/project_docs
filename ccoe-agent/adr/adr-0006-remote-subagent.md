---
name: adr-0006-remote-subagent
title: ADR-0006 远程机直连操作员子 agent(remote)——ssh-mcp 先例 + workflow 工具首用
status: accepted
date: 2026-12-10
tags: [adr, ccoe-agent, remote, ssh, workflow, ctx-ask]
---

# ADR-0006 远程机直连操作员子 agent(remote)

## 裁定链(2026-12-10)

- 「给 ccoe-agent 的主 agent 加 ssh workflow 工具,参考 tufantunc/ssh-mcp」+完整粘贴方案(两层:基础 defineTool+workflow defineWorkflowTool)
- 「看看这套工具适合给主 agent 还是给专门的子 agent?」→ **裁定:独立子 agent**(remote)——工具量不稀释根/上下文隔离/与 operator(hc 通道)分通道/与 keeper 协同

## 先例与研究([[ccoe-agent/research/ssh-mcp-precedent]])

- ssh-mcp v2.32.0:借设计不引依赖(bin-only 无 exports);分类器/审批五档/流式传输/审计全可借
- **eve workflow API 实证**:defineWorkflowTool 真存在(入口恰一:execute/task/serve);ctx.ask 真存在(answer 三态:answered/cancelled/**unavailable**——scheduled run 无人面即拒);**ctx.sleep 不存在**(粘贴方案 4.4 已修正)

## 落地(2026-12-10,commit e5862f8,GitHub 已推)

**lib 五件**(agent/lib/):ssh-config(profile JSON,~/Library/Application Support/ccoe-agent/ssh-profiles.json)/ssh-policy(四级分类:read-only allowlist+参数限/shell 控制字符全拒+never-allowed 路径+提权与变更模式;审批矩阵)/ssh-pool(连接池 keepalive+idle 回收+超时兜底)/ssh-session(interactive 持 cwd+background 缓冲读)/ssh-sftp(read/list/write(sha256 审批串)/transfer)

**remote 六工具**(subagents/remote/tools/):

| 工具 | 形 | 关键面 |
|---|---|---|
| ssh_list_profiles | 普通 | profile/连接/会话三清单 |
| ssh_read_command | 普通 | 分类器把关,非只读即拒并指路 workflow |
| ssh_change_with_confirm | **workflow** | destructive/privileged→ctx.ask 人面确认;unavailable 即拒 |
| ssh_multi_host_check | **workflow** | 批量只读;部分失败→ask 是否继续 |
| ssh_sftp | 普通 | 四合一;write 须显式 overwrite+sha256 |
| ssh_session | 普通 | open/run/read/close;Windows interactive 不支持 |

**profile 四台**:lan-linux(192.168.88.12)/lan-linux2(域名)/lan-ubuntu(192.168.88.7,注:SSH 当时不可达)/lan-pve(域名 root,ask-all 全确认)

## 验收(全绿)

- typecheck 0 错;34/34 测试(8 新策略测)
- **活体**(dev 服 t5b 派单):remote 3 工具 6s——4 profile 全列+**lan-linux 真机** hostname=lan-linux/uptime=13 天
- 纪律:纯只读,分类器放行,零变更

## 判例(三新)

1. **裸对象键含 `-` 非法**:`redis-cli: 4` 须 `"redis-cli": 4`——tsc 报错列号远离真凶行,二分找
2. **tsx 转译层与 ssh2 不兼容**(脚本挂死,同代码 node 直跑 330ms 通)——活体验收必须走框架运行时,不信 tsx
3. **native 依赖装不进 eve bundle**(cpu-features .node)→ `build.externalDependencies: ["ssh2"]` 是官方解法(agent-definition.d.ts 实证);热载 50 次 reload failed 由此根因

## 边界

- remote=SSH 直连通道(ssh2 库);operator=herdr 通道(hc 生态)——不混
- profile 凭据配置由 keeper 分发(未来);值不进 remote 对话
- 变更命令必过人面确认;无人面(scheduled)即拒

## 未完(可选批)

- workflow ctx.ask 真人面活体(需 owner 在 herdr GUI 按一次确认)
- lan-ubuntu SSH 当时不可达(TCP fail)——待查(设备睡眠/网络)
- glkvm/云 5 机 profile 未建(glkvm=KVM 屏幕系统豁免,owner 裁定)

## 关联

[[ccoe-agent/research/ssh-mcp-precedent]] · [[ccoe-agent/adr/adr-0004-vault-three-pillars]] · [[ccoe-agent/adr/adr-0005-keeper-subagent]]
