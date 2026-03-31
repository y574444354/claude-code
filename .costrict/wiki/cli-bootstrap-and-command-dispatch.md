# CLI 入口、启动流程与命令分发

本文基于以下实际代码生成：`src/entrypoints/cli.tsx`、`src/main.tsx`、`src/commands.ts`、`src/entrypoints/init.ts`，以及 `src/commands/` 下已有命令结构。重点说明 CLI 如何在“轻量 bootstrap → 主初始化 → Commander/命令体系 → REPL/服务入口”之间完成分层分发。

## CLI bootstrap 快速路径

`src/entrypoints/cli.tsx` 是最外层入口。它的目标不是完整初始化，而是**尽量在最少模块加载下完成若干高频/性能敏感路径**。文件顶部已经包含一些必须在导入前生效的环境修正：

- 关闭 `COREPACK_ENABLE_AUTO_PIN`，避免 corepack 自动改写用户 `package.json`
- 在 `CLAUDE_CODE_REMOTE=true` 时给子进程追加 `--max-old-space-size=8192`
- 在 `ABLATION_BASELINE` 特性打开且环境变量存在时，提前写入一组关闭复杂能力的环境变量，例如 `CLAUDE_CODE_SIMPLE`、`CLAUDE_CODE_DISABLE_BACKGROUND_TASKS`

核心思想是：**只有命中快速路径时，才动态导入对应模块；否则最后再导入 `src/main.tsx`**。

### 快速路径总览

```mermaid
flowchart TD
  A[cli.tsx 启动] --> B{argv 是否命中快速路径}
  B -->|--version| V[直接输出版本并退出]
  B -->|--dump-system-prompt| DSP[启用配置并渲染 system prompt]
  B -->|--daemon-worker| DW[导入 daemon/workerRegistry 并运行 worker]
  B -->|remote-control / rc / remote / sync / bridge| BR[桥接/远控快速入口]
  B -->|daemon| DM[导入 daemon/main 并运行 supervisor]
  B -->|ps/logs/attach/kill/--bg| BG[导入 cli/bg.js 管理后台会话]
  B -->|new/list/reply| TMP[模板任务快速入口]
  B -->|environment-runner| ER[导入 environment-runner/main]
  B -->|self-hosted-runner| SHR[导入 self-hosted-runner/main]
  B -->|--worktree + --tmux| TMUX[尝试提前 exec 到 tmux worktree]
  B -->|未命中| M[startCapturingEarlyInput → import main.js]
```

### `--version`：零额外模块加载

`cli.tsx` 对 `--version/-v/-V` 做了最极端的快路径处理：

```ts
if (args.length === 1 && (args[0] === '--version' || args[0] === '-v' || args[0] === '-V')) {
  console.log(`${MACRO.VERSION} (Claude Code)`)
  return
}
```

这一分支在注释中明确要求“zero imports beyond this file”，因此不会加载启动分析、配置、Commander 或 REPL 相关模块。

### `--dump-system-prompt`：只加载 prompt 所需最小集合

当 `DUMP_SYSTEM_PROMPT` 特性打开且首参为 `--dump-system-prompt` 时，bootstrap 会：

1. `enableConfigs()`
2. 获取模型：优先 `--model`，否则 `getMainLoopModel()`
3. 调用 `getSystemPrompt([], model)`
4. 直接输出文本后退出

这条路径刻意绕开 `main.tsx` 的完整初始化，适合“在某个 commit 上抽取系统提示词”的离线用途。

### daemon worker / daemon supervisor

`cli.tsx` 将 daemon 分成两层：

- `--daemon-worker <kind>`：直接导入 `src/daemon/workerRegistry.js` 执行具体 worker
- `daemon [subcommand]`：导入 `src/daemon/main.js` 启动长生命周期 supervisor

其中 worker 路径尤其强调“lean”：

- 不在 bootstrap 层执行 `enableConfigs()`
- 不初始化 analytics sinks
- 如果某个 worker 自己需要配置或认证，由其 `run()` 内部负责

这说明 daemon worker 被设计为**由 supervisor 派生、启动成本敏感的内部子进程**。

### bridge / remote-control 快速入口

以下别名都在 bootstrap 层提前截获：

