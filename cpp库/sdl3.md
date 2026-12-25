---
aliases: [sdl3, SDL, SDL3, Simple DirectMedia Layer]
tags: [cpp库, 多媒体, 游戏开发, 跨平台]
---

# SDL3

Simple DirectMedia Layer 3 —— 跨平台底层多媒体开发库（C 编写）。提供对音频、键盘、鼠标、摇杆/手柄、图形渲染的直接访问，是众多游戏、模拟器与播放器的底层基础设施。官网 <https://www.libsdl.org/>，Wiki 文档 <https://wiki.libsdl.org/>，迁移指南 <https://wiki.libsdl.org/SDL3/README-migration>，仓库 <https://github.com/libsdl-org/SDL>。

相关：[[sfml]]、[[imgui]]、[[libraries]]

## 一、定位

- 底层、C 风格 API，贴近操作系统：窗口/视频、渲染、音频、输入、事件、线程、定时器、文件系统、GPU 等子系统。
- 渲染器无关：可配合 OpenGL / Vulkan / Metal / Direct3D 或 SDL 自带 2D renderer；「任何能渲染带纹理三角形的地方都能渲染 UI」（ImGui 等库常以 SDL3 作 platform backend）。
- 跨平台：Windows、Linux、macOS、Android、iOS 等；SDL3 移除了 WinRT 支持。

## 二、从 SDL2 迁移到 SDL3 的关键变化

### 头文件与构建
- 头文件统一改到 `<SDL3/SDL.h>`（通常只需这一个）；扩展库为 `<SDL3_image/SDL_image.h>` 等。
- `SDL.h` 不再包含 `SDL_main.h`，有 `main()` 的源文件需显式 `#include <SDL3/SDL_main.h>`；静态 `libSDLmain` 库被移除，改为 header-only。
- CMake：`find_package(SDL3 REQUIRED CONFIG REQUIRED COMPONENTS SDL3)` + `target_link_libraries(mygame PRIVATE SDL3::SDL3)`；pkg-config 用 `sdl3`。
- 官方提供 `rename_symbols.py`、`rename_headers.py`、`rename_macros.py` 与 `SDL_migration.cocci` 帮助自动迁移。

### 返回值约定
- 原先返回负错误码的驼峰函数（如 `SDL_[A-Z]*`）现返回 **bool**：`if (SDL_Function()) { /* 成功 */ } else { /* 失败 */ }`。小写函数（如 `SDL_strcmp`）不变。

### 事件系统
- 事件常量统一加前缀：`SDL_QUIT` → `SDL_EVENT_QUIT`、`SDL_WINDOWEVENT` 拆为 `SDL_EVENT_WINDOW_*` 顶层事件、`SDL_DISPLAYEVENT` → `SDL_EVENT_DISPLAY_*`；手柄事件 `SDL_CONTROLLER*` → `SDL_EVENT_GAMEPAD_*`。
- 事件时间戳 `SDL_Event.timestamp` 改为**纳秒**；按键字段 `event.key.keysym.sym` → `event.key.key`（移除 keysym 间接层）；`state` → `bool down`。
- 鼠标坐标改为**浮点数**（支持亚像素）；`SDL_PRESSED/RELEASED` 移除，用 true/false。
- 事件内存由 SDL 管理：拖放文件文本等不要自行 free，要保留需拷贝。
- 手柄/摇杆 ID 由 `Sint32` 改 `Uint32`（0 为无效）；新增 `SDL_GetJoysticks()` 等按实例 ID 查询的 API。

### 音频子系统（改动最大）
- 主推 **AudioStream 绑定到设备**，不再以回调函数为主要播放方式（回调仍可用）：`SDL_OpenAudioDeviceStream()` + `SDL_PutAudioStreamData()`（播放）/ `SDL_GetAudioStreamData()`（录音）。
- 术语：`capture` → `recording`，`output` → `playback`。
- `SDL_AudioStream` 的转换/重采样工作从输入阶段移到**请求数据阶段**（`SDL_GetAudioStreamData`）。
- 设备用 `SDL_AudioDeviceID` 实例 ID 打开（不再用任意字符串名）；新增 `SDL_GetAudioPlaybackDevices()` / `SDL_GetAudioRecordingDevices()`。
- 音频流内部自带锁，可从任意线程使用；移除 `SDL_LockAudioDevice` 等；`SDL_PauseAudioDevice` 不再带第二个参数。
- 格式转换：`SDL_AudioCVT` 移除 → `SDL_ConvertAudioSamples()`（完整缓冲）或 AudioStream（分批）。`SDL_MixAudioFormat` → `SDL_MixAudio`（float 音量 0.0~1.0）。

