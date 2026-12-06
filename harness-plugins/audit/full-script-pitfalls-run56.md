---
project: harness-plugins
tags: [pitfalls, full-script-migration, run-56]
---
# 全量脚本化落地坑清单(run #56 pitfalls)

来源:decision-0021 + rust-script 缓存深研(#122/#162/#125)+ vulnforge 判例 + 本机实测。

1. **#122 stale 引擎坑(最高危)**:path 依赖源码变化不触发失效(PR #162 未合并)——物化库升级后脚本照跑旧引擎,且无任何报错。修法双保险:派发壳检测物化库版本戳 ≠ registry 戳时主动失效(touch 物化脚本副本强制过门);#162 逻辑(信 cargo)做第二道
2. **移动即孤儿**:路径即 id——物化脚本必须**固定位**(~/.config/harness-plugins/tools/<name>.rs),绝不移动;项目脚本(.claude/scripts/)声明"移动会留孤儿产物,GC 兜底清"
3. **注册表先于脚本**:registry.json {name, path(固定位), 物化库版本戳, last_marked}——物化安装的原子序:写物化库源码 → 写脚本 → 写注册表;中断时 GC 按注册表收敛(半装态=未注册=清扫)
4. **GC 触发点**:setup 末尾 + 升级后;不挂每次运行(rust-script 每跑 walk 反判例)。清扫幂等:标记 → 删未标 → build/ 不动
5. **预热预算**:新机首装预热 = 冷编译分钟级 ×N 脚本;setup 要打进度行且**预热失败不阻门**(降级为"首用时编译",warn 提示)
6. **派发壳兼容面**:旧命令面(harness-call hook/lint/graph/…与 hook.sh/render.sh 寻址)零破坏——壳先找物化脚本+rust-script,找不到回落旧二进制(PATH > ~/.config/bin > scripts/bin);三源回退链保 CI 与无 Rust 机器(pve)
7. **statusline stdin 契约**:渲染吃 CC 传 JSON——rust-script 脚本同样能读 stdin(测试验证);但 CC 对 statusline 超时敏感,壳层加缺位即回落(旧二进制在位时首选旧道,warm 检测另轮做)
8. **hook 热路径 34ms 判例**:实测 warm spawn 34ms 但那是常驻缓存;**hook.sh 壳加 cache 探测**(物化脚本产物存在即走脚本道,否则走二进制道)——渐进切换不赌
9. **遥测零变化**:脚本 main 照发 OTLP(span 属性带 script 名);但派发壳不要再包一层 span(双计)
10. **版本协调**:物化库大版本变更会破脚本 pub API——升级流程含"grep 物化脚本调用点"步骤(同 evo-governance 引擎面收紧判例)

## 验收形态

- 物化安装后 `harness-call` 兼容入口跑 lint/graph 各一遍出正确结果(与旧二进制输出对拍一致)
- registry.json 存在且 GC 清扫后孤儿产物数=0(预置假孤儿验证)
- 物化库改一行源码 → 派发壳版本戳失效 → 下次运行重编译(新逻辑生效,证明非 stale)
- hook.sh 壳:物化道断(rust-script 移走)自动回落二进制道,fail-open 不变
