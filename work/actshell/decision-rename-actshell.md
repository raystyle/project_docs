# 判例:项目改名三面迁移(仓/配置/分发)

**事件**:2026-12-08,SplashShell fork → **ActShell**(CodeAct + Shell,用户命名:简洁有力、好记、突出 Action 核心、产品感强、搜索冲突少)。minor bump 0.16.0,`-ray.N` 后缀随旧名退役,发布 tag `ray-v*` → `act-v*`。

## 三面清单(改名 = 三面同时动,缺一即产生半改名病灶)

### 1. 仓面(代码 + CI)
- AssemblyName/RootNamespace/命名空间(内嵌资源名跟随:`ActShell.adapters.*`)
- 环境变量(`SPLASHSHELL_*` → `ACTSHELL_*`)、配置目录(`~/.splashshell` → `~/.actshell`)、worker 日志/管道名
- **CI 管线**:上游 release.yml 已删 → 自己的 fork-release.yml 更名 release.yml(唯一管线不留 fork 前缀)
- **先例对齐**:上游自己 v0.15.0 做过 ripple→splashshell(纪律:minor bump + 全量字符串清扫 + 零兼容别名,grep ripple=0)
- **尾扫不可省**:首发 sed 后仍有 5 类残留——README 示例 MCP key(4 处 `splash`)、稳定路径名(`actshell-fork`)、注释例子、bb.yaml 测试字面量(假 grep 命中)、工作流文件名不副实。全仓 grep 最终只剩 7 处=上游署名 URL,合法历史

### 2. 配置面(本机 + 客户端注册)
- 稳定部署目录 `%LOCALAPPDATA%\Programs\actshell`、user-scope MCP 注册名 `actshell`
- `~/.claude.json`:`githubRepoPaths` 映射 + `projects` 键(注意 git-bash heredoc 里 `\a` 转义成 BEL 咬人,用 `chr(92)` 拼路径)
- 依赖目录(splashshell-deps → actshell-deps,jar 先拷后删)
- 上游 URL(yotsuda/SplashShell)与上游 npm 包名**保持原样**——它们是署名/历史,不是本项目名

### 3. 分发面(GitHub + 远程部署矩阵)
- GitHub repo rename(旧 URL 自动重定向)+ remote set-url + 推送
- 首发 tag `act-v0.16.0` 走 release.yml 端到端验证(CI 三平台 → Release 挂二进制)
- **远程机二进制改走 CI Release 产物 curl 直装**(放弃逐台源码编译:三机 282-314MB 仓 → curl 16MB 即达)
- 远程迁移脚本下发:repo 目录 mv + reset --hard + smoke YAML/驱动脚本 sed 同步改名;mac stash 保留调试中间态
- **mac 孤儿 worker 判例**:历次测试遗留 35 个 pwsh worker(各 30% CPU)不随 proxy 死亡;SIGTERM 无效,`kill -9` 逐 PID 清;集成临时文件 65 个另清——**迁移后必须主动清 mac worker**

## 验证基线
- 本机:unit 85/85,全量 --adapter-tests 75/75
- CI:act-v0.16.0 三平台构建 + Release 全绿
- 远程:lan-ubuntu/lan-linux/lan-mac 无头冒烟验证中(改名后 ACTSHELL_ADAPTERS_DIR 路径生效)

**关联**:[[actshell]] [[splashshell-unix-fixes]]
