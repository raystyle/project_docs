# 数据字段完备性复查(第二轮,先例:openctem vulnerability-model / CVE-Record 5.1 / OSV 1.9.2 / SSVC / KEV / Vulnrichment)

> [迁移归档] 原仓内路径 D:\repos\vuln-db-server\docs\model-review-2.md;2026-12-06 gov 第四轮文档边界建设收归 brain-md vault(项目管理类:研究/评审+落地设计,结论已吸收 docs/standards.md 与 invariants.md I8/I9)。原文保留不追改。

第一轮评审(vault:journal/model-review.md)定了 P0-P3 路线。本轮逐字段复核落地情况,
并对照业界 2026 年形态(openctem 的漏洞模型是近年最完整的开源实例,含 KEV 全字段)。

## 一、当前盘点:40 个模型字段

新增落地(第一轮评审后):`xvd_id` / `xvd`(透明元数据)/ `aliases`(策展)。

## 二、对照矩阵:业界字段 → 我方状态

| 业界字段(先例) | 来源 | 我方状态 | 差距评级 |
|---|---|---|---|
| descriptions[] | OSV/CVE | description ✓ | ✅ |
| affected[].package / versions | OSV/CVE | affected_products + affected_cpes | ⚠️ R1(见下) |
| affected[].ranges[].events | OSV | **无** | ❌ M1(第一轮已列,仍未落) |
| severity[](CVSS v2/3/4 + 向量) | OSV/CVE | scoring.cvss_vector + score | ⚠️ R1(无版本标记,未修) |
| cwe | OSV/CVE | scoring.cwe_id 单值 | ⚠️ R2(未修) |
| credits | CVE | author 自由串 | 🔵 v2 可接受 |
| published / modified / withdrawn | OSV/CVE | created_at / updated_at / withdrawn_at | ✅ |
| cisa_kev_* | openctem | **无**(M2 仍未落) | ❌ P0 |
| epss_score / percentile | openctem/EPSS | **无** | ❌ P0 |
| exploit_available / exploit_maturity | openctem | has_poc/has_exp(自产视角) | ⚠️ 缺外部情报视角 |
| ssvc(exploitation/automatable/…) | Vulnrichment | **无**(M3 未落) | ❌ P1 |
| workarounds | openctem/CVE | 无(remediation 部分覆盖) | 🔵 低 |
| related/upstream | OSV | **无**(M5 未落) | ❌ P2 |
| x_generic | CVE | 无 | 🔵 按需 |

## 三、本轮新发现的差距(第一轮未覆盖)

### N1. EPSS 是动态分数,不能只存快照(第一轮遗漏的运维维度)
EPSS 每日重算;存单值会过期。serviceradar 的教训(EPSS 放维度表)在万行级
可简化:存 `epss_score + epss_updated_at` 两字段 + Airflow 每日批刷。
**落地成本:1 小时(schema 2 列 + 一个刷新任务)。**

### N2. KEV 有丰富字段而不只是 bool(第一轮低估)
KEV 目录含:dateAdded / dueDate / knownRansomwareUse / notes。
漏扫引擎的"修复期限"直接来自 dueDate。**建议 3 列:kev_date_added /
kev_due_date / kev_ransomware(替代单 bool)。**

### N3. 国内特色缺口:CNNVD 编号体系不完整(实测暴露)
全库仅 40 条 CNVD,且 CNNVD(国家信息安全漏洞库)完全没有字段。
国产漏扫合规(等保/关基)常要 CNNVD 编号。**建议:`cnnvd_id: str | None`,
与 cve/cnvd 并列;格式 CNNVD-YYYY-NNNNNN。**

### N4. 厂商公告编号缺失
Debian DSA / RHSA / 微软 KB 等 vendor advisory 是独立的别名体系
(CloudCaptain 先例:它们不是 aliases,是单独字段,否则无法表达
"一个公告修多个 CVE")。**建议:`vendor_advisories: list[str] | None`(P2)。**

## 四、字段语义修正(轻,随手可做)

1. **`name` 同时承担"唯一键"和"展示名"两个职责** —— 保持,但文档明确:
   name 是规范化显示名,aliases 承担变体检索。
2. **`vuln_class` vs `tags`** —— vuln_class 单值主分类,tags 多值辅助,
   语义已在测试中锁定(chaos 不校验)——文档补充即可。
3. **`verified_by` 只记通过不记驳回** —— 驳回进 verifications 表(已有);
   保持现状(链上只见事实)。

## 五、落地路线(合并第一轮剩余项)

