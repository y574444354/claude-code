# Claude Code 源码解析

> Anthropic 官方 CLI 工具 `@anthropic-ai/claude-code` 的源码分析仓库

## 项目概述

本仓库包含 Claude Code（版本 `^2.1.87`）的完整源代码，是 Anthropic 发布的 AI 辅助编程命令行工具。Claude Code 通过与 Claude 模型深度集成，提供交互式代码编写、调试、重构等能力，支持 CLI、桌面端（Mac/Windows）、Web 端以及 IDE 插件（VS Code、JetBrains）多种接入方式。

## 技术栈

| 技术 | 用途 |
|------|------|
| TypeScript / TSX | 核心业务逻辑与 UI 组件 |
| React (Ink) | 终端 UI 渲染框架 |
| Bun | 构建运行时 |
| Node.js | 跨平台运行支持 |

## 目录结构

```
claude_code_source/
├── src/
│   ├── entrypoints/        # 程序入口（CLI、SDK、MCP 服务器等）
│   ├── assistant/          # 对话历史管理
│   ├── bootstrap/          # 启动与状态初始化
│   ├── bridge/             # 远程桥接层（跨环境通信）
│   ├── buddy/              # AI 伴侣精灵（可视化交互角色）
│   ├── cli/                # CLI 核心逻辑（I/O、传输层、更新）
│   ├── commands/           # 内置斜杠命令实现
│   ├── components/         # React UI 组件库
│   ├── constants/          # 全局常量与提示词
│   ├── context/            # React Context 状态管理
│   ├── coordinator/        # 多 Agent 协调器
│   ├── hooks/              # React Hooks（通知、权限等）
│   ├── ink/                # 终端渲染组件与布局
│   ├── keybindings/        # 键盘快捷键绑定
│   ├── memdir/             # 持久化记忆目录管理
│   ├── migrations/         # 数据迁移工具
│   ├── native-ts/          # 原生 TypeScript 实现（颜色差异、文件索引等）
│   ├── outputStyles/       # 输出格式化样式
│   ├── plugins/            # 插件系统（内置 + 第三方）
│   ├── query/              # API 请求封装
│   ├── remote/             # 远程执行支持
│   ├── schemas/            # 数据结构校验 Schema
│   ├── screens/            # 全屏交互页面
│   ├── server/             # 本地服务器模块
│   ├── services/           # 业务服务层
│   ├── skills/             # 技能系统（内置技能定义）
│   ├── state/              # 全局状态管理
│   ├── tasks/              # 异步任务执行引擎
│   ├── tools/              # 工具集（Claude 可调用的能力）
│   ├── types/              # TypeScript 类型定义
│   ├── upstreamproxy/      # 上游代理配置
│   ├── utils/              # 通用工具函数
│   ├── vim/                # Vim 模式支持
│   └── voice/              # 语音输入输出
├── vendor/                 # 原生模块源码
│   ├── audio-capture-src/      # 音频捕获
│   ├── image-processor-src/    # 图像处理
│   ├── modifiers-napi-src/     # 键盘修饰键 N-API
│   └── url-handler-src/        # URL 协议处理
├── package.json
└── package-lock.json
```

## 核心模块详解

### 工具系统（`src/tools/`）

Claude 可调用的原子能力，每个工具独立封装：

| 工具 | 功能描述 |
|------|---------|
| `AgentTool` | 启动子 Agent 执行复杂任务 |
| `BashTool` | 执行 Bash 命令 |
| `PowerShellTool` | 执行 PowerShell 命令（Windows） |
| `FileReadTool` | 读取文件内容 |
| `FileEditTool` | 精确编辑文件（字符串替换） |
| `FileWriteTool` | 写入文件 |
| `GlobTool` | 文件模式匹配搜索 |
| `GrepTool` | 基于 ripgrep 的内容搜索 |
| `WebFetchTool` | 获取 Web 页面内容 |
| `WebSearchTool` | 网络搜索 |
| `MCPTool` | MCP 协议工具调用 |
| `TaskCreateTool` | 创建任务追踪条目 |
| `TaskUpdateTool` | 更新任务状态 |
| `ScheduleCronTool` | 定时任务调度 |
| `EnterPlanModeTool` | 进入计划模式 |
| `EnterWorktreeTool` | 创建 Git Worktree 隔离环境 |
| `SkillTool` | 执行用户自定义技能 |
| `AskUserQuestionTool` | 向用户提问 |
| `NotebookEditTool` | 编辑 Jupyter Notebook |
| `LSPTool` | LSP 语言服务协议集成 |
| `SendMessageTool` | 向子 Agent 发送消息 |

### 命令系统（`src/commands/`）

超过 60 个内置斜杠命令，涵盖：

