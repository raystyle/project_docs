# herdr 空间操作开发方法(实测配方,2026-12-09 ccoe-agent 实战固化)

> 场景:在新目录开发新 agent 项目,需要「lan-win GUI 可见的工作区窗口 + 主窗格直跑 eve TUI」——与 eve-ccoe 空间同形。零子窗口。

## 配方四步(全部实测)

### 1. 建空间(绑开发机)
```bash
ssh 100.64.0.3 "pwsh -NoProfile -Command \"\$exe = Join-Path \$env:LOCALAPPDATA 'Programs\\herdr-app\\herdr-app.exe'; & \$exe do space.new --name <项目名> --machine lan-mac --folder /Users/ray/repos/<路径>\""
```
- 必须走 **ssh → GUI 主机 → pwsh → herdr-app**(Join-Path 写法);hc exec 通道建的 space GUI 不见(双 core 世界)
- `--machine lan-mac` = 远程空间,整树(侧栏+tab)落 lan-mac,但窗口显示在 lan-win GUI
- 验证:`herdr-app ls` 里 space 出现且 machine/folder 正确;space.new 自带 1 个 tab(默认 shell 主窗格)

### 2. 找主窗格台
```bash
ssh ... herdr-app ls → spaces[].tabs[].terminals[].terminal
```
自带 tab 的主窗格台地址形如 `lan-mac/t5b`(本机可裸用 t5b)。

### 3. 主窗格启动 eve TUI(不开子窗口)
```bash
# 先清口(若别处已起过 dev):lsof -tiTCP:2000 -sTCP:LISTEN | xargs kill
hc keys t5b n p m space r u n space d e v enter   # 逐键打 npm run dev
sleep 6 && hc read --lines 12 t5b                   # 屏面验:☰eve vX · <项目名> · Run /help
```
- **hc keys 正形**:位置参数逐键(`hc keys t5b n p m space ... enter`),**不是** `--terminal`/`--keys` 标志(会 usage error)
- 长驻程序必须打在主窗格 shell 里(子窗口禁令)——**不要** `hc run --bg --parent <自己台>`:那样台挂在自己名下不进空间窗格,且 die_with_parent 会连坐

### 4. 状态可见性(与 eve-ccoe 同)
- hc ls 里主窗格台会带 labels(space/tab/where),turn 计数随交互推进
- GUI agents 树只渲染主窗格台:agent 跑在 tab 主窗格里,窗口树自然有行

## 坑清单(本轮实测吃过的)

| 坑 | 正形 |
|---| --- |
| `hc keys --terminal X --keys '...'` | 位置参数形:`hc keys <台> k e y s ...` |
| hc run 起 dev 挂自己名下+die_with_parent 连坐 | 主窗格 shell 逐键打,或 nohup 后 kill 孤儿 |
| 端口占用(别处 nohup 的 dev 还在) | 启动前 `lsof -tiTCP:<口> -sTCP:LISTEN \| xargs kill` |
| pwsh 吃引号参数 | space.new 的 --folder 裸 Unix 路径本次可用;不行时去 --folder 用 hc run --cwd 补 |
| herdr-app 直接 `& "路径\exe"` 转义失败 | 必须 Join-Path 形 |

关联:[[herdr-ops-channel-discipline 相关记忆]] · ccoe-agent 仓 AGENTS.md(结构约定节)。
