# 数据模型对照评审(先例:OSV / CVE-Record / SSVC / KEV / EPSS)

> [迁移归档] 原仓内路径 D:\repos\vuln-db-server\docs\model-review.md;2026-12-06 gov 第四轮文档边界建设收归 brain-md vault(项目管理类:研究/评审,结论已吸收 docs/standards.md)。原文保留不追改。

对照先例:OSV schema 1.9.2(ossf)、CVE Record Format 5.x(CVE Services)、
SSVC(CISA Vulnrichment)、CISA KEV、FIRST EPSS。逐字段审计 30 个模型字段
+ 9 个支撑字段,给出「保持 / 改进 / 缺失 / 过度」四类结论。

## 一、结论总表

| 类别 | 数量 | 摘要 |
|---|---|---|
| ✅ 与业界一致(保持) | 18 | 身份/描述/引用/版本链等主干 |
| ⚠️ 可改进(待办) | 6 | 结构升级与语义补强 |
| ❌ 缺失(业界标配,我们没建模) | 5 | OSV/SSVC/KEV 核心概念 |
| 🔵 自有扩展(高于业界) | 6 | 版本签名链/核验流水/引擎适配等独有能力 |

## 二、✅ 与业界一致的字段(18)

| 我方字段 | 对应先例 | 评价 |
|---|---|---|
| id(UUIDv7) | — | 时间有序,自增友好;优于 OSV 的随机 UUID |
| name(唯一键) | OSV summary | ✓;normalized_name 对齐 CVE 标题语义 ✓ |
| description / impact | OSV details / CVE impact | ✓ |
| references | OSV references[{type,url}] | ⚠ 见改进 R3 |
| severity(4 级) | CVSS bands | ✓;Nuclei/aipts 数据源对齐 |
| scoring(cve/cnvd/cwe/cvss) | OSV severity + aliases 思想 | ✓ CNVD 双编号是国产库特色 ✓ |
| affected_cpes | CVE-Record configurations CPE | ✓ 格式强校验 ✓ |
| affected_products | CVE-Record affected[].product | ✓ |
| author / source | OSV credits / database_specific | ✓ |
| created_at / updated_at | OSV published / modified | ✓ 增量导出协议已对齐 |
| withdrawn_at | OSV withdrawn(2026 新增) | ✓ 与 OSV 1.9 对齐,领先大部分自建库 |
| dedup_key | —(自建) | 内容哈希防重 ✓;见改进 R6 |
| remediation / patch_url | CVE remediations | ✓ |
| protocols | —(自建) | 漏扫场景合理 |

## 三、⚠️ 待改进(6 项,按优先级)

### R1. CVSS 向量存了但没存向量版本(中)
`cvss_vector` 只有串;OSV/CVE-Record 区分 v2/v3.0/v3.1/v4.0。
Vulnrichment 数据入库时无法区分 `CVSS:3.1/...` 与 `CVSS:4.0/...` 的语义。
**建议**:Scoring 加 `cvss_version: Literal["2.0","3.0","3.1","4.0"] | None`,
可从向量串前缀自动推导(`CVSS:3.1/` → "3.1")。

### R2. CWE 多值能力(中)
实测 nuclei 数据源 4.2% 是连写(`"CWE-20,CWE-917"`)。当前清洗取第一个,丢信息。
OSV/CVE-Record 均为多值(affected[].severity 每包可带多个 weakness)。
**建议**:`cwe_ids: list[str]`,保留 `cwe_id` 兼容视图(首个)。

### R3. references 无类型(低)
OSV references 每条带 type(advisory/database/report/web)。
当前全当 WEB;下游无法区分"NVD 官方链接"和"博客"。
**建议**:`references: list[Ref(url, type="WEB")]`,type 默认 WEB,清洗器按域名启发(advisory → nvd/mitre/vendor 域)。

### R4. protocols/vuln_class/tags 是自由文本(低,接受现状)
业界无直接对应;tags 类似 OSV database_specific。自由文本对漏扫场景务实,
但缺词表约束会导致统计噪声(实测 tags 已有大小写混用)。
**建议**:维持自由;在分析层(v_severity 类视图)做 lowercase 归一聚合即可,不引入策展负担。

### R5. script_type 与 has_poc/has_exp 三者冗余(低)
`script_type=poc` 与 `has_poc=True` 语义重叠(实测定时不一致)。
**建议**:保留两者但定准:has_poc/has_exp 是**存在性事实**(资产清单),
script_type 是**资产类型声明**;导入器统一推导(has_poc ⇐ script_type in (poc,both))。

