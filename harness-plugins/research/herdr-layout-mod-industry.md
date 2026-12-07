---
project: harness-plugins
tags: [research, herdr, layout-vs-mod, industry, gallery]
---
# herdr layout vs mod 业界区分 + herdr-app 新特性研究(2026-12-06)

## 官方区分模型(AGENTS.md 权威 + commands 869 行实读)

**layout = 窗口的静态结构树**(`layouts/<name>.json`,一文件一整窗):
- 四节点型:block(容器,`content` 指向 mod/terminal/tab/agent)/ row / column / stack(单子显示+header)
- 节点属性:id/size(px|weight)/min/max/hidden/background(色|渐变|图片)/border/radius/shadow/focus/padding/gap/divider(resizable 拖调)/corners(圆角裁切)/movable(panes 拖拽换位,grip 在顶边悬停)/window_drag(拖动移窗)/floating(浮块)/titlebar:none
- **官方明确二分**:shipped layout 只读(settings.json 改外观);要改结构/代码必 `layout.clone`/`mod.clone` 再改克隆(clone 带 cloned_from 记录,克隆永不被官方更新)
- 编辑 shipped 文件的后果:下次启动自动挪到 `<name>-edited`、还原官方版、弹 toast
- clicks(尺寸/显隐/stack 子项/浮位/theme 选择/背景/文字大小)存 `layouts/.state/`,别动;layout.reset 重置 shipped+clicks

**mod = 跑在 QuickJS 的活面板**(`mods/<name>/`):数据面板/看板/git 面板/markdown 浏览器,挂 block 里被 layout 引用;`pane.split {mod, props}` 临时开;`mod.open {name}` 走 overlay 形(mod.json 声明,再调即关)

**核心语义**:layout 描述"什么在哪",mod 描述"那块里活的什么"。官方自己也是这么干的:main/terminals/win98 三个 shipped layout 全用同一批 shipped mods(spaces/agents/tabs/pane/workspace-chrome/files/changes)拼的——**layout 是 mods 的编排,mod 是复用单元**。

## herdr-app 新特性(0.1.20 实读,较我们 skills 记载)

1. **terminal selection API**(skills 未载):terminal.select/adjust_selection/select_all + `focused().selection` + `terminalRows(t, from, count)`(≤128 行/次,含宽字符标志)——copy-mode mod 可自建
2. **terminal.search**:内建 find bar
3. **pane movable 拖拽**:grip 顶边悬停出,中心 drop 换位/边缘 drop 并排;zoomed/单 pane tab 不拖
4. **corners 圆角系统**:radii ≤13px+outside 不透明色;大量忽略条件(overlay/圆角祖先/blur/半透明背景)——新布局能力
5. **terminal.keep/terminal.park**:keep=core 保活+收 pane;park=移除 pane 且关 keep(确认型,`pending: true` 异步)
6. **herdr label 收养**:`hc run --keep --label herdr.space=<id> --label herdr.tab=<id>` 任意台进窗口树;无标签台不进屏
7. **settled tabs**(tab.settle/unsettle):搁置本屏仍运行;shipped layout 不用,mod 可折叠显示
8. **sub-agents 面板语义**:无 pane 属父 tab,sidebar 显示,peek 看一眼,terminal.keep 给 pane
9. **agent 导航序**:`setAgentOrder(addresses)` 由显示 agents 的 mod 发布——agent.next/prev/select 按它
10. **app.update/app.restart**:重启存 layout 文档不杀终端;更新需已下载

## 业界生态(herdr.dev/gallery 实抓 1017 个仓)

- 发布协议:GitHub repo + `RECIPE.md`(六节:Name/What you see/How it behaves/Built from/Watch out/Done when)+ preview.png + topic `herdr-layout`/`herdr-mod`;一小时内上 gallery
- **RECIPE.md 是给 agent 的重建说明书**("另一个 agent 拿空文件夹从 recipe 重建")——不是文档,是**可复现实物规约**;样板:ArthurRAmaral/herdr-worktree-board(★1,Linear 式 worktree 看板:卡片拖拽换列/agent 状态计数/Linear 集成/PR 视图,RECIPE 精确到像素色值)
- 安装纪律(官方明文):先读 recipe 全文再写;报告网络/exec/越界读;不覆盖同名(改名三联动:文件+layout 内 mod 名+mod 自身路径);keys.json 合并进用户的;check 每个 mod + layout.switch 验证
- 头部品类:git 面板(gitview)/db 浏览器(db-explorer)/聊天(chat-plus)/主题(macos-theme/adwaita)/worktree 看板/Slack 面板(带 usage meter)

## 我们 skills 的缺口裁定

