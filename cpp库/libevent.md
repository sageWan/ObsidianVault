---
aliases: [libevent, libevent 事件库]
tags: [cpp库, 网络库, 事件循环]
---

# libevent

事件通知库（event notification library），用于开发可扩展网络服务器。C 编写，提供「fd 上发生特定事件 / 超时 / 信号时执行回调」的机制。应用只需调用 `event_base_dispatch()`，即可动态增删事件而无需改动事件循环。官网与文档 <https://libevent.org/>，当前文档版本 2.2.2。

相关：[[libev]]、[[libraries]]

## 一、核心概念

- **event_base**：事件循环的核心结构，由 `event_base_new()` / `event_base_new_with_config()` 创建。负责跟踪哪些事件是 pending（被监视）、哪些是 active（就绪）。每个 event 必须绑定到一个 event_base。
- **event**：要监视的事件对象，用 `event_new()` 创建（或栈上声明后 `event_assign()` 初始化）。创建后要用 `event_add()` 加入监视列表；active 期间必须保持其内存有效（通常堆分配）。
- **回调**：事件就绪 / 超时 / 信号时触发，替代传统事件驱动的 while 循环。

## 二、快速上手（官方用法）

```c
#include <event2/event.h>

static void read_cb(evutil_socket_t fd, short events, void *arg) {
    char buf[1024];
    int n = recv(fd, buf, sizeof(buf), 0);
    // ... 处理数据
}

int main(void) {
    evutil_socket_t fd = /* 已创建的监听/连接 socket */ -1;
    // 多线程需先初始化线程支持：evthread_use_pthreads();
    struct event_base *base = event_base_new();
    struct event *ev = event_new(base, fd, EV_READ | EV_PERSIST, read_cb, NULL);
    event_add(ev, NULL);                  // NULL 表示无超时
    event_base_dispatch(base);            // 进入事件循环，阻塞
    event_free(ev);
    event_base_free(base);
    return 0;
}
```

编译：`gcc main.c -o main -levent`（只用核心+buffer IO 可链接 `-levent_core`）。头文件统一放 `event2/` 下：`#include <event2/event.h>`。

注意：`EV_PERSIST` 让事件就绪后保持注册；不加则一次性事件触发后自动删除。

## 三、库初始化

调用任何其他 libevent 函数之前：
- 多线程程序先调用 `evthread_use_pthreads()` 或 `evthread_use_windows_threads()`（见 `<event2/thread.h>`）。
- 可用 `event_set_mem_functions()` 替换内存管理函数。
- 可用 `event_enable_debug_mode()` 开启调试检查（有额外开销）。

## 四、事件 API 流程

| 函数 | 作用 |
|---|---|
| `event_base_new()` / `event_base_new_with_config(cfg)` | 创建 event_base |
| `event_new(base, fd, events, cb, arg)` | 创建事件（fd、事件类型、回调、用户参数） |
| `event_assign(ev, base, fd, events, cb, arg)` | 初始化已分配的事件结构 |
| `event_add(ev, tv)` | 加入监视；`tv` 为超时值（`struct timeval *`） |
| `event_del(ev)` | 从监视中移除 |
| `event_free(ev)` / `event_base_free(base)` | 释放资源 |
| `event_base_dispatch(base)` | 循环派发事件直到无 active/pending 事件或 `event_base_loopbreak` |
| `event_base_loop(base, flags)` | 更细控制的循环（`EVLOOP_ONCE` / `EVLOOP_NONBLOCK`） |
| `event_base_loopbreak(base)` / `event_base_loopexit(base, tv)` | 跳出循环 |
| `event_base_get_method(base)` | 查看实际使用的后端 |

事件类型 flag：`EV_READ`、`EV_WRITE`、`EV_SIGNAL`、`EV_TIMEOUT`、`EV_PERSIST`。同一 event_base **同一时刻只能有一个线程派发**；多线程可让 base 把工作丢进工作队列，或每线程一个 base。

## 五、I/O 缓冲：bufferevent

