---
title: hindsight-coding-agents 插件：实现思想与架构
created: 2026-12-16
tags:
  - AI
  - hindsight
  - 插件架构
  - 长期记忆
---

# hindsight-coding-agents 插件：实现思想与架构

> 来源：本机安装源码 v0.9.1（`C:\Users\w30031453\.dsh\profiles\desktop\node_modules\@vectorize-io\hindsight-coding-agents`）+ 官方 README + 发布说明，读取于 2026-12-16。当前 `~/.hindsight/coding-agent.json` 不存在，运行在全部默认配置（云端模式，未配置 token）。

## 结论先行

`@vectorize-io/hindsight-coding-agents`（本机已作为 DSH 插件启用）本质是一个**给编码 Agent 加“跨会话、跨工具、按仓库隔离”的长期项目记忆的适配层**。它不改造 Agent 主循环，而是挂在宿主生命周期事件上：会话开始种数据、每轮注入相关记忆、会话结束把对话写回记忆库。

核心赌注：真正决定修复质量的“最后一公里”信息（取整规则、重试白名单、tie-break 策略）不在代码里，而在 commit message 和过往对话里——提前喂给 Agent，就能省掉用户纠正的往返。

## 一、实现思想

1. **记忆是“提炼过的决策”，不是聊天记录转储。** 源码里的 `CONVERSATION_MISSION` / `GIT_MISSION` 明确约束抽取：只取最终生效的决策与精确字面值、具体代码实体的变更、问题与解法、已确立的约定；同一设置多次变更只留最后一次；被否决方案只作为一条 rejected fact 出现。写入端做减法，读取端才划算。

2. **数据飞轮：代码历史 + 对话 + 知识页三路进，一路注入。**
   - 冷仓库首次打开：从 git 历史做种子摄取，并跑一次只读 codebase survey（刻意排除 `AGENTS.md`/`CLAUDE.md`，防止旧指令覆盖当前指令），生成组件图、核心概念、约定、技术栈等文档。
   - 每次会话：后台补齐新 commit、新对话，并维护 5 个知识页（架构、约定、进行中的 initiative 等）。
   - 会话结束：整段 transcript 自动写回 bank。下一轮会话因而更聪明。

3. **注入时机与位置是精心选的。**
   - SessionStart 只做 seeding，不注入 roster（进程长于会话，会过期）。
   - 首轮 prompt 触发一次 `reflect` 深合成 + pages preamble；后续轮次按需 recall。
   - **注入进 user turn，绝不进 system prompt**——块内容逐轮变化，放 system 会破坏 provider 的前缀缓存（源码注释 `#5914`）。
   - 注入去重：与会话里最后一次注入文本相同就跳过，避免自我重复。

4. **跨工具共享一份记忆。** 默认 bank 模板 `coding-agent::{gitProject}`——同一个仓库被 Claude Code、Codex、Cursor、DSH 打开，看到同一份记忆；worktree 复用主仓库 bank。记忆属于项目，不属于工具。

## 二、架构

```text
各 Agent 宿主 (20+)
  ├─ hook 型: HookSpec + hookAdapter（claude/codex/cursor/...）
  └─ 常驻插件型: HarnessAdapter 或直接绑定宿主 API → RuntimeCore（opencode/cline/dsh/...）
                          ↓
              RuntimeCore（共享引擎）
   client(HTTP) · bankId · cfg · cursors · injection/turnCount/sessionState
   seedIfCold / onPrompt / getInjection / onSessionIdle / retain / replayOrphans
                          ↓
              Hindsight 记忆服务
   retain · recall · reflect · observations(整合层) · pages(知识页)
                          ↓
   三种部署: Cloud(默认) / self-hosted / 本地 daemon(127.0.0.1:9077)
```

关键分层：

- **薄适配层**：每个 Agent 一个极小入口文件（`dist/` 下几十个 `*-hook.js` / `*.js`），共享同一核心，差异只在“宿主事件叫什么、transcript 在哪、上下文怎么送进去”。
- **RuntimeCore**：与宿主无关的状态机。`cursors` 落盘而非内存，写入失败可跨进程重放；写回是 fire-and-forget，靠服务端 `engine.retain.fold` 把同一 document 的排队 retain 合并成一次抽取——每轮 upsert 不会带来每轮一份抽取成本。
- **配置单一来源**：`~/.hindsight/coding-agent.json`，6 层覆盖（默认 → 环境变量 → 顶层 → `harnesses.<name>` → `paths.<prefix>` → `banks.<bankId>`）。唯一例外是 `apiToken`：服务端 401 时热重载，不用重启长驻 Agent。
- **工具面**：`hindsight_search_pages` / `list_pages` / `read_page`（快、首选）、`hindsight_reflect`（慢、回答 WHY 和精确值）、`hindsight_capture_initiative` / `ingest_document`（写）、`sync_status` / `diagnose`。`writeTools:false` 可摘掉写工具。Skill 教 Agent “搜到记忆要显式署名 🧠 From Hindsight memory”，并要求发现错误记忆时用 `Correction:` 文档纠正而不是默默忽略——新事实在检索中会压过旧事实。

