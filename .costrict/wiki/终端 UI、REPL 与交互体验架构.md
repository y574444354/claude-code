# 终端 UI、REPL 与交互体验架构

## 文档范围与依据

本文基于以下源码与可确认结构整理：

- `src/screens/REPL.tsx`
- `src/screens/Doctor.tsx`
- `src/screens/ResumeConversation.tsx`
- `src/components/PromptInput/PromptInput.tsx`
- `src/components/Messages.tsx`
- `src/components/FullscreenLayout.tsx`
- `src/components/TaskListV2.tsx`
- `src/components/permissions/PermissionRequest.tsx`
- `src/components/permissions/SandboxPermissionRequest.tsx`
- `src/components/tasks/BackgroundTasksDialog.tsx`
- `src/components/SessionBackgroundHint.tsx`
- `src/components/RemoteCallout.tsx`
- `src/hooks/useReplBridge.tsx`
- `src/hooks/useRemoteSession.ts`
- `src/hooks/useSSHSession.ts`
- `src/hooks/useIDEIntegration.tsx`
- `src/hooks/useBackgroundTaskNavigation.ts`
- `src/hooks/useSessionBackgrounding.ts`
- `src/context/modalContext.tsx`
- `src/context/overlayContext.tsx`
- `src/context/promptOverlayContext.tsx`
- `src/context/QueuedMessageContext.tsx`

只总结源码中能直接确认的事实，不对未展开文件做推断。

---

## TUI 技术基础

### Ink / React 在项目中的职责

该项目的终端 UI 明确建立在 **React + Ink** 之上。

- `src/screens/REPL.tsx`、`src/screens/Doctor.tsx`、`src/screens/ResumeConversation.tsx` 都以 React 组件形式组织屏幕。
- 终端渲染基础组件来自 `../ink.js`，例如 `Box`、`Text`、`useInput`、`useStdin`、`useTerminalTitle`、`useTerminalFocus` 等，说明项目在 Ink 之上封装了一层本地终端能力。
- `src/components/FullscreenLayout.tsx` 中使用 `ScrollBox`、绝对定位、底部固定区域、ModalContext、PromptOverlayProvider 等机制，说明 TUI 已不只是“顺序打印文本”，而是具备布局、滚动、浮层、粘性头部和交互状态管理的完整 UI 框架。

可以把职责粗分为：

| 层 | 职责 |
|---|---|
| React | 组件树、状态组合、条件渲染、hook 驱动流程 |
| Ink / 自定义 ink 扩展 | 终端事件、布局、滚动、Alt Screen、标题、通知、输入 |
| Screen 组件 | 把业务会话、权限、任务、恢复、远程连接拼成完整交互屏幕 |

### 全屏与非全屏两套渲染语义

`src/components/FullscreenLayout.tsx` 明确支持两种模式：

- **Fullscreen 模式**：
  - 使用 `ScrollBox` 承载滚动区。
  - `bottom` 区域固定在底部。
  - `overlay` 渲染在滚动区内部、消息之后。
  - `modal` 渲染为绝对定位的底部锚定面板。
  - 通过 `PromptOverlayProvider` 把提示建议与 prompt 上方浮层挪出裁剪区域。
- **非 Fullscreen 模式**：
  - 直接顺序渲染 `{scrollable}{bottom}{overlay}{modal}`。

这意味着 REPL 的 UI 代码并不是“为一种终端表现写死”，而是围绕 `FullscreenLayout` 提供统一抽象，然后由该布局在不同终端策略下决定最终渲染方式。

### 上下文型 UI 基础设施

项目为 TUI 维护了若干 UI 上下文：

- `src/context/modalContext.tsx`
  - 提供 modal 内可用的 `rows`、`columns`、`scrollRef`
  - 用于让对话框在 modal slot 内按真实可用空间分页和滚动
