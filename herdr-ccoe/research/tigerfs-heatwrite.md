---
title: TigerFS 事故报告(为什么判死、以及它的思想还在哪里)
project: herdr-ccoe
type: research
tags: [research, tigerfs, postmortem, storage-seam, retirement-gate]
created_at: 2026-12-09
status: final(面向半年后的人)
anchors: [decision-0031, arch-card-0006, case-ledger]
---

# TigerFS 事故报告:为什么判死、以及它的思想还在哪里

> 写给**半年后、不知道今天发生过什么**的人。读这一篇就能明白:我们为什么评估过 TigerFS、为什么不能用它、以及它的设计思想现在活在哪里。
>
> **一句话结论**:TigerFS 的两个写面缺陷意味着**随时可能静默丢数据**,加上项目本身已休眠(没人会修),因此在生产链上判死、全栈拆除。**零生产损失**(判死时数据尚未进来)。它的思想被吸收进我们的 DAG 记录 schema。

## 1. 两个实测缺陷(不是论文,是复现记录)

### 缺陷一:fchmod 一律 ENOENT(上游 issue #74,v0.7.0 回归,main 未修)

实测形(lan-linux,挂载 /mnt/tigerfs,3 遍/组):

```
A组 os.open(O_CREAT|O_WRONLY,0600) -> fchmod(0644) -> write -> close
  A#1 open=ok0600 fchmod=FAIL errno=2 No such file or directory write=ok8B close=ok exists=True
  (A#2 / A#3 同形 —— 3/3 复现)
B组 原子替换(写 tmp -> os.replace):rename 成功、内容正确、tmp 清理正常,fchmod 仍 3/3 ENOENT
C组 对照 touch a && chmod 644 a   :chmod 3/3 ENOENT(连文件确实存在时也一样)
```

**意味着什么**:能写、能原子替换,**但不能改权限位**。凡是依赖 chmod / install -m / cp -p / 部分 git 落盘路径 / **AI agent 的文件写工具**(上游报告原文就点了这一类)的工作流,都会踩 ENOENT。

### 缺陷二:空文件生命周期 —— 建了之后自己消失(比 #74 更狠)

实测形(4 组 × 3 样本 = 12 个样本,形全一致):

```
t0      touch f -> stat 正常(mode=644 size=0),但 mtime 显示 1970-01-01、属主 root
t+60~90s     -> stat: cannot statx 'f': No such file or directory
             -> ls / cat 同形 ENOENT;readdir 命中 0 of 6
对照组       同窗口内有内容的文件(28B)不受影响,stat 正常、内容可读
```

**意味着什么**:**静默丢数据**。任何『先建空文件占位、稍后填内容』的流程(锁文件、临时占位、工具链的先 create 后 write)都会中招,而且**不报错**。对一个要在生产链上承载 agent 协作的文件系统,这是判死刑的缺陷 —— 比 #74 更致命,因为它连『能写』这个前提都不成立。

## 2. 一个项目面事实:它已经休眠了

| 指标 | 实测 |
|---|---|
| 最后功能 commit | `96d41a9fc6` **2026-06-02**(与最后一版发布同日) |
| 末次 commit | `fc7d11175f` 2026-11-03,内容 `chore(ci)`(**非功能**) |
| 距今 | **190 天无功能提交** |
| 单作者占比 | 572 / 584 = **97.9%** |
| open issue | **3 条,全零回应**;其中 #74 自 2026-09-21 起无任何回应 |
| 许可 | **MIT**(不是 BUSL;可自行 fork,但那是接手成本) |

**意味着什么**:上面两个缺陷**不会有人修**。#74 已经挂了三个月零回应,而我们新发现的空文件缺陷连 issue 都还没人去开。

## 3. 一条语义级不合:它给的接口形状和我们需要的不是一回事

我们的账本/事件面需要三件套:**追加写 + 乐观锁 + 多消费者**。TigerFS 的文件接口给不了:

| 我们需要 | TigerFS 实测 |
|---|---|
| 追加写 | **文件级没有 append**:`fuse/row.go` 只支持 offset 0 起写、整 buffer 替换;`nfs/ops_filesystem.go` 明写『writes replace the entire content』 |
| 并发安全 | **同文件并发写 = 整文件 last-write-wins**;全仓 `pg_advisory` 0 命中;`spec.md` 自述『No additional locking in TigerFS』 |
| 内容级乐观锁 | **无内容 CAS**;CAS 只用于 rename(『两个并发 rename 恰好一个成功』) |
| 持久化语义 | Fsync **是 no-op**(靠 Flush 落库) |

**意味着什么**:即便两个写面缺陷都修了,它的文件接口也**不适合当账本热写面**。它真正能给的是:版本历史/undo/savepoint(需目标库装 timescaledb)、rename 原子 CAS、按 user_id 的审计日志。这三样的正确用法是**队列与实验工作区**,不是账本。

## 4. 结论链(时间顺序,每步都有证据)

1. **三线研究红旗**:坑史/演进/图三线拉完,退役闸门三项全中 => 先判『不投产』(但允许受控实验);
2. **受控实测**:PG 18.7 + TimescaleDB 2.32.2 独立实例 + 0.7.0 二进制 + FUSE 挂载,跑 #74 探针与队列抢单(后者 5/5 通过:rename CAS 确实『恰好一个赢』);
3. **判死**:#74 3/3 复现 + 新发现空文件生命周期缺陷(12/12 一致)=> 两个写面缺陷,判死;
4. **全撤**:容器/卷/网络/挂载/二进制/unit/挂载点/反代 site block/DNS 记录**全部拆净**;保留 compose + .env + tarball + 镜像作为**重建依据**(重建 10 分钟);
5. **零生产损失**:判死时数据尚未进来,down -v 销毁的只是实验残留五张表。

## 5. 遗产(短的,但重要)

1. **退役红线判例**(`tooladopt/retirement_gate_is_redline`):>=6 个月无功能提交 / 单作者 >=95% / 关键 issue 零回应 >=30 天,**三项全中即判不投产**(≠判不用)。这条以后能挡住『下一个 Infisical』;
2. **存储中间件三探针判例**(`fs/storage_middleware_three_probes`):**权限位 / 原子替换 / 空文件生命周期**,缺一不可。以后评估任何 FUSE/NFS/对象存储网关/目录即队列产品,先过这三针;
3. **思想进了 DAG schema**:它那份『目录状态机 + frontmatter 依赖 + 调度』的建模被吸收 —— status 值域(todo/ready/blocked/doing/done/failed)、depends_on 对齐、新增 outputs、retry_count、savepoint 等效于 hc doc 的 version 号;
4. **一条防复活句**(写在 decision-0031 里):若将来真需要『执行型队列』,底座用 **PG 唯一约束 + 行锁**,**不是** TigerFS。

## 6. 给半年后的你:想重开它,先做三件事

任何『TigerFS 据说已经稳了,要不要再用』的主张,必须先解释这三条反向锚**为什么失效**,否则讨论不得进入『要不要投产』:

1. **190 天无功能提交**(更新数字,给出新的最后功能 commit 日期);
2. **#74 至今零回应**(或:已被修,给出修复 commit 与发版号);
3. **Fsync no-op + 无同路径并发写测试**(或:已被改,给出代码与测试锚)。

另:**空文件生命周期缺陷**当时未向上游提交 issue —— 若重开,第一件事是补一条最小复现。

---

## 附录位(待归位)

- 研究证据包:`research-tigerfs-heatwrite`(hc doc v1,四线 + 假设裁决表 + Q1–Q3 + 六维对位);
- 决策卡:`decision-0031`(含『不投产』准入标签、实验面禁令五条、退出条件五条、反证责任条款);
- 判例:退役红线 / 存储三探针 / verified 标签须带客体 / 四元限定(见 `case-ledger`);
- 外部资料(思想遗产):目录状态机 + frontmatter 依赖 + 调度 agent 那份实践资料,与死因**同卷归档**(立项的直觉、判死的证据、留下的思想,三段都在)。
