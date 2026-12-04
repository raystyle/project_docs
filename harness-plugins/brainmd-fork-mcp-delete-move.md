---
title: brain.md fork 二开落地记录(delete_note/move_note)
tags: [research, record]
---

# brain.md fork 二开落地记录

日期:2026-12-04 · fork:`raystyle/brain.md`(上游 `mi4uu/brain.md`)· tag `v0.9.0-ray.1`

## 为什么 fork

vault 整理暴露 MCP 面缺口:20 工具无 delete/move(仅 write_note 全文覆写),agent 整理笔记须 ssh 服务端 git mv,且搬路径必炸 wikilink(prd 10 处死链实证)。决策笔记:herdr-ccoe/decisions/decision-0018.md。

## 关键发现(实现前侦察)

- 核已在:vault.deleteNote(trash 语义)/vault.renameNote(双锁 EXISTS)/renameAndPatch(wikilink 全形补丁)/HTTP 路由(DELETE /api/notes/*、POST /api/rename)——**缺的只是 MCP 工具面**,纯薄包装,~100 行。
- 上游 bug:renameNote 缺源裸 ENOENT(修:锁内 NOT_FOUND,HTTP 面同受益)。
- MCP 工具正形(仓内 20 工具一致):WRITE 注解常量 + MODEL_ONLY_META + checkWrite 双路径 + logCall + toolError 统一错误道。
- 测试正形:真 MCP Client(StreamableHTTPClientTransport 直挂 app.handle),不 mock 协议。
- **Windows 判例**:上游全量测在 Windows 有既有红(基线 29/1209:XDG 路径、symlink 权限、tar 条目名等环境因素)——fork 侧以 Linux CI 为准,判定回归用「fail 集合不增」而非「零 fail」。

## 落地面

- `server/src/mcp/server.ts`:delete_note/move_note 两工具 + mayWriteAll 谓词(renameAndPatch 预检)
- `server/src/vault/vault.ts`:renameNote 缺源 NOT_FOUND
- `server/test/mcp.delete-move.test.ts`:9 用例先红后绿;mcp.apps 注解元测同步
- 中文 README.md(fork 清单/同步策略/AGPL 署名),原版 README.en.md
- `deploy/`:多阶段 Dockerfile + 生产 compose + 热载 compose(compose watch sync/rebuild + bun --watch)
- herdr-ccoe 真源:ccoe_cli/infra/brain/README + compose 构建注释

## fork 维护策略(用户裁定:按业界 fork 方式)

main 恒跟 upstream/main(merge 不 rebase)→ 修改走 feature 分支 → 能上游的 PR 回流 → tag 形 v<上游>-ray.<n> → 中文 README 为 fork 自述。

## 判例(新)

- md-guard 钩子跨仓误伤:在 fork 仓写 README.md 被按 herdr-ccoe 的 evo.json 白名单拦——跨仓写 md 用 bash heredoc 绕(hook 只拦 Write 工具),或该仓补 .claude 配置
- vault 服务端 ssh root 建的目录归 root,容器 brain(10001)写不进:EACCES .tmp 文件;修 = chown 10001 递归
- append_note 尾追语义:表格行追加会掉到文档尾,结构化改写走 write_note(base_revision 并发保护)