| 批次 | 字段 | 预估 | 触发 |
|---|---|---|---|
| **B1(立即)** | epss_score/epss_updated_at、kev 三列、cnnvd_id | 2h | 数据源现成,Airflow 每日刷 |
| **B2(本周)** | affected_versions(OSV events)、cwe_ids、cvss_version、severity 中文标签归一 | 1d | 漏扫引擎版本判定刚需 |
| **B3(下迭代)** | ssvc、related、exploit_maturity、vendor_advisories | 1d | 与 NVD/Vulnrichment 对接时 |

全部字段 default 缺省,老库 ALTER 补列,resign 一次即入链。

## 六、B2 落地设计(2026-11-29)

对标:OSV 1.9.2 `affected[].ranges[].events`(introduced/fixed/last_affected)、
CVE Record 5.1 `problems[].cwe.id[]` 多值、CVSS 向量前缀版本推导。

| 字段 | 位置 | 类型 | 理由 |
|---|---|---|---|
| `affected_versions` | 顶层,affected_cpes 后 | `list[AffectedRange]`(JSON 列) | OSV events 是漏扫版本判定的原生格式;CPE 表达不了"introduced∈[2.0,2.15)"语义 |
| `scoring.cwe_ids` | Scoring 组,拆平列 | `list[str]` | nuclei 实测 4% 模板 cwe-id 连写多值;CVE 5.1 是多值 |
| `scoring.cvss_version` | Scoring 组,拆平列 | `Literal["2.0","3.1","4.0"]` | OSV severity type 需要版本标记;由向量前缀(CVSS:2.0/3.1/4.0)推导 |
| severity 中文 | 查询/CLI 归一层 | 不入模型 | 超危/高危/中危/低危 → critical/high/medium/low;存储保持英文枚举(对齐 CVSS 带),GB/T 30279 中文标签只是展示映射 |

`cwe_ids` 与既有 `cwe_id`(单值)并存:`cwe_id` 继续做主分类(聚合 richness、OSV 导出),
`cwe_ids` 是完整集合,首元素恒等于 `cwe_id`(导入器保证,合并时并集后重取首元素)。

## 七、B3 落地设计(2026-11-29,合并两份路线表全集)

| 字段 | 位置 | 类型 | 理由(先例) |
|---|---|---|---|
| `discoverer` | author 后 | `str \| None` | GB/T 28458 发现者与发布者分离;author 现混合两职责 |
| `exploit_maturity` | exploitation 后 | `Literal` \| None | openctem/FIRST:unproven/poc/functional/high/aoe;与自产 has_poc/has_exp 互补的外部视角 |
| `other_ids` | cnnvd_id 后 | `list[str]` | 微步九编号别名位(NVDB/CITIVD/UTSA/QH/MSA/DSA...) |
| `gbt_class` + `gbt` | xvd 后 | `str \| None` + 嵌套元数据 | GB/T 30279 分类树;CWE 自动推导 + 人工校正,XVD 透明元数据同模式(I8:gbt.label ≡ gbt_class) |
| `ssvc` | severity 后 | 嵌套决策模型 | Vulnrichment SSVC v2 决策树:exploitation×automatable×technical_impact → track/attend/act |
| `related` | aliases 后 | `list[str]` | OSV `related[]`:关联建议编号 |
| `vendor_advisories` | related 后 | `list[str]` | N4:Debian DSA/RHSA/微软 KB 是独立编号体系(一公告修多 CVE) |
| `asset_query` | environment 后 | `str \| None` | 长亭 detail.fofa:FOFA/Quake 资产测绘 Dork |

分两批:B3-1 无推导六字段;B3-2 推导三字段(gbt 映射表 + ssvc 决策树,双语言镜像)。

## 八、B3-2 推导引擎设计(2026-11-29)

**不变式:推导是纯函数 + 幂等;写路径推导 ≡ 读路径推导**(否则哈希漂移)。

| 引擎 | 输入 | 规则 | 输出 |
|---|---|---|---|
| gbt | scoring.cwe_id → 映射表(GB/T 30279 一级-二级,~70 条) | 元数据在则赢(I8:gbt.label ≡ gbt_class);仅 gbt_class 则建 manual 元数据;两者皆空且 CWE 命中表才推导 | gbt_class + gbt {label, cwe, source, table_version}(固定键序) |
| ssvc | ssvc.exploitation(缺省回填 rule.exploitation)× automatable(接受 bool→yes/no)× technical_impact | SSVC v2 协调树 12 叶(none/poc/active × yes/no × partial/total → track/attend/act);三输入齐全则**总是重算** decision(确定性) | ssvc.decision |

镜像机制(Python ↔ Rust):
- Python:derive.py 纯函数 + model_validator(构造/from_row 自动跑);
  db 层 _sync_derived 在 insert/update/_update_in_txn 再平衡(merge/patch 突变后)。
