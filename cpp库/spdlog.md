---
aliases: [spdlog, spdlog 日志库]
tags: [cpp库, 日志, 基础库]
---

# spdlog

高性能 C++ 日志库。特点：**极快、header-only 或编译库两种模式、基于 [[fmt]] 的丰富格式化、同步/异步、多种输出目标（sink）**。官网仓库 <https://github.com/gabime/spdlog>，文档 <https://spdlog.docsforge.com/>。

相关：[[fmt]]（格式化引擎）、[[libraries]]

## 一、核心概念

- **logger**：日志器，用户通过它打日志（`info`/`warn`/`error` 等）。可从全局注册表用名字获取。
- **sink**：日志输出目标。一个 logger 可挂多个 sink，每个 sink 可有独立的格式和日志级别。
- **pattern**：格式化字符串，用 `%l`（级别）、`%v`（消息）、`%^...%$`（颜色范围）等占位符。
- **level**：日志级别 trace/debug/info/warn/error/critical/off，可在编译期与运行时调整。

## 二、快速上手

```cpp
#include "spdlog/spdlog.h"

int main() {
    spdlog::info("Welcome to spdlog!");
    spdlog::error("Some error message with arg: {}", 1);

    // 带名字的 logger（全局注册表）
    auto log = spdlog::get("my_logger");
    // 或创建：auto log = spdlog::basic_logger_mt("my_logger", "logs/my.txt");
    log->warn("easy padding in numbers like {:08d}", 12);
}
```

header-only 用法：定义 `SPDLOG_HEADER_ONLY` 并 include `spdlog/sinks/*.h` 等实现头文件；或常规链接编译好的库。简单场景可直接用 `spdlog::info()` 等免费函数（默认 logger）。

## 三、logger 与 sink

- 工厂函数（`-mt` 多线程 / `-st` 单线程）：
  - `spdlog::stdout_color_mt("console")`、`stderr_color_mt`
  - `basic_logger_mt(name, filename)`、`rotating_logger_mt(name, file, max_size, max_files)`
  - `daily_logger_mt(name, filename, hour, minute)`
- 多 sink 示例（控制台只显示 warn 以上、文件记全部）：

```cpp
auto console_sink = std::make_shared<spdlog::sinks::stdout_color_sink_mt>();
console_sink->set_level(spdlog::level::warn);
console_sink->set_pattern("[%H:%M:%S] [%^%l%$] %v");

auto file_sink = std::make_shared<spdlog::sinks::basic_file_sink_mt>("logs/all.txt", true);
file_sink->set_level(spdlog::level::trace);

spdlog::logger log("multi", {console_sink, file_sink});
log.set_level(spdlog::level::debug);
log.info("hello");
```

- 内置 sink：stdout/stderr（彩色）、基础文件、rotating（按大小轮转）、daily（按天）、syslog、Windows event log、null sink 等；也支持继承 `sink` 自定义输出目标。

## 四、异步日志

异步模式把格式化与 I/O 放到后台线程，业务线程只把消息推入有界队列，延迟更低：

```cpp
spdlog::init_thread_pool(8192, 1);              // 队列大小, 线程数
auto async_logger = spdlog::async_logger(
    "async", sink_ptr, spdlog::thread_pool(), spdlog::async_overflow_policy::block);
```

`async_overflow_policy::block`（满时阻塞）或 `overrun_oldest`（丢弃最旧）。队列满策略、flush 间隔等可配置。

## 五、常用特性

- **格式化**：完全复用 fmt 语法（`{}`、`{:.2f}`、`{:08d}` 等），支持用户自定义类型。
- **日志级别**：编译期 `SPDLOG_ACTIVE_LEVEL` 与运行时 `set_level()` 双重控制；`SPDLOG_LOGGER_CALL` 宏。
- **backtrace**：`spdlog::enable_backtrace(n)` + `dump_backtrace()`，保留最近 n 条日志，便于出错时回溯。
- **MDC（Mapped Diagnostic Context）**：`spdlog::mdc::put/update/remove`，在 pattern 中用 `%X` 输出上下文信息。
- **环境变量/命令行加载级别**：从 env 或 argv 读取日志级别。
- **错误处理器**：`set_error_handler()` 自定义内部错误处理；`flush_on(level)` 按级别刷盘。
- **周期性清理**：registry 自动清理等。

## 六、性能与设计

- 号称极快（官方 benchmark 数据可参考仓库 README）；核心优化：后台异步、编译期格式检查、格式化与 sink 分离。
- 线程安全：`*_mt` logger/sink 内部加锁；单线程场景用 `*_st` 省去锁开销。
- 依赖 fmt（v1.x 起内置 bundled fmt，也可外链）；C++11 起可用。

## 七、与 fmt 的关系

spdlog 的 `{}` 格式化完全基于 fmt：日志消息里的格式串与 fmt 一致，自定义类型同样通过 `fmt::formatter<T>` 扩展。可以把 fmt 理解为底层格式化引擎，spdlog 是在其上构建的日志框架（sink、级别、异步、registry）。见 [[fmt]]。

## 参考

- spdlog GitHub 仓库与 README（2026-12-15 查阅）：<https://github.com/gabime/spdlog>
- spdlog 文档：<https://spdlog.docsforge.com/>

## 许可证

- **MIT**（注意：bundled 的个别头文件如 `mpmc_bounded_q.h`、`format.h` 带有各自的许可声明，商用分发时应核对 LICENSE）。
- 依据：spdlog 官方仓库 LICENSE <https://github.com/gabime/spdlog>（2026-12-16 查阅）。