### R6. dedup_key 语义未定死(中)
当前"内容哈希前 16 位",但 Python(nuclei)按 `cve|name|文件名` 合成,
aipts 按文件字节,含义漂移。OSV 无对应概念,业界用 purl+cpe 组合。
**建议**:定义两种 dedup 模式并显式标记:`dedup_mode: file|composite`;
文件型哈希用于二进制/脚本资产,composite 用于模板类。

## 四、❌ 缺失字段(业界标配,建议补)

### M1. 影响版本范围(影响大,OSV 核心)
只有 CPE 精确串,没有 **版本范围**:`affected.ranges[].events(introduced/fixed/last_affected)`。
漏扫引擎判"这个版本在不在范围内"需要范围语义,精确枚举不可扩展。
**建议**:`affected_versions: list[{type: ECR|SEMVER|GIT, introduced, fixed?, last_affected?}]`
(OSV 同构,导入器从 CPE 通配符 `cpe:2.3:a:apache:log4j:*` 推导 introduced="*")。

### M2. 在野利用状态(影响大,SSVC/KEV 核心)
业界 2025-2026 共识:**CVSS 不是优先级,exploitation status 才是**。
KEV(CISA 已知被利用)+ Vulnrichment 的 exploitation 字段(none/PoC/active)。
**建议**:`exploitation: none|poc|active|unknown = unknown`,
`kev: bool|None`、`epss_score: float|None`(EPSS v5 每日更新,注意 ADR——
参照 serviceradar 教训放维度表而非事实行,但漏扫库量级 1 万行可先放事实行 + 每日批刷)。

### M3. SSVC 决策输出(中)
NVD 2026-06 起在 CVE feed 直接带 SSVC 数据(exploitation/automatable/
technical_impact/decision)。**建议**:`ssvc: {exploitation, automatable,
technical_impact, decision} | None`,导入器从 Vulnrichment ADP 容器取。

### M4. credits(贡献署名,低)
OSV credits[] 结构化署名(name/contact/type);当前 author 是自由串。
**建议**:维持 author 串,credits 作为 v2 考虑。

### M5. 相关漏洞关联(中)
OSV `related[]/upstream[]`:变体漏洞(如 CVE-2021-45046 之于 44228)。
当前无法表达"这个规则是那个的变体"。**建议**:`related_rule_ids: list[str]`
(指 XRed-ID)或 `related_cves: list[str]`。

## 五、🔵 自有扩展(业界没有,是竞争力,保持)

| 字段/机制 | 说明 |
|---|---|
| version + signature + content_hash | 版本签名链,OSV/CVE 均无;防篡改审计是合规刚需 |
| rule_history + 时间旅行 | 追加式历史,Dolt 级能力零依赖实现 |
| write_ledger(actor/batch_id) | 谁改的哪批改的;OSV 只有 modified 时间戳 |
| verified_by + agent/human_verified | 核验流水与积分;漏扫规则质量门槛的量化 |
| engine_versions / detection_type / damage_level / interactions / prerequisites / environment | 漏扫引擎适配专属;OSV 完全不管执行面 |
| xvd_id | 无 CVE 资产的自维护编号体系(国产漏洞库刚需) |
| aliases(受控) | 策展昵称,与自由 tags 分离 |

## 六、落地优先级

| 优先 | 项 | 工作量 | 理由 |
|---|---|---|---|
| P0 | M2 exploitation/kev/epss | 半天 | 优先级驱动,数据源现成(CISA/First.org) |
| P0 | R1 cvss_version | 1 小时 | 向量前缀自动推导 |
| P1 | M1 affected_versions | 1 天 | OSV 同构;CPE 通配推导 |
| P1 | M3 ssvc | 半天 | NVD feed 现成数据 |
| P2 | R2 cwe_ids 多值 | 2 小时 | 迁移已有连写数据 |
| P2 | M5 related | 2 小时 | 变体关联 |
| P3 | R3 references 类型 / R5 语义定准 / R6 dedup_mode | 各 1-2 小时 | 打磨 |

所有新增字段均可 serde/pydantic default 缺省(向后兼容),老库 ALTER 补列,
签名链 EXCLUDE 无需变更(新字段默认值参与哈希,历史行 resign 即可)。