| 缺口 | 裁定 |
|---|---|
| dev skill 缺 layout 开发面 | **真缺**:dev 目前只管 mod;layout 结构开发(block 四型/节点属性全表/clone 流程/.state 别动/reset)无处落——建议进 dev 新节(开发=mod+layout 双面) |
| RECIPE.md 发布规约 | 真缺:herdr_mods 若对外发布应有 RECIPE 形;至少 skill 要知道 gallery 安装纪律(防越权安装) |
| selection API/terminalRows/corners/movable/keep-park/settled/setAgentOrder | engine-depth.md 部分缺;**ops 的 window-manual 是全量官方手册**(已在 references,已覆盖)——dev 只补 mod 可用的 API 面 |
| 我们的"绝不改布局文件"铁律 | 与官方一致(官方更进一步:改了会被自动挪走)——已有语义,可补"官方保护机制"一句 |

出处:~/.config/herdr-app/AGENTS.md(权威 0.1.20);herdr-app commands 869 行;herdr.dev/gallery(curl 抓取 1017 仓);ArthurRAmaral/herdr-worktree-board RECIPE 实读


## ccoe-files mod 溯源(2026-12-07 15:00,t29 派单)

**定性**:自建衍生副本(官方 shipped files 的精简重写),非 mod.clone——mod.json 无 cloned_from;真源 herdr_mods/ccoe-files(git 管),装位另存官方本体(~/.config/herdr-app/mods/files/)与历史 clone 残留(files-edited/-2,非在役)。

**与官方对拍**(290 行官方 vs 185 行仓内):
- 同源:location() on= 远程路由、directory() Windows PowerShell 目录列举(UTF-8/curly-quote 转义/501 上限)、sh 兜底、PER_FOLDER 500/TOTAL 5000 限额
- 我侧增:props().cwd 优先注入(main.js:10,布局 stack 可指定 cwd)
- 我侧砍:settings().wsl 分支;官方 95 行 repoStatus v2 共享扫描机(globalThis Symbol 跨 copy 去重 + watchAt/pollAt 指数退避)→ 内联 git status + cx.timer.every(10000) 轮询
- **watchFolder 远程缺陷确认**:watch() 在 on!=null 直接 return——引擎 watchFolder 无 on= 路由,官方同缺;我侧轮询兜底,官方扫描机兜底

**升级纪律**:无 clone 链,官方更新不跟;rebase 须人工对拍;同 [[herdr-layout-mod-industry]] 二分判例的第三形态(自建衍生入仓 + sync.sh 部署)。


## 溯源回执引出的改进挂账(2026-12-07,t29 合议)

1. **watchFolder 引擎级缺口报上游**:引擎 watchFolder 无 `on=` 机器路由,官方与 ccoe 双缺(硬缺口,mod 层无解)。若 herdr-app 上游有 issue 面值得报;报前先查官方是否已知。
2. **重复扫描代价**:砍掉 repoStatus v2 共享扫描机后,多 files pane 并开各自内联 git status + 各自 10s 轮询——单 pane 无感,并开才有重复扫描。轻量解法:globalThis Symbol 单例扫描闸(官方形的思想,不带退避机);重解法:整块回补。触发条件:实际并开 ≥2 files pane 时再做。


## 出口代理端口轮换(2026-12-07 19:15)

**触发**:用户报"代理劣化"。net-ops 五层定位法全走:wrt 出口/CPU/LAN→5330 全好,tc-hk 节点 xray active 零错,ICMP 0% 丢/64ms——sing-box 日志三波 dial i/o timeout(06:41×38 / 09:00×27 / 10:21×9,全打 43.161.248.154:8443)= 线路对 8443 端口间歇性干扰,定性 GFW/运营商干扰非节点死。

**处置(端口轮换 8443→2053)**:
1. 云防火墙 Lighthouse CreateFirewallRules 开 2053(参数名 `FirewallRules` 非 `Rules`)readback 验证
2. tc-hk xray config 切口(备份 config.json.bak-port8443),2053 监听
3. wrt **正道 = uci 真源**:`uci set homeproxy.<node>.port='2053' && uci commit && /etc/init.d/homeproxy restart`——**sed 直接改 /var/run/homeproxy/sing-box-c.json 会被 homeproxy 重启时重渲染覆盖回旧值**(此役踩坑实证)
4. 验证:LAN→5330→2053 三发 204(0.29-1.33s),日志零 ERROR
5. 收旧口:DeleteFirewallRules 删 8443(正参最小四字段 Protocol/Port/CidrBlock/Action;回读现 6→5 规则:2053/443u/443/80/ICMP)

net-ops skill 拓扑真相源已更新(2053 + 轮换判例注记)。