- `src/context/overlayContext.tsx`
  - 用于跟踪当前是否存在 overlay
  - 解决 Escape 键在 overlay 打开时的协调问题
  - 还区分了 `autocomplete` 这类 non-modal overlay
- `src/context/promptOverlayContext.tsx`
  - 为 prompt 上方浮层提供数据/对话框双通道 portal
  - 避免被 Fullscreen bottom slot 的 `overflowY:hidden` 裁剪
- `src/context/QueuedMessageContext.tsx`
  - 为排队消息提供布局上下文，描述是否排队、是否首项、padding 宽度

这些 context 说明该项目的终端交互已经具备“多层 UI 叠加”的复杂度：滚动层、底部输入层、浮层、modal 层、队列消息层彼此独立但可协同。

### 架构示意图

```text
+------------------------------------------------------+
| AlternateScreen / Ink Root                           |
|  KeybindingSetup                                     |
|   Global handlers / cancel / scroll handlers         |
|    FullscreenLayout                                  |
|    +----------------------------------------------+  |
|    | scrollable: Messages / status / tool JSX     |  |
|    | overlay: permission overlay after transcript  |  |
|    | bottom: prompt / spinner / task list / dialogs| |
|    | modal: local-jsx centered dialogs             |  |
|    +----------------------------------------------+  |
|                                                      |
| Contexts: Modal / Overlay / PromptOverlay / AppState|
+------------------------------------------------------+
```

---

## 核心屏幕与职责

### 1. `src/screens/REPL.tsx`：核心交互屏幕

`REPL` 是项目的核心 TUI 屏幕，职责明显超过“输入一行 prompt 并显示输出”。从导入与状态组织可以直接确认，它承担了以下能力边界：

1. **会话主循环入口**
   - 负责消息状态 `messages`
   - 负责输入状态、提交、取消、中断、恢复
   - 负责 query 生命周期与 streaming UI

2. **多来源消息协调**
   - 本地提交
   - 远程会话 `useRemoteSession`
   - SSH 会话 `useSSHSession`
   - direct connect
   - bridge 模式 `useReplBridge`
   - inbox / mailbox / scheduled tasks / proactive tick

3. **多类弹窗与交互优先级仲裁**
   - `getFocusedInputDialog()` 明确统一管理焦点归属
   - 支持 message selector、tool permission、sandbox permission、prompt、elicitation、cost、idle-return、IDE onboarding、remote callout、LSP/plugin hint、desktop upsell、ultraplan 等

4. **任务与后台会话入口**
   - 背景任务导航 `useBackgroundTaskNavigation`
   - 会话后台化 `useSessionBackgrounding`
   - 任务列表 `TaskListV2`
   - 背景任务详情 `BackgroundTasksDialog`

5. **远程/IDE/桥接集成入口**
   - `useRemoteSession`
   - `useSSHSession`
   - `useDirectConnect`
   - `useReplBridge`
   - `useIDEIntegration`

6. **恢复与继续会话能力**
   - 初始化消息与恢复消息
   - 会话切换、工作区恢复、成本恢复、文件历史恢复

7. **全屏 TUI 运行时拼装**
   - 通过 `FullscreenLayout` 统一组织消息区、底部区、overlay、modal

### 2. `src/screens/ResumeConversation.tsx`：会话恢复入口

`ResumeConversation` 的职责非常清晰：

- 加载同 repo 或跨项目会话日志：`loadSameRepoMessageLogsProgressive`、`loadAllProjectsMessageLogsProgressive`
- 支持按 PR 过滤：`parsePrIdentifier()`
- 校验跨项目 resume：`checkCrossProjectResume()`
- 恢复会话内容、agent 信息、工作树、metadata、cost
- 最终在 `resumeData` 准备好后转交给 `REPL`

关键行为：

```tsx
if (resumeData) {
  return <REPL
    initialMessages={resumeData.messages}
    initialFileHistorySnapshots={resumeData.fileHistorySnapshots}
    initialContentReplacements={resumeData.contentReplacements}
    initialAgentName={resumeData.agentName}
    initialAgentColor={resumeData.agentColor}
    ...
  />
}
```