- `remote-control`
- `rc`
- `remote`
- `sync`
- `bridge`

命中后流程为：

1. `enableConfigs()`
2. 读取 bridge 相关能力：`getBridgeDisabledReason()`、`checkBridgeMinVersion()`
3. 先做认证检查：`getClaudeAIOAuthTokens()?.accessToken`
4. 再做 GrowthBook/runtime gate 检查
5. 再做组织策略检查：`waitForPolicyLimitsToLoad()` + `isPolicyAllowed('allow_remote_control')`
6. 最终进入 `bridgeMain(args.slice(1))`

代码注释特别强调：**认证检查必须先于 GrowthBook gate**，因为后者需要带用户上下文初始化，否则会拿到陈旧/默认值。

### background sessions 快速路径

`BG_SESSIONS` 打开时，以下入口不会走完整 CLI：

- `ps`
- `logs`
- `attach`
- `kill`
- 任意参数中包含 `--bg` 或 `--background`

bootstrap 仅做：

1. `enableConfigs()`
2. 动态导入 `src/cli/bg.js`
3. 按首参数分发到 `psHandler / logsHandler / attachHandler / killHandler / handleBgFlag`

这条路径直接操作 `~/.claude/sessions/` 注册表，避免完整 REPL 启动。

### `environment-runner` 与 `self-hosted-runner`

这两条都是完全 headless 的 runner 快速入口：

- `environment-runner` → `src/environment-runner/main.js`
- `self-hosted-runner` → `src/self-hosted-runner/main.js`

两者都通过 `feature()` 做构建期裁剪，只有命令存在时才会保留到构建产物里。

### `--worktree --tmux` 预处理

当同时检测到：

- `--tmux` 或 `--tmux=classic`
- `-w / --worktree / --worktree=...`

bootstrap 会先启用配置并检查 `isWorktreeModeEnabled()`，然后调用 `execIntoTmuxWorktree(args)`。若结果 `handled=true`，则**在进入 `main.tsx` 之前就完成 tmux/worktree 切换**。

### 兜底：进入 `main.tsx`

未命中快速路径时，bootstrap 只做三件事：

```ts
startCapturingEarlyInput()
const { main: cliMain } = await import('../main.js')
await cliMain()
```

这意味着 `src/main.tsx` 是**完整 CLI 生命周期的真正装配层**；`cli.tsx` 只负责预过滤和性能敏感分流。

---

## main.tsx 初始化责任

`src/main.tsx` 不是单纯的 Commander 注册文件，而是整个 CLI 会话的主编排器。它处理的职责可以概括为：

1. **极早期安全/预取初始化**
2. **Commander 顶层选项与 `preAction` 初始化**
3. **默认命令 action 的重型装配**
4. **交互式 REPL / headless print / 远程会话 / SSH / direct connect 等执行分支**

### 顶层副作用：在大规模 import 前抢时间

文件顶部在大量 import 之前就执行：

- `profileCheckpoint('main_tsx_entry')`
- `startMdmRawRead()`
- `startKeychainPrefetch()`

注释说明这些调用的目的都是**把较慢的系统读取并行化到后续模块加载期间**。这不是业务初始化，而是启动性能优化。

### `preAction`：只在真正执行命令时初始化

`run()` 中创建 `CommanderCommand` 后，为整个 program 注册了 `preAction` hook：

```ts
program.hook('preAction', async thisCommand => {
  await Promise.all([ensureMdmSettingsLoaded(), ensureKeychainPrefetchCompleted()])
  await init()
  const { initSinks } = await import('./utils/sinks.js')
  initSinks()
  // 处理 --plugin-dir
  runMigrations()
  void loadRemoteManagedSettings()
  void loadPolicyLimits()
})
```

这段代码体现了 `main.tsx` 的初始化边界：

- `help` 展示不触发完整初始化
- 只有命令实际执行时，才触发 `init()`、日志 sinks、迁移、远程设置和策略加载

因此 `preAction` 是 **“命令执行前的通用初始化闸门”**。

### `src/entrypoints/init.ts` 的职责边界

`main.tsx` 中调用的 `init()` 由 `src/entrypoints/init.ts` 提供，它负责偏底层、可复用的初始化：

