---
name: research-reader-rs-cli-contract
description: reader_rs CLI 命令面与输出契约：命令树、--llms 自省、JSON 包膜、退出码语义、分页 filter 与 MCP 启示（第 2/7 篇）
project: rdg-mcp
status: done
tags: [research, reader_rs, cli, json, contract]
---

# reader_rs CLI 与输出契约（第 2/7 篇）

> 源：src/lib.rs、src/introspect.rs、src/output.rs。上级：[[research-reader-rs-overview]]。

## 命令树

五个文档子命令 + 两个管理组 + 一个发现旗标：

| 命令 | 语义 | 退出码 |
| --- | --- | --- |
| search 文件或目录 关键词 | 字面/正则/忽略大小写搜，-C N 上下文 | 命中 0 / 无命中 1 / 出错 2 |
| extract 文件 | 按页/节读，--offset/--limit 分页 | 成功 0 / 出错 2 |
| query 文件 mq表达式 | jq 风格结构化提取（mq-lang） | 命中 0 / 无命中 1 / 出错 2 |
| figures 文件 | 图片本体导出 + 元数据对齐 | 有图 0 / 无图 1 / 出错 2 |
| export 文件 | 文本+图片+manifest 落一个目录 | 成功 0 / 出错 2 |
| self update [--force] | 自升级 | 0 / 出错 2 |
| ocr init / doctor / switch | 模型管理三件套 | 见 OCR 篇 |
| --llms [--json] | agent 说明书（发现接口） | 0 |

通用旗标（多命令共享）：--format text/json、--filter 点路径（仅 json）、
--pages 1-3,5（页/节范围，1 起）、--ocr / --offline（offline 须与 ocr 同用否则报错）。

裸 reader（无子命令无旗标）：输出全貌帮助走 stdout、退出 0——无参是导航事件非错误。
--pages 与 --ocr 不适用于目录搜索，query 不支持目录（错误信息里带指路 CTA）。

## text 行式契约

- search 命中行：单元:行号:文本；上下文行：单元-行号-文本
- 目录批量命中行加路径前缀：路径:单元:行号:文本
- extract 节头：== page N == / == section N == / == part N ==
- figures 行式：figure: kind | 锚 | 图题或- | 落盘路径 | 字节数B
- OCR 管理行：ocr_init: / ocr_doctor: / ocr_switch: 前缀，ASCII token 前置

## JSON 包膜（output.rs）

成功 {"ok":true,"data":...,"meta":{"command":...,"duration_ms":...}}；
失败 {"ok":false,"error":"...","meta":{...}}。

- compact 单行 UTF-8 原样输出（不转 \uXXXX），token 经济
- 顶层包膜字段序 ok/data/meta 是 typed 声明序；data 内键为字母序
- 失败时 stdout 出包膜，stderr 仍出人读行，退出码不变
- ok 表执行成败，与命中有无分轨：无命中是 ok:true + 空 hits，退出码仍 1

## 各命令 data 树

| 命令 | data |
| --- | --- |
| search | hits[]（unit/line/text/before[]/after[]）+ needs_ocr_units[] |
| search 目录 | hits[]（多 file 字段）+ files.scanned / files.skipped |
| extract | units[]（kind/no/needs_ocr/lines[]） |
| query | results[] + count |
| figures | figures[]（kind/anchor/caption/context[]/file/bytes/format）+ count |

## 分页与 filter

- --offset N（0 起，两形态同用）+ --limit M；JSON 形态有剩余时 meta 附
  next_offset 与 cta（下一条可直接执行的完整命令字符串）
- --filter 点路径裁剪 data（包膜保留）：键访问链（a.b）、数组映射（hits[].text）、
  下标（units[0].lines）
- filter 实现在 output::filter_value：首个 [] 切分后对数组逐项递归；
  非法路径报错退出 2，不静默

## --llms 自省（introspect.rs）

设计依据 S002 + REQ-057 三面统一：

- 命令表自活 clap 命令树渲染（深度优先收叶子，跳过 help 子命令），零手维护双份；
  curated 段只承载 clap 不知道的语义（退出码、行式契约、env）
- --llms 出 markdown 紧凑手册（子命令表 + 通用旗标 + 常用例 + 契约节，
  总长目标至多 120 行）；--llms --json 出机器形态
  （name/version/description/globalFlags/commands 叶数组，对齐族标准）
- 漂移守卫：tests/cli.rs 集成测试断言 clap 命令树旗标全覆盖 --llms 输出
- --json 仅与 --llms 同用，单挂报错退出 2（命令级 JSON 走 --format json）

## 帮助面模板

--help 与解析错误走已套「路径@版本」头行模板的同一棵树（lib.rs 的 command_tree()
递归注入，根 reader@版本、子命令带父路径如 reader self update@版本），与 --version、
--llms 三面同源，版本编译期自 Cargo.toml 注入禁手写。

## 对 rdg-mcp 的启示

- --llms --json 的机器形态可直接当 MCP 工具清单的生成源
- --filter + --offset/--limit + cta 组合是 token 经济三件套，MCP 工具参数可原样投影
- 退出码 0/1/2 与 ok 包膜分轨（无命中不是错误）——MCP 工具结果应保留这个区分，
  不要把「无命中」抛成异常
- needs_ocr 信息走 stderr/needs_ocr_units[]，MCP 面应把它带进结构化结果
- 错误信息自带「下一步」CTA（如指路 --ocr、指路 issues 开单）——MCP 工具错误
  描述可继承此风格
