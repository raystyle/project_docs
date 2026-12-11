---
name: vault-2.2.2-lineage-2026-12-11
title: vault 2.2.2 血统核(OpenBao? → 实为官方 HashiCorp Vault 2.x)· 2026-12-11
status: active
date: 2026-12-11
tags: [research, vault, openbao, lineage, pier, w6, ccoe-agent]
---

# vault 2.2.2 血统核(2026-12-11)

> **工单**:vault 2.2.2 血统核(W4 队首件,gh 只读)。
> **起因**:lan-win 上 `vault version` 报 `Vault v2.2.2 (c56e7e67…), built 2026-11-11`;派单假设「官方 Vault 只有 1.x ⇒ 2.2.2 必为 OpenBao / 社区发行 / 伪装名」。
> **本文方法**:不做任何 lan-win 执行(非本岗面),只做 **github 公开仓对拍**;凡未实测者单列在「边界」。

## 一、裁定(结论先行)

**血统 = 官方 HashiCorp Vault 2.2.2,不是 OpenBao、不是社区发行、不是伪装名。**

**派单的核心假设不成立**:官方 Vault 在 2026 年**确有 2.x 版本线**。vault 仓 tag 表里 `v2.0.0`(2026-04-13 构建)→ `v2.2.2`(2026-11-11 构建)逐级存在,且 1.x 线并行到 `v1.21.4`。所以「2.2.2 不可能是官方」是**过期前提**。

## 二、证据链(五环相扣)

**① 报告形 = hashicorp/vault 的 `FullVersionNumber` 模板**

`version/version.go`(vault):

```go
fmt.Fprintf(&versionString, "%s v%s", binaryName, c.Version)   // binaryName 缺省 "Vault"
if rev && c.Revision != "" { fmt.Fprintf(&versionString, " (%s)", c.Revision) }
if c.BuildDate != "" { fmt.Fprintf(&versionString, ", built %s", c.BuildDate) }
```

⇒ `Vault v2.2.2 (hash), built YYYY-MM-DD` **逐字对上**。

**② hash 命中官方 2.2.2 tag**

`GET https://api.github.com/repos/hashicorp/vault/tags?per_page=40`:

| tag | commit |
| --- | --- |
| **v2.2.2** | **c56e7e670bd8c79104c27b6c10138226538a6db2** |
| v2.2.1 | 0e7c41b936218bd2401ab0f891c93bec10e2e8e4 |
| v2.2.0 | 2891bfd23893… |
| v2.1.2 / v2.1.1 / v2.1.0 | … |
| v2.0.4 → v2.0.0 | v2.0.0 = cf1ce4df8af6e323558bd5f8c37e771388cbc951 |
| v1.21.4 … v1.18.0 | 1.x 线与 2.x 线并行在册 |

报告里的 `c56e7e67` 就是 tag `v2.2.2` 指向的 commit 前 8 位。**这是全篇最硬的一环**。

**③ 构建日同源**

`gh get_commit hashicorp/vault c56e7e67` → `c56e7e670b`,message:

> "This is an automated pull request to build all artifacts for a release (#32197)" — Vault Automation · **2026-11-11**

⇒ 报告里的 `built 2026-11-11` 与官方 release 构建流水线日期**同日**。同形对照:`v2.0.0` tag = `cf1ce4df8a`,同类自动化构建 commit,2026-04-13。

**④ 发布说明在册**

`hashicorp/vault/CHANGELOG.md` 首段即 **`## 2.2.2` / `### November 12, 2026`**(构建 11-11、发版说明 11-12,时序合理);其 SECURITY/CHANGES 段出现 `auth/approle`、`secrets/kv`、`Transit (enterprise)` 等条目 ⇒ 三件在 2.2.2 里都在。

**⑤ OpenBao 侧逐个排除**

