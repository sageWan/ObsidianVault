---
title: dsh-prime-memory 插件：分层蒸馏记忆总结
created: 2026-12-16
tags:
  - AI
  - DSH
  - 插件
  - 分层记忆
  - 本地存储
---

# dsh-prime-memory 插件：分层蒸馏记忆总结

> 来源：本机安装 `dsh-prime-memory@0.34.0`（`C:\Users\w30031453\.dsh\profiles\desktop\node_modules\dsh-prime-memory`）的 README / package.json / cordis.patch.yml / 运行日志，读取于 2026-12-16。仓库：https://github.com/drscrewdriver/dsh-prime-memory （MIT）；上游 `JunNanLYS/dsh-layered-memory`，核心设计参考腾讯 `TencentDB-Agent-Memory` 的 MemoryCore。

## 结论先行

`dsh-prime-memory` 是一个**完全跑在本机、基于本地 SQLite 的分层蒸馏长期记忆插件**：对话自动走 L0 捕获 → L1 原子记忆 → L2 场景块 → L3 核心画像/团队方法论，模型每一步前自动召回相关记忆注入上下文。它与上一篇的 hindsight 插件目标相同（给 Agent 长期项目记忆），但**数据不出本机**：落在 `~/.dsh/memory/`，蒸馏复用 DSH 自己的 LLM，语义检索默认关（纯 FTS），要用向量也支持本地 CPU 嵌入模型（数据不出机器）。

本机状态（2026-12-16 日志）：v0.34.0 已启用，数据目录 `C:\Users\w30031453\.dsh\memory`（含 `memory.db` + WAL、`records/`、`scenes/`、`audit/`、`trace/`），蒸馏路由跟随当前默认模型 `workbuddy/hy4flash-free`，检索 FTS=true / 向量=false（hybrid 自动降级为 keyword），L1 记忆 0 条（刚初始化，尚未积累）。

## 一、实现思想

1. **分层蒸馏，逐层精炼**：原始对话不是直接塞给模型，而是像炼油一样逐层提纯——L0 原文留档、L1 抽可复用原子事实、L2 整合成场景块、L3 蒸馏出稳定画像。越往上越精炼、越稳定、越少。

2. **写读分离、异步后台**：捕获和蒸馏在后台事件里完成，不阻塞对话；召回（`agent/pre-step`）以一条合成消息形式排在新用户消息前，界面显示「上下文注入 · memory」，用户能看到"记忆生效了"。注入有双重预算（长度 + 5s 超时），超时跳过，绝不拖慢对话。

3. **可见、可控、可逆**：
   - 会话级四档记忆档位：日常(chat) / 工作(work) / 智能(auto，默认双族) / 关闭，输入栏 pill 切换，按 sessionId 持久化；还有「只写不读」档（照常沉淀但不注入，适合敏感会话）。
   - 删除两档：软删（默认，可恢复）与物理清理（唯一不可逆，默认干跑 + 删除前快照校验）。
   - 人格泄露审计：从 DSH 人设词表单向只读推导，纯关键词零 LLM 检测人设串味，默认只报告不删（`autoRetire=false`）。
   - 成本看板：每次蒸馏调用的 token 成本按 provider/model 写入 SQLite，设置页可视化趋势。

4. **确定性写面与可追溯**：图谱是 L1 的派生投影，纠正=改源+重投而非手写 SQL（零无源事实）；`memory_receipts` 记录每次 L1 去重决策的候选池摘要（凭证必须先于事件存在）；矛盾冻结机制把机器判不了的冲突停放人工裁决，默认关。

## 二、架构与数据流

```text
会话事件(session/event) → L0 捕获(脱敏/去代码块/截断) → L0 落盘(JSONL 只增不改)
        ↓ 攒够阈值/闲置兜底
   L1 抽取(LLM: 原子记忆) → 去重(update/merge/conflict) → 落 l1_records
        ↓ 每新增 5 条
   L2 整合(LLM: 场景块, ≤12 个, chat/work 分族)
        ↓ 每新增 20 条
   L3 蒸馏(LLM: 核心画像 persona / 团队方法论)

读取：agent/pre-step 召回 → 检索(keyword FTS5 / embedding / hybrid RRF k=60)
      → L1 + 画像 + 场景导航注入(消息侧 + systemPrompt.context 稳定区)
      → 记忆工具 memory_search / conversation_search / memory_read_scene
```

