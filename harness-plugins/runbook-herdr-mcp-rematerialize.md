---
title: herdr-mcp 启动失败根因与修复 + 三 MCP 会话连修记录(2026-12-07)
tags: [runbook, mcp, herdr-mcp, gh-mcp, openobserve-mcp, harness-plugins]
---

# herdr-mcp 连接失败根因修复(2026-12-07)

## 症状

本会话 SessionStart:herdr-mcp "Skipping connection (recent failure cached, retries in 15 min)"——服务起不来,连接失败被 CC 缓存,会话内 hc 操作被迫降级 CLI 域(触发裸 hc 的 PostToolUse hook 提示,合规豁免依据 = 此役)。

## 根因链

1. herdr-mcp 入口 `~/.config/harness-plugins/bin/herdr-mcp.sh` → pin 0.9.4 插件 `tools/herdr_mcp.rs`
2. 该脚本调 `harness_call::telemetry::start_child`(child-span API,`herdr_mcp.rs:729/738`)
3. 物化库 `~/.config/harness-plugins/lib/harness-call` 停在 **0.7.4**(只有 `start`),上游 main/0.8.4 才有 `start_child`
4. rust-script 现场编译 → E0425 cannot find function → MCP 服务进程起不来 → 连接失败缓存

**定性**:harness-plugins 仓版本漂移 bug——插件(tools 脚本)超前于物化库(setup 部署面)。CC 端插件自动升 0.9.4,但本机 setup 脚本没有跟着重跑,物化库滞留 0.7.4。

## 修法(标准道)

`bash ~/.claude/plugins/cache/harness-plugins/config/0.8.2/scripts/setup-harness-call.sh` 重物化:

- 物化库 0.7.4 → **0.8.4**(带 start_child),源 = marketplace 克隆 `crates/harness-call`
- 附带:hc-gc 清孤儿产物 4 个 + 孤儿工程 6 个;probe 预热
- 验证:stdio 握手 initialize 200,`serverInfo: herdr-mcp 0.2.0`
- CC 客户端 15 分钟重试窗后自动重连,恢复 MCP 面(schema 补全 + OpenObserve 遥测 span)

## 判例

- **物化库是唯一漂移面**:插件自动升级(CC 管),物化库手动升级(setup 管)——**插件大版本更新后须重跑 setup-harness-call.sh**,否则 tools/*.rs 新 API 对旧库编译炸
- 三 MCP 会话连修对照:gh-mcp(客户端 env 缺 token,settings.json 补)/ herdr-mcp(服务端版本漂移,重物化)/ openobserve-mcp(待修,5080 容器凭据)——401/连接失败先分**服务死 vs 客户端配置缺 vs 版本漂移**,三种病三种药
- smoke 形:printf initialize 握手 + `timeout` 起服务是标准自证(rust-script 编译错误会直接打到 stderr)

## 挂账

- 修复已同步 harness-plugins 工位(t7g)报 issue 形;后续应防再发:setup 触发条件可以是"检测到 tools/*.rs 引用符号在物化库缺失"(编译探针),或插件 setup 钩子在升级时自动重跑

## 防再发已落地(harness-plugins 86ca7c7,herdr 0.9.5)

t29 建议两条(编译探针 / launcher 版本守卫)裁定取 **launcher 版本守卫**——升级后 CC 第一个执行点就是 MCP launch,守卫放这里是拦截窗口,无需等待人工跑探针。落位 `plugins/herdr/scripts/herdr-mcp.sh` 发射前 `heal_materialized_lib`:

- marketplace 克隆(插件的下载源必然 ≥ pin)在而物化位滞旧 → 就地重拷两 crate + touch tools/*.rs(强制失效链同 setup,坑 #122)+ registry lib_version 戳同步
- **directional 只升不降**:开发机物化超前克隆的窗口不回写
- 修不了不阻发射(fail-open):让 rust-script 报原始编译错,诊断面保真
- HERDR_MCP_LIB 显式覆盖 = 开发者自管,不碰
- 新坑实弹:registry 戳 jq 写链,MSYS 形路径**作参数**传原生 Windows jq 不转换报错且被 2>/dev/null 吞——stdin/stdout 重定向形三平台安全(deploy-scripts.md 判例的又一面)

实弹验证:本机当时正处漂移态(克隆 0.8.4 vs 物化 0.8.3,即本判例的复现态)→ 注入回退 0.8.3 → 自愈 0.8.3→0.8.4 → 戳同步 → 自检 initialize ✓ tools=12 skills=2。

**残留边界(不覆盖)**:marketplace 克隆自身滞后(用户久不重开 CC,CC 拉取新插件但 marketplace clone 未刷新)的场景守卫无能为力——源都不在,自愈无从对照。该面归 setup 重跑纪律(判例第一条:插件大版本更新后重跑 setup-harness-call.sh)。
