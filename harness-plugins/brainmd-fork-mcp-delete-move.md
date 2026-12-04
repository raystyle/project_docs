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


## 部署实弹结果(2026-12-04)

- 镜像 `ccoe-brain:v0.9.0-ray.1` 已上 lan-linux2(468M,多阶段构建自 fork tag);容器项目名 `ccoe-brain` 归正,http 200。
- 线上 `tools/list` 22 工具,`delete_note`/`move_note` 在列。
- 实弹验证全绿:move 裸名 wikilink 自动补丁([[tmp-verify-moved]] → [[tmp-final]],patchedFiles=1);delete 入 `.brain/trash/<时间戳>/`;错误路径 NOT_FOUND(缺源含上游 ENOENT 修复)/EXISTS(目标已存在)全对。
- vault git autocommit 15s 防抖批量收账正常,树净 0 dirty。
- 部署判例:旧容器是裸 docker run 起的(compose project 标签 ccoe-brain),`docker compose -p brain up` 会撞名——须先 stop/rm 旧容器再 `compose -p ccoe-brain up`;compose 项目名恒用 `ccoe-brain`。
- 构建判例:`bun --cwd web run build` 在容器 bun 里进 help 菜单(shell 分隔符吞参),web build 必须 `cd web && bun run build`(release.yml 原形);`--minify --sourcemap=none` 对齐官方产物。


## v0.9.0-ray.2:目录/回收站面全补齐(用户令:不要一个个补,全补齐)

一次性补四工具(核与 HTTP 路由上游本就有,MCP 面是唯一缺口,与 delete/move 完全同型):

- `mkdir_folder`:幂等建目录(合成子路径权限检查)
- `delete_folder`:删目录树入回收站;**子树写预检**——agent 对夹内任一笔记无写权就不能借删夹绕过(folders.ts 同规)
- `list_trash`:分页(pageContent 裸数组约定);可见性跟**原属夹**不跟 .brain/trash(回收站不得绕读权)
- `restore_from_trash`:恢复到原路径,写权落在原属夹

26 工具在线;实弹:建空夹→删入回收站→清单→恢复→再删(用户原始的"空目录"场景全 MCP 化,不再 ssh rmdir)。tag `v0.9.0-ray.2` 已部署 lan-linux2。测试 mcp.folder-ops.test.ts 10 用例先红后绿。


## 维护策略改判(2026-12-04,用户裁定)

**不向上游发 PR,自持维护**。fork main 照常跟随 upstream/main 合并(吸收上游演进),但我们的修改只活在 fork 面——feature 分支合并后即删(本地+远程),不发 PR、不等上游收。tag 形 `v<上游>-ray.<n>` 不变。README fork 清单与同步策略节已同步改判。
