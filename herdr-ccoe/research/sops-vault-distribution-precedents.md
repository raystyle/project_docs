---
title: SOPS+Vault 分发先例证据包(Transit / exec-env on Windows / 多接收者与轮换)
project: herdr-ccoe
type: research
tags: [research, sops, age, vault, distribution, precedents]
created_at: 2026-12-09
source: researcher 面 2026-12-09 回执(本笔记为代落摘要,原文见当轮回执)
---

# SOPS + Vault 分发先例(证据包)

> 用途:卡 0007(凭据分发统一架构)的事实底座。**只出事实与锚,不含方案**。

## A. Vault Transit(为何不采纳)

- **官方语义**:Transit「Vault 不存数据,**要拿明文必须把密文送回 Vault 解密**」(docs/transit index.mdx)⇒ 每次取明文 = 一次在线调用;
- **无官方延迟/吞吐数字**(docs 通篇无 latency/QPS);仓库内唯一量化旁证 = issue #22314(限流包装 ~0.5ms);
- **断网 = 硬失败**(代码级):SOPS `hc_vault_transit` 的 `DecryptContext` 每次新建 client 并打 `transit/decrypt/<key>`,**无任何缓存**;
- 批处理是**引擎内串行**(`path_encrypt.go` 单 goroutine + 一把 policy 锁),请求上限 32MB;
- ⇒ 对「吃 env 文件的工具族」结构上不契合(需中间在线组件解密 ⇒ 出现新的单点)。

## B. `sops exec-env` 在 Windows / Git-Bash(为何 Windows 面不走它)

- Windows 上 exec 实现 = **`cmd.exe /C <command>`**(`cmd/sops/subcommand/exec/exec_windows.go`);
- **`--same-process` 不支持 Windows**;**fifo 不支持**(退化为普通临时文件 + warn);
- **env 面有结构性上限**:complex value 直接报错、key 必须 string、key 不能含 `=`;
- **Git-Bash(MSYS)支持性:上游零文档零 issue ⇒ unverified**;`SOPS_AGE_KEY_FILE` 是否被 MSYS 路径转换 **unverified**;
- 历史坑:#784(多行/转义值注入 env 出错,已由 PR #1436 改为专用 env 序列化);#626(退出码不传递,现行 main 已修);
- ⇒ **Windows 面应走 `exec-file` / 由分发端渲染 0600 文件**;`exec-env` 限「持 age 身份的中心面/一次性 job」。

## C. 多接收者与轮换(撤销语义)

- **一个文件只有一把数据密钥**;每个 recipient 只增加一份「被包裹的数据密钥」⇒ 边际成本 = N 次小对象公钥加密,与文件大小无关;
- **`sops updatekeys` = 只重包数据密钥**(不换 data key、不重加密 payload);**`sops rotate` = 换 data key + 全量重写**;
- ⇒ **硬事实 1**:移除某机 recipient 后,**旧 git 版本仍可被旧 age key 解密**;
- ⇒ **推论(inferred)**:data key 未变 ⇒ 泄漏过 data key 的一方对新版本里「未改动字段」的密文仍可解;
- ⇒ **撤销三步** = `rotate` + 轮换真实凭据值 + 认定旧 data key 已泄;
- 按文件分接收者组有官方机制(`creation_rules[].path_regex` + `age`/`key_groups`/`shamir_threshold`);**坑**:`updatekeys` 取离 PWD 最近的 `.sops.yaml`、`--encrypt` 取离项目根最近的(issue #786 open)⇒ 建议单一仓库根 `.sops.yaml`。

## D. 一机一身份(AppRole)的代价面

- 官方 best practice 写的是「**一应用一 role**」,不是一机一 role;RoleID 非密、SecretID 才是密;
- **secret_id 爆炸会让 role 删不掉**(vault#8598 **open**:25K+ secret_id、`secret-id-accessor/lookup` 无分页、`DELETE role` 报 500);
- **按 role 批量吊销长期缺口子**(vault#3478);**CIDR 绑定在 LB/NAT 后失效**(vault#12334);
- token TTL 长 ⇒ purge 上百万 AppRole lease 会 OOM;官方建议高吞吐用 batch token;
- ⇒ 若坚持每机一 role,**必须配短 TTL + 定期清理**,否则必踩 #8598。

## E. 未取到 / 必须保标记

- Transit 官方性能数字:**unverified**(谁给数字谁给锚);
- Git-Bash 支持性、`SOPS_AGE_KEY_FILE` MSYS 路径转换:**unverified**;
- PR #1436 的具体发布版本号:**unverified**;
- 「一机一身份运维爆炸」的端到端复盘文章:**取不到**(博客面不可达),现有最强 = vault#8598/#3478/#12334 + 官方 best-practice 自陈成本。

## F. 锚清单(可复核)

- Vault docs:`hashicorp/web-unified-docs` `content/vault/v1.21.x/content/docs/secrets/transit/index.mdx`(定位/在线性/32MB/无性能数字)、`api-docs/secret/transit.mdx`(batch/partial_failure)、`docs/auth/approle/approle-pattern.mdx`(CIDR/wrap/num_uses/Agent);
- Vault code:`builtin/logical/transit/path_encrypt.go`(串行批处理);
- SOPS code:`cmd/sops/subcommand/exec/exec_windows.go`、`cmd/sops/main.go`(exec-env 检查/toExitError/--pristine)、`age/keysource.go`(SOPS_AGE_KEY_FILE 无权限校验)、`sops.go`(GenerateDataKey)、`cmd/sops/subcommand/updatekeys/updatekeys.go`、`cmd/sops/rotate.go`、`config/config.go`(creation_rules/key_groups);
- 上游 issue:#22314 / #784 / #1436 / #626 / #527 / #1303 / #786 / #365 / #1137 / #8598 / #3478 / #12334。