## 三、在 DSH 上的具体落地

- **装载方式极简**：`cordis.patch.yml` 只有一行 `insert`，包通过 `package.json` 的 `dsh.bundle.patch` 声明。挂 host plane，覆盖 Web UI 下所有工作区会话；不依赖 MCP，直接注册 native tools。
- **四个事件钩子**：
  - `agent/session-start` → 注册 live agent、确保 seeding；
  - `agent/pre-step`（`prepend: true`）→ 先 `next()`，拿到 enter 决策后解析 prompt、注入一条 `source.kind = plugin:hindsight` 的 user message；
  - `agent/turn-stopping` → 重新拉取完整 transcript（缓存里没有本轮回复）后写回；
  - `agent/disposed` → 清理 live agent。
- **按工作区而非按进程解析 bank**：`workspaceRoot(agent) = agent.session.header.cwd`，`workspaces` Map 缓存 `{core, root, tools}`；`origin === "subagent"` 直接跳过（子代理不写、不注入）；fork 会话用 `inheritedEventCount` 只取自己新增的 turns，避免重复写父会话内容。
- **DSH 专属工程处理**：zod inputSchema 被投影成 string-only 的 JSON Schema；工具注册带 `{ when: ({agent}) => hasMemory(agent) }`，让关闭记忆的工作区看不到这 8 个 schema；transcript 解析会剥掉 `<hindsight_session_context>` 等注入标签，防止插件把自己的注入再吃回去；seed 提示走插件日志而不是 UI；压缩上下文时 `resetSessionCache` 把该会话当新一轮首轮处理。

## 四、效果与来源

官方 README 引用 AMB sdebench 61 个真实仓库任务的数据：准确率基本不变（60–61/61），但**每任务用户纠正次数** Claude Code 0.85→0.36、Codex 1.34→0.47；**每任务成本** $0.445→$0.338、$0.577→$0.276。机制：一次纠正就是一次“猜错→打断→重做”的往返，提前给出决策就消掉了往返。

来源链接与日期：

