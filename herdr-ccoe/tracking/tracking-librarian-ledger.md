---
title: librarian 治理台账
project: herdr-ccoe
type: tracking
tags: [tracking, ledger, librarian, governance, single-source]
maintainer: librarian
created_at: 2026-12-09
---

# librarian 治理台账(librarian-ledger)

本面**唯一**台账:一格一行,只追加不改写(勘误另起一行,前缀「纠:」)。**只存在于 brainmd**——不在任何 hc doc 复制(owner 2026-12-09 明令:不制造第二个 hc doc 常驻知识面);外部引用一律 `[[tracking-librarian-ledger]]`。

| # | 日期 | 事项 | 内容 / 证据 | 状态与权属 |
|---|---|---|---|---|
| 1 | 2026-12-09 | 术语表归口 | glossary-terminology(定义权 owner / 维护 librarian) | 待办:漂移对拍首轮(ccoe/CCoE、eve、eve-ccoe、orchestrator、十六位名) |
| 2 | 2026-12-09 | 记忆相真源归位 | 三件 hc doc → brainmd | 原「方案待批」;**2026-12-09 更新**:批 1(glossary)/批 2(rsi)已归位,批 3(case-ledger)待 ③ yaml 镜像(surgeon) |
| 3 | 2026-12-09 | 根面写权收窄 | 根 context-gateway 66→2(仅 brainmd_write_note/append_note) | 实证:正负控双证,连接面可热刷新不需重启;探针笔记已删 |
| 4 | 2026-12-09 | 谱系漂移 | keys.yaml:72 `openobserve_org` 在金库无对应键;另 `GIST_API_KEY` 确定错名 | 判定:`openobserve_org` = ③ 合法占位 / `GIST_API_KEY` = 确定错名;判定归 keysmith,改动归 surgeon + owner 批 |
| 5 | 2026-12-09 | 路由表建面 | herdr-ccoe/tracking/tracking-source-of-truth.md(单一事实源路由 + 归位判据附录) | 首条=术语表真源;rsi 已归位;case-ledger 明写「不得预登记为已归位」 |
| 6 | 2026-12-09 | 归位批 2 复核 | rsi-system-definition hc doc v3→v4(指针)+ brainmd reference/rsi-system-definition.md(实测 3202 字符/72 行/9 键/七节齐) | 三同数过、结构齐、`superseded_by` 目标路径可解析;③ yaml 镜像归 surgeon |
| 7 | 2026-12-09 | 决策索引纳管 | decisions/README 加 0031(tigerfs-no-production-and-experiment-face-ban,proposed)+ 索引自述范围 0030→0031 + 主题线加「存储与接缝」 | 未碰任何卡正文;索引面归 librarian |
| 8 | 2026-12-09 | 归位批 1 复核结论 | glossary-terminology hc doc v3→v4(指针)+ brainmd reference/glossary-terminology.md(4281 字符,实测 103 行) | 结构侧通过:12 键齐/五节齐/20 术语(5 核心+16 逐条去重)/11 旧名/5 纪律/4 示例/1 备注;①三同数归档、②三字段回读全过、④入链 0 无悬挂;③归 surgeon;行数以复核方实测为准 |
| 9 | 2026-12-09 | backlog | `brainmd 缺 purge_trash` | 证据:`delete_note(.brain/…)`→INVALID_NAME、`delete_folder(.brain/trash/…)`→INVALID_PATH(refuse root/brain)、工具面仅 list_trash/restore_from_trash;残留 1 笔快照 `.brain/trash/20261209-030607-297/herdr-ccoe/reference/_root-write-probe-20261209.md` |
| 10 | 2026-12-09 | 术语漂移对拍首轮 | 真源=`glossary-terminology`;全库 164 篇逐篇字面比对(排除真源自身)。命中:eve-ops 15 处(2 处沿革字段 + 13 处历史叙述,保留)/ 旧面名 `self` 面 11、`exec` 面 1、`services` 面 1、`tailnet` 面 1(历史文本,按命名纪律 §五-5 不回改)/ 「编排器」3 处(半称,待人工确认)/ `Eve Agent` 1 处(大小写)/ 面名拼错 0、`CCOE` 裸写 0(`CCOE_*` 6 处豁免)、`EVE` 0、十六位数字表述 0 漂移 | 结论:索引/标题面 0 漂移;非豁免的现行文本漂移 0;回改他人笔记另批 |
| 11 | 2026-12-09 | 术语面增补与漂移收口 | ①glossary 增补「命名豁免」条(owner append:4281→4453 字符 / 103→107 行;CCOE_* 前缀 + 外部专名 vault/桶名/mod exec 豁免);②对拍口径固化进 [[tracking-source-of-truth]] 附录二(语义限定匹配 / 真源排除 / 豁免清单 / 判定分级);③`eve-agent/research-eve-dev-workflow.md`:8 按批加括注 `Eve Agent(eve)`,题名未改 | C 类定调:0006:23 豁免;0001:21 交 architect 改「编排者」;harness-plugins 业界引述保留;B 类头注交 architect(0029/0030,H1 后 `>` 形,不动 frontmatter) |