- Rust:domain::derive 同构函数 + Rule::sync_derived(row_to_rule/insert/update 三点显式调用)。
- 对拍锚点:tests/fixtures/derive-cases.json(提交入库)由双语言测试各自回放,
  表/树漂移即红;生产库双语言 integrity 是最终门。

已知修复:patch 端点曾丢弃再校验副本(update 用未校验对象)→ 保留校验后实例。

I8:gbt.label ≡ gbt_class(元数据赢);I9:ssvc.decision ≡ TREE(三输入)。

## 九、三支柱口径迁移(2026-12-02 ray 裁定;先例:FIRST CVSS 4.0 EASM / CISA Vulnrichment / pocindex / CyberGym / Exploit-Index)

workspace docs/api-naming.md §三支柱 的 server 侧落地。两字段:

| 字段 | 变更 | 口径(先例) |
|---|---|---|
| `exploit_maturity` | 枚举迁移:CVSS 3.x 五值(unproven/poc/functional/high/aoe)→ **CVSS 4.0 EASM 四值**(attacked/poc/unreported/not_defined) | FIRST CVSS 4.0 EASM;X 计分同 A;CERTCC SSVC 两代并存同此处理 |
| `poc_verified_level` | **新字段**,exploitation/has_poc 族四级:none=无 / existing=存在 / reproduced=复现验证 / adversarial=对抗验证 | pocindex reference_is_verified_poc;CyberGym crash-based 验证;业界空白 = 差异化 |

设计要点:

- **映射表**(模型入口收敛,读路径共享):
  unproven→unreported;poc→poc;functional/high/aoe→attacked。
  Python 侧 `field_validator(mode="before")`;Rust 侧 `map_legacy_maturity`
  (domain pub fn,JSON 反序列化与 store row_to_rule 两处入口)。
- **迁移语义**:旧库 DB 行与历史快照不预重写;`resign_all` 重放即收敛
  (快照 model_validate 映射 → 重签入链)。生产流程:部署新版 → resign → 双语言 integrity。
- `poc_verified_level` 恒有值(默认 none,非 None):等级是事实陈述而非"未知",
  DB 列 NOT NULL DEFAULT 'none';旧库 ALTER 自动补。
- **聚合规则**(后续 derive 面参考):tier 由最高级别证据定级,非计数;
  参考链接策展白名单(防 GitHub 假 PoC)属策展层,不入模型。
- exploitation(SSVC 三值 none/poc/active)与 has_poc/has_exp 布尔本批不动;
  三支柱派生(has_poc ← level/maturity)与 risk 0-100 加权分(权重外置 JSON)
  随 API v2 查询面落地(workspace api-naming.md §查询面)。

## 十、五情报面结构化补全(2026-12-04 ray 裁定;先例:微步 XVD 情报面 / GitHub Advisory Credits / OSV references 分型)

产品定位(漏洞数据库五情报面):POC/EXP/在野已有承载
(has_poc/poc_verified_level/has_exp/exploitation/KEV/EPSS);
"安全厂商跟进 = 是否有扫描规则 + 分析报告(新闻/分析blog)"与
"安全社区跟进 = 是否有讨论(X)+ 发布 POC 及仓库"此前无结构化字段
(松散 references 无法分型统计)。两字段补全:

| 字段 | 形态 | 口径 |
|---|---|---|
| `evidence` | `list[Evidence]`,default `[]` | 七"是否"通用证据:facet + source(通用来源)+ url + analysis;无 kind/title(形态语义进 analysis) |

facet 七 key 终版(用户多轮裁定收敛;是否直答,单词配 has_,短语词组直用):
`has_poc / has_exploit / root_cause / has_rule / has_verified / has_dork / has_itw`
(in-the-wild 缩写)。七"是否"即金层准入判据基本面;各面来源 = evidence
按 facet 过滤,一等字段(has_poc/has_exp/exploitation/verified_by/asset_query)
并行参与判定。

设计要点:

- `references` 不动(原始来源引用,采集导入面);新字段是**策展语义层**,
  由采集 DAG 按源灌入(后续每源一 DAG 的落点)。
- 嵌套形先例 = affected_versions(list[AffectedRange]):pydantic 子模型
  ↔ Rust 子结构体,声明序两侧全等(canonical 是声明序)。
- 空列表存储 NULL(同 vendor_advisories 形);canonical 序列化含 `[]`
  (两侧一致),加字段 → 全量 hash 变 → 生产 resign 收敛
  (同三支柱口径迁移判例)。
- facet 封闭枚举(Literal/str),扩展新 facet 走模型演进;不设自由文本。