- 本机安装源码 v0.9.1，读取于 2026-12-16（仓库地址见包内 `package.json`）。
- [官方 README（GitHub）](https://github.com/hindsightai/hindsight/blob/main/hindsight-integrations/coding-agents/README.md)，同源码仓库。
- [Hindsight Coding Agents 0.9.0 发布说明](https://hindsight.ai/oss/blog/2026/11/30/coding-agents-090)，2026-11-29。

**一句话评价**：这是“适配器矩阵 + 共享状态机 + 外部记忆服务”的干净架构，真正的智能在写入端的抽取 prompt 和服务端的 consolidate/reflect；插件自身解决的是在十几种宿主各异的生命周期里，可靠地把恰当的记忆送到恰当的那一轮。


---

## 补：记忆是如何存储的（2026-12-16 补充）

> 同样来自本机 v0.9.1 源码，重点见 `dist/dsh.js` 的 `HindsightClient.retain`、`configureBank`、`writeSession`、`RuntimeCore` 与 `missions.ts` 段。

### 一句话

插件自身**几乎不存原始记忆**，它只是把“提炼指令 + 原始文档”通过 HTTP POST 给一个外部 Hindsight 服务（bank），由服务端完成抽取、整合（consolidate）、检索与页面合成。本地只存少量“游标/缓存”用于去重、断点续传与失败重放。

### 1. 存储位置：远端 bank，按仓库隔离

- API 根：`serverMode = cloud|self-hosted|daemon`，默认云端；daemon 模式是 `127.0.0.1:9077` 的 `hindsight-embed`，端口上已有服务就复用、不重启，冷启动后台进行。
- 所有请求打到：`{apiUrl}/v1/default/banks/{encodeURIComponent(bank)}`。
- bank id 默认 `coding-agent::{gitProject}`，worktree 复用主仓库 bank；可用 `mapPathToBank`、`bankId`、`banks.<id>.bank` 改写。DSH 下按 `session.header.cwd` **逐会话**解析，不是进程级。

### 2. 写入：异步 POST /memories，服务端抽取

`retain()` 的核心是：

```
POST /v1/default/banks/{bank}/memories
{
  items: [{
    content, context, document_id, tags, strategy,
    observation_scopes, timestamp?, metadata?, update_mode?
  }],
  async: true,
  operation_id?
}
```

要点：
- **必异步**：抽取绝不能卡住编码 Agent 的 hook；返回 `operation_id`，本地收集后由 `drain()` 轮询 `GET /operations/{id}` 到终态（completed/failed/cancelled/error）。
- **document_id 是幂等键**：每个来源一个稳定 id，服务端按同一文档追加/替换，不会重复建记忆。例如会话 `conversation:{sessionId}`、单个 commit `git:{sha}`、initiative `initiative-marker-{slug}`。
- **strategy 决定怎么抽取**，由服务端 mission 驱动（都在 `missions.ts`）：
  - `git`：单个 commit 的消息 + diff → 技术决策、原因、不变量，绑定具体代码实体，issue/PR 号与 REF-ID 原样保留。
  - `gitlog`：聚合的提交消息 → 项目层面的 initiative/feature/theme，不来回改的单条代码细节。
  - `conversation`：JSONL 对话（`{role, content}` + 压缩的 action turns）→ 只留最终生效的决策和精确字面值，同一设置多次改只留最后；被否决方案作为单条 rejected fact；验证方法（命令/文件/列）也记下来。
  - `document`：结构文档 → 具体事实、概念、结构（codebase survey 用它）。
  - `survey`：带条件规则——内部状态标记产出 0 条记忆，真正的 findings 才抽成结构事实。
- `context` 告诉抽取器“这是谁说的话”：默认明确区分 user 的话和 agent 的声称，避免把 agent 的提议记成用户的决定。
- `tags` 形如 `source:chat`、`harness:dsh`，以及用户配置的 `retainTags`（支持 `{gitProject}` 等占位符）；`metadata` 记录 `session_id`、`ref_id`、`source`、`harness` 和自定义 provenance。
- `observation_scopes` 决定观察层按什么范围整合（默认 `shared`；`per_source` 时按 `source:` 标签分别整合）。

### 3. 原始文档怎么进 bank

- **git 历史**：按 commit 逐个 `retain`，document_id=`git:<sha>`；用 `GET /documents?tags=source:git` 拿到已存 id 集合，增量只补新 commit（commit message 聚合块用 `gitlog`）。
- **会话 transcript**：`readDshEvents()` 从 DSH 的事件流解析出 turns（只取 `inheritedEventCount` 之后的，fork 不重复写父会话；剥掉插件自己的注入标签），渲染成 JSONL。`writeSession()` 把它以 `conversation:{sessionId}` 写回：
  - 服务端支持 `operation_id` 时用 **append 模式**（`update_mode: "append"`），只提交新增 turns 的增量；否则用 replace 整段覆盖。
  - 本地 `cursors`（落盘）记录已写 turns 数、fingerprint、operation ids、路径/分段；写入失败标记为 `dirty`，下次会话 `replayOrphans()` 从 session store 重新拉取补写。
  - 写回是 fire-and-forget，不阻塞对话；服务端把同一 document 的多次 retain 折叠成一次抽取。

### 4. bank 自身的配置也是“存储”的一部分

插件通过 `POST /banks/{bank}/import` 把一份 coding bank manifest **加性**写入银行（已有配置不被覆盖）：5 种 strategy 的 mission/抽取模式、`knowledge` 实体标签组（component/concept/convention/decision/feature-work）、reflect mission 和 observations mission。页面通过 `POST /pages` 按名字幂等创建，已存在则 PATCH source_query/trigger，不会重建丢内容。

### 5. 存进去之后，服务端把它变成三层可读形态

1. **Documents（原始文档层）**：git diff、对话 JSONL、结构文档，带 document_id/tags/metadata。
2. **Facts + Observations（整合层）**：抽取器从文档抽 facts，consolidation 再合并成 observations。`OBSERVATIONS_MISSION` 要求：新事实与旧 observation 冲突时**更新原 observation 而不是新建兄弟**，并在历史里标注规则被修订——这是“纠正记忆”能压过旧记忆的底层机制。默认 recall 只取 `types: ["observation"]`、`budget: low`、`max_tokens: 2000`。
3. **Pages（知识页）**：5 个固定页（Component map / Core concepts / Conventions and patterns / Key decisions and rationale / Initiatives and enhancements）+ 自定义 initiative 页，按 `knowledge:<value>` 标签从 facts 合成；触发方式是 `consolidation 后刷新` 或 cron（支持 `H` 哈希打散）。`hindsight_search_pages` 走服务端 BM25 + 向量混合检索（RRF 融合），`hindsight_read_page` 取合成后的正文。

读取路径：自动注入用 `POST /reflect`（LLM 合成，自动 hook 15s 低预算，工具可高预算）和 `POST /memories/recall`（无 LLM、快，默认 observations）；reflect 超时/5xx 回退到 recall。

### 6. 用户纠正错误记忆为什么有效

发现记忆过时后，Agent 被要求写一条 `Correction: <topic>` 文档（通过 `hindsight_ingest_document`）：包含旧说法、可验证的新事实、证据，并原样引用精确值。由于 consolidation 的规则是“最新事实覆盖旧 observation”，这条新文档会在下一次整合后成为检索中的最新陈述，旧说法退为历史——不用手动删旧记忆。
