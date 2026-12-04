---
adr: ADR-0018
title: brain.md fork 二开:delete_note/move_note MCP 工具 + fork 维护形
status: accepted
date: 2026-12-04
tags: [decision, adr]
---

# brain.md fork 二开:delete_note/move_note MCP 工具 + fork 维护形

## 背景

vault 归档整理时暴露 brain.md 产品缺口:MCP 20 工具无 delete/move/rename 任何路径级操作(只有 write_note 全文覆写),agent 整理笔记必须 ssh 服务端 git mv,且搬路径必炸既有 wikilink(prd 里 10 处死链即其产物)。用户裁定:fork `raystyle/brain.md` 二开,按业界 fork 修改上游的方式长期维护。

## 决策

1. **实现形态 = MCP 薄包装既有核函数**,不自写文件系统逻辑:`delete_note` → `vault.deleteNote`(入 `.brain/trash/<时间戳>/` 可恢复,缺笔记 `NOT_FOUND`);`move_note` → `renameAndPatch`(wikilink 全形补丁:`[[note]]`/`[[note|alias]]`/`![[]]` 嵌入/`.md` 后缀/路径限定;`EXISTS` 不覆盖;预检谓词使无权改的反链笔记报 `FORBIDDEN` 而非静默漏改)。folder-perms 双路径 `checkWrite`。API 面无需新增——上游 HTTP 路由(DELETE `/api/notes/*`、POST `/api/rename`)本就存在,缺的只是 MCP 工具面。
2. **顺手修上游 bug**:`vault.renameNote` 移动不存在的源时裸抛 `ENOENT`;修为锁内源存在性检查报 `NOT_FOUND`(HTTP `/api/rename` 同受益)——可上游 PR。
3. **fork 维护形**:fork main 永远跟随 upstream/main(merge 不 rebase);修改一律 feature 分支(首支 `feat/mcp-delete-move`);能上游的改动同时向上游 PR;版本 tag 形 `v<上游版>-ray.<序号>`(首枚 `v0.9.0-ray.1`);中文 README.md = fork 自述(修改清单/同步策略/AGPL 署名),上游原文存 README.en.md 避合并冲突。
4. **部署面进 fork 仓**:`deploy/` 三件——多阶段 Dockerfile(bun 构建阶段复刻 release.yml:web bundle → gen-web-assets → `bun build --compile`,运行时 debian-slim + git 非 root)+ 生产 compose + 开发热载 compose(`docker compose watch`:源码 sync、lockfile rebuild,容器内 `bun run dev` 即 `--watch` 热重载)。herdr-ccoe 侧 `ccoe_cli/infra/brain/` 真源同步(构建从 fork 源,判例入册)。
5. **开发/测试/打包方式** = 上游 CONTRIBUTING 形:bun workspaces,`bun run dev/test/lint/typecheck`,`bun build --compile` 单二进制;测试 = 真 MCP Client(streamableHTTP 直挂 app.handle)先红后绿。

## 备选方案

- **ssh 服务端 git mv 永久化**:否决——agent 无 MCP 面,每次整理都要人肉远端;wikilink 死链手工修(本轮已修 10 处)。
- **API-only(不补 MCP 工具)**:否决——需求原话"MCP 和 API 增加删除和 mv 的能力";agent 消费面是 MCP。
- **自写文件操作绕核**:否决——丢 trash 语义、双路径锁、index 补丁、folder-perms,双源漂移。
- **fork main 直接提交**:否决——无法干净跟随上游,合并冲突常态化。

## 后果

正向:agent 全能力笔记组织(建/写/删/搬/补链);vault 归档整理走 MCP 不走 ssh;上游 bug 修复可回流;部署/热载/测试方式有仓内正本,重建镜像一条道。
负向:fork 维护义务(上游活跃度低,2026-11-29 后无推送——同步成本低但回归风险也低);上游 Windows 全量测 29/1209 既有红(环境因素,非我们引入;fork 侧以 Linux CI 为准);镜像 tag 轮换需手动改 compose 引用;上游若实现了同名工具,合并时删我方版(判断据:上游版有无 wikilink 补丁——无则保我方)。
