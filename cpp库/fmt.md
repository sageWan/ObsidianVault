---
aliases: [fmt, fmtlib, {fmt}]
tags: [cpp库, 格式化, 基础库]
---

# fmt

现代 C++ 格式化库（{fmt}），提供 Python 风格的 `{}` 占位符格式化。目标是对标并超越 `printf` 和 iostream：**更快、类型安全、可扩展、支持编译期检查**。是 C++20 `std::format` 的设计基础。官网 <https://fmt.dev/>，API 文档 <https://fmt.dev/latest/api/>，源码 <https://github.com/fmtlib/fmt>。

相关：[[spdlog]]（spdlog 的格式化即基于 fmt）、[[libraries]]

## 一、核心用法

```cpp
#include <fmt/core.h>   // 精简核心；完整功能用 <fmt/format.h>

std::string s = fmt::format("The answer is {}.", 42);        // "The answer is 42."
fmt::print("Hello, {}!\n", "world");                          // 直接输出到 stdout
fmt::print("{0} {0} {1}\n", "a", "b");                        // 位置参数: "a a b"
fmt::print("{:.2f}\n", 3.14159);                              // 格式说明: "3.14"
fmt::print("{name} is {age} years old\n",
           fmt::arg("name", "Ann"), fmt::arg("age", 30));     // 命名参数
```

语法：`{ [arg-id] [: format-spec] }`，格式说明符类似 Python（如 `{:>10}`、`{:04d}`、`{:.3f}`、`{:x}`）。

## 二、主要 API

| 接口 | 作用 |
|---|---|
| `fmt::format(fmt, args...)` | 返回格式化后的 `std::string` |
| `fmt::print(fmt, args...)` / `fmt::print(f, fmt, args...)` | 输出到 stdout 或指定 `FILE*` |
| `fmt::format_to(out_it, fmt, args...)` | 写入输出迭代器（避免中间字符串） |
| `fmt::format_to_n` / `fmt::formatted_size` | 限长写入 / 计算所需长度 |
| `fmt::vformat` / `fmt::vprint` | `fmt::arg` 列表（`format_args`）版本 |
| `fmt::runtime(s)`（新）/ `FMT_STRING(s)`（旧） | 运行时 / 编译期格式串 |

头文件分层：`<fmt/core.h>` 最小依赖、编译最快；`<fmt/format.h>` 完整 API（宽字符、输出迭代器、自定义类型）；`<fmt/compile.h>` 格式串编译；`<fmt/chrono.h>`、`<fmt/ranges.h>`、`<fmt/ostream.h>` 等扩展。

## 三、编译期格式串检查

fmt 在编译期校验占位符与参数类型是否匹配，写错会直接编译失败（对比 printf 的运行时 UB）。

```cpp
std::string s = fmt::format("{:d}", "foo");  // 编译错误：字符串不能用 d 格式
```

- C++20 起用 `consteval` 自动检查；旧编译器用 `FMT_STRING("...")`。
- `FMT_COMPILE("...")` 或 `_cf` 字面量（`<fmt/compile.h>`）把格式串编译成专用解析代码，进一步提升运行时性能。
- 定义 `FMT_ENFORCE_COMPILE_STRING` 可强制只能传编译期格式串。

## 四、自定义类型格式化

特化 `fmt::formatter<T>` 即可让自定义类型参与格式化：

```cpp
struct Point { int x, y; };
template <> struct fmt::formatter<Point> {
    constexpr auto parse(format_parse_context& ctx) { return ctx.begin(); }
    auto format(const Point& p, format_context& ctx) const {
        return fmt::format_to(ctx.out(), "({}, {})", p.x, p.y);
    }
};
fmt::print("{}", Point{1, 2});   // "(1, 2)"
```

也可用 `fmt::join()` 拼接范围，或用 ostream 适配（`fmt/ostream.h`）复用 `operator<<`。

## 五、优势与特性

- **性能**：通常显著快于 iostream 与 printf（格式化逻辑在编译期展开，避免运行期解析）。
- **类型安全**：编译期检查，无 printf 的可变参数陷阱；自动根据类型选择格式。
- **可扩展**：`formatter` 特化、chrono/ranges/optional 等内置支持。
- **可移植**：header-only（`FMT_HEADER_ONLY`）或编译成库两种模式；C++11 起可用，C++20 特性自动启用。
- **影响**：C++20 `std::format` 直接源自 fmt 提案。

## 参考

- fmt 官方 API 文档（latest，2026-12-15 查阅）：<https://fmt.dev/latest/api/>
- fmt GitHub 仓库：<https://github.com/fmtlib/fmt>

## 许可证

- **MIT**（permissive MIT license；文档部分采用 Python Software Foundation license，仅分发文档时适用）。
- 依据：fmt 官方仓库 README <https://github.com/fmtlib/fmt>（2026-12-16 查阅）。