这说明 **ResumeConversation 本身不是另一套聊天 UI**，而是“会话选择与恢复前置流程”，真正的交互仍回到 `REPL`。

### 3. `src/screens/Doctor.tsx`：诊断型信息屏幕

`Doctor` 并非 REPL 子视图，而是一个独立的诊断屏幕，用于展示：

- 安装状态、版本、包管理器、安装路径、可执行路径
- ripgrep 状态
- auto-update 频道与版本信息
- 设置校验错误
- 沙箱诊断区 `SandboxDoctorSection`
- MCP 解析告警 `McpParsingWarnings`
- keybinding 告警 `KeybindingWarnings`
- 环境变量校验
- 版本锁、agent 解析错误、插件错误
- 权限规则不可达警告与上下文使用警告

可见项目的屏幕组织不是“只有 REPL 一页”，而是 **REPL 作为核心工作台，Doctor 作为运维/诊断屏幕**。

---

## REPL 运行时组成

### 1. REPL 的主要状态域

从 `src/screens/REPL.tsx` 可确认，REPL 至少同时维护以下状态域：

- **会话消息**：`messages`
- **输入与输入模式**：`inputValue`、`inputMode`、`vimMode`
- **加载 / streaming**：`isLoading`、`streamingText`、`streamingToolUses`
- **权限与弹窗队列**：
  - `toolUseConfirmQueue`
  - `sandboxPermissionRequestQueue`
  - `promptQueue`
  - `workerSandboxPermissions.queue`
  - `elicitation.queue`
- **任务与后台状态**：
  - `tasks`
  - `foregroundedTaskId`
  - teammate view / expandedView
- **远程状态**：
  - remote session
  - ssh session
  - repl bridge
- **恢复与会话元数据**：
  - `conversationId`
  - 初始消息 / 初始文件历史 / content replacement
- **UI 模式状态**：
  - transcript mode
  - message selector
  - cost dialog
  - idle return
  - IDE onboarding
  - remote callout

这表明 REPL 本质上是一个 **终端交互运行时协调器**。

### 2. 远程 / SSH / bridge / direct connect 统一为活动远程通道

`REPL` 中明确把多种远程方式汇总为一个 `activeRemote`：

```tsx
const remoteSession = useRemoteSession({...})
const directConnect = useDirectConnect({...})
const sshRemote = useSSHSession({...})

const activeRemote = sshRemote.isRemoteMode
  ? sshRemote
  : directConnect.isRemoteMode
    ? directConnect
    : remoteSession
```

说明 REPL 对上层交互暴露的是统一语义：

- 是否远程模式
- 如何发送消息
- 如何中断请求
- 如何断开连接

这是典型的“**不同传输实现，同一屏幕交互契约**”。

### 3. bridge 集成的职责边界

`src/hooks/useReplBridge.tsx` 可确认以下职责：

- 后台初始化始终在线的 bridge 连接
- 观察 `AppState.replBridgeEnabled`
- 把远端用户/助手消息写回 REPL 会话
- 从 claude.ai 注入 inbound user message 到本地命令队列 `enqueue(...)`
- 管理 bridge 连接状态、重试、失败熔断

注释中明确写到：

> Inbound messages from claude.ai are injected into the REPL via queuedCommands.

因此 bridge 并不是独立 UI，而是 **把 Web/remote 端交互并入本地 REPL 输入流**。

### 4. Remote Session 的职责边界

`src/hooks/useRemoteSession.ts` 负责：

- 通过 WebSocket 接入远程 CCR 会话
- 将 SDK message 转成 REPL message
- 将本地用户输入 POST 到远程会话
- 将权限请求桥接到现有 `ToolUseConfirm` 队列
- 跟踪远程 background task 数量
- 检测超时与 compacting 状态

