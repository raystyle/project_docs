---
name: research-know-mcp-pitfalls
description: know-mcp 实测踩坑判例集：通道死锁、zvec flush 碎片化、GPU 空转、llama.cpp 上游 bug、daemon 竞态与工程守卫（第 4/4 篇）
project: rdg-mcp
status: done
tags: [research, know-mcp, pitfalls, performance, debugging]
---

# know-mcp 踩坑判例集（第 4/4 篇）

> 源：CLAUDE.md（勿回退清单）、代码内注释、测试守护。
> 上级：[[research-know-mcp-overview]]。每条都是实测，非推测。

## 性能判例

1. **逐文件嵌入 GPU 空转（1.1 files/s）**：逐文件调 embed 是 GPU
   反模式——批嵌入（EMBED_BATCH=64）后 92 chunks/s。守护：
   embed_documents_throughput_guard（地板 20）
2. **multi-sequence 批处理实测否决**：正确配置下 width-2 仍比单序列
   慢 1.52x（稠密 attention 对全 padding KV 宽度付 mask 计算费）；
   flash attention 强制 ON 也慢（89 vs 92 chunks/s，短 chunk ~250 token
   付不起 FA kernel 开销）。别在没有新证据时重试
3. **zvec flush() 封存向量索引 block**（alibaba/zvec#869）：小批量
   频繁 flush = 碎片化（曾出现 4892 个 segment）。攒大批量、每 16k
   chunks 才 flush，全程 ~10 个 segment
4. **通道关闭死锁**：producer 借用共享 sender，shutdown 循环等待，
   工作全完成但进程永不退出。守恒规则：**每 producer 持有 clone、
   main 在 join 前 drop 原始 sender**。守护：pipeline_shutdown_test

## 正确性判例

5. **llama.cpp 上游 bug 是嵌入慢的历史元凶**（llama.cpp#30323）：
   pooled embedding 每次解码把全词表 logits（n_vocab=151,669，
   ~600KB/token）从 GPU 拷回 host。修复在 PR #30445（v0.8.0+）；
   llama-cpp-2 crates.io 0.1.161 早于修复，项目钉 git rev 0364f5da
6. **daemon probe-then-bind 竞态**：双模型加载 ~90s 窗口内两 spawner
   都过探测、都绑临时端口（临时端口永不撞）、互覆 port file
   （实测 60340/60505 双 daemon）。修复：daemon.lock create_new
   在模型加载前；守护 daemon_mutex_test（顺序互斥 + 陈旧接管 +
   4 路并发恰好 1 赢）
7. **Windows PID 判活**：OpenProcess 对已退出进程也能开句柄
   （父进程 Child 句柄存活期）——僵尸报活。正解
   WaitForSingleObject(0)：已退出进程的句柄是 signaled
8. **WMI spawn 环境丢失**：Win32_Process.Create 不继承环境；
   KNOW_PORT_DIR 不显式回传则测试 daemon 与 caller 互不可见。
   spawn 异步性：返回值 0 只算受理，权威就绪判定是 wait_for_ready
9. **终端 job 杀子**：DETACHED_PROCESS + CREATE_BREAKAWAY 在 job
   禁 breakaway 时 daemon 活得和 launcher 一样长；WMI 服务宿主
   创建进程天然脱离 caller job
10. **自研协议 params 静默 None**：handle_admin 不做 legacy 回退时
    params.get("query")? 静默 None → 客户端挂死等回复。自研协议
    的错误路径必须显式
11. **named pipes 读侧挂死**：interprocess Stream 读侧 20s 挂
    （.NET 客户端 1ms 已发）——换 TCP loopback + port file
12. **跨目录 know-cli 缺 DLL**：WMI 拉起 cwd=System32，zvec/CUDA
    DLL 不在 exe 目录则 daemon 死在 store open，caller 轮询 300s。
    register 复制时 DLL 随行；KNOW_LIB_DIR 走 SetDllDirectoryW
    （CUDA DLL delay-load，早注册即可）

## 工程守卫（防回退机制）

- clippy.toml disallowed-methods 禁踩坑 API，每条注明原因：
  embeddings_ith（多 token 读嵌入有坑，用 embeddings_seq_ith）、
  delete_by_filter（zvec 侧已知问题）——**把坑固化进 lint**
- 质量守护测试：embed_documents_deterministic_and_consistent_
  with_embed（cosine 0.9999998+）
- test-support 的 with_phase：阶段级时间预算断言 + [phase] 证据日志
- nextest：进程隔离 + slow-timeout/terminate-after（hang 即杀）+ CI
  profile 重试与 JUnit
- CLAUDE.md「性能基线（勿回退）」节：数字 + 实测日期 + 守护测试名

## 构建环境判例

- CUDA 13.5 显式指定：系统 CUDA_PATH 12.9 炸 MSVC 14.44
  （source scripts/env.sh 内注释有细节）
- 构建零网络依赖：zvec 预编译库 vendor 进仓（换平台从
  zvec-rust releases 取 prebuilt 替换）
- llama.cpp 源码编译需 cmake + LLVM（bindgen 要 libclang）

## rdg-mcp 视角

- rdg-mcp 若走 stdio 直连（无 daemon/无嵌入），上面大半坑不踩；
  但「把实测坑固化成 lint/守护测试/CLAUDE.md 勿回退清单」的
  三层防回退方法论直接可抄
- 与 reader_rs 研究的 [[research-reader-rs-testing-engineering]]
  互证：两个项目都用「测试守护历史 bug + 文档钉死数字」防回退
