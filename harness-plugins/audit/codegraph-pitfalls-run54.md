---
project: harness-plugins
tags: [pitfalls, codegraph, adr, run-54]
---
# codegraph 落地坑清单(run #54 pitfalls 节点)

来源:research 笔记(codegraph-precedents.md)风险表 + briancai/sdsrss 坑史 + 拆分决策新坑。实现时逐条对照,一票否决"看起来能跑"。

## 坑清单

1. **GPLv3 隔离**:参照 briancai 是 GPL v3——trait 形/三分类只抄思想,代码一行不抄(MIT 参照 sdsrss 可细读);贡献者须知晓本条(评审时查 diff 相似度)
2. **名字解析精度天花板**:module::Type::method() 限定调用不出边(需语言服务器级类型信息)、同名符号歧义丢弃、字符串动态派发无边——输出必须标 `unresolved+原因`,CLI --help 与 README 抄 sdsrss 盲区披露表;**evo skill 侧用图结论时必须配 search_code 对拍**(与 gh-research 同判例)
3. **tree-sitter 语言 crate 版本碎片**:六语言各锁 crate.io 最新(0.23-0.25 并存),不追统一版本线;升级时逐语言验证解析回归
4. **跨语言边界只做文件级**:JS import ./x、Python import mod 落文件边,符号级跨语言边不做(先例都不做)——文档披露,不假装
5. **首版全量重扫**:~2s/10k 节点可接受;索引缓存 .claude/codegraph.json 的失效判定用 git 提交时间戳(graph.rs 同判例,fs mtime 会误判);Merkle 增量留 v2
6. **派发器缺位降级**:harness-call graph code 找不到外挂二进制时——warn 一行+指路,exit 0(fail-open;ast-grep relations.rs:430 同形);**evo skill 污点反查回落文档边**(graph deps 仍在)
7. **Windows MSVC**:tree-sitter 全系常态绿(先例三平台发布),但 CI 三平台都要编译两二进制——build job 加 harness-codegraph target
8. **二进制命名与寻址**:`harness-call-codegraph`(连字符区分主二进制);寻址序 PATH → ~/.config/harness-plugins/bin → 仓内 target/debug 与 target/release(hook.sh 解析序同形)
9. **CLI 契约**:子命令 defs/refs/callers/callees/impact/map + index;输出 JSON 行(one fact per line,机器可读);--json 全量开关;版本不匹配时主二进制派发器向后兼容(unknown subcmd 传透不吞)
10. **测试形**:六语言各一个 fixture 仓内目录(codegraph/fixtures/<lang>/),断言 defs/callers 命中已知符号;盲区测试(unresolved 标注在);先红后绿

## 验收形态

- `harness-call graph code impact <符号>` 在本仓对 harness-call 自身出调用闭包(telemetry::start 的 callers 含 main/hookctl 实测锚)
- 缺位降级:PATH 清空时 warn+exit 0
- 六语言 fixture 全绿 + 盲区标注测试绿