可见其设计目标是：**尽可能重用 REPL 现有权限与消息渲染体系，而不是另起一套远程专用 UI。**

### 5. SSH Session 的职责边界

`src/hooks/useSSHSession.ts` 与 `useRemoteSession` 形状一致，但底层使用 SSH 子进程：

- 同样暴露 `isRemoteMode / sendMessage / cancelRequest / disconnect`
- 同样把权限请求转成 `ToolUseConfirm`
- 同样把 SDK message 转成普通 REPL message
- 在连接掉线时追加系统消息提示

这让 REPL 可以以统一方式处理 SSH 与 WebSocket 远程模式。

### 6. IDE 集成的职责边界

`src/hooks/useIDEIntegration.tsx` 负责自动初始化 IDE 集成，并把 IDE 连接信息写入 `dynamicMcpConfig`：

```tsx
setDynamicMcpConfig(prev => ({
  ...prev,
  ide: {
    type: ide.url.startsWith("ws:") ? "ws-ide" : "sse-ide",
    url: ide.url,
    ideName: ide.name,
    authToken: ide.authToken,
    ideRunningInWindows: ide.ideRunningInWindows,
    scope: "dynamic"
  }
}))
```

这说明 IDE 集成在 UI 架构中主要扮演：

- 自动发现/连接 IDE
- 通过 MCP 动态配置把 IDE 接入会话能力层
- 必要时触发 onboarding 与安装状态 UI

### 7. 焦点对话框仲裁机制

`getFocusedInputDialog()` 是 REPL 中非常关键的状态仲裁函数。它按优先级决定当前占据输入焦点的交互单元。

可确认的候选包括：

- `message-selector`
- `sandbox-permission`
- `tool-permission`
- `prompt`
- `worker-sandbox-permission`
- `elicitation`
- `cost`
- `idle-return`
- `ide-onboarding`
- `model-switch`
- `undercover-callout`
- `effort-callout`
- `remote-callout`
- `lsp-recommendation`
- `plugin-hint`
- `desktop-upsell`
- `ultraplan-choice`
- `ultraplan-launch`

这意味着 REPL 并不依赖“谁先 render 谁抢焦点”的隐式规则，而是显式维护一个 **交互优先级决策点**。

### 8. 运行时组织图

```text
用户输入 / 远程输入 / inbox / scheduled tasks
                  |
                  v
            REPL submit/cancel loop
                  |
   +--------------+---------------+
   |              |               |
   v              v               v
Messages     Permission queues   Task/session state
   |              |               |
   +--------------+---------------+
                  |
            FullscreenLayout
      (scrollable / bottom / overlay / modal)
```

---

## 组件分层与类别

### 1. 屏幕层

屏幕层负责完整页面语义：

- `src/screens/REPL.tsx`
- `src/screens/Doctor.tsx`
- `src/screens/ResumeConversation.tsx`

这层组件拥有最多的跨域状态协调逻辑。

### 2. 布局与基础容器层

核心代表：`src/components/FullscreenLayout.tsx`

其职责：

- 统一组织 scrollable / bottom / overlay / modal
- 管理新消息 pill
- 管理 sticky prompt header
- 提供 ModalContext 和 PromptOverlayProvider
- 在 fullscreen 下封装 `ScrollBox`

它是 REPL 视觉骨架。

### 3. 消息组件层

`src/components/Messages.tsx` 是消息总入口；其下从文件名可确认存在多类消息组件：

- assistant 类：
  - `messages/AssistantTextMessage.tsx`
  - `messages/AssistantThinkingMessage.tsx`
  - `messages/AssistantToolUseMessage.tsx`
- user 类：
  - `messages/UserTextMessage.tsx`
  - `messages/UserImageMessage.tsx`
  - `messages/UserPromptMessage.tsx`
  - `messages/UserCommandMessage.tsx`
  - `messages/UserBashInputMessage.tsx`
  - `messages/UserBashOutputMessage.tsx`
