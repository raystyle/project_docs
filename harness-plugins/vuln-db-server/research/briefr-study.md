# briefr 学习研究(vuln-db-server /evo:adr,2026-12-07)

**status**: accepted
**研究仓**: https://github.com/Soldier0x0/briefr(FastAPI+React 19+Postgres/pgvector 的 SOC CVE 分诊工作台;AI agent 协作开发样本仓:AGENTS.md+.cursor+.claude+Cursor 署名提交)
**形态对照**: 与本仓同域互补——briefr 是"消费/分诊面"(feed 聚合→本地库→分析师 UI),本仓是"生产/账本面"(签名链/双语言对拍/ETL)。

## 核心设计要点

- **可解释评分分面**(backend/scoring/):Threat/Environment/OP 查表 P1-P4 + SSVC 并列;每档配 `_RATIONALE` 人类可读理由(priority.py),拒绝黑盒分;权重显式常量(risk.py v1.1b 六分量含 Momentum 0.05)
- 调度与限流分离(外源同步全在 scheduler;NVD 503 冷却不硬刷)
- 降级韧性(SQLite 开发回退;embeddings 不可用→启发式;db 损坏→backup 自动恢复)
- agent 协作纪律(AGENTS.md 读序 1 CONTRIBUTOR_RULES danger zones→2 PRODUCT_STATUS→3 ONBOARDING;UI 必读 design-system;合并门 verify-local.sh)

## 对本仓可吸收(优先级)

1. **高·评分理由机制**:risk 0-100 加权分(data/risk-weights.json)加"每档一条人类可读理由"——五情报面天然适合
2. **高·AGENTS.md 形**:读序+danger zones+merge gate 一行三件套——本仓 CLAUDE.md 缺位判例的对照候选
3. 中·MCP UI 消费面组织(.mcp.json 仓根一等配置)
4. 中·情报源 license 纪律(每源一 issue 定边界,确认后才写代码)——bronze 预置数据适用
5. 中·数据快照 allowlist(公开分发前按源裁切)

## 坑(转译锚)

- 双后端行访问不对称(aiosqlite 位置取值 vs Postgres dict→KeyError)——双语言对拍同理:SQL 形态差异测试锁
- 无限滚动+排序重写回归回滚——SearchPage 若加无限滚动须带 e2e 锚
- 生产构建必须 npm ci(npm install 改 lock)
- 迁移后方言残留扫全文
- **UI 诚实性(#915)**:数据未多源前隐藏/降级功能不假装有——直接吸收为 frontend-ui 规则行