- **会话管理**：`/resume`、`/session`、`/clear`、`/compact`、`/export`
- **配置管理**：`/config`、`/model`、`/theme`、`/permissions`、`/hooks`
- **认证**：`/login`、`/logout`、`/oauth-refresh`
- **MCP 集成**：`/mcp`、`/remote-env`
- **AI 功能**：`/plan`、`/review`、`/agents`、`/skills`、`/memory`
- **开发工具**：`/diff`、`/branch`、`/issue`、`/pr_comments`
- **调试诊断**：`/doctor`、`/stats`、`/cost`、`/debug-tool-call`
- **多媒体**：`/voice`、`/chrome`
- **个性化**：`/vim`、`/stickers`、`/color`

### 桥接层（`src/bridge/`）

实现 Claude Code 在不同执行环境间的通信协议：

- **`replBridge`**：REPL 模式双向通信
- **`remoteBridgeCore`**：远程环境桥接核心
- **`codeSessionApi`**：会话 API 封装
- **`jwtUtils`**：JWT 认证工具
- **`trustedDevice`**：可信设备管理
- **`flushGate`**：消息刷新门控

### 服务层（`src/services/`）

| 服务 | 功能 |
|------|------|
| `AgentSummary` | Agent 执行摘要生成 |
| `MagicDocs` | 智能文档生成 |
| `SessionMemory` | 会话记忆持久化 |
| `extractMemories` | 自动记忆提取 |
| `compact` | 对话压缩（上下文管理） |
| `lsp` | 语言服务器协议集成 |
| `mcp` | MCP 服务器管理 |
| `oauth` | OAuth 认证流程 |
| `settingsSync` | 设置同步 |
| `teamMemorySync` | 团队记忆同步 |
| `policyLimits` | 策略限制管理 |
| `analytics` | 遥测数据收集 |

### 任务引擎（`src/tasks/`）

支持多种任务执行模式：

- **`LocalShellTask`**：本地 Shell 任务
- **`LocalAgentTask`**：本地 Agent 任务
- **`RemoteAgentTask`**：远程 Agent 任务
- **`InProcessTeammateTask`**：进程内协作 Agent
- **`DreamTask`**：后台梦境任务（实验性）

### 技能系统（`src/skills/`）

内置技能列表：

| 技能 | 用途 |
|------|------|
| `loop` | 循环执行命令 |
| `simplify` | 代码简化优化 |
| `remember` | 持久化记忆 |
| `claudeApi` | Claude API 集成开发 |
| `updateConfig` | 配置更新 |
| `skillify` | 将 Markdown 转化为技能 |
| `scheduleRemoteAgents` | 调度远程 Agent |
| `ultraplan` | 超级计划模式 |

## 多 Agent 架构

Claude Code 通过 `coordinator` 模块实现多 Agent 协作：

```
用户输入
   │
   ▼
主 Agent（Orchestrator）
   │
   ├── AgentTool → 子 Agent 1（独立上下文）
   ├── AgentTool → 子 Agent 2（独立上下文）
   └── AgentTool → 子 Agent 3（独立上下文）
                        │
                   SendMessageTool（跨 Agent 通信）
```

支持的 Agent 后端（`src/utils/swarm/backends/`）：
- 本地进程内执行
- 远程 CCR 容器执行
- Swarm 分布式执行

## MCP（Model Context Protocol）集成

通过 `src/services/mcp/` 和 `MCPTool` 实现：

- 动态发现并连接 MCP 服务器
- 支持工具调用、资源读取
- OAuth 认证流程支持
- 服务器审批与信任管理

## 权限与安全

工具调用权限分层管理（`src/components/permissions/`）：

- **自动允许**：信任列表中的操作
- **需要审批**：文件写入、Shell 命令、Web 请求等
- **沙箱模式**：隔离执行环境（`src/utils/sandbox/`）
- **Hooks 系统**：`PreToolUse` / `PostToolUse` / `Stop` 钩子

## 快速开始

### 安装

```bash
npm install -g @anthropic-ai/claude-code
```

### 运行

```bash
# 交互模式
claude

# 非交互模式（单次任务）
claude -p "帮我重构这个函数"

# 指定模型
claude --model claude-opus-4-6

# 查看版本
claude --version
```

### 环境变量

```bash
# Anthropic API Key（直接 API 访问）
export ANTHROPIC_API_KEY=sk-ant-xxxxx

# 远程模式
export CLAUDE_CODE_REMOTE=true

# 禁用自动压缩
export DISABLE_AUTO_COMPACT=1

# 禁用后台任务
export DISABLE_BACKGROUND_TASKS=1
```

## 相关资源

- [官方文档](https://docs.anthropic.com/claude-code)
- [npm 包页面](https://www.npmjs.com/package/@anthropic-ai/claude-code)
- [问题反馈](https://github.com/anthropics/claude-code/issues)

## 许可证

本仓库仅用于源码研究与学习目的。Claude Code 版权归 Anthropic 所有。
