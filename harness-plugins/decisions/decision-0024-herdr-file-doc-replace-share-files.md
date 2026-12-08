---
adr: true
title: herdr-file-doc-replace-share-files-domain
status: accepted
date: 2026-12-08
tags: [herdr, share, mcp, ablation, harness-plugins]
---

# herdr file/doc 命令域:取代 share 插件的 files 面

## 背景

用户需求(原话):研究 herdr 的文件/文档命令功能,取代 share 插件。herdr-core 36 方法 OpenRPC 契约实证:`file.read/write/edit`(≤8MB base64,跨机 `on` 参数,cwd 随机)、`doc.get/set`(CAS KV ≤1MiB,version 冲突带建议,原子持久 + doc 事件);herdr-mcp 0.9.x 已暴露 hc_file_read/write/edit + hc_doc_get/set + hc_put。share 插件 = 四 skill(files/streams/pipes/ports)包装 agent-primitives CLI(2026-12-05 建)。

## 决策

**取代不成立,分工成立**——按能力逐项对照:

| share 面 | herdr 等价物 | 裁定 |
|---|---|---|
| files(哈希键交付,≤日常报告/日志/配置) | file.write on 直落对方路径 | **取代**:哈希键是中间层;MCP 会话内已用 hc_file_* |
| files >8MB 大件 | put 四件套(between-cores 内部件,客户端无门) | **不可取代**:share 保留大件道 |
| streams(append-only 留痕/回执/回放) | 无(events 是订阅非持久流) | **保留 share** |
| pipes(实时字节) | 无(attach 是 PTY 帧流,v2 已拒) | **保留 share** |
| ports(tailcat 端口映射) | 无(正交域) | **保留 share** |

落地:share:files skill 场景并入 herdr chat skill 交付道(小文件 file.write 跨机直落;大件留 pipes+files);share 插件瘦身为三原语。CLI 程序化面走 `hc file write --on` 或 mcp2cli。

## 备选方案

- **全消融 share**:否决——streams/pipes/ports 无对应物,pipes≠attach(匿名字节管道 vs PTY 帧协议 RESIZE/FOCUS),强并造语义错位
- **herdr file.* 不暴露双通道并存**:否决——同一能力两套工具面,agent 选型成本(gov 消融判例);MCP 面已在用
- **doc 做交付面**:部分采纳——doc = 会话状态共享(CAS),文件交付走 file.*;两域并存不互桥

## 后果

**positives**:交付链路短一层(哈希键中转 → 直落路径);MCP 会话零降级;share 边界更清(三原语)。

**negatives**:CLI 脚本形 files put 失入口(hc file 子命令或 mcp2cli 替);>8MB 仍需 share;file.write base64 膨胀 33%(8MB raw ≈ 6MB 输入)。

**坑判例**:①#191 同域:写后验证读回;②doc.set null 删值留版本,重写走 CAS 不裸写;③herdr 在场前提——非 herdr 机器(纯 server)share 仍独立可用。

关联:[[herdr-core-deep-study]](契约源研)· [[decision-0023-skill-review-two-defects]]。