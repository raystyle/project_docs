# S3 直采设计稿(vuln-db-server ADR-025 修订,2026-12-08)

**status**: draft(设计稿,待用户过目后进 impl)
**裁定**: 采集不留本地文件——git mirror/git pull 机制整个退役,DAG 采集 task 直采进 S3。

## 各源直采通道

| 源 | 旧(本地 mirror) | 新(直采 S3) |
|---|---|---|
| ghsa | git clone/pull advisory-database | GitHub tarball API 流式直传 `iron/ghsa/advisory-db-{tag}.tar.gz`(tag 用最新 release tag,替代 git 水位) |
| nuclei | git clone/pull nuclei-templates | 同上 `iron/nuclei/templates-{tag}.tar.gz` |
| kev | curl 本地 feeds/ | CISA 镜像源(raw)流式直传 `iron/feeds/kev-{date}.json`(镜像可达已验证) |
| epss | 下载 gz | FIRST 全量 gz 流式直传 `iron/feeds/epss-{date}.csv.gz` |
| aipts | 仓内 bronze(随 git) | 保持仓内(git 基线天然版本化,不进 S3 采集流) |

## S3 键规范与水位

- `iron/{source}/{artifact}-{tag-or-date}.{ext}` immutable 原始件,tag 命名天然幂等(同 tag 直传跳过 = up-to-date,替代 git pull 判空)
- `queue/pending/{id}.json` 条件写;metadata 带 {source, s3_key, tag},done/ 查重判已处理
- `.watermark` 文件退役(tag/date 键即水位)

## 采集 task 形

```
fetch_to_s3(source, url, s3_key):
  if s3_exists(s3_key): return "up-to-date"
  s3_put(s3_key, http_get_stream(url))   # 流式零本地
  queue.enqueue(ingest_file, {source, s3_key})
```

## queue_drain 消费(零本地)

claim → s3_get 流式 → tar.gz 内存解包逐文件 → 清洗器流式形
`scan_stream(files: Iterator[(name, bytes)])`(从 scan_dir(Path) 扩)→ SDK 入库 → complete。

## 退役清单

`/opt/vuln-db/data/iron` mirror 全族(git_sync/watermark/本地 feeds)。

## 验证锚

- ghsa tag 直传 → drain 清洗入库,本地零新增文件
- 同 tag 重跑 up-to-date(幂等)
- RustFS If-None-Match 条件写首验项
