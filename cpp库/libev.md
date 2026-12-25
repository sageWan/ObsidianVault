---
aliases: [libev, libev 事件循环]
tags: [cpp库, 网络库, 事件循环]
---

# libev

高性能、功能完整的事件循环库，纯 C 编写（头文件 `ev.h`）。作者 Marc Lehmann，是 libevent 的精简强化版：更小、更快、特性更多，但 API 更复杂。官网 <http://libev.schmorp.de/>，文档 <http://pod.tst.eu/http://cvs.schmorp.de/libev/ev.pod>。

相关：[[libevent]]、[[libraries]]

## 一、核心概念

libev 就是一个**事件循环（event loop）**：你注册对某些事件（如 fd 可读、超时）的兴趣，libev 管理这些事件源，并通过**回调（callback）**把事件通知给你。

- **loop（事件循环对象）**：`struct ev_loop *`。两种：
  - 默认循环 `EV_DEFAULT`（宏）/ `ev_default_loop(0)`：唯一能处理 `ev_child` 的循环，会注册 `SIGCHLD` 处理器；非线程安全。
  - 动态循环 `ev_loop_new(flags)`：线程安全，常用「每线程一个 loop」模型；不支持 child watcher。
- **watcher（观察者）**：记录你关心的某个事件的小 C 结构体（如 `ev_io`、`ev_timer`）。步骤：分配内存 → 初始化（绑定回调）→ 设置参数 → `start` 注册进 loop。
- **revents**：回调第三个参数，事件位掩码（`EV_READ`/`EV_WRITE`/`EV_TIMER`/`EV_SIGNAL`/`EV_CHILD`/`EV_STAT`/`EV_IDLE`/`EV_PREPARE`/`EV_CHECK`/`EV_ASYNC`/`EV_ERROR` 等）。

## 二、快速上手（官方示例）

```c
#include <ev.h>
#include <stdio.h>

ev_io stdin_watcher;
ev_timer timeout_watcher;

static void stdin_cb (EV_P_ ev_io *w, int revents) {
    puts("stdin ready");
    ev_io_stop(EV_A_ w);              // 一次性事件需手动 stop
    ev_break(EV_A_ EVBREAK_ALL);      // 退出所有嵌套 ev_run
}
static void timeout_cb (EV_P_ ev_timer *w, int revents) {
    puts("timeout");
    ev_break(EV_A_ EVBREAK_ONE);      // 只退出最内层 ev_run
}

int main(void) {
    struct ev_loop *loop = EV_DEFAULT;
    ev_io_init(&stdin_watcher, stdin_cb, 0 /*STDIN_FILENO*/, EV_READ);
    ev_io_start(loop, &stdin_watcher);
    ev_timer_init(&timeout_watcher, timeout_cb, 5.5, 0.); // 5.5s 超时，不重复
    ev_timer_start(loop, &timeout_watcher);
    ev_run(loop, 0);   // 进入事件循环，阻塞直到无活动 watcher 或 ev_break
    return 0;
}
```

编译：`gcc main.c -o main -lev`

## 三、watcher 生命周期（通用函数）

| 函数 | 作用 |
|---|---|
| `ev_init(w, cb)` | 初始化通用部分，绑定回调 |
| `ev_TYPE_set(w, ...)` | 初始化类型特有部分（各类型参数不同） |
| `ev_TYPE_init(w, cb, ...)` | 上面两步合一，最常用 |
| `ev_TYPE_start(loop, w)` | 激活 watcher（只有 active 才收事件） |
| `ev_TYPE_stop(loop, w)` | 停止并清除 pending 状态 |
| `ev_TYPE_again(loop, w)` | 按当前超时值重新调度 timer/periodic |
| `ev_feed_event(loop, w, revents)` | 手动向 watcher 投递一个事件 |

注意：watcher **active 期间不能改其内部值**（不能重新 init 或 `ev_TYPE_set`）；别在栈上分配 watcher（用堆或全局）。

## 四、watcher 类型一览

- `ev_io`：fd 可读/可写事件，后端支持 select、poll、epoll（Linux）、kqueue（BSD）、event ports（Solaris）。
- `ev_timer`：**相对定时器**（如「5.5 秒后」），用 `ev_tstamp`（浮点秒数，通常 double），after 为延迟、repeat 为重复周期（0=一次性）。
- `ev_periodic`：**绝对定时器**（如「每小时整点」），可自定义重调度回调，适合按时间边界触发。
- `ev_signal`：同步信号；`ev_child`：子进程状态变化（仅默认 loop）。
- `ev_stat`：文件属性变化（Linux inotify），timeout 指定轮询间隔。
- `ev_idle`：无其他事件时触发；`ev_prepare` / `ev_check`：每轮循环采集事件前/后触发，配合自定义 `ev_run` 用。
- `ev_async`：线程间异步唤醒（eventfd），唯一可从其他线程安全调用的函数是 `ev_async_send`。
- `ev_embed`：嵌入另一事件循环；`ev_fork`：fork 子进程中恢复；`ev_cleanup`：loop 销毁前。

## 五、循环控制函数

