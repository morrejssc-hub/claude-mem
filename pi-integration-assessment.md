# Claude-Mem 核心架构分析与 Pi-Coding-Agent 集成可行性评估报告

## 1. Claude-Mem 核心架构梳理

Claude-Mem 是一个为 CLI 类型的 AI Agent 工具设计的长效记忆压缩和检索系统。其核心架构围绕**会话监控（Transcript Watching）**、**数据持久化（SQLite & Chroma）**、和**基于 Provider 的语义压缩（Summarization & Observation generation）**展开。

### 1.1 核心组件与数据流转
- **Transcript Processor (会话监控与解析)**: 位于 `src/services/transcripts/`。核心类 `TranscriptEventProcessor` 负责监听和解析底层 CLI 工具（如 Claude Code、Codex）产生的日志（如 `.claude/transcripts/` 中的 JSON 文件）。
  - **主要事件拦截**: `session_init`（会话开始）、`user_message`（用户提问）、`tool_use` / `tool_result`（工具调用及返回）、`session_end`（会话结束）。
  - **数据规范化**: 这些日志文件被解析后，将其标准化为 `claude-mem` 内部的格式，推送到内部数据库中。

- **SQLite 存储核心 (Database & Models)**: 位于 `src/services/sqlite/`。底层数据结构由 `schema.sql` 定义。
  - **`sdk_sessions`**: 记录各个 CLI 工具的会话（包括开始、结束时间、平台来源等）。
  - **`user_prompts`**: 记录用户的查询历史。
  - **`pending_messages`**: 作为处理队列，暂存待处理的工具调用和会话上下文，等待 Worker 去读取和处理。
  - **`observations`**: 长期记忆的核心。每当检测到工具调用完成（特别是读取或修改文件时），系统会将其作为一条 observation。
  - **`session_summaries`**: 会话结束时生成的总结性记忆。

- **Worker Service & Provider 压缩机制**: 位于 `src/services/worker/`。
  - 系统内置了多个 Provider（如 `ClaudeProvider.ts`, `OpenRouterProvider.ts`），其作用并不是作为前端对话的 LLM，而是作为**记忆压缩引擎**后台运行。
  - **Observation Generation**: 系统调用 LLM，配合 `buildObservationPrompt`，将枯燥的工具调用日志转化为带有语义、摘要信息的“Observation”。
  - **Session Summary**: 在 `session_end` 时，利用 `buildSummaryPrompt` 读取整个会话上下文，让 LLM 总结出经验、问题和项目整体进展。
  - **Chroma Vector DB (`src/services/sync/ChromaSync.ts`)**: 最终的记忆除了存入 SQLite，还会同步到 ChromaDB 进行向量化，以支持未来的 RAG 语义搜索（即 `mem-search` 工具）。

---

## 2. 基于 "Pi-Coding-Agent" 的静态会话分析集成评估

### 2.1 Pi-Coding-Agent 简介
`pi-coding-agent` 是由 `@earendil-works/pi` 提供的一个交互式编码助手 CLI。它具备完整的状态管理、工具调用（tool calling）机制，并且其执行过程通常会保留为本地会话记录。

### 2.2 “仅静态分析 Session 存档”的可行性分析
你提出 **“session对接部分可以简化为从各类工具的session存档开始分析”**。这是一个非常高效的切入点，**完全可行，且能大幅降低集成成本**。

#### A. 为什么可行？
1. **解耦实时 Hook 的依赖**: 当前 `claude-mem` 针对 Claude Code 设计了复杂的实时生命周期 Hooks（如通过 MCP 拦截或进程监控）。而基于“静态存档分析”的方法，意味着我们不需要修改 `pi-coding-agent` 的源代码或注入 Hook，只需要等待会话结束或定期扫描其日志目录。
2. **事件映射的兼容性**:
   - `pi-coding-agent` 必定存在类似的日志输出，包含大模型的思考、工具调用（输入和输出）以及用户的提示词。
   - `claude-mem` 的 `TranscriptEventProcessor` 就是通过匹配预定义的 Schema（`TranscriptSchema`）来工作。只需编写一个适配 `pi` 日志格式的新 JSON Schema 或 Parser 脚本，将 `pi` 的对话树解析为 `session_init`、`tool_use`、`tool_result` 等标准事件即可。

#### B. 实施步骤与核心抽象层对接
如果要完成这一集成，具体路径如下：

1. **日志监控层 (Log Watcher)**:
   - 探明 `pi-coding-agent` 会话存档存放的路径及其格式（通常是 JSON 数组或 JSONL 格式）。
   - 在 `claude-mem` 的 `src/services/transcripts/config.ts` 或对应配置处，新增一个针对 `pi-coding-agent` 目录的 Watch Target。
2. **Schema 转换层**:
   - 编写针对 `pi` 存档的解析规则（类似于 `claude-mem` 内部现有的 Transcript Schema 匹配逻辑）。
   - 将 `pi` 的历史记录提取并映射为 `claude-mem` 中的 `sdk_sessions` 和 `pending_messages` 表项。
3. **记忆生成复用**:
   - 一旦数据进入 `pending_messages` 且带有 `platform_source='pi'`，现有的 Worker Service 会自动接管。
   - 现有的 `OpenRouterProvider` 或 `ClaudeProvider` 将继续工作，它们会读取这些 `pending_messages`（即提取出的 pi 工具调用记录），生成结构化的 `observations` 和 `session_summaries`。

---

## 3. 结论

将 `claude-mem` 更换/扩展为支持基于 `pi-coding-agent` 是**高度可行**的。

由于你的需求仅限于**从各类工具的 session 存档开始静态分析**，这恰巧击中了 `claude-mem` 现存架构中最核心也最解耦的部分（Transcript Processor -> SQLite -> Background LLM Summarization）。

**最核心的部分** 是：
1. **统一数据模型（SQLite Schema）**：一切不同平台的数据最终都收束于 `pending_messages` 和 `observations` 表。
2. **Transcript 处理管道**：只需要适配 `pi` 的日志格式生成标准事件流。

这意味着你不必触碰复杂的 MCP 接口或进程注入逻辑，仅需专注于编写一个**“Pi Session Log to Claude-Mem DB”**的数据清洗和导入模块，剩下的长效记忆压缩、向量化存储和搜索检索机制，`claude-mem` 原有的后台 Worker 会自动完成。