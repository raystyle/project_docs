# MCP 工具 schema 兼容先例对照:联合类型与宽松 type(2026-12-06)

来源:herdr-mcp hc_doc_set 被 CC 拒载(`schema/properties/value/type must be equal to one of the allowed values`)修后(herdr 0.8.4),用户令先例对照验证修法。三线:spec 原文 / Hexis 代理双模块 / openrpc-mcp-server + TS SDK issue 史。

## 核心事实链

1. **spec 层无罪**:MCP 2026-07-28 规定 inputSchema 为 valid JSON Schema(缺省 dialect 2020-12),而 JSON Schema 2020-12 **允许** `type: ["string","null"]` 数组形——我们的原始 schema 是 spec 合法的。真约束在下一层。
2. **真约束 = Anthropic 工具校验器子集**:CC 注册工具前用自家 zod 校验 inputSchema,`type` 必须是单值枚举;数组形/对象形 type 直接拒,**且静默拒**(工具直接不见,CC 新版才在Unavailable 列表点名)。Hexis 的原话:"Sanitize the schema into what the Anthropic tool validator accepts"——实用契约 = spec 2020-12 ∩ Anthropic 校验子集。
3. **CC 按工具隔离**:一个坏 schema 只拒那一个工具,其余照常加载(hc_doc_set 被单独点名、28 个其余工具全在 = 实证)。Hexis 在代理层自己做同样的 per-tool 隔离(drop + log)。

## 先例策略对照表

| 先例 | schema 策略 | 对 herdr-mcp 的印证 |
|---|---|---|
| MCP spec 2026-07-28(basic/index.mdx JSON Schema Usage 节) | dialect 缺省 2020-12;组合关键字合法但建议限深防 DoS;$ref 非本地不自动解引用 | 我们裸传 OpenRPC $ref(display/size 指向不存在的 components)CC 容忍了,但这是**残留风险** |
| Bevel-Software/Hexis ★3.3k(packages/mcp-core/src/{schema-validity,proxied-tool}.ts) | 三件:①检测不修复(ajv 2020-12 元 schema + pattern 可编译检查,fail-open——校验器自身故障不算工具的错)②sanitize(本地 $ref 内联/非局部 $ref 降 `{}`;丢非标 format 只留 9 个标准值;顶层强 type:object;properties 非对象形强 {})③per-tool 隔离 | **修法同向**:顶层 object 包裹我们同款;他们的"必须能判定才报"纪律 = 我们的 lint 判例。他们明确列出 Anthropic 接受的 format 九值(date-time/time/date/duration/email/hostname/uri/ipv4/ipv6/uuid) |
| shanejonas/openrpc-mcp-server ★41(同域唯一前作) | **不映射 schema**:只 2 个通用工具(rpc_call/rpc_discover),params 用字符串化 JSON,作者注"claude seems to have issues with nested parameters" | 反面印证:松极点把复杂度全推给模型;我们的 typed 极点(31 工具真 schema)对 agent 人体工学优。OpenRPC→MCP 桥域内无成熟先例,我们属头部 |
| TS SDK issue 线(#745 闭/#2084/#2677 开) | zod-to-json-schema 曾发 draft-07 $schema 破坏 CC(SEP-1613 定 2020-12 缺省);ZodUnion 天然转 anyOf | **anyOf 是生态原生联合形**——我们 type 数组 → anyOf 转换与 zod 生态同构,修法正名 |

## 我们修法 vs 最优先例(Hexis)的差距清单

1. **$ref 悬空**:我们透传 OpenRPC 的 `#/components/schemas/Display` 等(目标不在我们 schema 内);Hexis 会内联或降 `{}`(客户端 resolve 失败 = 拒)。CC 今天容忍 = 侥幸面,非保证面。
2. **非标 format**:我们透传 `format:"uint64"/"double"`(OpenRPC 习惯);Anthropic 只收 9 标准值,Hexis 直接丢非标(format 非承重,丢了不改变行为)。
3. **自检缺失**:Hexis 在工具装载时跑元 schema 校验提前抓(带 owner 可读的 marker);我们只有 normalize,没有检测兜底。
4. **"any" 形**:无 type 时我们标 `{"type":"any"}`(CC 接受但非 2020-12 严格合法);Hexis 用 `{}`(空 schema = any value,任何 schema 位都合法)——规范正形。

## 裁定

- **0.8.4 修法方向正确**(type 数组→anyOf 与 zod 生态同构、单值直通、any 兜底),即时坑已闭。
- 差距 1/2/4 列入 herdr-mcp v2 队列($ref 降级 + 非标 format 剥除 + `{}` 替代 "any"——一次 normalize 升级收齐,半小时量级);差距 3(装载时自检)性价比低不排(CC 自身按工具隔离已兜底,我们的 28 工具实弹面就是检测)。
- 判例沉淀:**MCP 工具 schema 的实用合规线是"spec 2020-12 ∩ 目标客户端校验子集",按最严客户端设计**——桥层(OpenRPC→MCP)必须带归一层,裸透传 = 把上游的风格变成客户端的拒载。

锚:Bevel-Software/Hexis@b4271bfb(packages/mcp-core/src/schema-validity.ts:1-264, proxied-tool.ts:107-466);shanejonas/openrpc-mcp-server@main(src/index.ts:44-104);modelcontextprotocol/specification@7c223d30(docs/specification/2026-07-28/server/tools.mdx + basic/index.mdx JSON Schema Usage);typescript-sdk #745/#2084/#2677。