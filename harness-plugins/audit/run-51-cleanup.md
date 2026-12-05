---
project: harness-plugins
tags: [audit, report]
---
# audit run #51 报告卡:垃圾衍生文件清理(2026-12-05)

## 清理清单(全 gitignore 内,纯磁盘)

| 项 | 大小 | 处置 |
|---|---|---|
| mutants.out + .old | 7.9M | 删(mutation 结果已录 vault run-28/30) |
| target/debug + flycheck0 + llvm-cov-target | 437M | 删(派生构建;release 保留部署用) |
| .claude/state 陈旧缓存 | 92→20 个 | 删旧 session 的 statusline cache/hook runlog(保最近 3 会话) |
| sl-span-s/smoke 垃圾 flag | 2 | 删(测试残留) |
| .claude/sessions 70M | 5 jsonl | 保留(会话归档=事实) |

释放约 450M。git 树零变化(全部已 ignore);lint 六面绿;statusline 渲染正常。

## 判例

- state 缓存按 session id 保最近 3 个(超窗即垃圾)
- mutation 产物窗内用完即删(结果真源在 vault)
- target 只留 release(debug/llvm-cov/flycheck 均派生)
