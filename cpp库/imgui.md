---
aliases: [imgui, Dear ImGui, dear imgui]
tags: [cpp库, GUI, 调试工具]
---

# imgui

Dear ImGui —— 免臃肿（bloat-free）的 **立即模式图形用户界面（Immediate Mode GUI）** C++ 库。作者 Omar Cornut，MIT 许可。它输出优化过的顶点缓冲（vertex buffers）和绘制命令列表，由你在自己的 3D 渲染管线中渲染；快速、可移植、渲染器无关、零外部依赖。仓库 <https://github.com/ocornut/imgui>，Wiki <https://github.com/ocornut/imgui/wiki>，FAQ <https://www.dearimgui.org/faq>。

相关：[[libraries]]

## 一、定位与适用场景

- 目标：**快速迭代**，赋能程序员创建**内容创作工具、可视化 / 调试工具**（而非面向普通最终用户的 UI）。偏向简洁与生产力，缺少一些高级 UI 库才有的特性。
- 特别适合：游戏引擎（工具链）、实时 3D 应用、全屏应用、嵌入式应用、主机平台（操作系统特性不标准的场合）。
- 典型用途：调参面板、日志查看器、检视器、profiler、调试器，乃至完整的游戏编辑器框架。可配合热重载（Edit & Continue）在运行中临时加控件调变量，用完即删。

## 二、立即模式（IMGUI）范式

- 与传统**保留模式（retained-mode）** UI 相反：不保留 widget 对象树，每帧重新描述界面。
- 核心思想：**最小化状态重复、状态同步与用户侧状态存储**（minimize state synchronization / state storage on user side）。控件直接读写你的变量，UI 逻辑与普通代码写在一起，更少代码、更少 bug，天然适合动态界面。
- 常见误解：IMGUI ≠ 立即模式渲染（immediate mode rendering）。Dear ImGui **不直接碰 GPU**：它只产出顶点缓冲 + 少量绘制调用批次（draw call batches），你可在应用里任意时刻、甚至远程渲染这些数据。

## 三、集成方式

核心就在仓库根目录几个**平台无关文件**（`imgui.cpp`、`imgui.h`、`imgui_draw.cpp`、`imgui_tables.cpp`、`imgui_widgets.cpp`、`imgui_demo.cpp` 等），把 .cpp 加进现有工程即可，**无需特定构建流程**。

还需要一个 **backend（后端）**：负责把鼠标/键盘/手柄输入和配置传给 ImGui，并渲染它产出的顶点。集成到自定义引擎只需三步：
1. 接入鼠标/键盘/手柄输入；
2. 上传一张字体纹理到 GPU；
3. 提供一个能绑定纹理、渲染带纹理三角形的渲染函数。

官方维护的后端（`backends/`）：
- **Renderer**：DirectX 9/10/11/12、Metal、OpenGL (legacy)、OpenGL3/ES/ES2、Vulkan、WebGPU。
- **Platform**：GLFW、SDL2、Win32、Glut、OSX。
- **Framework**：Emscripten、Allegro5、Marmalade。

第三方有大量语言绑定（C、C#、Python、Rust、Lua、Go、Java 等）与框架后端（Unreal、Unity、Godot、Qt、SFML、SDL_Renderer 等），见 Wiki 的 Bindings 页。C 绑定 `cimgui` 自动生成，可据此生成其他语言绑定。

## 四、基本用法（每帧循环）

```cpp
// 初始化（启动阶段）：创建 ImGui 上下文、设置样式、后端 Init、上传字体纹理

// 每帧：
ImGui::NewFrame();                 // 开始新帧：输入、计时、布局

ImGui::Text("Hello, world %d", 123);
if (ImGui::Button("Save"))         // 控件返回 true 表示被交互
    MySaveFunction();
ImGui::InputText("string", buf, IM_ARRAYSIZE(buf));
ImGui::SliderFloat("float", &f, 0.0f, 1.0f);

// 窗口与菜单栏
ImGui::Begin("My First Tool", &my_tool_active, ImGuiWindowFlags_MenuBar);
if (ImGui::BeginMenuBar()) {
    if (ImGui::BeginMenu("File")) {
        if (ImGui::MenuItem("Open..", "Ctrl+O")) { /* ... */ }
        ImGui::EndMenu();
    }
    ImGui::EndMenuBar();
}
ImGui::ColorEdit4("Color", my_color);                 // 颜色（4 个 float）
ImGui::PlotLines("Frame Times", my_values, 6);        // 绘制曲线
ImGui::BeginChild("Scrolling");                       // 滚动区域
for (int n = 0; n < 50; n++) ImGui::Text("%04d: ...", n);
ImGui::EndChild();
ImGui::End();

ImGui::Render();                   // 生成本帧顶点数据（DrawData）
// 由后端渲染 ImGui::GetDrawData()：ImGui_ImplXXXX_RenderDrawData(...)
```