| 检验 | 结果 |
| --- | --- |
| `c56e7e67` 在 openbao/openbao? | **HTTP 422 "No commit found for SHA: c56e7e67"** ⇒ 不在 |
| OpenBao 自己的 v2.2.2 | tag 存在,但指向 **8c0322c042**(Release v2.2.2 by Jan Martens,**2025-05-29**)—— 版本号撞车、hash 与日期全不同 |
| OpenBao 最新线 | CHANGELOG 首段 **2.7.3(2026-11-19)**;v2.2.2 是它 **2025-05** 的旧版 |
| OpenBao 的版本报告形 | `internal/version/version.go` **硬编码** `"OpenBao v%s"` + `", committed %s"`(无 BinaryName 字段)⇒ 永远不会自称 `Vault`,也永远用 **committed** 不用 **built**;二进制名 `bao` |

⇒ **只要输出首词是 `Vault`、日期词是 `built`,就不是 OpenBao**(双判据,任一即可排除)。

## 三、落地(对 W6 Pier vault 面板的影响)

1. **不需要 OpenBao 探测分支。** 面板按 **HashiCorp Vault API v1** 打即可;2.x 未改 HTTP 面:`http/logical.go` 仍 `strings.TrimPrefix(r.URL.Path, "/v1/")`;Go client 模块路径仍是 `github.com/hashicorp/vault/api`(未升 v2 模块)。
2. **版本解析器要「容忍但不分叉」**:首词 + 日期词双正则留作**展示层兼容**(`^Vault v` / `^OpenBao v`),但**不**据此切 API 分支;真判血统靠 hash 对 tag 表。
3. **许可面记录一笔**:vault 仓 `LICENSE` = **BUSL-1.1**,Licensor **IBM**,Licensed Work「Vault Version 1.15.0 or later」(version.go 头已是 `Copyright IBM Corp.`)。内部自持使用属 Additional Use Grant 允许面;W6 面板只做内部运维面即可,别做成对外托管/嵌入。
4. **W6 探活三连**(建议):`GET /v1/sys/health`(version 字段)、`GET /v1/sys/seal-status`(sealed/t)、`GET /v1/auth/approle/...` 权限自检;KV v2 走 `/v1/<mount>/data/<path>`。
5. **若将来再遇可疑版本串**,判别法(照序):①首词 `Vault` vs `OpenBao`;②日期词 `built` vs `committed`;③hash 前 8 位打 `api.github.com/repos/hashicorp/vault/tags` 与 `.../openbao/openbao/tags`;④API 面探 `/v1/sys/health` 的 version 串。**版本号本身不能判血统**(Vault 2.2.x 与 OpenBao 2.2.x 撞车是真实存在的坑)。

**附:OpenBao 三项能力面(备查,本案不用)** —— `internal/builtin/credential/approle`、`internal/builtin/logical/kv`、`internal/builtin/logical/transit` 均在仓;官网 `website/content/docs/api/libraries.mdx` 与 `relatedtools.mdx` 载「**OpenBao intends to remain API compatible with HashiCorp Vault**」⇒ 若哪天真要迁 OpenBao,API 面基本平移,断点在版本报告形与二进制名(`bao`)。

## 四、验收

- [x] OpenBao 版本线/最新 release/版本报告形 —— 2.x 至 2.7.3;报告形 `OpenBao v…, committed …`
- [x] `c56e7e67` 归属 —— **hashicorp/vault v2.2.2**(OpenBao 无此 commit)
- [x] 官方 2.x 存在性 —— tag v2.0.0…v2.2.2 在册,1.x 并行至 v1.21.4
- [x] AppRole / KV / transit 支持面(OpenBao 侧)—— 三件俱在
- [x] 反假设分支 —— 已给出四步判别法(首词/日期词/tag 表/API 探活),供 W6 及后续复用

## 五、边界(不越界声明)

- **未在 lan-win 上执行任何命令**:二进制本身未验(`sha256sum` 与官方发布产物、`vault version -format=json` 全字段比对留给有 SSH 面的岗)。本文的「血统=官方」= **报告形 + hash + 构建日 三证同源**,不是「盘上文件已验证」。
- 若真要防「伪装名」(二进制自报假版本),唯一硬判据是**产物哈希对官方 release checksum**;本页不覆盖。
- 只读面:全程 `gh_*` + `api.github.com` 只读,未写任何外部仓;未触及 eve-ccoe 与组织私有仓。
- 不落任何凭据值:本页只出现版本号、commit hash、路径名 —— 这些均为公开信息。