bufferevent 是建立在普通事件回调之上的**缓冲 I/O 抽象**：自带输入/输出缓冲区，自动填充和排空。用户不再直接读写 socket，而是从输入缓冲读、往输出缓冲写。

- 创建：`bufferevent_socket_new(base, fd, options)`；之后可反复用 `bufferevent_enable()` / `bufferevent_disable()` 开关。
- 读写：`bufferevent_read()` / `bufferevent_write()`（另有 `bufferevent_write_buffer()`）。
- 回调：读使能时从 fd 读数据并触发读回调；输出缓冲水位低于 write low watermark（默认 0）时触发写回调。用 `bufferevent_setcb()` 设置读/写/事件回调。
- 相关头：`<event2/bufferevent*.h>`、`<event2/buffer.h>`（evbuffer 管理）。

## 六、定时器

`evtimer_new(base, cb, arg)` 宏返回用作定时器的 event，`evtimer_add(ev, tv)` 激活，`evtimer_del(ev)` 取消。它们只是 `event_new` / `event_add` / `event_del` 的薄封装。超时用 `struct timeval`，不是 libev 的浮点 `ev_tstamp`。

## 七、高层组件

- **异步 DNS**：`<event2/dns.h>`，用 `evdns_base_new()` 等替代标准阻塞 DNS 函数。
- **HTTP 服务器/客户端**：`<event2/http.h>`，`evhttp_new()` 等可嵌入程序提供 HTTP 服务；`evhttp_connection_base_bufferevent_new()` 构造 HTTP 连接（默认超时：连接 45s、读 50s、写 50s）。
- **RPC 框架**：`<event2/rpc.h>`，自动完成数据结构的 marshal/unmarshal。
- **watch 机制**：`<event2/watch.h>`，提供 prepare / check watcher（类似 libev 的 ev_prepare / ev_check）。
- **工具函数**：`<event2/util.h>`，跨平台非阻塞网络与 socket 操作。

## 八、后端（事件机制）

libevent 内部事件机制与对外 API 完全解耦，升级底层无需改应用。支持的后端：`/dev/poll`、`kqueue`（BSD）、`select`、`poll`、`epoll`（Linux）、`evports`（Solaris）。可用 `event_base_new_with_config()` 中的 `event_config_avoid_method()` 等指定/排除后端。可编译运行在 Linux、*BSD、Mac OS X、Solaris、Windows。

## 九、多线程模型

- 多线程程序先初始化线程支持（`evthread_use_pthreads()` / `evthread_use_windows_threads()`）。
- 单个 event_base 同一时刻只能有一个线程 dispatch。
- 多线程方案：① 一个 base + 工作队列（事件回调把任务丢进队列）；② 每线程一个 event_base。
- 跨线程唤醒可用 `event_base_loopbreak` 配合通知机制，或 evthread 支持下的 event_active。

## 十、与 libev 对比

- libevent **生态更大、组件更全**：bufferevent、evbuffer、异步 DNS、HTTP、RPC 等开箱即用；libev 只保留事件循环核心，更精简。
- libevent API 相对更友好、跨平台更成熟（含 Windows）；libev 更小更快（官方 benchmark 宣称领先），但 API 更底层复杂。
- 定时器表示不同：libevent 用 `struct timeval`，libev 用浮点 `ev_tstamp`。
- libev 提供 libevent 兼容层；两者都支持 prepare/check 这类扩展机制。
- 选型：需要 HTTP/DNS/bufferevent 等完整组件 → libevent；只要极简高性能事件循环 → libev（见 [[libev]]）。

## 参考

- libevent 官方文档（2.2.2，2026-12-15 查阅）：<https://libevent.org/doc/>
- event2/event.h API 参考：<https://libevent.org/doc/event_8h.html>
- event2/bufferevent.h：<https://libevent.org/doc/bufferevent_8h.html>
- event2/http.h：<https://libevent.org/doc/http_8h.html>

## 许可证

- **BSD-3-Clause**（3 条款 BSD / modified BSD）。
- 依据：libevent 官网 <https://libevent.org/> "released under a 3-clause BSD license" 及仓库 LICENSE（2026-12-16 查阅）。