| 12 | 2026-12-09 | 归位批 3 复核(case-ledger)+ 三批全落·里程碑 | hc doc `case-ledger` v38→v39(加 `superseded_by/superseded_at/superseded_note`,53 条未丢)+ brainmd `reference/case-ledger.md`(复核方实测 **32677 字符 / 520 行 / 53 条**;frontmatter `cases: 53`、`source_version: 38`) | ①三同数过:渲染侧 32677 = 实读 32677;编号 1..53 连续无缺号、53 个 ID 唯一无重复、逐族计数合计 53(31 族);无围栏(0 个 ```)/末字符为完整句「。」②结构:`## 41. load/three_face_loading_classes` 内修正段在位(发现/落地形/备注三段全;标识符 `amendment_20261209` 仅存于版本沿革 v29 行,节内标题为中文「修正(2026-12-09,append-only)」= 内容不缺、标识符未落节内,待 owner 定是否补)→ ③尾部两段原文齐(版本沿革 v14→v38 连续、账本备注 v9→v38 连续)④`superseded_by` 目标路径 **实读可解析**(该笔记本体存在且合规);旧引用清点 = backlinks 为空、0 悬挂。路由表已改「已归位」+ 指针留位;③ yaml 镜像(`gen-case-families`)仍归 surgeon。**里程碑:hc doc 常驻知识面清零(glossary / rsi / case-ledger 三批全落)** |

| 13 | 2026-12-09 | 判例账**双侧零 diff** 定档 + 标识符补正回填 | ①`case-ledger.md` 程序侧补标识符:§41 修正段标题 →「修正(`amendment_20261209`,2026-12-09,append-only)」,复核实测 **32696 字符(+19 = 标识符本身)/ 520 行(不变)**、`amendment_20261209` 全文 **2 处**(§41 内 @17589 + 版本沿革 v29 @29368),可 grep 可对拍;②严格双侧比对:hc doc v39 导出 53 ID vs 笔记侧 `## N. <id>` 53 条 ⇒ **集合相等(仅 hc 有 0 / 仅笔记有 0),顺序亦逐位一致(hc:53 唯一 / 笔记:53 唯一)** | **结论:双侧零 diff 成立**(①三同数 ②结构齐 ③`superseded_by` 目标实读可解析 ④旧引用 0 悬挂 ⑤yaml 镜像仍归 surgeon `gen-case-families`)。`reference/index.md` 经 owner 批已建(3 篇各一行);附录二第 4 条补注行模板全角形。**判例面归位收口,不再有待登记项** |

| 14 | 2026-12-09 | 8002 撤销的文档同步(**库内**全扫) | 范围:brainmd **167 篇逐篇字面扫 `8002`**(含 hidden/skip-search)+ gist 3 篇全文。命中 **2 处**,假阳性 **0 处**,现行指引需改 **0 处**。①`harness-plugins/vuln-db-server/journal/adr-legacy-snapshot.md:241`「- MCP 面(:8002)读 **silver**(agent 要最新状态;gold 是漏扫引擎稳定交付物)」—— 位于 **ADR-010** 决策正文,该篇自标「已归档(只读)· 库化前快照」⇒ **历史叙述**;②`harness-plugins/vuln-db-server/journal/self-reflection-3.md:22`「端口 8001/8002」自省裁定表 ⇒ **历史记录**。另:`herdr-ccoe` 四篇 runbook(fleet-inventory / services-cleanup / tc-bj-oob-rescue / vault-cleanup)**全篇无 8001/8002 端口表述**(逐篇扫 0 命中,只提 vuln-db 为 4 容器栈/extra-records 域名指向),故**不存在「runbook 把 :8002 当 agent 入口」的现行说法** | **改了 0 处 / 保留 2 处 / 假阳性 0 处**(另:全库 0 处 `过渡别名/重复发布/8002→8001` 类表述)。两处均在 `journal/` —— **非本面写面**,且 snapshot 标只读 ⇒ **括注尚未落,待 owner 批**;ADR-015 本体不在库内(快照仅有 ADR-010,无 ADR-015 节)。**建议**:若接入指南/README 在私有 repo,须派 gatekeeper 或 surgeon 仓内扫 `8002`(本面无 bash、gh 面仅公开仓) |

| 15 | 2026-12-09 | ADR-010 快照端口时效头注(owner 批,纯增不改) | `harness-plugins/vuln-db-server/journal/adr-legacy-snapshot.md`:既有 `>` 归档注块末追加 2 行(一行 `>` 分隔 + 「**端口时效注**:本篇正文所述 MCP 面 :8002 已于 2026-12-09 撤销(过渡别名期结束),现行统一 :8001/mcp;以下 ADR 正文按原样保留,不作回改。」);实测 **11520→11615 字符(+95)/ 356→358 行** | **纯增已证**:删去插入的 2 行后与改前**逐字相等**(逐行还原比对 true),正文一字未动;体例按该篇取**半角**括号与冒号(实测该篇全角括号 0 / 半角 175、全角冒号 0 / 半角 135)。`self-reflection-3.md:22` 按批**不动**(当时裁定记录,已自带「缺 ADR 固化」状态,加注价值低于噪声)。**顺带发现(待批下一轮)**:`reference/case-ledger.md` 现 `source_version: 39` / `cases: 53`,而 hc doc 已到 **v42 / 57 条**(判例 `probe/numbers_need_literal_sweep_not_search` 已由根入账)⇒ **笔记落后 3 个版本、差 4 条**,需下一轮增量归位(渲染归 surgeon / 或 owner 程序侧),归位后我按附录一三同数 + 双侧集合比对复核 |

| 16 | 2026-12-09 | 判例账重灌至 **v43 / 59 条** 复核 | `reference/case-ledger.md` 实测 **37910 字符 / 580 行**、frontmatter `source_version: 43` + `cases: 59`(与 owner 报值一致);59 个 `## N. <id>` 节、编号 1..59 无缺号、59 ID 唯一、逐族计数合计 59(32 族,新增族 `config`);`amendment_20261209` 全文 **2 处**(§41 内 @17589 + 版本沿革 @33972)、**在 §41 节内**;尾部两段齐(版本沿革 3364 字符、账本备注 2226 字符,均收于 v43);非判例 `##` 仅这 2 段 | **增量闭合成立**(比已双侧证过的 v39/53 条):**删除 0 条**、**前 53 条顺序逐位不变**、实增 **6 条** = 版本沿革明列(v39 +2 / v41 +1 / v42 +1 / v43 +2,数字账 53→55→56→57→59 一致),且 6 条 ID 与沿革文字**逐条对上**(`platform/error_anchor_needs_lib_and_version`、`config/two_source_conflict_means_half_finished`、`platform/hcdoc_write_only_own_product`、`probe/numbers_need_literal_sweep_not_search`、`cred/two_shapes_same_key_name`、`cred/401_source_can_be_client_side`)。**⚠️「双侧零 diff」本行暂不宣布**:hc 侧 v43 的 59 ID 导出(=比对客体)本单未随附,按判例 `verify/verified_label_needs_object_in_same_sentence` 不落无客体结论;待 owner 给导出后我当轮补一行钉死。路由沿革已改 `v38→v43` |

| 17 | 2026-12-09 | 判例账 **双侧零 diff** 钉死(v43 / 59 条)+ v40 口径澄清 | **客体到位**:hc doc v43 导出 59 ID(程序读,零手抄)vs 笔记侧 59 个 `## N. <id>` 逐条比 ⇒ **集合相等(仅 hc 有 **0** / 仅笔记有 **0**)、顺序**逐位一致 59/59**(0 处错位)、两侧各 **59 唯一**(0 重复)**;#16 结尾那条「⚠️ 双侧零 diff 待客体」**由本行结清**(#16 正文不回改)。路由表沿革已在 #16 同轮改为 `v38→v43` | **v40 口径(owner 程序侧查明,非 hc 缺记录)**:沿革里那行「v39(root,响应 t29 2026-12-09 裁):新增 platform/error_anchor_needs_lib_and_version + config/two_source_conflict_means_half_finished」实为 **标签错位,该批真实版本 = v40**(cases 53→55);真 v39 = `load/three_face_loading_classes` 的 amendment 那笔。记账口径:**v40 = error_anchor + two_source(2 条,53→55)**。沿革/账本备注两段**原文按时间性原则保留错标不回改**(错标亦留痕),澄清只存本台账。⇒ 判例账 v43 / 59 条:**三同数 + 结构 + 双侧集合 + 双侧顺序 全过**;yaml 镜像(`gen-case-families`)应以 v43 / 59 为基 |

| 18 | 2026-12-09 | 散件删除 + 判例账 70 条现态复核 + 路由沿革 v49 | ①**删散件**(owner 批):`herdr-ccoe/rsi-system-definition.md`(漏 `/reference` 段误落的 append 产物,576 字符 / 15 行、无 frontmatter)→ 删前实读确认含「三个面都有凭据,没有一个能用」,已删至 `.brain/trash/20261209-043148-284/…`(可恢复);删后 `herdr-ccoe/` **57→56 篇**,**lost 仅该 1 篇 / gained 0**(集合差集实测),其余 56 篇逐一在位。②**判例账现态**:`## N. <id>` **70 条**(编号 1..70 连续)、**47267 字符 / 708 行**(上版 v43/59 为 37910 / 580);67–70 顺序接在 66 之后(`platform/migrate_needs_write_path_switch` / `tool/action_shape_did_nothing_looks_like_success` / `probe/warn_side_effect_signature_in_advance` / `platform/predeclare_gives_branches_not_leanings`);`amendment_20261209_exit_vantage` 1 处,**位于 §50 `network/exposure_claim_needs_structure_and_negative_control` 内**(属 1..66 主体)。③**rsi 正本**:`reference/rsi-system-definition.md` 4415 字符 / 103 行,「真源公式的实证注脚」**仅 1 处**、「三个面都有凭据」**仅 1 处** ⇒ **无重复** | ④路由表沿革改毕:`v38→v43` → **`v49 快照 66 条 + 追加 67–70,共 70 条;hc doc v50 终版已冻结`**;glossary/rsi 两行仍 v3→v4(本轮无可判漂移的证据,brainmd 面文本未变)。**⚠️ 待 owner 定**:`case-ledger` frontmatter `cases: 66` 与实体 **70 条**不一致(64…66 为快照口径、67–70 为 append)—— 以 frontmatter 为准的查询(`query_notes`)会读成 66,建议改 `cases: 70` 或加 `cases_appended: 4`;属改属性,未动待批 |

| 19 | 2026-12-09 | 自省:签名 `brainmd_read_note/not_found ×2` 查账与规则提案 | **查账**:判例账 **71 条**中**无按该签名建条的条目**(精确串 `brainmd_read_note/not_found` 命中 0);近族三条 = **#29 `hc_exec_readonly/probe_path_before_stat`**(一次 not_found 不驳倒『不存在』;踩空别换前缀赌)、**#31④ `probe/enumeration_by_missing_key`**(签名计数会混入有意负控,自省先问『是不是我自己打的探针』)、**#44 `brainmd/trash_not_readable_and_evidence_before_mutation`**。**实况**:本 turn 2 次失败**全是我自己的删除确认负探针**(读回证 `herdr-ccoe/rsi-system-definition.md` 已删),**真实故障 0** | **判:①缺规则 ⇒ 提案入账**(我不自行写 case-ledger 正文,交根裁定):`probe/negative_probe_is_expected_not_fault` —— 适用「先删/先改后读回证不存在」的一切确认步骤 + 工具失败签名自省;规则 = ①确认性负探针的 not_found 是**期望结果**,判据=有明确预期 + 只打一次 + 结果写进回执 ②自省先问『是不是我自己的负探针』(承 #31④)③**外层错误码可能是通用壳**:本例外层 `EXECUTE_CALL_ERROR`、内层 `{"error":"note not found: <path>","code":"NOT_FOUND"}` ⇒ 判语义读**内层 code/文案**,不按外层码分流(同族 authz/status_code_blind)④负探针只证『不存在』,不得证『存在』⑤已拿到 NOT_FOUND 再原样重打 = 刷签名,禁。**②注入面**:旧规则(父面 instructions 里那条)确实到我面上,但**措辞对不上场景** —— 它只写『误撞后换通道、勿原样重发』,未给『确认性负探针豁免』,也未点出『外层壳码/内层语义』⇒ 撞签名是**规则不可操作**,非注入缺失。**顺带**:复核期 `case-ledger` 由 70→**71 条**(+`config/static_lists_rot_against_reality`,active/endorsed t29),`cases: 66` 与实体差的额度由 4 扩到 **5** |

## 常规定规(owner 2026-12-09)

1. **索引不得说谎**:凡加索引行,同批维护索引自述里的编号范围(如 0001..0030 → 0031);不做即视为索引失真。
2. **归位判据**:统一见 `[[tracking-source-of-truth]]` 附录(三同数 / 指针三字段 / yaml 镜像零 diff 归 surgeon / 旧引用清点 / 行数以复核方实测为准、尾换行=已知一字节差)。
3. **本笔记是唯一台账**:hc doc 面不得复制;新增行由 librarian 直接追加,判据变更或删行须 owner 批。

## 追加行(承接上表 · 2026-12-09 批)

| # | 日期 | 事项 | 实测 / 动作 | 回读与待批 |
| --- | --- | --- | --- | --- |
| 20 | 2026-12-09 | `cases` 字段对齐(owner 批)+ 判例 **#104** 入账(append-only) | ①**实测条目数(追加前)**= **103**:`## N.` **74** 条 + `### N.` **29** 条;编号 1..103 连续、无缺号、无重复。只用 `## N.` 粗数会得 74(整批 75–103 是 `###` 形),故按 `#{2,6} N.` 全层级数,并剥离围栏后复算仍 103(无代码块假命中)。②`update_properties(cases: 99→103)` @ rev `96c0137…`;**追加 #104 后该字段又陈旧一位**,同轮二次 `update_properties(cases: 103→104)` 收口 | ③**回读**:编号条目 **104**、1..104 连续无缺号无重复;他人条目零改动(锚点行号 20 / 761 / 774 / 944 / 989 / 1022 / 1048 与追加前逐位一致,仅 1054 之后为新增);账新 rev `7a94c5a…`。④**待批**:`reference/index.md:18` 仍写「99 条判例 ID …99 条正文」、路由表沿革仍「70 条」,与现态 104 不符 —— 属改他人索引正文,未动。⑤**沿革**:yaml 镜像(`gen-case-families`)归 surgeon,应以 **104 条** 为基;hc doc 侧仍冻结快照 |
