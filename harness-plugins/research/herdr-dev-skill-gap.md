---
project: harness-plugins
tags: [research, herdr, dev-skill, gap-analysis]
---
# herdr dev skill 补齐研究(2026-12-06)

用户令:研究 herdr dev 补齐,参考官方仓库 + 本地 herdr-ccoe。

## 三源对照

| 源 | 资产 | 深度 |
|---|---|---|
| 我们 dev skill | SKILL.md 109 行(四铁律/命名/数据层标准形/视图要点/调试闭环/挂载模型/配套脚本/排障) | 结构完整但引擎面浅 |
| ccoe 仓 | herdr-mod skill 66 行 + references/engine.md 297 行 + cases.md 41 行 + rules/herdr-app-ops 25 行 + rules/herdr-mods-views 24 行 + herdr_mods/VIEWS-GUIDE 79 行 + 8 个服役 mod | 实战最深,判例密集 |
| 官方 raystyle/herdr-app | repo 只有 README/AGENTS.md/src(手册靠 `herdr-app --skill` 运行时输出,已在 ops references) | 类型真源在 ~/.config/herdr-app/gpui-kit.d.ts(813KB,运行时分发表自动生成)+ herdr.d.ts |

## 我们 dev 缺的(ccoe 有、我们没有)

1. **引擎事实面(QuickJS/gpui-kit)**:`?.`/`??`/尾逗号支持、`.child()` 只吃一个(数组须 `.children()`)、无 line/canvas/border_l_color(连线用细 div)、色值白名单(theme/#rgb/#rrggbb/#rrggbbaa,`transparent` 不认)、writeTextFile CAS 配对、鼠标三事件+local_position/position/bounds 判空+stop_propagation
2. **渲染正形**:单树返回/busy 门+cx.spawn+finally notify/cx.timer.every 轮询/布局三段式(顶栏 flex_none+左栏固定宽+主区 flex_1+min_w(0)+overflow_y_scrollbar)/不跨回调持有 cx/原生动画优先
3. **check 的盲区语义**:只验无数据首帧——删代码块后必须 grep `this.<方法>` 悬空调用;数据路径炸点靠窗口浮层+status errors(node --check 与 check 双绿仍可能数据路径炸)
4. **exec 细节**:默认 30s 超时(上限 600s 显式传)、**无 env 选项**(传了被静默忽略——配置走 mcp2cli 显式配置名或 CLI 参数)、看门狗模式(busy+lastStart 防轮询悬死)
5. **自由拖拽完整手法**:drag 状态机四步+on_hover(false) 同 key 才清(防跨画布误杀)+稀疏网格 order
6. **主题色表**:atom-one-dark 全键(canvas/chrome/popover/raised/accent/working/blocked…;background 与 popover 同明度,画布必须用 canvas 键)
7. **判例集**:tracking 字距 API 不存在/check 假绿 row() 误删/transparent 两犯/跨机 base64 中转/msys kill 看不见 native pid 等 8+
8. **面板操作纪律**(部分在 ops):pane.split 锚定全流程(hc ls→hc get 取 labels→pane.split --pane <聚焦id> --mod <名>)、禁关空间最后 pane、split 后重读 view.json 校验
9. **types 探针纪律**:新样式/API 先 `grep -n "<method>(" gpui-kit.d.ts` 再写——d.ts 是运行时从真实分发表生成的,类型编译过=运行时存在

## 补齐裁定

- **正文补引擎事实+渲染正形+check 盲区+exec 细节**(压缩为紧凑节,~40 行):这些是"不写就踩"的机械事实,该在正文
- **拖拽完整手法+主题色表+判例集外移 references/**:engine-depth.md(引擎深手册)+ cases.md(判例)——SKILL 正文引用
- **面板操作纪律不重复**:ops skill 已管窗口操作;dev 只留"挂载=split 新 pane 可关"一句指路
- **types 探针纪律进正文**:一行(grep d.ts 先于写)
- 官方仓库无额外可抄(手册运行时输出已收录 ops references;ccoe 是深源)

## 出处

ccoe: D:/repos/herdr-ccoe/.claude/skills/herdr-mod/(含 references/engine.md、cases.md)、.claude/rules/herdr-app-ops.md、herdr_mods/VIEWS-GUIDE.md;类型真源 ~/.config/herdr-app/gpui-kit.d.ts + herdr.d.ts


## 实弹验证补记(2026-12-06,强化 gh-research graph 面时)

- **depth=1 鸟瞰问句的 Start 解析陷阱**:"what are the main subsystems" 会被解析成从 `main()` 函数起的 BFS(词面命中 main),返回的是 main.rs 的调用面而非子系统图——**鸟瞰问句要带模块词**("what modules exist and what does each do")或直接问具名子系统;实测 konippi/servo-fetch:词面 Start=[main()] 9 节点,换成具名符号问句 Start=[目标符号] 才准
- **截断提示是精确数字**:实测 2500 budget 截断 501 节点,回复自带"raise to 12971 to get all 501"——照数字加即可,不用试探
- **交互问句实测形**:"how does the MCP server tool dispatch connect to the browser engine fetch" 一次抓到三跳链:dispatch.rs session_fetch() → bridge.rs EngineTx/EngineMsg(WakeFlag 队列)→ servo_thread/build_servo(浏览器线程)——问句里多放几个具名词(文件名/类型名),Start 集合就按它们锚定,命中率远高于纯概念词
