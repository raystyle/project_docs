# HTTP→S3 采集传输稳定性研究(vuln-db-server ADR-025,2026-12-08)

**status**: accepted
**裁定**: 用 SpooledTemporaryFile 阈值缓冲,不裸传流——"S3 中转"是目标,"流式"不是;本地缓存合法(用户 2026-12-08 追加裁定)。

## 标准形(Python 采集侧)

```
iter_content(1MB) → SpooledTemporaryFile(max_size=64MB) → upload_fileobj
```
- kev/epss(2-3MB)纯驻内存零落盘;ghsa/nuclei tarball 溢出落系统临时盘(业界共识:rclone copyurl 与三个生产先例同判定——裸流省不掉重放问题)
- boto3 必配:Config(read_timeout=, connect_timeout=, retries=5)

## 坑清单(带出处)

- 非 seek 流 multipart 重试挂死(botocore):SpooledTempFile 包裹修
- chunked transfer 被 S3 兼容实现拒(aws-sdk-rust #623/botocore #911):SpooledTempFile 给 Content-Length
- 上游断流(CISA 403/GitHub 限流实测):下载段独立重试(immutable tag 键整重传幂等)
- gzip 中途损坏:complete 前校验(长度/解压测试)
- 断点续传不要:对象是 immutable tag 键,失败整重传即幂等

## RustFS 首验项(合并)

条件写 If-None-Match + chunked transfer 支持面,一并验。
