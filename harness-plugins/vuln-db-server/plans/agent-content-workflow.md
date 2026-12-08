# 待开发:agent 漏洞内容工作流(vuln-db-server,2026-12-08 记档)

**status**: draft(用户裁定"后续开发",记档防丢)

## 形态(漏斗内容层的 agent 化)

漏洞名称/描述是 agent 工作流产物,非源直采:
1. **聚合**:读同 CVE 全部存在性证据(evidence ref 文件内容)+ 情报(EPSS/KEV)
2. **撰写**:规范化名称/描述(中文,词法模板同浮层术语约束)
3. **自评**:ai_reviewed 草稿态
4. **人工审核** → 内容入漏洞本体,验证流水记 human

## 落点

- 服务端:GET /vulns/by-cve/{cve}/evidence-bundle(同 CVE evidence 打包,文件内容 inline——agent 消费底座)
- MCP 工具:draft_vulnerability_content(cve)
- 人审 UI:详情页草稿区 + timeline "content drafted" 事件

依赖:漏斗模型(ADR-024)进口层已就绪;GHSA 内容源可与此工作流互补(权威源直采 vs agent 撰写,人工审核统一)。
