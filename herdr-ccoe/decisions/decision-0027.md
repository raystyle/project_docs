---
adr: true
title: infisical-experiment-stage1
status: accepted
date: 2026-12-08
tags: [decision, adr, vault, infisical, experiment]
---

# infisical-experiment-stage1(自托管 Infisical 第 1 段试验立项)

## 背景

迁移收官(2026-12-08,见 [[decision-0026]])后恢复金库线:在 lan-linux2 上以自托管形部署 Infisical,作为"新金库第 1 段"试验面。

[[decision-0006]](2026-12-03)裁定金库形态维持 SOPS+age,并明确否决当期的服务器型方案(OpenBao/Infisical/Vault),同时留了三条迁移触发器(决策 4):①需要短期动态凭据(TTL token、按会话发云密钥);②需要按路径 ACL(agent 只能取某几组);③出现第二个操作者。[[decision-0021]] 备选段重申该裁定"免重考,触发器未满足"。

本次立项的性质因此必须写清:**这是对 0006 决策 4 触发器的实证评估,不是对 0006 的推翻,也不是金库迁移的开工令。**

## 决策

1. **试验非替换**。SOPS+age(`~/.ccoe` 单文件 vault.yaml + age 身份链)仍是唯一现役凭据源,本试验期内不动、不迁、不并行双写。Infisical 是新增的并行试验面,试验失败/否决时直接下掉,现役面零回滚成本。
2. **试验目标 = 三项能力实证**,逐项对应 0006 决策 4 的触发器:
   - 自托管多租户(项目/环境/机器身份分层是否可用、是否值这份运维代价);
   - 动态凭据(TTL token / 按会话签发是否落地可用);
   - 按路径 ACL(agent 只能取某几组凭据,是否比现役 grant/secrets set 面更细)。
3. **试验结论出来才谈是否重开 [[decision-0006]]**。结论形:三项能力逐项"满足/不满足触发器 + 代价(运维/备份/secret zero 存放)";若不满足,本 ADR 记为否决性结论并下掉实例,0006 维持不动。
4. **部署位**:lan-linux2 的 `/opt/infisical`,compose 形(backend `infisical/infisical:v0.167.23` + `postgres:16.16-alpine` + `redis:7.4.12-alpine`,双 volume `pg_data`/`redis_data`),绑定 `100.64.0.5:8080`(仅 tailnet IP,不暴露 0.0.0.0)。
5. **secret zero 纪律**:Infisical 自身的 `ENCRYPTION_KEY`/`AUTH_SECRET` 是新的根秘密链,其留档只经现役金库(`grant`/`secrets set`,隐藏输入),不进 git、不进明文文件、不回显值。

## 实施状态(滚动)

- 2026-12-08:`/opt/infisical` 的 compose 与 `.env` 已就位(键齐:ENCRYPTION_KEY/AUTH_SECRET/DB_*/REDIS_URL/SITE_URL,均非空),`docker compose config -q` 通过;但**镜像两次拉取失败**(docker hub 大层 TLS handshake timeout),从未成功启动过——零容器、零 volume、无 DB 迁移痕迹。阻塞项=镜像落地(后台长超时重试 + 从可拉取舰队机 `docker save | ssh | docker load` 平移)。
- 8080 空闲,与 brain:3000 / rustfs:9000-9001 / caddy:80:2019 不冲突;资源面充裕(848G 磁盘空闲、14Gi 可用内存)。

## 备选方案

- **直接改 0006 为迁移开工**:否——三项触发器仍是"待实证"而非"已满足",先验再裁,避免运维代价先付。
- **配 registry mirror / 改 dockerd 以解拉取**:否——会重启 docker daemon,冲击同机 pin 面(brain / rustfs / fleet-proxy),代价与收益不配;改走镜像平移。
- **同机再起 Mongo 栈(0006 原文所述形态)**:不必——现版本 compose 只需 PG + Redis,按实测形不按旧文描述。

## 后果

- 正向:触发器从"纸面三条"变成可实测三问;试验面隔离在单机单 compose,失败成本=一次 down。
- 负向/挂账:新增一个 7×24 服务面(备份、升级、secret zero 轮换都在待建清单);试验期内**两套凭据面并存**,须守"现役只读、试验只试验"的纪律,不出现双写。
- 收口条件:三项能力结论落纸 → 重开 0006 或不重开(二选一),不留中间态。
