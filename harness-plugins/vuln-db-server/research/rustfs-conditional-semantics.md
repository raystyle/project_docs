# RustFS 条件语义实测(vuln-db-server S3 队列适配,2026-12-08)

**status**: accepted(实弹:grant 凭据直连 RustFS,四语义全链绿)

## 语义面实测表

| 语义 | RustFS 表现 | 队列用法 |
|---|---|---|
| PutObject + If-None-Match(新 key) | ✅ 创建;重复 412 拒 | enqueue 创建幂等 |
| copy_object + CopySourceIfMatch + IfNoneMatch | ✅ 双条件;重复 412 拒 | claim 竞态锁 / complete 留痕 |
| PutObject + If-Match(**新 key**) | ❌ NoSuchKey(参考件假设差异) | claim/complete 改走条件 copy |
| PutObject + If-Match(已存在 key) | ✅ | renew/lease 元数据写 |
| delete_object 幂等 | 静默(二次无错) | 不用作锁 |

## 适配判例(写进 s3_queue.py)

- claim:pending→claimed 走条件 copy(源 IfMatch + dst IfNoneMatch),成功者写 lease(claimed 已存在,If-Match 可用)后删 pending;claimed lease 过期重投走 If-Match 改写
- complete:claimed→done 走条件 copy(现取 claimed etag,dst IfNoneMatch 防重复);不再用调用方 etag(lease 改写后漂移,PreconditionFailed 判例)
- 竞态锁由 dst 的 IfNoneMatch 承担(双 worker 只一胜)

## 生产桶

vuln-db-server-grant-smoke(grant-smoke 冒烟桶同形);正式桶建 queue/ 前缀即可。