- **四层**：L0 原始对话（JSONL 事实源）；L1 原子记忆（结构化事实，带类型/有效性/取代链/Room 分类）；L2 场景块（按主题聚合的 `.md`）；L3 画像（`persona-chat.md` / `persona-work.md` + 团队方法论）。
- **双写存储**：JSONL 事实源（只增不改，断电最多丢尾部，可据此重建）+ `memory.db` 主检索库（SQLite + FTS5；可选 sqlite-vec 向量）。
- **检索**：jieba 词级分词 + CJK 二元组并集（BM25 精确整词 + 子词召回）；默认纯 FTS，`hybrid` 在无向量时自动降级 keyword（本机日志即如此）。
- **蒸馏管线**：复用宿主 `ctx.llm`，支持按层路由（L1 高频便宜快稳 / L3 低频强能力）、回退链（失败/空输出逐个降级，每条路由享全额超时）、二线大容量兜底（肥调用走大窗口模型）；输入/输出都有字符预算和分块，单块失败只丢该块。
- **时效加权**：召回排序 = 相关度 × max(0.5, 0.5^(距更新天数/30))，新鲜记忆优先但老记忆有地板（长期事实不沉底）；半衰期可调。
- **作用域**：`scope=global`（跨工作区可见，默认）| `workspace`（work 族按工作区隔离），与 `family`（chat/work 内容分族）正交。

## 三、关键能力细节

- **记忆工具**：`memory_search` / `conversation_search` / `memory_read_scene` / `memory_receipts` / `memory_search_graph` / `memory_expand_graph_node`，及高权限 `memory_add` / `memory_import` / `memory_delete` / `memory_resolve_conflict` / `memory_ruminate` 系列；TUI 还有 `/memory` 系列斜杠命令（只读为主，`/memory on|off --yes` 两轴写入）。
- **时效四轴**：退场方式、有效性六态（current/historical/expired/expired_suspect/superseded/retired）、objective persistence、valid_to；三扇门：门1 退场只认取代标记（历史记忆不再被静默遮蔽）、门2 灰度剔除可信过期项、门3 `memory_search` 的 `include_expired`/`as_of`/`follow_supersede` 反查。
- **嵌入源三态**：关闭（默认，纯 FTS）/ 远程（自备 OpenAI 兼容 `/embeddings`）/ 本地（内置白名单模型 BGE small / EmbeddingGemma / BGE-M3，ONNX 量化 CPU 推理，独立 worker，数据不出本机，默认走 hf-mirror 下载并 sha256 校验）。**选用本地嵌入即可实现完全离线的语义检索**。
- **脱敏**：写入即把 8 类密钥（PEM/Bearer/JWT/Cookie/厂商 API key/邮箱/长号/高熵 ID）替换为 `[REDACTED:<KIND>]`，默认开（`capture.redactSecrets=true`）。

## 四、实测效果（作者自建 DSH-MemBench）

- 对话赛道（插件 0.8.5，20 场景 × 10 题型 × 3 次）：端到端准确率 **95.2%（400/420）**，被动注入召回率 78.1%，其余靠模型主动调记忆工具兜底（75 题）；注入不增加延迟（反而平均快 210ms），占每轮输入约 10.3%，缓存率 89.1%（注入不伤缓存）。
- 工作流赛道（0.8.3 存档）：探针段完成度 **85.5% vs 43.5%（+42pp）**；无记忆组每场景输入 token 是有记忆组的 **6.8 倍**（1.81M vs 266k），步骤 +70%。价值在于省掉无谓往返与重复探索。
- 诚实局限：单机、A 组 ×3 / B 组 ×1、作者自建场景库（偏记忆优势）、判卷被测部分同源；灌 600 条噪声 recall@5 仅降 2.8pp（抗干扰）。

## 五、与本机的关系（隐私视角）

- 数据**全部在本机** `~/.dsh/memory/`，卸载插件数据也保留，删目录即彻底清除。
- 蒸馏调用走 `workbuddy/hy4flash-free`（本机默认模型）——这意味着对话内容会被发给该模型服务处理；若要做到绝对全本地，需把蒸馏路由指向本地模型，并把嵌入源设为「本地」。默认纯 FTS 时连嵌入都不联网。
- 与 hindsight 插件可共存，但两者会各自维护一套记忆、各自注入，注意上下文预算叠加。

## 来源

- 本机安装源码与日志，v0.34.0，读取于 2026-12-16。
- 仓库 README：https://github.com/drscrewdriver/dsh-prime-memory
- MemoryCore 上游：https://github.com/TencentCloud/TencentDB-Agent-Memory
