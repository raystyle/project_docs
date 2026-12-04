# MCP 会话验证(重启后)

2026-12-04 重启会话后 brain-md MCP 工具面加载验证:

- list_notes ✅(5 文件夹 + 笔记清单)
- read_note ✅(revision hash 返回)
- search_notes ✅(全文命中)
- write_note ✅(本笔记即 MCP 写入)

## 乱码事故与修复

首笔记(经 Windows bash 直接 curl MCP)中文字节在写入时即损坏——GBK 终端把 UTF-8 串经
codepage 转换写成 U+FFFD 替换符(文件里 45 处 EF BF BD),不是 brain.md 的问题。
修复:经 MCP 工具(本会话)重写,UTF-8 落盘正常(od 验证 E4/B8/AD 三字节序列)。
判例:非 ASCII 内容经 MCP 走工具通道,不走 Windows bash curl 直发。

相关:[[brainmd-first-note]]([[rustfs-mcp]] / [[ccoe-grant]])
