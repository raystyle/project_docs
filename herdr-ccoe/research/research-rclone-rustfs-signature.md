---
title: rclone × RustFS SignatureDoesNotMatch 根因研究(rclone 1.76 obscured 不 reveal)
tags: [research, rustfs, rclone, backup]
---

# rclone × RustFS 签名失配根因(2026-12-04)

## 症状

rclone 1.75/1.76 对 RustFS(1.0.7 与 main 镜像同)全部 403 SignatureDoesNotMatch;aws CLI v1、botocore、手搓 SigV4 全通。官方文档四因(签名版本/代理改头/路径风格/版本 bug)均不命中——直连无代理,SigV4,provider=Other + force_path_style=true。

## 破案链(三锤定音)

1. **wire 捕获 + SDK 签名日志**:`--s3-sdk-log-mode Signing` 拿到完整 canonical request;按 canonical 用配置明文 secret 手算签名 ≠ wire 上的签名。但**用 rclone obscure 后的字符串当 secret 手算 = wire 签名精确对上**(0ee6a434…)。
2. **同 wire 手签发服务端 200**:同样的头、同样的 canonical、明文 secret 签的请求被 RustFS 接受——服务端签名实现无罪,客户端 secret 值有罪。
3. **配置形对拍**:env 注入(`RCLONE_CONFIG_SIGTEST_SECRET_ACCESS_KEY=明文`)通;配置文件写 obscured 值不通;**配置文件写明文通**。

## 根因

rclone v1.75/1.76(SDK 日志佐证 1.70.1 同)对 `rclone.conf` 里的 `secret_access_key` **不再自动 reveal obscured 值**——把 obscured 字符串(如 `rzNKia1XmM…`)当明文 secret 参与 SigV4。老教程("rclone obscure 后填配置")全变坑。

## 正解(部署形)

配置文件直接写**明文** secret + `chmod 600` 文件权限保护;或走 env(`RCLONE_CONFIG_<NAME>_SECRET_ACCESS_KEY`)。官方文档形:`provider = Other` + `force_path_style = true` + `region = us-east-1`。

```ini
[brain-backup]
type = s3
provider = Other
access_key_id = rustfsadmin
secret_access_key = rustfsadmin
endpoint = http://127.0.0.1:9000
region = us-east-1
force_path_style = true
```

## 附带发现

- RustFS 1.0.7 线上跑的是**默认凭据对**(rustfsadmin/rustfsadmin,服务启动日志 WARNING 自证);金库里另有一对 hex 凭据从未生效(creds 判例:首启后才写 .env 不重种)——重种挂账(须清数据目录重启,破坏性,单独一轮)。
- RustFS main 镜像起隔离容器:需 `-u 0` + 777 /data(flexi_logger 权限面),main 已带新 gateway 栈。
- min.io 下载 410 Gone(MinIO 归档),mc 无处取;apt 的 mc 是 Midnight Commander。
- rclone SDK 调试开关 `--s3-sdk-log-mode Signing` 是签名问题破案利器(吐完整 canonical + string-to-sign)。


## 备份路线改判(2026-12-04,用户裁定)

rustfs brain-backup 桶路线**退役**,vault 备份改 **git 推送**:`lan-linux2:/opt/brain/vault` 整目录(含 .git 全历史)→ GitHub `raystyle/project_docs`(public,用户裁定)。

- 推送形:deploy key(`/root/.ssh/vault_docs_ed25519`,read-write,SSH 别名 github-vault,IdentitiesOnly)
- 定时:`/usr/local/bin/brain-vault-sync.sh` + cron 每 10 分钟(vault autocommit 15s 防抖先落,脚本只 push;本地干净则 no-op)
- 三台 rclone `brain-backup` remote 已撤(用户指令);备份脚本/cron/残桶(`vault` 桶是 rclone --backup-dir bug 产物)全清
- 敏感扫描过仓:唯一命中 `192.168.x.x` 为占位符,非真值