- system / status 类：
  - `messages/SystemTextMessage.tsx`
  - `messages/SystemAPIErrorMessage.tsx`
  - `messages/RateLimitMessage.tsx`
  - `messages/ShutdownMessage.tsx`
  - `messages/CompactBoundaryMessage.tsx`
- tool result / plan / task 类：
  - `messages/UserToolResultMessage/*`
  - `messages/PlanApprovalMessage.tsx`
  - `messages/TaskAssignmentMessage.tsx`

`Messages.tsx` 本身还能确认以下处理职责：

- `normalizeMessages`
- `reorderMessagesInUI`
- tool use grouping：`applyGrouping`
- collapse：
  - `collapseBackgroundBashNotifications`
  - `collapseHookSummaries`
  - `collapseTeammateShutdowns`
  - `collapseReadSearchGroups`
- transcript 截断与虚拟滚动切换
- streaming tool use 合成消息

因此消息层不是简单 map 渲染，而是 **消息预处理 + 视图优化 + 行级组件分发**。

### 4. 输入组件层

`src/components/PromptInput/PromptInput.tsx` 是输入系统总入口。

从源码可确认其组织了：

- 文本输入：`TextInput`、`VimTextInput`
- 输入模式：`PromptInputModeIndicator`
- 提示与底栏：`PromptInputFooter`
- 排队命令：`PromptInputQueuedCommands`
- stash notice：`PromptInputStashNotice`
- model / fast / thinking / quick open / global search / history picker 等局部弹窗
- 背景任务对话框 `BackgroundTasksDialog`
- TeamsDialog / BridgeDialog / AutoModeOptInDialog

同时它深度依赖多个 hooks：

- `useArrowKeyHistory`
- `useHistorySearch`
- `useInputBuffer`
- `usePromptSuggestion`
- `useTypeahead`
- `useMaybeTruncateInput`
- `usePromptInputPlaceholder`
- `useShowFastIconHint`
- `useSwarmBanner`

因此 PromptInput 并不是一个单纯输入框，而是 **交互控制台的底部控制面板**。

### 5. 权限组件层

`src/components/permissions/PermissionRequest.tsx` 明确是 tool permission 的分发器。

它会按 Tool 类型分派到不同权限 UI：

- `FileEditPermissionRequest`
- `FileWritePermissionRequest`
- `BashPermissionRequest`
- `PowerShellPermissionRequest`
- `FilesystemPermissionRequest`
- `NotebookEditPermissionRequest`
- `EnterPlanModePermissionRequest`
- `ExitPlanModePermissionRequest`
- `SkillPermissionRequest`
- `AskUserQuestionPermissionRequest`
- `WebFetchPermissionRequest`
- 以及 fallback

这意味着权限 UI 层是一个 **以 Tool 为中心的可扩展渲染体系**。

另外，`src/components/permissions/SandboxPermissionRequest.tsx` 处理的是 **沙箱外网络访问**，并不走 `PermissionRequest` 的工具分发逻辑，而是独立弹窗。

### 6. tasks / 后台任务组件层

与任务视图相关的组件可从命名确认包括：

- `src/components/TaskListV2.tsx`
- `src/components/tasks/BackgroundTasksDialog.tsx`
- `src/components/tasks/BackgroundTask.tsx`
- `src/components/tasks/BackgroundTaskStatus.tsx`
- `src/components/tasks/ShellDetailDialog.tsx`
- `src/components/tasks/RemoteSessionDetailDialog.tsx`
- `src/components/tasks/AsyncAgentDetailDialog.tsx`
- `src/components/tasks/InProcessTeammateDetailDialog.tsx`
- `src/components/tasks/DreamDetailDialog.tsx`

其中：

- `TaskListV2` 负责底部展开式任务摘要
- `BackgroundTasksDialog` 负责后台任务列表与详情切换

### 7. settings / wizard / 其他界面族

从文件命名可确认项目存在多个独立 UI 家族：