| 函数 | 说明 |
|---|---|
| `ev_run(loop, flags)` | 运行事件循环；flags: 0 / `EVRUN_ONCE`（处理一次事件后返回）/ `EVRUN_NOWAIT`（非阻塞轮询一次）。返回 true 表示被 break、可再调用 |
| `ev_break(loop, how)` | 让 `ev_run` 提前返回；`EVBREAK_ONE` 退最内层，`EVBREAK_ALL` 退所有嵌套 |
| `ev_ref` / `ev_unref` | 增减 loop 引用计数；unref 后该 watcher 不再阻止 `ev_run` 返回（start 后 unref，stop 前 ref） |
| `ev_now(loop)` | 当前「事件循环时间」，回调处理期间不变，是相对定时器的基准 |
| `ev_now_update(loop)` | 向内核查询并刷新当前时间（开销大，长回调后有用） |
| `ev_suspend` / `ev_resume` | 挂起/恢复 loop（暂停期间不处理超时） |
| `ev_set_io_collect_interval` / `ev_set_timeout_collect_interval` | 批量收集 I/O/定时器事件，牺牲延迟换吞吐和省电（如 0.01~0.1s） |
| `ev_backend(loop)` | 返回实际使用的 `EVBACKEND_*` 后端 |

### 循环后端（flags，可或运算）

`EVBACKEND_SELECT`（可移植，O(最高fd)，fd 少时最快）、`EVBACKEND_POLL`（O(总fd)）、`EVBACKEND_EPOLL`（Linux，O(活跃fd)，大量连接首选）、`EVBACKEND_KQUEUE`（BSD）、`EVBACKEND_DEVPOLL` / `EVBACKEND_PORTS`（Solaris）。辅助 flag：`EVFLAG_AUTO`（默认自动选最优）、`EVFLAG_NOENV`（忽略 `LIBEV_FLAGS` 环境变量）、`EVFLAG_FORKCHECK`（每轮检查 fork）、`EVFLAG_SIGNALFD`、`EVFLAG_NOSIGMASK`。

## 六、错误处理与全局函数

- 错误分三类：**OS 错误**（调用 `ev_set_syserr_cb` 设置的回调，默认打印并 `abort()`）、**使用错误**（如负的定时器间隔，assert 报错）、**内部错误**（bug）。
- 全局函数（无需初始化即可调用）：`ev_time()`、`ev_sleep(interval)`（亚秒级 sleep）、`ev_version_major/minor()`（ABI 版本）、`ev_supported_backends()`、`ev_recommended_backends()`、`ev_set_allocator()`、`ev_feed_signal(signum)`。

## 七、定时器细节

- `ev_timer` 用**相对时间**，受系统时间跳变影响小；`repeat` 非零则周期性重复，回调里可用 `ev_timer_again` 重调度。
- 长时间回调会导致定时器延迟（libev 每次循环更新一次 `ev_now`），必要时回调里手动 `ev_now_update`。
- `ev_periodic` 用**绝对时间** + 可选重调度函数，适合「每分钟第 0 秒」这类对齐需求。
- 省电技巧：把 periodic 对齐到整秒边界；用 collect interval 合并回调。

## 八、多线程模型

- 推荐：**每线程一个 loop**（`ev_loop_new` 线程安全），默认 loop 留给主线程。
- 跨线程唤醒只能用 `ev_async_send`（async watcher）；不要在别的线程直接操作 loop 上的 watcher。
- 若多线程共享一个 loop：用 `ev_set_loop_release_cb(loop, release, acquire)` 在阻塞前后释放/获取锁；也可用 `ev_set_invoke_pending_cb` 把回调投递到其他线程执行。
- `ev_feed_signal` 可安全地在任意线程/信号处理器中模拟信号。

## 九、与 libevent 对比

- libev 更轻量、代码更小、性能通常更高（官方 benchmark 宣称比 libevent 快）；libevent 生态更大、API 更友好、支持更多平台特性（bufferevent、HTTP/DNS 等）。
- libev 只做事件循环核心，不含 buffer/HTTP 等高层组件；libevent 提供 `event_base`、`bufferevent`、 evhttp/evdns 等完整组件。
- libev 提供 **libevent 兼容层**（`ev_event` 风格 API），可将 libevent 代码移植过来。
- 选型：追求极致性能、嵌入式、只需事件循环 → libev；需要成熟生态/高层组件 → libevent（见 [[libevent]]）。

## 十、C++ 封装与绑定

libev 本身是 C 库，但头文件支持 C++（用 `throw()` 异常规范）。常见 C++ 封装：`ev++`、`libevpp`、Boost.Asio（不同库）。语言绑定：Perl（EV 模块）、Python（`pyev`）、Ruby、Node.js 等。

## 参考

- ev(3) manpage（libev 4.33，2025-01 查阅）：<https://manpages.debian.org/trixie/libev-dev/ev.3.en.html>（查阅日期 2026-12-15）
- 官方 ev.pod 文档：<http://pod.tst.eu/http://cvs.schmorp.de/libev/ev.pod>
- 官方性能 benchmark：<http://libev.schmorp.de/bench.html>

## 许可证

- **BSD-2-Clause 或 GPL-2+**（双许可，可任选其一）。
- 依据：libev Debian 打包版权说明 <https://sources.debian.org/src/libev/1:4.25-1/debian/copyright/>（2026-12-16 查阅）。
