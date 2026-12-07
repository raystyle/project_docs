# OpenCTI 学习研究(vuln-db-server /evo:adr,2026-12-07)

**status**: accepted
**研究仓**: https://github.com/opencti-platform/opencti(Filigran STIX 2.1 威胁情报平台头部:Node/TS graphql+React/Relay+Python worker,ES+RabbitMQ+Redis,6.x 活跃)
**形态对照**: 亿级知识图谱 vs 本仓 1 万行级记录库——吸收**形态与纪律**不吸收堆栈。

## 六面要点

- **数据模型**:STIX 类型层级(core/domain/observable/relationship/sighting);UUIDv5 确定性 ID(类型+身份键);属性注册表声明式;历史=jsonpatch 差分(fast-json-patch)非全量快照
- **connector 生态**:独立进程消费队列;bundle base64 投队列;每次运行建 work 实体跟踪
- **任务编排**:backgroundTask 实体(893 行 taskManager)分布式锁竞选+游标续跑+expected 计数+批 500;~30 推理规则也是任务制
- **UI/前端**:React+Relay+codegen;i18n locale JSON;**AGENTS.md 设计系统优先铁律+两个 CI 机器门**(check-mui-regression/check-fds-conformity)——组件库有则强制用,缺口记 LIBRARY-FEEDBACK.md;GENERATED 头禁手改、改源头再生成
- **测试/CI**:按阶段编号分片(01-unit/02-dataInjection/03-integration/10-streams/20-rules/30-httpTaxii)+每片独立 vitest config
- **演进**:任务 API→worker 迁移留三处兼容债;STIX 2.0 大导出 13 chunk 逐类型+issue 跟余项

## 对本仓可吸收(优先级)

1. **高·生成物铁律+机器门**:GENERATED 头禁手改+CI 门——与 ts-rs bindings(RuleRowDto)/`vuln-db schema` 产物完全同构;照抄其形:铁律一句+机器门清单进 rules 而非散文
2. **高·测试分片**:01-unit/…/20-rules 编号+独立 config——本仓 16 文件平铺 324 测 4.5 分钟,分片后 CI 可单跑 unit 片秒级反馈
3. 中·backgroundTask 实体制——接 Temporal 时(ADR-012 既定)的现成参照形
4. 中·jsonpatch 差分历史——rule_history 均值 2 版内全量快照更简;10M 级演进项记档
5. 低·i18n/分布式锁/UUIDv5(单语单进程,身份键已等价)

## 避坑

1. **续跑扫描按不可变字段排序**(updated_at 重列已更新元素死循环)——分块 resign_all/重扫按 id/created_at
2. 执行模型迁移留债——Temporal 推迟被其痛苦佐证为对
3. hang 不死也不红(#7381)——healthcheck 之外遥测观测线必需(佐证 ADR-013+tlm 线)
4. 大改造 chunk 化+issue 跟余项——与 B1/B2/B3 批次纪律同构
5. 仓根 CLAUDE.md 一行 import AGENTS.md 形——本仓"无 CLAUDE.md 导航在 README"裁定的未来对照项