- settings：`src/components/Settings/*`
- wizard：`src/components/wizard/*`
- sandbox：`src/components/sandbox/*`
- teams：`src/components/teams/*`
- TrustDialog：`src/components/TrustDialog/*`

这些说明 REPL 所在的 TUI 框架已支持多类型工作流对话界面，而不是只服务聊天记录本身。

---

## 输入、消息与权限交互

### 1. 输入处理链路

REPL 中，输入并非直接提交到模型，而是先经过多层协调：

1. `PromptInput` 收集输入与编辑状态
2. `onSubmit(...)` 执行提交前处理
3. 即时命令（local-jsx / immediate command）可直接拦截
4. 普通 prompt 进入 query 主循环
5. query 期间 streamingText / streamingToolUses / messages 会被分别更新

代码中可见对即时命令的特别处理：

```tsx
if (matchingCommand && shouldTreatAsImmediate && matchingCommand.type === 'local-jsx') {
  // Execute the command directly
}
```

这说明 PromptInput 同时承担：

- 自然语言输入
- slash command 输入
- 粘贴内容引用展开
- 历史与搜索
- 本地 JSX 命令弹窗入口

### 2. 消息显示链路

`Messages.tsx` 的消息链路可以概括为：

```text
raw messages
  -> normalizeMessages
  -> compact-boundary awareness
  -> reorderMessagesInUI
  -> brief/transcript filtering
  -> grouping
  -> collapse
  -> renderable slice / virtual list
  -> MessageRow / message components
```

相关代码片段：

```tsx
const normalizedMessages = useMemo(
  () => normalizeMessages(messages).filter(isNotEmptyMessage),
  [messages],
)

const { messages: groupedMessages } = applyGrouping(messagesToShow, tools, verbose)

const collapsed = collapseBackgroundBashNotifications(
  collapseHookSummaries(
    collapseTeammateShutdowns(
      collapseReadSearchGroups(groupedMessages, tools)
    )
  ),
  verbose,
)
```

这体现出消息层的核心职责是 **把原始事件流整理成适合人阅读的终端会话视图**。

### 3. 权限交互分两大类

#### Tool permission

`PermissionRequest.tsx` 通过 `permissionComponentForTool(tool)` 分发不同权限组件。

特点：

- 与 Tool 类型强绑定
- 支持 sticky footer（见 `setStickyFooter`）
- 使用 `useNotifyAfterTimeout` 做权限等待通知
- 统一接入 REPL 的 `toolUseConfirmQueue`

#### Sandbox permission

`SandboxPermissionRequest.tsx` 独立处理网络访问授权：

- 展示 host
- 支持“允许”“允许并记住”“拒绝”
- 使用 `PermissionDialog + Select`

REPL 中这类请求还支持：

- swarm worker 通过 mailbox 转发给 leader 审批
- 本地批准后批量解决同 host 的待决请求
- 可把允许规则持久化到本地 settings

### 4. 焦点压制与取消逻辑

REPL 对“输入中”和“弹窗中”的关系管理得很细：

- `getFocusedInputDialog()` 决定当前焦点对话框
- `hasSuppressedDialogs` 表示用户正在输入，因此某些 dialog 虽已存在但被压制
- `overlayContext` 让 Escape 在 overlay 激活时不要误伤全局取消

这说明其交互设计目标是：

- 用户正在输入时，尽量不突然抢焦点
- 但高优先级弹窗仍能正确展示
- Esc/中断行为能依据当前交互上下文做正确处理

### 5. Prompt 上方浮层机制

`promptOverlayContext.tsx` 的注释说明非常明确：

- Fullscreen bottom slot 带 `overflowY:hidden`
- 浮在 prompt 上方的内容会被裁剪
- 因此 suggestion / dialog 需要通过 provider 转移到布局层外部渲染

这是一处典型的 TUI 细节：布局裁剪、滚动与浮层之间存在真实冲突，项目用专门 context 解决了它。

