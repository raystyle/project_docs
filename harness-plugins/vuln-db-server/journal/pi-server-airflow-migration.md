# pi-server Airflow 迁移部署记录(vuln-db-server ADR-025 配套,2026-12-08)

**status**: accepted
**执行**: ccoe(t79)远程执行;**部署位 = pi-server(tailnet 100.64.0.9,独立节点非 lan-pve)**,目录 /opt/vuln-db-airflow,compose 真源 ccoe_cli/infra/vuln-db-airflow(commit 19c2c81)。

## 终态验证(全绿)

- 四容器:postgres/init(Exited 0)/webserver/scheduler(healthy)
- webserver http://100.64.0.9:8090 tailnet-only(LAN 面实证拒——物理绑定收敛,无 headscale ACL 需求)
- 容器→rustfs 100.64.0.5:9000 连通(403 认证面)/ 容器→vuln-db API 100.64.0.4:8001 health 200
- lan-linux 旧 airflow 三容器退役(app+postgres 留守);airflow 元库全新(历史 run 不随迁,旧 postgres 卷可回滚)

## 判例(上游已修)

1. **pi-server 出网 88 LAN 单向玻璃**:88 网段不可达——endpoint 全走 tailnet IP(rustfs 100.64.0.5:9000 / API 100.64.0.4:8001)。compose 容器 DNS 判例:直连 IP。
2. **Dockerfile.airflow ENV PIP_INDEX_URL→ARG PYPI_INDEX**(vuln-db d5be0e3):ENV 恒赢宿主环境,pi-server 线路 tuna 不可达时部署位无法覆盖;ARG 形 --build-arg 即可。
3. iron 4.6G rsync 同步 + 传 S3 中转流程衔接:queue_drain 后续在 pi-server 消费。

## 后续(S3 队列第二小步)

RustFS 条件写(If-None-Match)+ chunked transfer 实弹验证——跑在 pi-server 容器(boto3+endpoint 已就位):enqueue/claim 四语义打通。