- `enableConfigs()` 启用配置系统
- `applySafeConfigEnvironmentVariables()` 提前应用“安全环境变量”
- `applyExtraCACertsFromConfig()` 在 TLS 连接前设置自定义 CA
- `setupGracefulShutdown()` 注册优雅退出
- 延迟初始化 1P event logging
- `populateOAuthAccountInfoIfNeeded()`
- `initJetBrainsDetection()`、`detectCurrentRepository()`
- 初始化 remote managed settings / policy limits 的 loading promise
- `configureGlobalMTLS()` 与 `configureGlobalAgents()`
- `preconnectAnthropicApi()` 预热网络连接
- 在远程环境下尝试初始化 upstream proxy
- Windows 下 `setShellIfWindows()`
- 注册 LSP manager cleanup 与 team cleanup
- 如启用 scratchpad，确保 scratchpad 目录存在

这说明 `init.ts` 更像**环境与基础设施初始化层**，而不是会话组装层。

### 信任、遥测与环境变量的时序

代码对“是否已经建立信任”非常敏感：

- `init.ts` 中先调用 `applySafeConfigEnvironmentVariables()`
- 完整的 `applyConfigEnvironmentVariables()` 则推迟到：
  - 非交互模式（`--print`）中直接执行，因为信任被视为隐含成立
  - 交互模式里，在 `showSetupScreens()` 之后执行后续需要信任的初始化
- `initializeTelemetryAfterTrust()` 也是在信任后才触发；若用户符合 remote managed settings 条件，还会等待远程设置加载后再重新应用 env 并初始化 telemetry

这套时序是 `main.tsx` 的核心机制之一：**避免在未信任目录中提早执行潜在危险的环境和外部程序逻辑**。

### 默认 action 中的装配职责

主命令 `.action(async (prompt, options) => { ... })` 非常大，但可以拆成几类职责：

#### 1. 早期 argv 重写与模式识别

在 `main()` 顶层，进入 `run()` 前已经处理了几类特殊入口：

- `cc://` / `cc+unix://` 连接地址：交互模式改写为主命令；headless 模式改写成内部 `open` 子命令
- `--handle-uri` / macOS URL handler：直接走深链处理后退出
- `assistant [sessionId]`：提前剥离 argv，让主命令使用完整 TUI
- `ssh <host> [dir]`：提前解析并剥离 argv，让后续主命令走 REPL 分支

这说明 `main.tsx` 自身也承担了一部分**比 Commander 更早的 argv 预处理**。

#### 2. 会话模式与入口类型判定

`main()` 会根据 `-p/--print`、`--init-only`、`--sdk-url`、TTY 情况计算 `isNonInteractive`，并据此：

- `setIsInteractive(...)`
- `initializeEntrypoint(isNonInteractive)`
- 进一步推导 `clientType`

这里的 `CLAUDE_CODE_ENTRYPOINT` 不只是埋点字段，也会影响后续行为分支，例如 `sdk-cli`、`remote`、`cli` 等。

#### 3. settings / permissions / tools / MCP 装配

主 action 里会依次完成：

- `eagerLoadSettings()` 提前解析 `--settings` 与 `--setting-sources`
- `initialPermissionModeFromCLI(...)`
- `initializeToolPermissionContext(...)`
- 解析 `--mcp-config` 为 `dynamicMcpConfig`
- 合并并过滤企业策略允许的 MCP server
- 处理 Claude in Chrome / Chicago MCP 等特殊来源的动态 MCP 配置
- 读取 `getClaudeCodeMcpConfigs(dynamicMcpConfig)` 或在 `--bare` / `--strict-mcp-config` 下缩减来源

这里可以看出：`main.tsx` 是**工具权限、CLI 动态 MCP、静态 MCP 配置、企业策略过滤**的汇合点。

#### 4. 插件、技能、命令与 agent 装配

在 `setup()` 前后，`main.tsx` 会完成以下关键拼装：

```ts
initBuiltinPlugins()
initBundledSkills()

const setupPromise = setup(...)
const commandsPromise = worktreeEnabled ? null : getCommands(preSetupCwd)
const agentDefsPromise = worktreeEnabled ? null : getAgentDefinitionsWithOverrides(preSetupCwd)
```

