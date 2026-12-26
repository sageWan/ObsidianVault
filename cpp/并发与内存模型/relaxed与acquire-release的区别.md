---
aliases: [memory_order 三档区别, Store Buffering litmus, SB 测试]
tags: [cpp/并发与内存模型, memory_order, atomic]
status: verified
date: 2026-12-26
---

# `memory_order_relaxed` 与 acquire-release 的区别是什么？

## 结论与适用条件

| 内存序 | 保证什么 | 典型用途 |
|---|---|---|
| `relaxed` | 只保证**单个原子对象**的原子性与修改顺序一致性，不约束与其他内存位置的顺序、不建立跨线程 happens-before | 统计计数、无依赖的标志位 |
| `release` 存储 + `acquire` 加载 | 配对后建立 **synchronizes-with**，使释放前的写对获取后的读可见 | 消息传递：先写数据，再 release 发布标志；对端 acquire 读标志后读数据 |
| `seq_cst` | 在以上基础上，所有 `seq_cst` 操作构成**单一全序 S** | 需要双标志互斥、全局一致顺序的场景 |

标准 `[atomics.order]/1-4`：relaxed 不排序内存；release/acquire 配对建立同步；seq_cst 有单一全序 S。因此「传数据」只需 release/acquire，「双标志 store-load 不重排」必须用 seq_cst。

## 依据

C++ 标准草案（2026-12-26 查阅）：

- `[atomics.order]/1-4`：三档语义与单一全序 S。<https://eel.is/c++draft/atomics.order>
- `[intro.races]/3,6,7`：同步操作、synchronizes-with 与 happens-before；relaxed 原子操作不是同步操作。<https://eel.is/c++draft/intro.races>

## 最小实验

实验工程：`C:\Users\w30031453\workbench\office\cpp-experiments\并发与内存模型\memory_order.cpp`（Store Buffering litmus）。

```cpp
// T0: x.store(1, Order); r1 = y.load(Order);
// T1: y.store(1, Order); r2 = x.load(Order);
// 判据：同一轮是否出现 r1 == 0 && r2 == 0
```

入口/出口各用单调递增 `seq_cst` 计数器做屏障，确保两线程同时进入 litmus，且**出口屏障后**才把 `x`/`y` 重置为 0。

**复现命令**

```powershell
cd C:\Users\w30031453\workbench\office\cpp-experiments\并发与内存模型
cmd /c run_all.bat
```

**实测输出（MSVC 19.52 / x86，`/std:c++20 /O2`，50000 轮，2026-12-26）**

```
relaxed   : (r1==0 && r2==0) = 410 / 50000 rounds
acq_rel   : (r1==0 && r2==0) = 0 / 50000 rounds
seq_cst   : (r1==0 && r2==0) = 0 / 50000 rounds
```

`/FAs` 反汇编对照：`relaxed` 的存储/加载是普通 `mov`（x86 store buffer 可导致 store-load 重排，出现 410 次违例）；`release` 与 `seq_cst` 存储被 MSVC 编成 `xchg`（全屏障）。

## 边界与反例

- **`acq_rel` 本机为 0 是「实现偏强」，不是标准保证**：MSVC 在 x86 上把 release store 编成 `xchg`，比标准要求的更强；在 ARM/POWER 等弱序架构上，acquire-release 仍允许 SB 违例。不要在 x86 单平台实测后得出「acq_rel 可替代 seq_cst」的结论。
- **relaxed 不是「随便用」**：`[atomics.order]/2` 要求 release/acquire 配对才建立同步；若消息传递里 `flag` 也用 relaxed，消费者可能看到标志却读不到数据。标准给了单对象一致性（coherence），不保证跨对象可见顺序。
- **不要混用弱序与 seq_cst 而不做形式化分析**：`[atomics.order]/6-7` 指出 S 不要求与 happens-before 一致，混用会破坏仅用 seq_cst 时的直观交错语义。
- **本实验未覆盖消息传递**：`data.store(42, relaxed); flag.store(1, release);` 与 `while (flag.load(acquire) != 1); assert(data.load(relaxed) == 42);` 的对照在弱序机器或 TSan 下更有说服力，设计见 [[cpp/并发与内存模型/实验设计]] E3，尚未实测。
- **实验陷阱（本轮实际踩过）**：① 把 `x`/`y` 声明在线程 lambda 内部会变成各线程私有栈变量（反汇编 `x$[rbp-121]`），结果恒为 100% 违例；② 循环内直接 `x.store(0)` 重置会被对端读到，造成 `seq_cst` 也大量假阳性；③ 只用 `if (flag == 0)` 而不循环等待不是 Dekker 互斥，不能用来测内存序。

## 关联

[[cpp/索引]]、[[cpp/并发与内存模型/索引]]、[[cpp/并发与内存模型/实验设计]]、[[cpp/调试与诊断/索引]]
