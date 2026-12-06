---
title: tlm-round2-ghmcp-post-s3-deploy
tags: [gh-mcp, telemetry, openobserve, post-deploy, refine]
---

# gh-mcp 遥测第二轮:v0.5.1 S3 持久层上线后回验(2026-12-06)

## 查询形(判例:六 org 分库,gh_mcp 独立 org;traces 走 REST `?type=traces`,MCP SearchSQL 吞 type 参数)

- org `gh_mcp`,窗口 24h(µs 时间戳),服务端 lan-linux 本地 curl
- `GET /api/gh_mcp/_search?type=traces`;字段名是 `span_status`(不是 status/status_code——400 报错建议列表给出)
- 聚合形:`GROUP BY operation_name`、`approx_percentile_cont(duration, 0.95/0.99)`

## 数据指纹(24h 窗,2026-12-05 12:50 → 12-06 ~09:30 UTC)

**流量面**:979 UNSET + 22 ERROR span;工具调用 n:get_file_contents 149 / search_repositories 36 / initialize 26 / search_issues 24 / search_code 21 / **graph_build 7** / get_issue 8 / search_commits 7 / graph_query 3 / graph_list 1。

**graph_build 时间轴(与部署排障史逐条对上)**:

| ts UTC | 耗时 | 状态 | 事件 |
|---|---|---|---|
| 12-05 12:50 | 38.6s | ✅ | 研究轮首镜像(clone+extract 全路径) |
| 12-05 13:21 | 469.5s | ✅ | bgahagan 大仓首建(p99 极端值来源,一次性) |
| 12-05 14:42-14:44 | 1.8/3.1s | ❌×2 | v0.5.0 rebundle shallow 炸(P19) |
| 12-05 15:05-15:06 | 6.7/1.8s | ❌×2 | 毒缓存目录 + 旧 schema 库(P20) |
| **12-05 15:08** | **2.4s** | **✅** | 收官还原(graph_e4c43760,S3 镜像路径) |

**p95/p99(ms)**:search_code 6132/9638(GitHub code search API 上游慢);get_file_contents 1982/3880;search_issues 2010/2424;search_repositories 1648/3085;graph_build p95=469s(n=7 被大仓首建拉爆;还原态实值 2.4s——**镜像还原 vs 首建 = 2.4s vs 38.6s,15.6× 加速,生产可见**);graph_query 691。

## 判定

1. **S3 持久层上线零回退**:22 个 ERROR 全落于 14:42-15:06 部署排障窗(P19/P20 已修),15:08 起零错误;GET ×8 错误同窗(容器重启探活),非独立问题。
2. **decision-0001 后果兑现**:refetch/LRU/GC/还原生产全绿;15.6× 加速 = 决策正面后果的数据指纹。
3. 469s 大仓首建是 BUILD_TIMEOUT 内正常 worst case,镜像后同仓复用不再出现——非优化目标。
4. search_code p99 9.6s 为 GitHub API 固有,不属本项目优化域(与首轮结论一致,[[tlm-findings-2026-12]])。

## 下轮入口(回验锚)

- graph_build 稳态 p95(排除首建样本)应 <10s(还原路径);再现 >60s 稳态值 = 镜像未命中率高,查 ls-remote/HEAD 漂移。
- 错误签名按小时桶突刺 = 新 bug 定位法,对照 git log 同窗提交。
- 首轮两 bug 状态不变(httpx 单位已修 0.4.4 面;default org 旧数据归 t79)。
