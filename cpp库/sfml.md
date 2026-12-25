---
aliases: [sfml, SFML, Simple and Fast Multimedia Library]
tags: [cpp库, 多媒体, 游戏开发, GUI]
---

# SFML

Simple and Fast Multimedia Library —— 简单、快速、跨平台的 C++ 多媒体库。作者 Laurent Gomila。为 PC 各组件提供简单接口，简化游戏与多媒体应用开发。当前版本 3.1。官网 <https://sfml.pages.dev/>（原 sfml-dev.org），仓库 <https://github.com/SFML/SFML>，文档 <https://sfml.pages.dev/documentation/3.1.0/>。

相关：[[sdl3]]、[[imgui]]、[[libraries]]

## 一、五大模块

| 模块           | 功能                                      |
| ------------ | --------------------------------------- |
| **system**   | 基础模块：时间、角度、向量、用户数据流、线程、时钟               |
| **window**   | 窗口管理、事件与输入处理、OpenGL 上下文、光标/剪贴板          |
| **graphics** | 2D 图形：精灵、纹理、形状、文本/字体、视图（相机）、变换、顶点数组、着色器 |
| **audio**    | 声音/音乐播放、录音、空间化（3D 音效）、自定义音频流            |
| **network**  | socket 通信、数据包（packet）、HTTP 请求、FTP 文件传输  |

## 二、特点

- **简单易用**：面向对象 C++ API，概念清晰，上手快。
- **跨平台**：Windows、Linux、macOS 开箱即用；Android、iOS 支持（有限制）。
- **多语言**：官方绑定 C 与 .Net；社区绑定 Java、Ruby、Python、Go 等。
- **预编译 SDK**：各主流 OS 可从 download 页直接获取；推荐用官方 CMake 项目模板集成（见下）。
- 底层窗口用 OpenGL 上下文，图形基于纹理矩形与着色器，适合 2D 游戏与多媒体工具。

## 三、官方 CMake 项目模板

SFML 官方提供一个基于 CMake 的**仓库模板**（repository template），是最推荐的入门方式：会自动下载并构建 SFML 连同你的应用，避免链接错误，便于日后升级 SFML 版本，并内置 GitHub Actions CI 在 Windows/Linux/macOS 上验证编译。

- GitHub 地址：<https://github.com/SFML/cmake-sfml-project>
- 用法：在 GitHub 上点 "Use this template" 创建自己的仓库 → clone → 按 README 配置；也可不用 GitHub 直接下载使用。
- 模板内含：基础 CMake 脚本（任意 OS 构建并链接 SFML）、三大平台 CI 配置。
- 官方教程：[SFML with the CMake Project Template](https://sfml.pages.dev/tutorials/3.1/getting-started/cmake/)。

典型模板 CMake（FetchContent 方式）：

```cmake
include(FetchContent)
FetchContent_Declare(SFML
    GIT_REPOSITORY https://github.com/SFML/SFML.git
    GIT_TAG 3.1.0
    GIT_SHALLOW ON
    EXCLUDE_FROM_ALL SYSTEM)
FetchContent_MakeAvailable(SFML)

add_executable(my_game src/main.cpp)
target_compile_features(my_game PRIVATE cxx_std_17)
target_link_libraries(my_game PRIVATE SFML::Graphics)
```

## 四、最小示例（渲染窗口）

```cpp
#include <SFML/Graphics.hpp>

int main() {
    sf::RenderWindow window(sf::VideoMode({800, 600}), "SFML works!");
    sf::CircleShape shape(100.f);
    shape.setFillColor(sf::Color::Green);

    while (window.isOpen()) {
        while (const std::optional event = window.pollEvent()) {
            if (event->is<sf::Event::Closed>())
                window.close();
        }
        window.clear();
        window.draw(shape);
        window.display();
    }
}
```

主循环套路：pollEvent 处理事件 → clear → draw → display。SFML 3 的事件 API 改为 `std::optional<sf::Event>` + `is<>` 访问（对比 SFML 2 的 `sf::Event event; while(window.pollEvent(event))`）。

## 五、教程路线（官方 tutorials 3.1）

- **入门**：CMake 项目模板（推荐）、Visual Studio、Code::Blocks(MinGW)、Linux、Xcode(macOS)、Android、iOS、源码构建。
- **System**：时间、角度；进阶：用户数据流。
- **Window**：打开/管理窗口、事件、键鼠与摇杆；进阶：在 SFML 窗口中使用 OpenGL。
- **Graphics**：绘制 2D、精灵与纹理、形状、文本与字体、变换（位置/旋转/缩放）、视图（2D 相机）；进阶：顶点数组自定义实体、着色器特效。
- **Audio**：播放声音与音乐、录音；进阶：3D 空间化音效、自定义音频流。
- **Network**：socket 通信、Packet；进阶：HTTP 请求、FTP 文件传输。

## 六、SFML 2 → 3 迁移要点

- **事件 API**：`pollEvent()` 返回 `std::optional<sf::Event>`，用 `event->is<sf::Event::Closed>()` 判定；移除 `sf::Event::EventType` 枚举成员的直接访问。
- **作用域枚举（scoped enums）**：大量枚举改为 `enum class`，如 `sf::Color::Green`、`sf::Style::Default`，不再隐式转整数。
- **CMake 目标**：改用 `sfml-graphics`、`sfml-window`、`sfml-audio` 等导入目标，链接更规范。
- **参数类型**：尺寸/位置等普遍用 `sf::Vector2f`/`sf::Vector2u`，构造函数更统一（如 `sf::VideoMode({800,600})`）。

## 七、选型与对比

- 与 [[sdl3]]：SFML 是 C++ 面向对象、API 更简洁、自带 2D graphics/audio/network 高级封装，适合快速开发 2D 游戏与多媒体应用；SDL3 是 C 风格底层库，控制更细、平台/后端覆盖更广、更贴近引擎底层。
- 与 [[imgui]]：SFML 是多媒体/窗口/2D 渲染框架；ImGui 只做立即模式调试 UI，可借 SFML 等后端渲染，二者常搭配使用。

## 参考

- SFML 官网首页（2026-12-16 查阅）：<https://sfml.pages.dev/>
- SFML 官方教程 3.1（2026-12-16 查阅）：<https://sfml.pages.dev/tutorials/3.1/>
- SFML 官方 API 文档 3.1.0：<https://sfml.pages.dev/documentation/3.1.0/>
- SFML GitHub 仓库：<https://github.com/SFML/SFML>
- 官方 CMake 项目模板：<https://github.com/SFML/cmake-sfml-project>（2026-12-16 查阅）

## 许可证

- **zlib/png 许可证**：可用于开源、专有、付费/商业项目；致谢是鼓励而非强制，但不得声称自己是 SFML 作者，也不得修改后冒充原版。
- 依据：SFML 官方 FAQ「Licensing」<https://www.sfml-dev.org/faq/licensing/>（2026-12-16 查阅）。