---

## 任务与后台会话界面

### 1. 任务摘要：`TaskListV2`

`src/components/TaskListV2.tsx` 可确认其职责包括：

- 显示任务总数、完成数、进行中、待处理
- 根据终端高度控制最大展示数
- 对最近完成任务设置 TTL（30 秒）
- 优先展示 recently completed / in_progress / pending
- 展示任务 owner、阻塞关系、活动摘要
- 与 swarm teammate 状态联动

这说明 TaskListV2 不是静态 todo 列表，而是面向 REPL 底部区域的 **紧凑任务摘要组件**。

### 2. 后台任务对话框：`BackgroundTasksDialog`

`src/components/tasks/BackgroundTasksDialog.tsx` 明确负责：

- 列表 / 详情双态切换
- 按任务类型分类：
  - local_bash
  - remote_agent
  - local_agent
  - in_process_teammate
  - local_workflow
  - monitor_mcp
  - dream
  - leader
- 注册为 overlay：`useRegisterOverlay('background-tasks-dialog')`
- 键盘导航与任务操作

因此它是 REPL 中“后台工作管理台”的核心。

### 3. 背景任务导航 hook

`src/hooks/useBackgroundTaskNavigation.ts` 可确认支持：

- `Shift+Up/Down` 在 leader / teammate / hide row 之间导航
- `Enter` 确认
- `f` 查看 transcript
- `k` kill 选中 teammate
- `Esc` 在 viewing / selecting 模式下分别执行不同退出逻辑

这说明后台任务并不是通过鼠标或命令调用才能管理，而是有一套 **键盘优先的导航协议**。

### 4. 会话后台化能力

`src/hooks/useSessionBackgrounding.ts` 负责：

- 将当前前台会话转入后台
- 将 foregrounded task 的消息同步回主视图
- 在任务结束后自动恢复状态
- 把任务 abortController 接回 REPL，使 Escape 仍可中断

这表示 REPL 支持“当前会话退到后台、以后再前台查看”的交互模式，而不是单路串行会话。

### 5. 后台会话提示

`src/components/SessionBackgroundHint.tsx` 显示 Ctrl+B 提示，并使用双击模式：

- 第一次按下：显示 hint
- 时间窗内第二次按下：执行背景化

注释明确提到只在以下场景启用：

1. `isLoading` 为 true
2. 没有更高优先级前台任务

这体现了 REPL 对快捷键冲突的谨慎处理。

### 6. 远程控制提示

`src/components/RemoteCallout.tsx` 是首开提示：

- 告知 Remote Control 作用
- 提供“Enable Remote Control for this session”与 dismiss 选项
- mount 时将 `remoteDialogSeen` 永久标记为已看过

说明远程控制能力在 UI 上被视作一个 **显式启用的会话级能力**，不是默认强侵入式行为。

---

## UI 相关维护要点

### 1. REPL 是高耦合协调层，新增交互优先放到明确边界内

`REPL.tsx` 非常大，且同时承担：消息、输入、任务、权限、远程、恢复、弹窗仲裁。维护时应优先把新能力挂到既有边界上：

- 新输入能力：优先进入 `PromptInput` 或其 hooks
- 新消息形态：优先进入 `Messages` 的预处理/分发链
- 新权限类型：优先进入 `PermissionRequest` 的 tool 分发体系
- 新底部/浮层对话框：优先复用 `FullscreenLayout` 的 `bottom / overlay / modal`

### 2. FullscreenLayout 是 TUI 视觉契约，避免绕开它直接叠 UI

从 `FullscreenLayout.tsx` 可确认项目已经把多种层级分清：

- scrollable
- overlay
- bottom
- modal
- prompt overlay

新增 UI 如果直接插入 scrollable 或 bottom，很容易导致：

- 滚动区抖动
- 裁剪异常
- 焦点错乱
- 新消息 pill / sticky prompt 行为失效

