---
name: devops-precedent-benchmark-2026-12-11
status: done
date: 2026-12-11
tags: [research, precedent, registry, secrets, panel, agent]
---
# DevOps 五件方案业界先例对拍(gh 只读检索,2026-12-11)

> 口径:gh 只读直读仓库 README/docs/代码;非 gh 可证处标「未gh实证」。差距表由 commander 合成,本页只放事实。
> 相关既有页:[[dokploy-deploy]] [[dokploy-https]] [[herdr-ccoe/research/sops-vault-distribution-precedents]] [[adr-0004-vault-three-pillars]]

## 1. 本地 registry 单点
- **Harbor**(github.com/goharbor/harbor,CNCF):projects+项目级 RBAC、策略化 replication(过滤+自动重试)、可插拔漏洞扫描器(Trivy/Clair/Anchore,scanner 走 API+鉴权)、GC 作业(可排程、可选删 untagged、2h 保护区)、tag retention、不可变 tag、proxy cache(每项目、9 类上游、默认 7 天 retention)、P2P preheat(只对接 Dragonfly/Kraken,不自带 P2P 引擎)、quota、cosign/notation、SBOM、审计、robot account、LDAP/OIDC、webhook。单机 compose 服务:proxy/core/portal/registry/registryctl/postgresql/redis/jobservice/trivy-adapter/exporter/log。
- **distribution registry:2 proxy 模式**(distribution/distribution `docs/content/recipes/mirror.md` + `about/configuration.md`):`proxy.remoteurl`+`ttl`(默认 168h,0=不过期);**一个 cache 实例只能挂一个上游**;mirror URL 必须是域根(不能带路径);cache 集群每实例各自持有本地 cache(无共享);文档明确「cache 建议用 filesystem 驱动、不要 S3」;清缓存依赖 `delete: true`;GC 是离线 `garbage-collect` mark&sweep,需 read-only(或停机);`cache.blobdescriptor` 只支持 inmemory|redis。
- **GitLab container registry**(doc/user/packages/container_registry,administration/packages/container_registry):JWT token 认证(realm=/jwt/auth,token 5 分钟)、存储驱动含 S3(s3_v1/s3_v2 beta)、metadata database(开启后支持在线 GC/排序)、cleanup policy(按 tag 定期清理)、Geo 复制 registry、OCI 1.1 subject 显示 cosign 签名;无内建漏洞扫描(归 CI/security)、无 P2P、无 pull-through cache(另设 Dependency Proxy)。
- **对照基点**:我们 = distribution 基线(pull/push+htpasswd+S3 blobs);Harbor 是「distribution + 控制面(DB/portal/jobservice)」的功能全集;两者对 S3 后端的定位不同(我们=唯一存储,Harbor proxy cache/上游 cache 官方不推荐 S3)。

## 2. SOPS exec-env 零明文注入
- **Vault Agent**(hashicorp/vault `command/client/agent/config/config.go`):`auto_auth`(auth method+sink)、`sink "file"`、`cache`(可 persist)、`api_proxy`、`templates`(consul-template 渲染到文件/触发 command)、`env_template`+`exec`(子进程环境注入)、`exit_after_auth`、`template_config.exit_on_retry_failure`。信任模型:Vault 为在线权威,agent 内存持 token、文件 sink 落盘。
- **Docker secrets**(docker/docs `manuals/engine/swarm/secrets.md`):manager 经 mTLS 收密文→存加密 raft log→授权 task 解密挂 tmpfs `/run/secrets`;仅 swarm service 可用(standalone 容器不可);上限 500KB;可轮换/撤权;Windows 落盘明文。Compose `secrets`(compose-spec `09-secrets.md`):file/environment 源,挂 /run/secrets,无静态加密、无轮换。
- **ESO**(external-secrets/external-secrets):SecretStore/ClusterSecretStore(认证+端点)、ExternalSecret(data/target template/refreshInterval,控制器 reconcile)、PushSecret(回写);以集群级特权 deployment 运行(需最小权限)。
- **sealed-secrets**(bitnami-labs/sealed-secrets):kubeseal 非对称加密→SealedSecret 进 git,只有目标集群控制器可解(作者亦不可);scope=strict/namespace-wide/cluster-wide;密钥按 renewal period 轮换。
- **对照基点**:同为「文件形态密钥分发」,差别在信任锚:Vault/ESO=服务端在线签发;sealed-secrets/SOPS=离线加密、私钥只在目标机;Docker secrets=引擎内建但需 swarm。