这里的顺序非常关键：

- 先 `initBuiltinPlugins()` 与 `initBundledSkills()`
- 再并行触发 `getCommands(...)`

注释明确说明这样做是为了避免 `getCommands()` 过早读取到“尚未注册 bundled skills/plugins 的空数组”。

#### 5. trust 之后的交互式初始化

调用 `showSetupScreens(...)` 之后，`main.tsx` 继续执行仅在信任后允许的逻辑：

- 若用户在 onboarding 中完成登录，则刷新 remote settings / policy limits / GrowthBook
- `initializeLspServerManager()`
- 展示 settings validation 错误
- 预取 quota、bootstrap data、passes eligibility、fast mode 状态
- 解析并连接 MCP 资源：`prefetchAllMcpResources(...)`
- 注册 session、统计并发 session
- 初始化 versioned plugins，并清理孤儿版本

这说明 `showSetupScreens()` 不是 UI 装饰层，而是**一条真正的信任边界**。

### 初始化责任分层图

```mermaid
flowchart TD
  A[cli.tsx] --> B[main.tsx main()]
  B --> C[判定交互/非交互与入口类型]
  C --> D[Commander program + preAction]
  D --> E[init.ts: 基础设施初始化]
  E --> F[action: setup / settings / permissions / tools / MCP / commands / agents]
  F --> G{交互还是非交互}
  G -->|交互| H[showSetupScreens → LSP/MCP/REPL]
  G -->|非交互| I[headless store → runHeadless]
```

---

## 命令注册中心设计

`src/commands.ts` 是 slash command 侧的注册中心，不是 Commander 子命令注册器。它服务的是 **REPL 内部命令/技能系统**，供 `main.tsx` 通过 `getCommands(cwd)` 取得整套命令集合。

### 命令类型模型

`src/types/command.ts` 定义了统一的 `Command` 类型，实际分为三类：

- `prompt`：将命令扩展为 prompt 内容，可被模型调用
- `local`：本地逻辑命令，返回文本/compact/skip 等结果
- `local-jsx`：本地 Ink UI 命令，按需 lazy-load 组件

典型定义例如 `src/commands/context/index.ts`：

```ts
export const context: Command = {
  name: 'context',
  description: 'Visualize current context usage as a colored grid',
  isEnabled: () => !getIsNonInteractiveSession(),
  type: 'local-jsx',
  load: () => import('./context.js'),
}

export const contextNonInteractive: Command = {
  type: 'local',
  name: 'context',
  supportsNonInteractive: true,
  description: 'Show current context usage',
  isEnabled() {
    return getIsNonInteractiveSession()
  },
  load: () => import('./context-noninteractive.js'),
}
```

这展示了同名命令可以按交互/非交互环境切换不同实现。

### 内建命令集合 `COMMANDS()`

`commands.ts` 中用 `memoize(() => [...])` 定义了 `COMMANDS()`，其特点有两个：

1. **延迟执行**：避免模块初始化时过早读取 config
2. **基础命令与条件命令统一在一个数组里汇合**

基础内建命令包括：

- `addDir`
- `agents`
- `branch`
- `clear`
- `compact`
- `config`
- `context/contextNonInteractive`
- `doctor`
- `help`
- `init`
- `mcp`
- `plugin`
- `resume`
- `skills`
- `tasks`
- `usage`
- `vim`
- 等等

同时也把条件命令通过扩展数组方式拼进去，例如：

```ts
...(webCmd ? [webCmd] : [])
...(forkCmd ? [forkCmd] : [])
...(buddy ? [buddy] : [])
...(assistantCommand ? [assistantCommand] : [])
...(bridge ? [bridge] : [])
```

### `INTERNAL_ONLY_COMMANDS`

文件中单独定义了 `INTERNAL_ONLY_COMMANDS`，并在：

```ts
...(process.env.USER_TYPE === 'ant' && !process.env.IS_DEMO
  ? INTERNAL_ONLY_COMMANDS
  : []),
```

条件下追加。也就是说，部分 slash commands 是 **按用户类型和 demo 环境显式裁剪** 的，而不是所有构建都暴露。

