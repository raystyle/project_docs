# 会话自省(第 3 轮,2026-12-01)

> [迁移归档] 原仓内路径 D:\repos\vuln-db-server\docs\self-reflection-3.md;2026-12-06 gov 第四轮文档边界建设迁入 vault(过程记录身份)。原文保留不追改。

主题:服务构建 / 数据事务 / 数据业务三工位边界,与 workspace 仓的同步机制。

## 一、量化画像(窗口 2026-12-01 全天)

### server 仓(9 commits,全部一次通过无返工)
f8e34ee 净化(bin 定名/命令标准化/bearer 门)→ b429537(bind mount)→ e9c1fae
(死引用清查)→ 1d5a33a(bind 参数修复)→ 764d780(事务原子性)→ 732cce0
(canonical 对齐+缓存)→ 5a24718/ee9fa4a/d68959c(派生物同步)。

### workspace 仓(15+ commits,Dockerfile.airflow 改 9 次、compose 改 7 次)
11-30 深夜连续 8 个 docker 相关 commit(rust 编译进镜像→去除→再 multi-stage
编译回来)是**设计反复**信号:airflow 容器要不要编译 Rust CLI 摇摆了三轮。

## 二、信号分类

| 信号 | 实例 | 判定 |
|---|---|---|
| 架构裁定(×4,同向收敛) | bin 名 vuln-db-rs;端口 8001/8002;seed/cli-builder 归 workspace;bind mount | 方向已定,缺 ADR 固化 |
| 术语纠正(×2) | "pip→uv";"seed 是 workspace 的活" | 概念漂移已纠 |
| 重复指令(×2) | 两次"清理死引用"各发现新遗漏 | 说明第一轮清理用 grep 而非体系门,后引入 system-lint/graph 后闭环 |
| 用户中断(×1) | Rust etl 子命令 | 方向纠正:清洗脚本该用 Python(pydantic+SDK),Rust 不重复造清洗面 |

## 三、三工位边界(本轮固化)

| 工位 | 仓库 | 职责边界 |
|---|---|---|
| **服务构建** | vuln-db-server | 二进制/镜像/API/MCP/密钥/数据卷(lan-linux 部署);**不含数据** |
| **数据事务** | vuln-db-server(Store) | 签名链/不变量/账本;所有写路径唯一实现,数据怎么进怎么变 |
| **数据业务** | vuln-db-workspace | 编排(airflow DAG 在线形态)+ 离线形态(python 清洗脚本)+ 铜层数据;**纯远程接口操作,无本地 docker 数据面** |

两种工作形态(用户裁定,已落地):
- **形态 1 离线**:`tools/seed_import.py`(pydantic 清洗 → SDK push_stream →
  /import/jsonl);实测 4744 条入 lan-linux 生产(4595+118+31,integrity 绿)
- **形态 2 在线**:airflow DAG(同一 API 管道,单一写入口铁律不变)

## 四、本轮踩坑固化(新修正模式)

| 模式 | 信号 | 固化为 |
|---|---|---|
| NDJSON 无尾换行 | push_stream failed:1 全零插入(model_dump_json 不带 \n,4744 行连一行) | SDK _gen 自动补 \n + docstring 契约;seed_import 生成器注释 |
| 命令行参数静默丢弃 | mcp bind 参数曾被忽略(旧部署能跑纯属巧合) | 参数>env>缺省三级优先;教训:**参数与缺省值相同时测试不出参数失效** |
| 跨仓 breaking 只知会不验证 | SDK token 字段加后靠 t5h 下轮重建才发现 | 跨仓接口改动须附"对拍验证请求"(重建 cli 镜像实测) |
| 脚本级 10053 误诊 | 一度当网络问题,实为 NDJSON 一行导致的下游连锁 | 现象归因先看协议层再看传输层 |

## 五、落地与验收

- 落地:seed_import.py(形态 1 入口)+ SDK 换行修复;workspace 侧 docker/
  vuln-db-cli 冗余构建面待清(裁定:纯远程接口操作,airflow 镜像保留,seed/
  cli-builder 面收敛为"装 uv+pydantic+SDK 的轻容器或宿主脚本")
- 验收:Rust store 36+11+25 绿;Python 272 绿(12 errors 为 SDK 端口测试
  环境残留);system-lint 0 findings;graph 25 边同步;lan-linux 生产
  stats 4595 + integrity ok:true
- 遗留:bronze/aipts_poc 双份(D:/repos/vuln-db 与 workspace 各一)——
  应以 workspace 为准,旧仓归档;workspace Dockerfile.airflow 9 次改动
  的摇摆需在清 docker/ 时一并收敛(见上表"数据业务"行)

## 六、下一轮

1. workspace 清理(docker/Dockerfile.seed、vuln-db-cli/ 冗余构建面)后,
   三工位 ADR 入 docs/adr.md(把本文件第五节表格升格为正式裁定)
2. seed_import.py 挂 CI 冒烟(本地起 api → 导入 10 条 → integrity)
3. 在线形态(DAG)与离线形态汇合同管道的对拍测试(ledger 里 actor
   区分 offline-seed / airflow,验证账本溯源两条形态可区分)
