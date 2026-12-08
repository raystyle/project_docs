---
title: github-reverse-proxy-download-path
tags: [runtime, github, proxy, download, harness-plugins]
---

# GitHub 反代下载道(proxy.ohmygh.com,2026-12-08 落账)

## 三用法

```bash
# clone
git clone https://proxy.ohmygh.com/https://github.com/<owner>/<repo>.git
# release / 大文件(支持 range,206 切片 5.5s/MB)
curl -LO https://proxy.ohmygh.com/https://github.com/<owner>/<repo>/releases/download/<tag>/<file>
# raw 文件
curl -O https://proxy.ohmygh.com/https://github.com/<owner>/<repo>/<branch>/<file>
```

## 判据(为何进 runtime 下载道)

- 官方直连在本机 MSYS curl 有写断 bug(16KB 即 `curl: (23) client returned ERROR on write`,http 200 size 0)——反代道实测无此病
- 容器健康(gh-proxy Up healthy,探针日志逐条对上);release range 请求 206 正常
- 大文件走反代 + `curl -LO`;**二进制落位**:Linux/macOS `~/.local/bin/`,Windows `~/.local/bin/*.exe` 或 `D:\agent-runtime\`(scoop 惯例位旁)
- 下载后必校验:release 侧 `<file>.sha256` 同道拉取对拍(先例:agentgateway v1.8.1)

## 与本仓的关系

runtime skill / bootstrap 的 GitHub release 下载段(直连 github.com)可切此道——**国际链路慢/断时的第一降级道**,不是默认替换(官方可达不切,镜像自适应判例同 bootstrap-agent-runtime.sh)。services.yaml 依赖全景已入册。

关联:[[decision-0022-uv-only-managed-python]](runtime 统一标准的下载面补充)。