### 聚合来源：不只有 built-in

真正对外的 `getCommands(cwd)` 不是简单返回 `COMMANDS()`，而是先走 `loadAllCommands(cwd)`：

```ts
return [
  ...bundledSkills,
  ...builtinPluginSkills,
  ...skillDirCommands,
  ...workflowCommands,
  ...pluginCommands,
  ...pluginSkills,
  ...COMMANDS(),
]
```

这说明命令中心的层次是：

1. bundled skills
2. built-in plugin skill commands
3. 文件系统中的 skills 目录命令
4. workflow 命令
5. 插件命令
6. 插件 skills
7. 内建 slash commands

随后 `getCommands(cwd)` 再执行两层过滤：

- `meetsAvailabilityRequirement(cmd)`：按认证/提供方能力筛选
- `isCommandEnabled(cmd)`：按 feature flag / runtime 条件筛选

最后还会把运行时发现的 `dynamicSkills` 去重后插到“插件技能之后、内建命令之前”。

### 命令注册中心的分层结构

```mermaid
flowchart TD
  A[getCommands(cwd)] --> B[loadAllCommands(cwd)]
  B --> C[bundled skills]
  B --> D[builtin plugin skills]
  B --> E[skills dir commands]
  B --> F[workflow commands]
  B --> G[plugin commands]
  B --> H[plugin skills]
  B --> I[COMMANDS 内建命令]
  A --> J[meetsAvailabilityRequirement]
  J --> K[isCommandEnabled]
  K --> L[插入 dynamic skills]
  L --> M[最终命令集]
```

---

## 条件命令与特性开关

`src/commands.ts` 大量使用 `feature('...') ? require(...) : null`，其作用不只是运行时判断，也是为了让构建系统进行 dead code elimination。

### 构建期 + 运行期双层裁剪

例如：

```ts
const assistantCommand = feature('KAIROS')
  ? require('./commands/assistant/index.js').default
  : null
```

以及：

```ts
const bridge = feature('BRIDGE_MODE')
  ? require('./commands/bridge/index.js').default
  : null
```

这里的 `feature()` 让某些命令在构建产物中直接消失；而命令本身通常还会有运行期 `isEnabled()`。

以 `src/commands/bridge/index.ts` 为例：

```ts
function isEnabled(): boolean {
  if (!feature('BRIDGE_MODE')) {
    return false
  }
  return isBridgeEnabled()
}
```

这意味着桥接命令同时受：

- 构建期 `BRIDGE_MODE`
- 运行期 `isBridgeEnabled()`

双重控制。

### 认证/供应商可用性过滤

除了 feature flag，命令还有 `availability` 机制：

- `claude-ai`
- `console`

`meetsAvailabilityRequirement(cmd)` 在每次 `getCommands()` 调用时重新判断，因此登录态变化（例如 `/login` 后）能立刻反映到命令可见性上，而不依赖缓存失效。

### 非交互环境过滤

`main.tsx` 在 headless 路径不会无脑暴露所有 slash command，而是进一步收敛：

```ts
const commandsHeadless = disableSlashCommands
  ? []
  : commands.filter(command =>
      command.type === 'prompt' && !command.disableNonInteractive ||
      command.type === 'local' && command.supportsNonInteractive
    )
```

因此：

- `prompt` 命令默认可进 headless，除非显式 `disableNonInteractive`
- `local` 命令必须声明 `supportsNonInteractive`
- `local-jsx` 不会进入 headless

### 远程模式过滤

`commands.ts` 还定义了 `REMOTE_SAFE_COMMANDS` 与 `filterCommandsForRemoteMode(commands)`，只保留在远程 viewer/bridge 模式下安全的本地命令，如：

- `session`
- `exit`
- `clear`
- `help`
- `theme`
- `cost`
- `usage`
- `plan`

这在 `main.tsx` 的 assistant remote session 等路径中被显式调用，防止本地依赖型命令短暂暴露到远程模式。

---

## 命令到交互/服务的流转

这里有两套“命令”体系，需要区分：

1. **外层 CLI 子命令**：由 `main.tsx` 中的 Commander `program.command(...)` 注册
2. **内层 slash commands / skills**：由 `commands.ts` 聚合，供 REPL 或 headless 使用