要点：
- 由于 ImGui 不直接操作图形状态，**可在代码任意位置调用**（甚至在算法执行中、渲染流程中）。
- 控件函数修改你传入的变量（`SliderFloat("float", &f, ...)`），ID 一般由 label 决定；重复 label 需用 `##` 隐藏后缀或 PushID 区分。
- 常用控件：Text/TextColored、Button、Checkbox、InputText、Slider/Drag、Combo、ListBox、TreeNode、Tabs、Table、ColorEdit、PlotLines/PlotHistogram、MenuBar 等，另有 `BeginChild`、`BeginPopup`、`BeginTooltip` 等容器。

## 五、关键概念

| 概念 | 说明 |
|---|---|
| Context | `ImGui::CreateContext()` / `DestroyContext()`；全局状态容器，每个上下文一个实例 |
| NewFrame / Render | 每帧驱动：NewFrame 采集输入并开始布局，Render 产出 `ImDrawData`；后端负责渲染 |
| Windows | `Begin`/`End` 配对定义窗口；窗口可折叠、移动、调整大小、停靠 |
| ID 栈 | widget 用 ID 标识状态（如滚动位置），label 重复时用 `##`/`###` 或 PushID/PopID 隔离 |
| DrawData | `ImGui::GetDrawData()`：顶点缓冲 + 命令列表，交给渲染后端 |
| Style / Font | `ImGui::GetStyle()` 调整配色与尺寸；字体通过 `ImFontAtlas` 加载，支持 `style.ScaleAllSizes()` 做 HiDPI |
| Demo | `ImGui::ShowDemoWindow()` 展示全部特性，源码在 `imgui_demo.cpp`，是最好的参考 |
| Docking / Multi-Viewport | 停靠与多 OS 窗口在 `docking` 分支（已逐步合并入 master），适合编辑器类应用 |

## 六、FAQ 要点

- **文档在哪**：README + Wiki + FAQ + `imgui_demo.cpp` + `examples/` 下的 20+ 示例程序（Windows/Mac/Linux 可编译）。
- **用哪个版本**：偶尔打 Release tag，但通常建议同步 master/latest；库较稳定，回归问题修复很快。高级用户可用 `docking` 分支获得 Docking 与 Multi-Viewport。
- **HiDPI 模糊**：示例程序不感知 DPI；按不同缩放加载/重载字体，并用 `style.ScaleAllSizes()` 缩放样式。
- **遇到问题**：编译/链接/字体/输入/显示问题可去 Discord（<http://discord.dearimgui.org>）；其他问题、bug、反馈用 GitHub Issues。
- 早期版本由 Media Molecule 支持开发，最早用于 PS Vita 游戏 Tearaway。

## 七、选型与对比

- 与 [[libev]] / [[libevent]] 这类底层库不同：ImGui 是**界面层**库，专注于给工具/引擎快速搭建调试与编辑器 UI，不涉及网络与事件循环。
- 相比 Qt/wxWidgets 等保留模式框架：ImGui 无对象树、无信号槽，代码更少、迭代更快；但不适合做面向大众的复杂传统应用界面（可访问性、布局约束、复杂文本等方面较弱）。

## 参考

- Dear ImGui 官方 README（仓库 docs/README.md，查阅版本 1.81 文档镜像，2026-12-16 查阅）：<https://sources.debian.org/src/imgui/1.81+ds-1/docs/README.md/>
- 官方仓库：<https://github.com/ocornut/imgui>
- 官方 FAQ：<https://www.dearimgui.org/faq>
- 官方 Wiki：<https://github.com/ocornut/imgui/wiki>

## 许可证

- **MIT**。
- 依据：Dear ImGui 官方仓库 LICENSE.txt <https://github.com/ocornut/imgui/blob/master/LICENSE.txt>（2026-12-16 查阅）。
