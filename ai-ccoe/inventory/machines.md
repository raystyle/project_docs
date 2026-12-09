# 机器资产登记(13 台)

> 解耦自 [[herdr-ccoe/reference/asset-inventory]] §1(2026-12-09 实勘;三面零差异:登记 13 = tailnet 13 = ssh 13)。IP/网络面另见 [[ai-ccoe/inventory/network-ip]];凭据落点矩阵见 [[ai-ccoe/inventory/tokens]] §消费面。

| 机器 | tailnet IP | OS | 角色 | 凭据面状态 |
| --- | --- | --- | --- | --- |
| lan-mac | 100.64.0.11 | macOS 26.6.2 arm64 | 人机主工位 + herdr GUI/core | 9 文件(settings 44 键);⑤面已修 |
| lan-win | 100.64.0.3 | Win11 LTSC 26100 | Windows 工位 + herdr mods/KMS | settings 31 键;oo token 已补发(探针 200) |
| lan-ubuntu | 100.64.0.6 | Ubuntu 26.04 | Linux 开发工位 | **无 age 身份**(明文 .env) |
| lan-linux | 100.64.0.4 | Ubuntu 26.04 | **服务主力**(18 compose/22 容器) | 40 文件;/tmp/vdb-air.env 644 待修 |
| lan-linux2 | 100.64.0.5 | Ubuntu 22.04 | 域名入口(TLS 终点)+ 存储/知识库 | /opt 下 root-only;fleet-proxy ALIYUN 键 |
| lan-pve | 100.64.0.2 | Debian 13 / pve 7.0.14 | 虚拟化宿主机 | authorized_keys **777** 待修;root age 空壳 |
| glkvm | 100.64.0.14 | Buildroot aarch64 | 带外 KVM(无 systemd) | 无 age;TOTP 644/0B |
| immortalwrt | 100.64.0.1 | ImmortalWrt 25.12 | LAN 路由+DNS+代理+garage | /root/.s2.env;无 age;册名 wrt、别名 openwrt |
| tc-hk | 100.64.0.12 | Ubuntu 22.04 | 公网边缘(edge-caddy+ghproxy+xray) | /opt/edge 是唯一 /opt/edge 面;age 空壳 |
| tc-bj | 100.64.0.8 | Ubuntu 24.04 | tailnet 控制锚(headscale/DERP/rustdesk) | age 空壳 |
| ali-bj | 100.64.0.13 | Ubuntu 22.04 | 云面空载 | age 空壳;registry client cert |
| pi-server | 100.64.0.9 | Ubuntu 24.04(aws) | 搜索/Airflow/incus 实验 | 无本机 sshd(全走 Tailscale SSH);/ 76% 水位 |
| oob-server | 100.64.0.10 | Ubuntu 24.04(aws) | 带外 canary(三腿已退役) | 零主机 ACL(基线挂账) |

盘外线索(未取数):routeos / hex-sw / vulhub-host(非 tailnet)。
云侧:腾讯 2(tc-hk/tc-bj)· 阿里 1(ali-bj)· AWS 2(pi-server/oob-server)。