### 外层 Commander 子命令

`main.tsx` 里明确注册了一批外层子命令，例如：

- `mcp ...`
- `server`
- `ssh <host> [dir]`
- `open <cc-url>`
- `auth login|status|logout`
- `plugin ...`
- `setup-token`
- `agents`
- `auto-mode ...`
- `remote-control`（仅帮助占位）
- `assistant [sessionId]`（仅帮助占位）
- `doctor`
- `update`
- `install`
- ant-only 的 `up`、`rollback`、`log`、`error`、`export`、`task`、`completion`

这些命令多数 `.action()` 后直接导入对应 handler 并执行，而不是进入 REPL。

例如 `mcp serve`：

```ts
mcp.command('serve')
  .action(async ({ debug, verbose }) => {
    const { mcpServeHandler } = await import('./cli/handlers/mcp.js')
    await mcpServeHandler({ debug, verbose })
  })
```

### 主命令 action：默认交互会话入口

没有显式子命令时，Commander 会进入默认 `.action(async (prompt, options) => { ... })`。这条路径才会继续进入：

- `setup()`
- `getCommands(...)`
- `getAgentDefinitionsWithOverrides(...)`
- `showSetupScreens(...)`
- MCP 资源装配
- REPL 或 headless 运行

### REPL 使用的命令集合

当进入交互模式时，`commands` 会与工具、MCP 客户端、初始消息、session 配置一起传给 `launchRepl(...)`。例如继续会话路径：

```ts
await launchRepl(root, {
  getFpsMetrics,
  stats,
  initialState: loaded.initialState,
}, {
  ...sessionConfig,
  mainThreadAgentDefinition: loaded.restoredAgentDef ?? mainThreadAgentDefinition,
  initialMessages: loaded.messages,
}, renderAndRun)
```

这说明 slash commands 的真正消费端不是 Commander，而是 REPL 运行时。

### headless 使用的命令集合

在 `--print` 路径中，`main.tsx` 构造 `headlessStore`、连接 MCP，并调用：

```ts
runHeadless(inputPrompt, () => headlessStore.getState(), headlessStore.setState, commandsHeadless, tools, sdkMcpConfigs, agentDefinitions.activeAgents, ...)
```

这里传入的就是经过非交互筛选后的 `commandsHeadless`。也就是说，同一套 `commands.ts` 注册中心同时服务：

- 交互 REPL
- headless print
- 技能索引/模型可调用命令筛选

---

## 典型命令执行示例

### 示例 1：`claude --version`

执行链最短：

```text
src/entrypoints/cli.tsx
  → 检测 --version
  → 输出 MACRO.VERSION
  → 退出
```

特征：

- 不进入 `main.tsx`
- 不初始化配置
- 不加载 Commander

### 示例 2：`claude remote-control`

执行链：

```text
src/entrypoints/cli.tsx
  → 命中 bridge 快速路径
  → enableConfigs()
  → 认证检查
  → bridge gate 检查
  → policy limits 检查
  → bridgeMain(args.slice(1))
```

说明：`main.tsx` 中虽然也注册了 `program.command('remote-control')`，但注释写得很清楚：**这个注册仅为 help 输出占位，真正执行通常在 bootstrap 已经被拦截**。

### 示例 3：`claude -p "hello"`

典型 headless 路径：

```text
cli.tsx
  → 未命中快速路径
  → import main.tsx
main.tsx
  → Commander preAction: init()
  → 默认 action
  → setup()
  → getCommands(cwd)
  → getAgentDefinitionsWithOverrides(cwd)
  → applyConfigEnvironmentVariables()
  → initializeTelemetryAfterTrust()
  → 连接 MCP 到 headlessStore
  → runHeadless(...)
```

关键点：

- print 模式跳过 trust dialog，视为已信任
- 仍然完整使用 `commands.ts`，但只保留可用于 headless 的命令
- MCP 在 headless 中不是一次性全量阻塞，而是逐批连接并写入 store；但对首轮仍有显式等待逻辑

### 示例 4：`claude`（进入交互 REPL）

典型交互路径：

