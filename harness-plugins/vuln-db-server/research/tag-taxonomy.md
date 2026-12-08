# 业界标准 tag 体系研究(vuln-db-server /evo:adr,2026-12-08)

**status**: accepted
**结论**: 我们乱在把 tags 当分类系统;业界正形 = 结构化字段做权威分类(cwe/gbt/cpe),tags 只做自由检索(英文小写)。

## 业界实测

- **nuclei-templates**:tags 全小写逗号串,四层混(漏洞类型 rce/lfi/sqli/ssrf + 编号 cve/kev + 方法 panel/detect/misconfig + 技术栈);同义词不归一(sqli 与 sql-injection 并存)是它的债不是惯例;classification 结构化块(cve/cwe/cvss/epss/cpe)才是权威分类;.review-bot CI 机器打标(kev/vkev/epss)
- **GHSA/advisory-database**:无 tags——分类全结构化(aliases/severity/ecosystem),检索靠字段
- **OSV**:无 tags;ecosystem 受控枚举
- **CWE**:严格 id+名称;仓内 GBT_CWE_MAP 已有 62 条 CWE→中文映射

## 落地(0b1e256)

1. tags 清洗映射(tag_map.py):中文分类词/family 结构信号/编号类 tag 滤除;同义归一(sqli→sql/弱口令→weakpass/跨站脚本→xss);未命中保留
2. source 注册表(data/source-tags.json):nuclei/ghsa/kev/epss/manual/aipts/ghpoc——每 DAG 一标准 source,显示名查表(前端不硬编码),可插拔
3. vuln_class 从 GBT_CWE_MAP 派生(cwe_id 有值自动填)——后续轮

## 词表标准

- 单词缩写风格无下划线(用户裁定):sql/lfi/rce/xss/ssrf/unauth/weakpass/panel/detect
- 中文词全部映射英文(展示分类交给 gbt/评分与分类区,ADR-023 ②区)
