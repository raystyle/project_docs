---
name: research-servo-fetch-embed
description: servo-fetch Rust 嵌入调用面：顶层函数/Client/BrowserSession 三层 API、FetchOptions 全参数、worker 子进程隔离机制（第 3/3 篇）
project: rdg-mcp
status: done
tags: [research, servo-fetch, rust, embedding, api-design, process-isolation]
---

# servo-fetch Rust 嵌入调用面（第 3/3 篇）

> 源：crates/servo-fetch/src/{lib,fetch,client,session,worker}.rs。
> 上级：[[research-servo-fetch-overview]]。rdg-mcp 同为「库嵌入引擎」
> 项目，此篇是「第三方如何调用本库」的 API 设计参照。

## 三层调用 API（由浅入深）

### 层 1：顶层快捷函数（一步到位）

```rust
// async
let md = servo_fetch::markdown("https://example.com").await?;
let page = servo_fetch::fetch(&FetchOptions::new("https://example.com")
    .timeout(Duration::from_secs(60))).await?;
let text = servo_fetch::text(url).await?;          // innerText
let json = servo_fetch::extract_json(url).await?;

// blocking 镜像（在 async 运行时里调用会 panic，文档明说）
let md = servo_fetch::blocking::markdown(url)?;

// crawl/map
servo_fetch::crawl_each(&CrawlOptions::new(url).limit(100)
    .user_agent("MyBot/1.0"), |result| { ... }).await?;  // 流式回调
let urls = servo_fetch::map(&MapOptions::new(url).limit(1000)).await?;
```

### 层 2：Client（复用默认值）

```rust
let client = Client::builder()
    .timeout(Duration::from_secs(60))
    .settle(Duration::from_millis(500))   // SPA 等待
    .user_agent("...")
    .build();
let md = client.markdown(url).await?;     // 默认值自动应用
client.fetch_with(&opts).await?;          // 显式 opts 优先于 client 默认
```

apply_defaults 语义：opts 已设字段赢，未设字段回填 client 默认
（get_or_insert）——**两层配置合并的标准写法**。

### 层 3：BrowserSession / SessionBroker（会话隔离与并发控制）

```rust
// 进程级配置（用任何 session 前一次性设置）
servo_fetch::set_default_worker_command(
    WorkerCommand::new(abs_exe_path).arg("worker"))?;  // 无 PATH 查找，必须绝对路径
servo_fetch::configure_default_broker(
    SessionBrokerConfig::default().queue_capacity(1024))?;
servo_fetch::initialize_default_broker()?;   // 可选：立即预热

// 显式会话
let mut session = broker.session(BrowserSessionConfig::new()
    .user_agent("...")
    .cookies(url, vec![CookieSpec::...])).await?;
let page = session.fetch(&opts).await?;
session.close().await?;

// 取消
let cancel = SessionCancellation::new();
let mut session = broker.session_with_cancellation(cfg, &cancel).await?;
cancel.cancel();   // 强杀 worker 树，session 立即可弃
```

## FetchOptions 全参数（builder，#[must_use]）

- new(url) 内容模式 / screenshot(url, full_page) 截图模式 /
  javascript(url, expr) JS 求值模式——**模式即构造器**，三种产物
  都落同一个 Page
- timeout（缺省 30s）/ settle（缺省 0，SPA 水合额外等）
- user_agent（过 sanitize）/ schema(ExtractSchema)（声明式 CSS
  selector 提结构化数据）/ visibility(Policy: moderate|strict|off)
- cookies(Vec<CookieSpec>) / headers(HeaderMap) /
  viewport(Viewport 缺省 1280x800)

## Page（返回物，#[non_exhaustive] + 派生方法族）

字段：url（重定向后终 URL）/ html（渲染后）/ inner_text / title /
console_messages / layout_json / accessibility_tree / extracted（schema
产物）/ js_result；PNG 字节走方法 screenshot_png()。

提取方法族（**渲染与提取解耦**，一 Page 多种提取）：

- markdown() / markdown_with_selector(url, sel)
- extract_json() / extract_json_with_selector
- article(url) / article_with_selector（结构化 ArticleData）

提取管线吃 ExtractInput（html + layout_json + visibility_json +
a11y + inner_text + selector + policy + viewport）——布局与可见性
数据在渲染期一次采集，提取期消费。

## worker 子进程隔离（为什么这么设计）

- **每逻辑会话一个一次性 OS 进程**：cookie/storage 进程级隔离
  （防跨会话状态泄漏）；Servo 引擎内的全局状态/panic 不污染宿主
- WorkerCommand 必须绝对路径（显式禁 PATH 查找——防劫持）
- 进程间协议：stdio 帧（postcard 紧凑序列化 + u32 BE 长度 + 魔数
  校验 + 帧上限），blob 分块传输
- **parent lifeline fd**：env 传 fd，worker 内 fcntl F_DUPFD_CLOEXEC
  复制后专门线程读——读到 EOF（父亡）libc::_exit(0) 自灭；
  注释强调「父亡需无 Servo 静态析构的进程级终止」
- scavenge 模块启动时清陈旧会话（孤儿容灾）
- 帧上限防炸弹：总帧 64MB / 请求帧 8MB / 协议信息 4KB

## 与 rdg-mcp（reader 嵌入）的映射

| servo-fetch 概念 | rdg-mcp 对应 |
| --- | --- |
| FetchOptions::new(url) 模式构造器 | document::extract(path, pages, OcrOpts) 已有 |
| Page + markdown() 方法族 | TextUnit[] 已有（分节即提取） |
| Client 默认值两层合并 | MCP 工具参数 vs 配置文件的合并语义可仿 |
| SessionBroker 双信号量 | reader 无并发会话需求（无状态），不需要 |
| worker 子进程隔离 | reader 纯库无全局态，**进程隔离不必要**——这是 rdg-mcp 比 servo-fetch 简单的结构性原因 |
| settle/timeout 参数 | OCR 下载与推理耗时段需要 timeout 语义 |

**结论**：rdg-mcp 嵌入 reader 只需层 1（顶层函数）+
FetchOptions 等价的 OcrOpts/pages 参数投影；层 2/3 的复杂度
（Client/Broker/worker）来自 Servo 的有状态与资源重量，
reader 无此负担。MCP 面照抄 servo-fetch 的 mcp.rs 启动器与
output.rs 尺寸预算即可。