因此应优先确认目标界面属于哪一层。

### 3. 焦点与取消语义是维护重点

新增弹窗时至少要考虑：

- 是否应该进入 `getFocusedInputDialog()`
- 是否应注册 overlay：`useRegisterOverlay(...)`
- 是否应该抑制 PromptInput 焦点
- Escape 是取消当前弹窗，还是中断当前请求

否则很容易破坏 REPL 当前已建立的键盘交互秩序。

### 4. 消息层性能优化是显式设计目标

`Messages.tsx` 中已有多处性能导向设计：

- normalize / grouping / collapse 使用 `useMemo`
- transcript 截断
- virtual scroll
- 非虚拟模式安全 cap
- streaming tool use 预计算

因此维护消息渲染时，应避免：

- 每次滚动都重新跑全量 O(n) 预处理
- 为消息行生成不稳定 key
- 在 fullscreen 下不必要地扩大渲染范围

### 5. PromptInput 是交互集线器，不宜把业务状态散落到外层

从 `PromptInput.tsx` 可见，其已经协调了：

- footer pill 导航
- team / bridge / tasks / model / quick open / history / search 等 UI
- 输入模式与光标状态
- history / suggestion / typeahead

因此新增底部交互项时，优先与 `PromptInput` 现有 footer/item 机制对齐，而不是在 REPL 外层重复做一次键盘逻辑。

### 6. 恢复能力与主 REPL 是同一体系

`ResumeConversation.tsx` 最终仍进入 `REPL`。因此新增会话级 UI 状态时，要考虑：

- 是否需要在 resume 时恢复
- 是否要进入 `initialMessages` 或相关恢复上下文
- 是否会影响 `switchSession / restoreSessionMetadata / restoreWorktreeForResume`

### 7. Doctor 屏幕适合放“诊断事实”，不适合承载运行时控制逻辑

`Doctor.tsx` 展现的是状态检查与告警聚合。新增 REPL 运行时控制功能时，应优先考虑 REPL / command / dialog；新增诊断可见性时，再考虑接入 Doctor。

---

## 附：核心关系总结

### REPL 与主要组件/Hook 的关系

```text
REPL
├─ 布局：FullscreenLayout
├─ 消息：Messages
├─ 输入：PromptInput
├─ 任务摘要：TaskListV2
├─ 工具权限：PermissionRequest
├─ 沙箱权限：SandboxPermissionRequest
├─ 背景任务界面：BackgroundTasksDialog
├─ 后台会话提示：SessionBackgroundHint
├─ 远程提示：RemoteCallout
├─ 远程连接：useRemoteSession / useSSHSession / useDirectConnect
├─ Bridge：useReplBridge
├─ IDE：useIDEIntegration
├─ 后台任务导航：useBackgroundTaskNavigation
└─ 会话后台化：useSessionBackgrounding
```

### 结论

该项目的终端 UI 不是“聊天输出 + 输入框”的轻量包装，而是一个围绕 `REPL` 构建的 **React/Ink 终端交互运行时**：

- `Ink/React` 负责声明式组件与终端渲染
- `FullscreenLayout` 负责滚动、底部固定、overlay、modal 的布局契约
- `Messages` 负责消息事件流到可读 transcript 的整理
- `PromptInput` 负责底部输入与快捷交互控制台
- `PermissionRequest / SandboxPermissionRequest` 负责两套权限交互模型
- `TaskListV2 / BackgroundTasksDialog / useSessionBackgrounding` 负责任务与后台会话体验
- `useRemoteSession / useSSHSession / useReplBridge / useIDEIntegration` 负责把远程、SSH、Web、IDE 能力并入同一交互面
- `ResumeConversation` 与 `Doctor` 分别提供会话恢复入口和诊断屏幕

整体上，这是一个以 `REPL` 为核心、以组件和 hook 分层、并通过 context + layout 把复杂 TUI 交互稳定组织起来的架构。
