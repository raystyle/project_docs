# 漏斗式运营模型定稿(vuln-db-server ADR-024,2026-12-08)

**status**: accepted
**用户定稿**: "我们是漏斗式的运营,只需要某个源的价值数据,约束好漏洞唯一 key";"aipts 源只是确定漏洞 poc 或扫描规则存在,建立好索引,漏洞的标题、描述和其他内容需要其他流程运营";"人工前再加更多漏洞(源)"。

## 漏斗层

```
进口层(存在性索引,平铺可扩):aipts · ghpoc · nuclei(待接)· …
   ↕ 唯一 key 汇流(scoring.cve_id > cnvd > name;dedup_key 管同文件重导替换)
内容层(运营流程):GHSA(标题/描述/受影响面/CPE 权威)· 人工录入
情报层:KEV · EPSS · intel 批刷
验证层(漏斗末端):ai/human × 面级 verifications → 金层
```

## 判据

- **源克制**:每源只产其独有信号——aipts = facet 存在性 + ref 文件指向 + 身份键;模板自带 description/severity/tags/产品不采信(产物属性≠漏洞内容,XRed-000070 脏汤判例)
- **merge 语义**(双语言同构):同 source+同 dedup_key(同文件)→ 新替旧(重导即干净);同 CVE 不同文件 → 并集(索引行独立);跨源 → 恒并集(富化)
- **severity LOW 占位**:NOT NULL 约束的临时值,运营流程覆写
- **唯一 key**:cve_id > cnvd > name;dedup_key 是文件指纹(替换域),不是漏洞身份

## 加源操作单

新源 = source-tags.json 注册 + 清洗器(index-only 同构形)+ 唯一 key 映射(cve/cnvd/xvd/name);产什么字段按漏斗层裁定。