## 3. multi-host agent 纳管
- **Portainer**(portainer/portainer + portainer-docs `advanced/edge-agent.md`):标准 agent=入站 9001,server 主动连 agent 代理 docker socket(legacy,官方推荐 edge);Edge agent=agent 反连轮询(默认 5s),EDGE_KEY base64 含 API URL/tunnel 8000 地址/指纹/endpoint id,按需开 tunnel(you-are-required 标志),5 分钟无通信则上报快照并关 tunnel;swarm 每节点都跑 agent。
- **Dokploy**(Dokploy/dokploy):**无 agent**,按 server 存 SSH 私钥、ssh2 直连远端 docker(terminal.ts/server.ts);多机部署、build 卸载到 build server、服务跨机迁移;一键回滚到上一次部署;Traefik 每 app 生成配置;MCP server 暴露 API。
- **Komodo**(moghtech/komodo):Core+Periphery;periphery 无常驻状态、主动建双向 websocket 到 Core,onboarding key+core 公钥 pinning+自动密钥轮换(`auto_rotate_keys`);Core 下发动作/取 usage/取日志;swarm 健康监控(nodes/tasks 与期望态比对,`send_unhealthy_alerts`);auto-update=poll 或 auto,按 digest 比对+全局 daily procedure;Procedures/Schedules/Webhooks 编排。
- **对照基点**:我们的 patch#6(server_id 路由 compose deploy + agent 只读心跳)最小;业界三形=入站代理(Portainer 标准)、反连 tunnel(Edge/Komodo)、无 agent SSH(Dokploy)。

## 4. 栈状态回填 + 心跳
- **Portainer**:`StackStatus`=Active/Inactive/Deploying/Error(`app/react/common/stacks/types.ts`);状态由部署动作写入(`api/stacks/stackutils/stack_status.go`:开始→Deploying,结束→Active 或 Error+message),不是持续 reconcile;edge 栈状态由 agent 上报(`api/http/handler/endpointedge/endpointedge_status_inspect.go`);UI 轮询(Deploying 时 3s refetchInterval)。事件订阅驱动栈状态:未gh实证。
- **K8s controller**(kubernetes/website `concepts/architecture/controller.md`):控制回路,spec=期望态/status=实际态,持续收敛(level-triggered),watch+resync,故障自修复。
- **Komodo**:swarm 整体 Healthy/Unhealthy 按「节点/任务是否匹配期望态」判定并出告警;镜像更新按 digest 轮询比对。
- **对照基点**:Portainer=部署结果事件写入;K8s=持续 reconcile;我们 patch#3=心跳+offline sweep(近似 lease 语义的补写),不与期望态比对。

## 5. 域名/证书接管
- **Dokploy**:domain 模型=host+https+`certificateType(letsencrypt|none|custom)`+`customCertResolver`(命名 resolver)+middlewares(validations/domain.ts、utils/traefik/*);ACME 走 Traefik static(acme.ts);有 certificate-conflicts 服务检测同域/custom-vs-letsencrypt 冲突;forward-auth 路由同套 certResolver;DNS provider 面板(Cloudflare/Route53/OVH…)。
- **Traefik dashboard**:纯只读可视化(api.dashboard/api.insecure 静态配置,`dashboard@internal`),看 routers/services/middlewares,不改配置、不管证书;生产必须挂 router+auth 并关 insecure。
- **joxit/docker-registry-ui**:静态 SPA(Riot)+nginx 单容器;`SINGLE_REGISTRY`、`NGINX_PROXY_PASS_URL`(规避 registry preflight 401 的 CORS 坑)、`DELETE_IMAGES`、仅 basic auth(浏览器弹窗)、删除只删 manifest 仍需 registry GC、S3 需配 CORS、catalog 有 1000 上限。
- **对照基点**:我们=traefik dynamic yml+泛证书+ts-cert-sync timer(离线文件分发);Dokploy=面板生成 traefik 配置+ACME 在线签发;Traefik dashboard 不接管证书;joxit 只做镜像面且无 SSL 概念(需反代前置)。
