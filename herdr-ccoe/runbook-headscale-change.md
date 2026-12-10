---
title: headscale 变更标准动作(policy / config / MagicDNS 记录)
name: runbook-headscale-change
status: active
date: 2026-12-10
tags: [runbook, headscale, policy, magicdns, change-management]
---

# headscale 变更标准动作(runbook)

> 适用:policy(policy.hujson)/ config.yaml / MagicDNS extra records 的一切变更。
> 实证日期:2026-12-10。实证来源已逐条标注(容器输出 / 客户端输出 / 文档条款)。
> 配套判例:[[case-ledger]] #120(先验容器)、#121(tagged 设备与 autogroup:self)、#122(nodeAttrs 靠客户端实证)。

## 一、裁定(硬约束)

1. **版本锁死**:用与生产同 tag 镜像做验证机。
2. **四关制** = ①空库校验 ②真实用户库只读副本校验(排除 user not found 假阴性)③反向对照(故意坏样本必须报错)④生产文件 sha256 前后一致。
3. **改错即全舰队掉线**:headscale 中控死 → 全 tailnet 节点 logged out(2026-12-07 已有事故实锤,见 [[tracking-tailnet-domains]]),所以「先验后推」不是建议而是前置条件。

## 二、落地(标准步骤)

1. 备份 → 起一次性容器(生产同 tag 镜像,`--network none` + tmpfs 空库 + 生产配置目录只读挂载)→ 用容器内真实 `--help` 找到的校验入口跑 → 生产文件 sha256 前后比对。
2. 推(策略面):备份 `policy.hujson.pre-<x>-<ts>` → 覆盖 → **SIGHUP 轻量重载** → 不重启容器 → 验活。
   实测 SIGHUP 日志原文:`Received SIGHUP, reloading ACL policy` + `Policy reload completed with changes`。
3. 验活判据:nodes list 齐、无 ERR。

## 三、验收(判据)

- **校验台不假绿**:昨版 broken 必须被精确复现 —— `Error: parsing policy file: parsing policy: tag not found: "tag:aliyun"`(exit 1);候选版 `Policy is valid`(exit 0)。
- **启动级事故可被提前拦住**:config.yaml 候选(想在 dns 段加 `extra_records`)容器验直接 exit 1 —— `FTL fatal config error: dns.extra_records and dns.extra_records_path are mutually exclusive. Please remove one of them from your config file`。若直接改生产,headscale 立刻起不来。
- **策略面放行要能收窄**:补完 SSH 放行后 —— `root` 通(exit 0)、`ubuntu@` 仍拒(exit 255)⇒ 「放行面被精确控制」本身也是判据。
- **MagicDNS 记录**:今日实证 `pier.ts.d3fend.cn` → `100.64.0.4` 追加 1 条,原子写 + `json.load` 复验,客户端 `tailscale dns query` / `getent` / `curl` **三证全过(303 → /login)**。

## 四、边界(必须一起记,否则下次会误信)

1. `headscale policy check` **只校语法 / 结构 / tag 定义,不校 owner 用户是否存在** —— 实测写不存在用户 `ghost@` 也回 `Policy is valid`。
2. 0.29.8 对 config **未知字段不严格**(静默忽略)⇒ 「没报错」不能证明字段受支持;要么看语义校验(如互斥错误),要么在二进制里 grep 字面量。
3. **MagicDNS 记录落点**:0.29.8 **不能**在 config.yaml 写 `extra_records`(与 `extra_records_path` 互斥,必挂),正确落点是 `extra_records_path` 指向的 JSON(本例 `/opt/desk/hs-data/extra-records.json`),fsnotify 热加载、改完不用重启;**该 JSON 必须存在(缺文件 = 起不来)**。
4. 热加载≠零延迟:删改记录类验收按 [[case-ledger]] #65 的窗口纪律(等窗口 + 换机复测)。
5. tag 变更的连带面(SSH 策略 / ACL 归属 / nodeAttrs 下发对象)见 #121;attr 名是否真生效只能用客户端三证判(#122)。
