# ai-ccoe 日结 2026-12-09(深夜补段:age 补链 + gist 桥修复 + 零余账清场)

> 接 [[ai-ccoe/tracking/day-closeout-2026-12-09]](晚段)。本段为深夜(21:00-01:00)增量,由「不要余账」指令驱动。

## 深夜完成链

1. **gist 桥修复(MCP delete 可用)**:根因=supergateway modern relay 每请求 spawn 新子进程,two-call token 存子进程内存 Map 必死。修=compose 加 `--stateful`(单子进程/session 粘性/30min TTL)。直连+穿网关双验 `"deleted":true`。
2. **网关粘性研究(误报澄清)**:agentgateway(Rust ★6.7k)是双层 session 设计——网关发 base64 路由令牌(内嵌四 target 子 session 绑定),客户端 session-id 不透传(源码显式剥离),网关自管各 target 上游 session。我此前"穿网关掉粘性"是探针用裸工具名(`create_gist`)路由不到(应带 `gist_` 前缀)的误报。网关自身另有 `backend.stateful`+`session_idle_ttl` 配置面(现用默认,已够)。
3. **Opengist 账号补全**:admin/admin + gistadmin/gistadmin(均 owner 内网弱形裁定),四键入金库(sops set --value-stdin);登录路由 `/-/login`,curl CSRF 是 cookie↔token 双提交对拍(gist 页 GET 必须带 -c 存新 cookie)。
4. **零余账清场(t54)**:12 项清零——redmap 四件(镜像/卷/别名/Caddyfile 备份)、fleet-proxy 19 件归档、infisical 站点证实已删、ch-mcp 404 取样错纠正、退役裸 IP 两处 fail-closed、判例镜像重生 112、金库回滚点、**判例 #113-#116**、dthack.io 死记录清理(A+AAAA 双删+四解析器负控)、9 件残留清(100KB)。
5. **age 补链完成(明日第一前置提前消)**:lan-linux/lan-ubuntu 装 age 1.2.1+sops 3.13.3;各生成自有身份(删 mac 私钥副本);rotate recipients 1→3;三机各自解 92 键;DEK 真换证明(明文 jq -S sha 不变+enc 块 h6 全变+旧密文负控 exit 128);SOPS_AGE_KEY_FILE 固化 bash -lc 实测。

## 判例增量(116 终态)

#113 probe/matrix_per_path_per_layer(逐路径×逐层码矩阵)· #114 vault/sops_direct_read_not_viable · #115 archive/permissions_and_sha · #116 tool/jq_on_yaml_silent_zero。

## t54 自曝四错(全修,有教学价值)

①commit 消息数字两错两次 amend;②age 负控规格自相矛盾(要求旧副本不可解又保留 mac 为 recipient)——正确负控入台账 #37;③幂等判据 grep 对注释行假阳性(keysmith 拦住)——判据须区分注释态/活跃态;④报告措辞缺陷两处。

## 提交链(177,f2118df→bb6f1f1,无 remote)

4232184(代码/判例#113-116/156+242 测试)→ 5666479(数据:判例 112 镜像/glossary status)→ bb6f1f1(台账并格)。commit 消息 stdin heredoc 形(`git commit -F -`)定为默认。

## 明日队列(更新)

1. **五机 profile 分册**(新首位;今晚 rotate 链=模板第一段)
2. **巡检 HTTP 判据立项**(t54 查明:巡检面无路径能力,RegEntry 加 health:{path,expect} 属判据语义变更,须差分清单过目;falco /healthz、vuln-db /health、pve-mcp /healthz 判据已 note 固化)
3. dthack.io 剩 5 条=活入口保留(台账 #38 防顺手清)
4. push 批(仓库无 remote——补 remote 是 owner 决策)

关联 [[ai-ccoe/reference/standard-alignment]](age gap #1 已消)。
