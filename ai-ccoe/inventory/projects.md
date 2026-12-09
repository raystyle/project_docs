# 项目与仓登记(内部 + 外部 138 仓)

> 解耦自 asset-inventory §4 + 会话实况。机器/服务见 [[ai-ccoe/inventory/machines]] / [[ai-ccoe/inventory/services]]。

## 内部项目(本地)
| 项目 | 位置 | 状态 |
| --- | --- | --- |
| **eve-ccoe**(app+ccoe_cli) | ~/repos/ai-ccoe/eve-ccoe | 唯一真仓;9 提交未 push;**无 git remote**(push 无落点,owner 待定) |
| ai-ccoe(容器) | ~/repos/ai-ccoe | 纯容器(CLAUDE.md 声明) |
| harness-plugins(marketplace 克隆) | ~/.claude/plugins/marketplaces/harness-plugins | HEAD 0054fa0;pin:mcps 0.4.4/herdr 0.9.8/config 0.8.5/dev 0.14.5/context 0.4.21/evo 0.5.9/share 0.1.9 |
| D:\repos\herdr-ccoe 系(lan-win) | t7f/t7g/t7h/t7q/t7v/t7y/t80/t81 八工作台 | gh-mcp/vuln-db-server/pve-mcp/rdg-mcp/actshell/herdr-gui/quake-mcp 仓群 |
| actshell | ~/repos(本地 clone 对得上远端) | 0.16.1+2ad952 三机已部署 |

## 外部仓(GitHub raystyle,组织 0)
**138 仓**:OWN 91/FORK 47;public 92/private 46;archived 4(ai-cloud/pi-rs/pi-rs-profiles/oh-my-winclaude)。
活跃度:≤7d 18 · 8-30d 15 · 31-90d 48 · 91-180d 33 · >180d 24(其中 20 fork)。

## 库表(数据资产)
nsm: dns 29.1万行 / flows 714.2万行(collector 登记矛盾:写「待建」实际在收)· ops: metrics_host 7377万行。
rustfs 11 桶全非 public ≈7.6GB(rdg-mcp-data 7.16GB 最大)· garage 5 桶 ≈1GB。
磁盘:pi-server / 76%(全队最高)· lan-linux 43% · 其余 ≤40%。

## MCP 工具面分布(会话内可用)
context-gateway 聚合 66 工具(gh/brainmd/gist/rdg)· openobserve-mcp 直连 · herdr-mcp(stdio)· servo-fetch(stdio)· actshell(stdio,22 shells)。
