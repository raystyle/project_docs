# ai-ccoe 日结 2026-12-09(晚段:盘点与 MCP/凭据线)

延续同日白天 RSI 线(黑板 15 面/verifier 改名/瘦身 25%/判例 109-112)。晚段从「让 eve 看看资产」起,走成完整链。

## 完成链(按序)

1. **资产盘点**(t54 七面并行实取):13 机三面零差异/71 服务登记/53 域名 37 HTTPS site/138 外部仓/SOPS 87 键。报告 [[herdr-ccoe/reference/asset-inventory.md]]。
2. **凭据盘点**(t54):四类(服务用户/口令库/密钥/服务 token)+13 机消费矩阵。报告仓内 app/docs/credential-inventory.md(282 行,提交 f2118df)。
3. **⑤面修复**(lan-mac):根因=头形错(裸 b64 vs Basic 派生),非值旧;行为验 200/401 正负控。判例:哈希对拍必须同解码链。
4. **泄露分级判例 #110**:暴露域不看键住哪,看消费者是否出公网(证据三件:容器 netns established/上游 base-url/域名公网解析)。实测 10 组泄露面键全内网域,必轮=0。真外网键(GITHUB_PAT/overcast provider keys)未进泄露面但落部署位明文——入金库缺口。
5. **MCP 域名化**:observe.ts.d3fend.cn(三源确认+带凭据 initialize 双形 200);OPENOBSERVE_URL 已灌;harness-plugins mcps 0.4.4 缺省全域名(grep 100.64.0.4 = 0)。
6. **版本摇摆根治**:根因=会话重启读 pin 不读克隆 HEAD;正形=pull 后必须 claude plugin update 才动 pin。t7g 判例自归档(harness-plugins/research/agentgateway-context-gateway-deploy.md)。
7. **actshell 三机部署**:0.16.1 对齐(GitHub Releases 反代道,sha256 对拍),ENOENT 消,22 shells 注册表零 load_issues。
8. **多机 token 分发**:lan-win 渲染道补投(stdin 管道零回显,content h6 对拍 87066f),探针 200;lan-linux/lan-ubuntu zero-key 收档(构建/部署面,遥测走 mcp2cli)。**五面管道单机模板踩通**。
9. **MCP 7/7 冒烟**(0.4.3 拓扑):context-gateway 聚合(gh/brainmd/gist/rdg)+openobserve(域名)+actshell+servo+herdr 全绿。

## 判例增量(109→112)

- #110 leak/severity_by_exposure_domain(暴露域分级)
- #111 verify/count_shortfall_take_actual(验收计数按实际值收,不凑数)
- #112 http/401_not_handler_proof(catch-all 鉴权下 401 不证 handler;正解:负控先行/能证不能证分开/闭合靠带凭据分化——POST initialize)
- t7g 侧:pin 机制判例+401 分诊判据(自归档)

## 结构性病根(明日序)

age 分发面残缺(4 台空壳 keys.txt+4 台无 key ⇒ 8 台只能走明文 .env)是五机管道第一前置;其余:SSH 单指纹 8 机 9 账号零 restrict/同值复用 4 组/权限越界 4 处/settings.json 644。

## 明日队列

age 补链(lan-linux/lan-ubuntu)→五机 profile 分册(今晚 lan-win 模板复用)→孤儿站点清理批(haoxuan.dthack.io/infisical.ts/ops-ch.ts)→yaml+glossary 镜像重生(surgeon+librarian 复验 13 键+status=生效)→push 批(9 提交 f2118df 起)。

## 台账

t54 librarian 台账 #29-#31;处置原则入 #31:**索引不许说谎 > 措辞统一**(批件与事实冲突按事实落+回报差异)。

关联 [[rsi-loop-first-principles]] [[credential-rotation-discipline]]。