### 初始化与其他
- `SDL_INIT_EVERYTHING` 移除（只初始化用到的子系统）；`SDL_INIT_GAMECONTROLLER` → `SDL_INIT_GAMEPAD`；`SDL_INIT_TIMER` 不再需要。
- 文本输入不再随视频初始化自动开启：需显式 `SDL_StartTextInput()` / `SDL_StopTextInput()`，且改为窗口级。
- 系统光标名对齐 CSS（`SDL_SYSTEM_CURSOR_DEFAULT`、`_POINTER`、`_TEXT`、`_NOT_ALLOWED` 等）；鼠标/摇杆相对模式改为窗口级 `SDL_SetWindowRelativeMouseMode()`。
- 提示/环境变量重命名：`SDL_VIDEODRIVER` → `SDL_VIDEO_DRIVER`、`SDL_AUDIODRIVER` → `SDL_AUDIO_DRIVER`；大量 hint 更名（如 `SDL_HINT_RENDER_SCALE_QUALITY` 移除，纹理默认线性过滤）。
- 渲染批处理始终开启（调用底层图形 API 前用 `SDL_FlushRenderer()`）；高 DPI 始终启用；WinRT、部分旧后端被移除。

## 三、最小示例（SDL3 窗口 + 事件循环）

```c
#include <SDL3/SDL.h>
#include <SDL3/SDL_main.h>

int main(int argc, char *argv[]) {
    if (!SDL_Init(SDL_INIT_VIDEO)) return 1;
    SDL_Window *window = SDL_CreateWindow("Hello SDL3", 640, 480, 0);
    SDL_Renderer *renderer = SDL_CreateRenderer(window, NULL);

    int running = 1;
    while (running) {
        SDL_Event event;
        while (SDL_PollEvent(&event)) {
            if (event.type == SDL_EVENT_QUIT) running = 0;
        }
        SDL_SetRenderDrawColor(renderer, 0, 0, 0, 255);
        SDL_RenderClear(renderer);
        SDL_RenderPresent(renderer);
    }
    SDL_DestroyRenderer(renderer);
    SDL_DestroyWindow(window);
    SDL_Quit();
    return 0;
}
```

注意 SDL3 中 `SDL_Init`、`SDL_CreateWindow`、`SDL_CreateRenderer` 等成功返回 true/非 NULL，失败返回 false/NULL，用 `SDL_GetError()` 查错。

## 四、常用子系统与扩展库

- 核心：`SDL_Init` / `SDL_Quit`、视频/窗口、2D Renderer、事件、键鼠/触摸、手柄（Gamepad/Joystick）、音频、线程/原子、定时器、文件 I/O、log、hint。
- 扩展库（独立仓库/包）：`SDL_image`（多格式图片）、`SDL_ttf`（TrueType 字体）、`SDL_mixer`（音频混合）、`SDL_net`（网络）。
- 生态：大量语言绑定与引擎集成；ImGui 官方后端含 SDL2/SDL3（`imgui_impl_sdl3.cpp`）。

## 五、选型与对比

- 与 [[sfml]]：SDL3 更底层、C 风格、平台与后端覆盖广，适合自研引擎或需要精细控制的项目；SFML 面向对象、自带高级 2D/音频/网络封装，适合快速开发 2D 游戏。
- 与 [[imgui]]：SDL3 是窗口/输入/渲染底座，ImGui 是可叠在其上的调试 UI 层。
- 迁移成本：SDL2 项目升级 SDL3 需应对大量函数重命名、返回值改 bool、事件与音频 API 变化；官方脚本可自动完成大部分机械改名。

## 参考

- SDL Wiki 迁移指南 SDL2→SDL3（2026-12-16 查阅）：<https://wiki.libsdl.org/SDL3/README-migration>
- SDL 官网：<https://www.libsdl.org/>
- SDL3 Wiki 文档首页：<https://wiki.libsdl.org/>
- SDL GitHub 仓库：<https://github.com/libsdl-org/SDL>
- SFML 官网与教程（对比用）：<https://sfml.pages.dev/tutorials/3.1/>

## 许可证

- **zlib 许可证**：可自由用于任意软件（含商业/闭源）。
- 依据：SDL3 Wiki 首页 <https://wiki.libsdl.org/SDL3/FrontPage> "SDL 3.0 is distributed under the zlib license"（2026-12-16 查阅）。
