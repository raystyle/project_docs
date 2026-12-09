# 标准对齐:个人多机凭据方案(SOPS+Age / Vault / Tailscale)× 我方实况

> 对照对象:通用参考方案「个人多机完整方案(Mac/Win/Ubuntu 开发机 + LAN 服务器 + 云服务器)」——Tailscale 组网 + Docker Vault 中心分发 + SOPS/Age 配置进 Git + 多接收者 + exec-env 工作流 + Vault SSH CA。
> 我方实况基线:2026-12-09 双盘点([[herdr-ccoe/reference/asset-inventory]] + 仓内 credential-inventory)+ ⑤面修复实战。本文是差距账+裁定记录,不是照抄改造单。

## 总判

**骨架已落地且多数维度超出参考方案;未到「成标准」的完成线**——差三块:age 分发面(8 台断链)、⑤面渲染链、派生键声明。参考方案可直接采纳的点只有一个半:多接收者 updatekeys 流程(半个:以 `.sops.yaml` 文件形不适用,流程语义适用)、SSH 收敛方向(Vault CA 或等效 restrict)。

## 逐节对齐

### 1. 网络基础(Tailscale)——✅ 已落地且超出
| 参考方案 | 我方实况 |
| --- | --- |
| 加入同一 Tailnet | 13 台在网,三面零差异(登记=在网=ssh 可达) |
| 公网零暴露端口 | split-horizon:公网 NXDOMAIN 属设计;*.ts.d3fend.cn 内部解析 |
| — | **超出**:自建控制面(headscale@tc-bj + DERP 经 caddy)+ MagicDNS 13 + extra_records 23 + 四 Caddy 入口分层(linux2 唯一 TLS 终点) |
| — | 注意项:5 云机 relay-only;hs.d3fend.cn 反代位未定位 |

### 2. 中心 Vault(Docker)——✅ 落地,形态更重,但**主从关系与方案相反**
| 参考方案 | 我方实况 |
| --- | --- |
| dev-mode + root token | **不用 dev-mode**:raft 单机 + 5 unseal key + AppRole(vault-migration 案 A,无人值守) |
| Vault 为中心,SOPS 配置进 Git | **反**:SOPS 金库(~/.ccoe/vault.yaml,87 键)是唯一真源;Vault 39 键 ⊂ 87(补充面) |
| 加密配置提交私有 Git 多点冗余 | **裁定分歧**:金库永不进仓(仓内 sops 文件=0;防 git 面扩大泄露面)。代价=无 git 冗余,金库靠 ~/.ccoe 备份(当前 20 份 .bak 是债,待清) |
| vault.ts 域名可达(lan-linux2:18200,307→ui) | ✅ |

### 3. 跨平台 Age——⚠ **最大 gap(第一前置)**
| 参考方案 | 我方实况 |
| --- | --- |
| 各机统一 SOPS_AGE_KEY_FILE | lan-mac 唯一在位;**8 台断链**:tc-hk/tc-bj/ali-bj/lan-pve(root) 空壳 + lan-ubuntu/pi-server/glkvm/immortalwrt 无身份 ⇒ 明文 .env 兜底 |
| .sops.yaml 多接收者 + updatekeys | 未成文(gap#3);且 `loadVaultTree` 对非 string 值静默丢键 ⇒ updatekeys 前置校验:decrypt 键数 == loadVaultTree 键数 |
| — | **超出**:profile 契约 + `ccoe env render --check/--write`(缺键硬失败/0600 原子写/零值 stdout)+ `--on` 远程渲染(值走 stdin→hc file write) |

### 4. 工作流(exec-env vs 渲染道)——✅ 同目标不同形,我们更重
| 参考方案 | 我方实况 |
| --- | --- |
| `sops exec-env enc.yaml 'cmd'` 直跑 | 渲染面:金库→~/.config/ccoe/env/*.env(0600)→进程注入(eve-dev-env.mjs 启动链 check→write→exec) |
| Compose 里 sops exec-env | compose env_file 消费渲染产物(不把 sops 塞进容器) |
| — | **超出**:五面管道(①金库②渲染③CLI 门④服务端⑤客户端)+ 两段探针(反代段+协议段 initialize)+ 轮换三步硬约束 + 泄露暴露域分级判例(#110) |
| — | **缺**:⑤面(settings.json env)无渲染链——今晚 401 事故实证:三机三态(mac 新/win 旧/两台缺位),每新增客户端消费面必须手工进轮换清单;派生键(OPENOBSERVE_AUTH_TOKEN=Basic(root))未进 profile derived_from 声明 ⇒ root 轮换后静默漂移 |

### 5. SSH——❌ **低于参考方案**
| 参考方案 | 我方实况 |
| --- | --- |
| 私钥入 SOPS,运行时临时挂载 | ssh_fleet_private 在金库(同思路) |
| Vault SSH CA 短期证书(推荐) | **未做**:长期共享密钥——单指纹 8 机 9 账号(含 root×3),86 公钥零 from/restrict/command;authorized_keys 777 两处 |
| — | 待决策高②:收敛方向 = restrict 先行(成本低),CA 模式为终态 |

### 6. 日常速查(我方等价命令)
| 场景 | 我方命令 |
| --- | --- |
| 编辑金库 | `sops ~/.ccoe/vault.yaml` |
| 渲染 profile | `ccoe env render --profile <p> --check/--write`(远端加 `--on <m>`) |
| 会话启动带 env | `npm run dev`(经 eve-dev-env.mjs 门) |
| 更新接收者 | **待成文**:`sops updatekeys` + 前置键数校验 |
| 轮换 | 三步硬约束(服务端+写回金库+消费方,缺一不合格)+ C1-C5 消费面清单逐端行为验 |

## 落地序(明日批)
1. **age 补链**(lan-linux/lan-ubuntu 优先)——参考方案 §3 的直接落地,8 台明文 .env 的根
2. **五机 profile 分册**——今晚 lan-win 单机模板(渲染道→注入→探针)复制五机
3. updatekeys 流程成文(含键数校验)
4. 两段探针自动化进 runbook(轮换后/工位机开机自动跑)
5. SSH 收敛(restrict 先行)

## 已超前清单(不因对齐而回退)
单金库真源 / profile 契约硬门 / 远程渲染道 / 轮换三步+行为验+暴露域分级 / 每消费者最小权限凭据(rustfs per-app 待收 per-bucket)/ 判例账 112 条坑史 / 零值投影纪律。

关联:[[ai-ccoe/inventory/tokens]](五面管道)· [[ai-ccoe/inventory/secrets]](age/SSH 实况)· [[ai-ccoe/tracking/day-closeout-2026-12-09]]。
