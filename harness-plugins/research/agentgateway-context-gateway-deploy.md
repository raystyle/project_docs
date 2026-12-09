---
title: agentgateway context 网关部署方案(gh+brainmd+gist)
tags: [mcp, agentgateway, gateway, deploy, decision-input]
---

# agentgateway context 网关:部署定稿(2026-12-08,adr run #65)

## 聚合面(用户裁定链)

context 类型三 target 并一网关:gh-mcp(http+Bearer)+ brain-md(http)+ gist(opengist-mcp stdio,连 lan-linux:6157)。**不并**:openobserve(遥测域直连)、servo-fetch/herdr-mcp/actshell(本地 stdio;actshell 尤其不可网关化——窗口可见性是其核心价值,窗口开在网关机则本机看不见,用户已裁定本机直连)。

本机实弹三绿:三 target 45 工具(gh 12/brainmd 26/gist 7)一端点;Bearer/Basic 凭据透传;`gist_list_gists` 真调用回 3 gists;instructions 按 target 拼接聚合。

## 生产部署位:lan-linux

- 二进制 `~/.local/bin/agentgateway`(v1.8.1 linux-amd64,反代道下载,sha256 对拍)
- config `~/.config/agentgateway/config.yaml`:gh target 指同机 `127.0.0.1:8080`(零跨机跳);brainmd 指 `lan-linux2:3000`;gist stdio `npx -y opengist-mcp` env 注入(OPENGIST_URL=127.0.0.1:6157 同机)
- 凭据:env 注入形(`$GH_MCP_BEARER_TOKEN` / `$OPENGIST_TOKEN`),不落 config 明文;值走 settings.env scp(不打印,判例红线);config 0600
- 常驻:用户级 systemd(`loginctl` linger 已开);单元 `~/.config/systemd/user/agentgateway.service`,ExecStart 带 env;SSH 非交互管 systemd 用户总线要 `systemctl --machine=ray@.host --user` 形
- CC 客户端面:mcps 插件 `.mcp.json` 的 gh-mcp/brain-md 两条改指 `http://lan-linux:3900/mcp`(单 server "context-gateway"),工具名从裸名变 `gh_*`/`brainmd_*`/`gist_*` 前缀形——gh-research/brain-md 两 skill 正文引用同步改;herdr-ccoe 仓 .mcp.json 的 opengist/brain-md 两条同改

## 坑清单(实弹+源研)

1. target 认证字段是 `policies.backendAuth.key`(env `$VAR` 引用;location 缺省= Authorization: Bearer),**不是 `headers`**——教程 headers 形是错的,实弹抓出
2. admin(15000)/stats(15020)端口固定——多实例必撞;生产单实例
3. config 路径原生 exe 认盘符形(Windows)/绝对路径(Linux)
4. `prefixMode` 默认加前缀——客户端 skill 里的工具名引用要迁移
5. #4652:停滞目标拖死聚合(tools/list 等 backendRequestTimeout,撞 CC 30s 放弃线)——三 target 全内网健康面,风险低;知悉
6. stdio target 的 `env` 段支持 `$VAR` 透传(实弹:OPENGIST_TOKEN 注入成功)
7. 反代道 curl 下载大文件正常(本机 MSYS curl 直连有 16KB 写断 bug,反代无)

## 客户端连接形(Streamable HTTP)

```bash
SID=$(curl -s -i -X POST http://lan-linux:3900/mcp -H "Content-Type: application/json" -H "Accept: application/json, text/event-stream" -d '<initialize>' | grep -i ^mcp-session-id | awk '{print $2}')
# 后续请求带 Mcp-Session-Id 头;tools/list 一次拿全部 45 工具
```

关联:[[github-reverse-proxy-download-path]](下载道)· [[decision-0024-herdr-file-doc-replace-share-files]](share 分工判例同轮)。

## 客户端切换预案(网关上线后执行)

- `plugins/mcps/.mcp.json`:删 gh-mcp/brain-md 两条,加 `context-gateway: http://lan-linux:3900/mcp` 一条(openobserve/servo-fetch 保持);herdr-ccoe `.mcp.json`:删 opengist/brain-md 两条,加同条
- 工具名迁移(前缀化):gh-research skill 12 处(`search_code`→`gh_search_code` 等)、brain-md skill 26 处(`read_note`→`brainmd_read_note` 等)
- mcp-registry skill 五步加 server 节改写网关管理形;CLAUDE.md 概念速查行同步
- 触发条件:lan-linux 网关 systemd 起服 + 远端三 target 握手验证绿 → 一把切 + 会话重启验收

## 起服三连(二进制下载完成后执行)

```bash
# lan-linux(SSH)
systemctl --machine=ray@.host --user daemon-reload   # SSH 非交互要 --machine 形
systemctl --machine=ray@.host --user enable --now agentgateway
systemctl --machine=ray@.host --user status agentgateway --no-pager | head -8
# 远端握手验证(三 target 45 工具)
SID=$(curl -s -i -X POST http://lan-linux:3900/mcp -H "Content-Type: application/json" -H "Accept: application/json, text/event-stream" -d '{"jsonrpc":"2.0","id":1,"method":"initialize","params":{"protocolVersion":"2025-06-18","capabilities":{},"clientInfo":{"name":"acc","version":"0"}}}' | grep -i ^mcp-session-id | tr -d '\r' | awk '{print $2}')
curl -s -X POST http://lan-linux:3900/mcp -H "Content-Type: application/json" -H "Accept: application/json, text/event-stream" -H "Mcp-Session-Id: $SID" -d '{"jsonrpc":"2.0","method":"notifications/initialized"}' >/dev/null
curl -s -X POST http://lan-linux:3900/mcp -H "Content-Type: application/json" -H "Accept: application/json, text/event-stream" -H "Mcp-Session-Id: $SID" -d '{"jsonrpc":"2.0","id":2,"method":"tools/list"}' | grep -o '"name":"[a-z]*_' | sort | uniq -c
# 期望:gh_ 12 / brainmd_ 26 / gist_ 7
```

注:npx gist target 首次冷启动要拉包(内网 npm 源或缓存);若 gist target 起不来,网关仍起(failOpen 未设时单 target 挂会拖 initialize——坑#5,#4652;必要时先验 gh/brainmd 两 target)。

## 判例:插件版本解析链(pin 机制,2026-12-09)

会话重启读的是 **installed_plugins.json 的 pin**(版本字段),不是 marketplace 克隆 HEAD;`/reload-plugins` 会把克隆新版本装进 cache,但 **pin 更新不稳定**(lan-mac 实测:reload 后 cache 有 0.4.1,pin 仍 0.3.3,重启后掉回直连注册形;t29 同日两次吃到 herdr 0.9.7→0.9.4 摇摆)。

**正形**:克隆 `git pull` → `claude plugin update <插件>@<marketplace>`(逐插件,裸命令报缺参)→ pin 钉死 → 此时清旧 cache 才安全。

附带判例:MCP env 快照——CC 进程 env 在启动时快照,网关 apiKey 上线早于/晚于进程启动决定 ${VAR:-} 是否为空;401 DCR rejected 先查本会话 env 快照时点,再查网关面(分诊判据,t29 定)。