```text
cli.tsx → import main.tsx
main.tsx
  → preAction/init
  → setup()
  → initBuiltinPlugins() / initBundledSkills()
  → getCommands()
  → getAgentDefinitionsWithOverrides()
  → createRoot()
  → showSetupScreens()
  → initializeLspServerManager()
  → prefetchAllMcpResources()
  → launchRepl(..., commands, ...)
```

进入 REPL 后，用户输入 `/xxx` 时，才会从 `commands.ts` 提供的命令集合中查找并执行对应 slash command。

### 示例 5：`claude ssh user@host`

这是一个“bootstrap/Commander help 与主 action 分离”的典型例子：

1. `main()` 早期先识别 `ssh` 并剥离 argv，把 host/cwd 等信息存到 `_pendingSSH`
2. 默认 action 继续执行完整会话装配
3. 后续在 REPL 分支前检测 `_pendingSSH?.host`
4. 调用 `createSSHSession(...)` 或 `createLocalSSHSession(...)`
5. 把 `sshSession` 注入 `launchRepl(...)`

而 `program.command('ssh <host> [dir]')` 本身只用于帮助输出和错误兜底，不承担主逻辑。

---

## 扩展命令接入点

### 1. `src/commands.ts`：内建 slash command 接入点

新增内建 slash command 的直接入口仍然是：

- 在 `src/commands/` 下实现命令模块
- 在 `src/commands.ts` 中 import 并加入 `COMMANDS()`

如果命令需要只在某些环境出现，可结合：

- `feature('...') ? require(...) : null`
- `isEnabled()`
- `availability`
- `supportsNonInteractive`

### 2. skills：文件系统与 bundled 接入点

`commands.ts` 中会聚合：

- `getSkillDirCommands(cwd)`
- `getBundledSkills()`
- `getBuiltinPluginSkillCommands()`
- `getPluginSkills()`
- `getDynamicSkills()`

这意味着技能类命令无需硬编码到 `COMMANDS()`，可以从 bundled、插件、用户 skill 目录或动态发现流程进入统一命令面。

### 3. plugin commands / workflow commands

同一个 `loadAllCommands(cwd)` 还会加载：

- `getPluginCommands()`
- `getWorkflowCommands(cwd)`（在 `WORKFLOW_SCRIPTS` 特性下）

因此插件和 workflow 不是 REPL 外挂逻辑，而是被正式纳入统一命令注册中心。

### 4. Commander 子命令接入点在 `main.tsx`

如果扩展的是**外层 CLI 子命令**（如 `auth`、`plugin`、`mcp` 这种），接入点是 `src/main.tsx` 的 `program.command(...)` 链，而不是 `commands.ts`。

这两层不要混淆：

- `program.command(...)`：外层 CLI 子命令
- `getCommands(...)`：REPL/headless 内部 slash command 与技能

---

## 命令体系分层总结

```mermaid
flowchart TD
  A[Node/Bun 进程入口] --> B[src/entrypoints/cli.tsx]
  B --> C{快速路径?}
  C -->|是| D[直接进入特定 handler / daemon / bridge / bg / runner]
  C -->|否| E[src/main.tsx]
  E --> F[Commander 外层命令体系]
  F --> G{显式子命令?}
  G -->|是| H[cli/handlers 或服务入口]
  G -->|否| I[默认 action]
  I --> J[setup + settings + permissions + MCP + plugins + skills + agents]
  J --> K{交互 or 非交互}
  K -->|交互| L[launchRepl]
  K -->|非交互| M[runHeadless]
  L --> N[commands.ts 提供 slash commands / skills]
  M --> N
```

可归纳为三层：

1. **bootstrap 层**：`src/entrypoints/cli.tsx`，负责高频快路径与最少导入
2. **装配层**：`src/main.tsx` + `src/entrypoints/init.ts`，负责环境、权限、配置、MCP、插件、技能、REPL/headless 路由
3. **命令注册层**：`src/commands.ts`，统一汇总内建命令、技能、插件命令、workflow 命令，并按环境和特性过滤

这也是本项目 CLI 启动与命令分发的实际设计：**先用 bootstrap 减少冷启动成本，再由 `main.tsx` 统一装配上下文，最后把 slash command/skills 交给 `commands.ts` 的注册中心管理。**
