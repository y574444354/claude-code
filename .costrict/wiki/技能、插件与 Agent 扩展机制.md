# 技能、插件与 Agent 扩展机制

本文基于以下源码文件整理：`src/skills/bundledSkills.ts`、`src/skills/loadSkillsDir.ts`、`src/plugins/builtinPlugins.ts`、`src/services/plugins/pluginCliCommands.ts`、`src/services/plugins/pluginOperations.ts`、`src/tools/AgentTool/loadAgentsDir.ts`、`src/tools/AgentTool/runAgent.ts`，并辅以 `src/commands.ts`、`src/utils/plugins/loadPluginAgents.ts`、`src/services/mcp/config.ts`、`src/utils/markdownConfigLoader.ts` 等调用方与依赖实现。本文只描述源码中可直接验证的行为。

---

## 扩展体系全景

这个项目的扩展能力不是单一入口，而是三套相互关联的机制：

- **技能（skills）**：本质上是 `Command` 中 `type: 'prompt'` 的一类命令，供模型或用户以 slash command 方式调用。
- **插件（plugins）**：承载技能、Hook、MCP 服务器、Agent、输出样式等组件的分发与启停单元。
- **Agent**：独立的子代理定义，可来自内建、用户/项目/策略目录、或插件；运行时会装配模型、工具、技能、Hook、MCP 等资源。

从装配关系看，`src/commands.ts` 是技能/命令的统一汇总点，`src/tools/AgentTool/loadAgentsDir.ts` 是 Agent 定义的统一汇总点，而 `src/tools/AgentTool/runAgent.ts` 负责把某个 Agent 定义变成真实运行实例。

### 总体关系图

```mermaid
flowchart TD
  A[Bundled skills<br/>src/skills/bundledSkills.ts] --> C[Command 集合]
  B[.claude/skills 与 legacy commands<br/>src/skills/loadSkillsDir.ts] --> C
  P1[Built-in plugins<br/>src/plugins/builtinPlugins.ts] -->|skills/hooks/mcp| C
  P2[安装式插件<br/>plugin loader / operations] -->|plugin skills / plugin commands| C

  P1 --> A1[Built-in plugin LoadedPlugin]
  P2 --> A2[LoadedPlugin]
  A2 --> AGP[Plugin agents<br/>src/utils/plugins/loadPluginAgents.ts]

  U1[内建 agents<br/>builtInAgents.ts] --> AG[AgentDefinition 集合]
  U2[.claude/agents markdown/json<br/>loadAgentsDir.ts] --> AG
  AGP --> AG

  C --> R[技能索引 / slash commands / Skill tool]
  AG --> RA[runAgent.ts]
  R --> RA
  MCP[MCP 配置与插件 MCP<br/>src/services/mcp/config.ts] --> RA
  TOOLS[可用工具池] --> RA
```

### 三类扩展对象的边界

| 机制 | 主要来源 | 注册/发现方式 | 典型承载能力 |
| --- | --- | --- | --- |
| 技能 | bundled、`.claude/skills`、legacy `commands`、插件技能、built-in plugin 技能、MCP 技能 | 转换成 `Command` 并汇入 `getCommands()` / `getSkillToolCommands()` | prompt、allowedTools、hooks、model、context、agent |
| 插件 | built-in 插件、安装式插件 | built-in 代码注册；安装式插件通过 marketplace + settings + cache 加载 | skills、hooks、MCP servers、agents、commands、output styles |
| Agent | built-in、自定义 markdown/json、插件 agents | `getAgentDefinitionsWithOverrides()` 汇总，按优先级覆盖同名 agentType | tools、disallowedTools、skills、model、mcpServers、hooks、memory、isolation |

---

## 技能系统：bundled 与目录加载

技能在实现上不是独立运行时类型，而是 `Command` 体系中的 prompt command。`src/commands.ts` 会将多个来源的技能统一合并，然后通过 `getSkillToolCommands()` 选出“模型可调用的 prompt 命令”供 Skill tool 和 slash command 体系使用。

```ts
return allCommands.filter(
  cmd =>
    cmd.type === 'prompt' &&
    !cmd.disableModelInvocation &&
    cmd.source !== 'builtin' &&
    (cmd.loadedFrom === 'bundled' ||
      cmd.loadedFrom === 'skills' ||
      cmd.loadedFrom === 'commands_DEPRECATED' ||
      cmd.hasUserSpecifiedDescription ||
      cmd.whenToUse),
)
```

— `src/commands.ts`

这意味着“技能”在模型侧的可见性，取决于：

- `type === 'prompt'`
- 未设置 `disableModelInvocation`
- 不是硬编码内建 slash command（`source !== 'builtin'`）
- 来自允许的来源，或拥有足够描述元数据

### 1. Bundled skills：代码内注册的内置技能

`src/skills/bundledSkills.ts` 定义了 `BundledSkillDefinition`。这类技能是“随 CLI 编译发布”的，启动时通过 `registerBundledSkill()` 注册进内存数组 `bundledSkills`。

#### 可配置元数据

`BundledSkillDefinition` 支持如下字段：

- `name`
- `description`
- `aliases?`
- `whenToUse?`
- `argumentHint?`
- `allowedTools?`
- `model?`
- `disableModelInvocation?`
- `userInvocable?`
- `isEnabled?`
- `hooks?`
- `context?: 'inline' | 'fork'`
- `agent?`
- `files?`
- `getPromptForCommand(args, context)`

注册后被转换为 `Command`：

```ts
const command: Command = {
  type: 'prompt',
  name: definition.name,
  description: definition.description,
  allowedTools: definition.allowedTools ?? [],
  model: definition.model,
  disableModelInvocation: definition.disableModelInvocation ?? false,
  userInvocable: definition.userInvocable ?? true,
  source: 'bundled',
  loadedFrom: 'bundled',
  hooks: definition.hooks,
  context: definition.context,
  agent: definition.agent,
  isEnabled: definition.isEnabled,
  isHidden: !(definition.userInvocable ?? true),
  getPromptForCommand,
}
```

— `src/skills/bundledSkills.ts`

#### 附带文件与懒提取

bundled skill 支持 `files`。如果定义了附带文件：

1. 首次调用技能时才提取到磁盘；
2. 通过 `extractionPromise` 在进程内 memoize，避免并发重复写入；
3. 提取成功后，会把 `Base directory for this skill: <dir>` 前缀注入 prompt；
4. 文件路径经 `resolveSkillFilePath()` 校验，禁止绝对路径和 `..` 逃逸；
5. 文件写入使用 `O_EXCL` / `O_NOFOLLOW` 风格的安全策略，避免覆盖和符号链接风险。

因此 bundled skill 虽然是编译内置的，但仍可在首次运行时为模型暴露一个只读的参考目录，行为上与磁盘技能一致。

### 2. 文件系统技能：`.claude/skills` 目录加载

`src/skills/loadSkillsDir.ts` 负责从文件系统加载技能。当前主路径是 `.claude/skills`；legacy 的 `.claude/commands` 兼容仍保留。

#### 搜索路径来源

`getSkillDirCommands(cwd)` 会加载：

- managed：`<managed>/.claude/skills`
- user：`~/.claude/skills`
- project：从 `cwd` 向上到 git root / home 范围内的 `.claude/skills`
- additional dirs：`--add-dir` 下的 `dir/.claude/skills`
- legacy commands：`commands` 子目录中的 markdown

其中项目目录遍历由 `src/utils/markdownConfigLoader.ts` 的 `getProjectDirsUpToHome()` 完成，并明确以 git root 为边界，避免父目录配置泄漏。

#### `.claude/skills` 目录格式

`loadSkillsFromSkillsDir()` 只接受目录格式：

- `skill-name/SKILL.md`

单个 `.md` 文件在 `/skills/` 目录中不会被当作技能加载。

#### frontmatter 可配置字段

`parseSkillFrontmatterFields()` 解析了技能 frontmatter 的共享字段：

- `name`
- `description`
- `allowed-tools`
- `argument-hint`
- `arguments`
- `when_to_use`
- `version`
- `model`
- `disable-model-invocation`
- `user-invocable`
- `hooks`
- `context`（仅 `fork` 被识别；否则视为默认 inline）
- `agent`
- `effort`
- `shell`

此外，`parseSkillPaths()` 会读取 `paths` frontmatter，把它变成条件激活所需的 gitignore 风格路径模式。

#### 生成的 Command 结构

文件技能最终由 `createSkillCommand()` 生成。其关键行为包括：

- `skillRoot` 设为技能所在目录；
- prompt 前自动加入 `Base directory for this skill: <baseDir>`；
- 支持参数替换 `substituteArguments()`；
- 支持 `${CLAUDE_SKILL_DIR}`、`${CLAUDE_SESSION_ID}` 替换；
- 对非 MCP 技能执行 markdown 内 shell 注入 `executeShellCommandsInPrompt()`；
- 执行 shell 时把 `allowedTools` 临时注入到 `alwaysAllowRules.command`。

示例：

```ts
let finalContent = baseDir
  ? `Base directory for this skill: ${baseDir}\n\n${markdownContent}`
  : markdownContent

finalContent = substituteArguments(finalContent, args, true, argumentNames)

if (baseDir) {
  const skillDir = process.platform === 'win32' ? baseDir.replace(/\\/g, '/') : baseDir
  finalContent = finalContent.replace(/\$\{CLAUDE_SKILL_DIR\}/g, skillDir)
}
```

— `src/skills/loadSkillsDir.ts`

#### 条件技能与动态发现

该文件还实现了两套延迟激活机制。

##### a. 条件技能（`paths` frontmatter）

- 带 `paths` 的技能在初始加载时不会直接进入可用命令集合；
- 它们先进入 `conditionalSkills`；
- 当文件操作涉及的路径匹配这些模式时，`activateConditionalSkillsForPaths()` 会把技能转移到 `dynamicSkills`，并记录已激活名称，避免重复激活。

##### b. 动态目录发现

`discoverSkillDirsForPaths(filePaths, cwd)` 会从给定文件路径向上查找更深层的 `.claude/skills` 目录，仅发现 `cwd` 以下的嵌套目录；找到后由 `addSkillDirectories()` 加载。

这里有两个重要细节：

- 目录按**更深优先**排序，离被操作文件更近的技能优先级更高；
- 若目录位于 gitignored 路径下，则跳过加载。

### 3. legacy `commands` 兼容层

`loadSkillsFromCommandsDir()` 仍会从 `commands` 目录中加载 markdown，并支持：

- `skill.md` 目录技能格式
- 单文件 `.md` 命令格式

这类条目会标记为 `loadedFrom: 'commands_DEPRECATED'`。从 `src/commands.ts` 的过滤逻辑看，这些 legacy 命令仍可进入 Skill tool 列表。

### 4. 技能加载的来源优先级与合并结果

`src/commands.ts` 中 `loadAllCommands()` 的拼接顺序是：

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

这说明：

- **bundled skills** 最早进入命令表；
- **built-in plugin skills** 紧随其后；
- **文件系统技能** 在其后；
- **安装式插件技能** 更靠后；
- 真正的硬编码 slash command 最后追加。

但“优先级”并不总是靠数组顺序解决，因为技能/命令查找还受名称唯一性、是否动态注入、是否启用等因素影响。源码中能确认的是：

- 文件系统技能内部会按“managed → user → project → additional → legacy”顺序加载，并基于真实路径去重，**先出现者保留**；见 `getSkillDirCommands()`。
- 动态技能在 `getCommands()` 中会插入到插件技能之后、内建命令之前，并对已有名称去重。
- `getActiveAgentsFromList()` 才是明确用“后写覆盖前写”的方式处理同名对象；技能系统没有看到同样的统一 name-based override 函数。

---

## 插件系统：内置与安装式插件

插件是分发容器，不等同于技能。built-in plugin 和安装式 plugin 的共同点是都可提供技能、Hook、MCP 等组件；不同点在于来源、启停方式和信任边界。

## 1. built-in plugins

`src/plugins/builtinPlugins.ts` 把 built-in plugin 描述为：

- 随 CLI 发布；
- 出现在 `/plugin` UI 的 Built-in 区块；
- 用户可启用/禁用，并把状态持久化到用户设置；
- 可提供多种组件：skills、hooks、MCP servers。

#### 定义模型

`BuiltinPluginDefinition` 支持：

- `name`
- `description`
- `version?`
- `skills?: BundledSkillDefinition[]`
- `hooks?: HooksSettings`
- `mcpServers?: Record<string, McpServerConfig>`
- `isAvailable?`
- `defaultEnabled?`

也就是说，built-in plugin 的 skill 定义本身仍然复用 `BundledSkillDefinition`。

#### 注册与实例化

通过 `registerBuiltinPlugin()` 写入 `BUILTIN_PLUGINS` map。之后 `getBuiltinPlugins()` 会：

1. 读取用户设置中的 `enabledPlugins[pluginId]`；
2. 若用户未显式设置，则使用 `definition.defaultEnabled ?? true`；
3. 把启用状态转成 `LoadedPlugin`；
4. 返回 `{ enabled, disabled }`。

plugin id 固定形如：

- `{name}@builtin`

#### built-in plugin 技能如何进入命令系统

`getBuiltinPluginSkillCommands()` 仅从**已启用**的 built-in plugin 生成 `Command[]`。转换时使用 `skillDefinitionToCommand()`，其 `source` 和 `loadedFrom` 都被设置为 `'bundled'`，并带有注释说明：

- 不使用 `source: 'builtin'`，因为那表示硬编码 slash command；
- 使用 `'bundled'` 可保留在 Skill tool 列表、analytics 和 prompt 截断豁免中的行为。

因此 built-in plugin skill 在技能系统里更接近“用户可控启停的 bundled skill”。

### 2. 安装式插件：核心操作与 CLI 包装

安装式插件的 CLI 包装位于 `src/services/plugins/pluginCliCommands.ts`，而真正的业务逻辑在 `src/services/plugins/pluginOperations.ts`。

#### CLI wrapper 的职责边界

`pluginCliCommands.ts` 明确说明自己是**thin wrappers**，负责：

- console 输出；
- `process.exit()`；
- telemetry 上报；
- 错误转译。

它调用的核心函数包括：

- `installPluginOp`
- `uninstallPluginOp`
- `enablePluginOp`
- `disablePluginOp`
- `disableAllPluginsOp`
- `updatePluginOp`

例如：

```ts
const result = await enablePluginOp(plugin, scope)
if (!result.success) {
  throw new Error(result.message)
}
console.log(`${figures.tick} ${result.message}`)
process.exit(0)
```

— `src/services/plugins/pluginCliCommands.ts`

所以文档层面要区分：

- **插件安装/启停逻辑**在 `pluginOperations.ts`
- **CLI 命令包装**在 `pluginCliCommands.ts`

#### install / uninstall / enable / disable / update 的语义

`pluginOperations.ts` 给出的代码证据非常明确：

- **install**：settings-first。先查 marketplace，再写 settings，再 cache/plugin 版本物化。
- **uninstall**：从 settings 删除启用项，清 caches，移除 `installed_plugins_v2` 中对应 installation，必要时清理 options/data dir。
- **enable / disable**：主要是写 settings 中的 `enabledPlugins` 状态；built-in plugin 走用户级设置，不依赖安装记录。
- **update**：非原地更新，计算新版本后复制到新的 versioned cache，再更新安装路径记录，提示“Restart to apply changes”。

#### 作用域与最具体优先

插件的安装/启停涉及多个 scope：

- installable scopes：`user`、`project`、`local`
- update scopes：额外允许 `managed`

`findPluginInSettings()` 的注释与实现说明了启停时的作用域查找顺序：

- `local > project > user`

这体现的是“最具体 scope 优先”。

### 3. 插件所能提供的扩展面

从 `LoadedPlugin` 类型看，安装式插件可携带的扩展面比 built-in plugin 更大：

- `commandsPath / commandsPaths / commandsMetadata`
- `agentsPath / agentsPaths`
- `skillsPath / skillsPaths`
- `outputStylesPath / outputStylesPaths`
- `hooksConfig`
- `mcpServers`
- `lspServers`
- `settings`

也就是说，插件不只是技能包，而是一个统一的扩展发布单元。

---

## Agent 定义模型

## 1. AgentDefinition 的三种来源类型

`src/tools/AgentTool/loadAgentsDir.ts` 把 Agent 分成三类：

- `BuiltInAgentDefinition`
- `CustomAgentDefinition`
- `PluginAgentDefinition`

统一并成 `AgentDefinition`。

对应来源分别是：

- **built-in**：代码内定义，`source: 'built-in'`
- **custom**：来自用户/项目/策略/flag 配置，`source` 为各类 `SettingSource`
- **plugin**：来自插件 markdown，`source: 'plugin'`

### 2. 基础字段与可配置元数据

`BaseAgentDefinition` 提供了 Agent 运行时可识别的主要元数据：

- `agentType`
- `whenToUse`
- `tools?`
- `disallowedTools?`
- `skills?`
- `mcpServers?`
- `hooks?`
- `color?`
- `model?`
- `effort?`
- `permissionMode?`
- `maxTurns?`
- `filename?`
- `baseDir?`
- `criticalSystemReminder_EXPERIMENTAL?`
- `requiredMcpServers?`
- `background?`
- `initialPrompt?`
- `memory?`
- `isolation?`
- `pendingSnapshotUpdate?`
- `omitClaudeMd?`

这些字段不是都在每个来源可自由使用，后文会说明来源差异。

### 3. 自定义 Agent：markdown 与 JSON 两种定义方式

#### a. Markdown agents

`parseAgentFromMarkdown()` 解析 `.claude/agents` 下的 markdown。关键 frontmatter 字段包括：

- `name`（必需）
- `description`（必需）
- `color`
- `model`（支持 `'inherit'`）
- `background`
- `memory`（`user | project | local`）
- `isolation`（外部构建仅 `worktree`；`remote` 仅 ant 环境）
- `effort`
- `permissionMode`
- `maxTurns`
- `tools`
- `disallowedTools`
- `skills`
- `initialPrompt`
- `mcpServers`
- `hooks`

正文内容本身就是 system prompt。

#### b. JSON agents

`parseAgentFromJson()` 支持用 JSON 对象定义 agent。字段大致与 markdown 版本一致，包括：

- `description`
- `tools`
- `disallowedTools`
- `prompt`
- `model`
- `effort`
- `permissionMode`
- `mcpServers`
- `hooks`
- `maxTurns`
- `skills`
- `initialPrompt`
- `memory`
- `background`
- `isolation`

这说明 Agent 定义模型在工程里已经抽象为统一结构，而不仅限于 markdown frontmatter。

### 4. 插件 Agent：能力受限的 AgentDefinition

插件 Agent 的加载在 `src/utils/plugins/loadPluginAgents.ts`。它与自定义 Agent 很像，但有三个重要限制：

1. `permissionMode` **不解析**
2. `hooks` **不解析**
3. `mcpServers` **不解析**

源码注释直接给出原因：插件是第三方 marketplace 代码，这些字段会提升 agent 权限，超出用户安装时批准的范围；因此更高控制级别必须写在 `.claude/agents/` 中。

相对地，插件 Agent 仍可设置：

- `tools`
- `disallowedTools`
- `skills`
- `color`
- `model`
- `background`
- `memory`
- `isolation`（仅 `worktree`）
- `effort`
- `maxTurns`

并且其 prompt 会先经过：

- `${CLAUDE_PLUGIN_ROOT}` 替换
- `pluginManifest.userConfig` 对应的用户配置替换

### 5. built-in / custom / plugin Agent 的覆盖优先级

`getActiveAgentsFromList()` 对同名 `agentType` 的覆盖顺序是源码中最清晰的一处优先级逻辑。它按以下组顺序依次 `agentMap.set(agent.agentType, agent)`：

1. built-in
2. plugin
3. userSettings
4. projectSettings
5. flagSettings
6. managed/policySettings

由于后写覆盖前写，最终优先级是：

**managed > flag > project > user > plugin > built-in**

这意味着：

- 插件 Agent 可以覆盖内建 Agent；
- 用户/项目/策略 Agent 又可以继续覆盖插件 Agent；
- 企业/策略层是最高优先级。

### 6. Agent 可用性过滤：required MCP servers

`hasRequiredMcpServers()` / `filterAgentsByMcpRequirements()` 支持用 `requiredMcpServers` 做“可用 MCP server 名称模式匹配”。

规则是：

- 如果未声明 `requiredMcpServers`，agent 可用；
- 否则每个 pattern 都必须命中至少一个现有 server 名称（大小写不敏感的 includes 匹配）。

---

## Agent 运行与资源装配

`src/tools/AgentTool/runAgent.ts` 是 Agent 生命周期的核心：它把 `AgentDefinition`、父上下文、工具池、MCP 客户端、技能预载规则等装配成一个实际运行的子代理。

## 1. Agent 启动总流程

```mermaid
flowchart TD
  A[输入 AgentDefinition + parent context] --> B[解析 model / permission / tool pool]
  B --> C[构建 systemContext 与 userContext]
  C --> D[注册 SubagentStart hooks]
  D --> E[注册 agent frontmatter hooks]
  E --> F[预加载 agent.skills]
  F --> G[初始化 agent.mcpServers]
  G --> H[合并工具集 resolvedTools + MCP tools]
  H --> I[createSubagentContext]
  I --> J[query() 循环]
  J --> K[记录 transcript / metadata]
  K --> L[cleanup: MCP/hooks/todos/tasks/cache]
```

## 2. Agent 定义如何被加载

在执行前，Agent 定义先由 `getAgentDefinitionsWithOverrides(cwd)` 汇总：

1. 读取 `agents` markdown 文件；
2. 解析为 custom agents；
3. 并行加载 plugin agents；
4. 获取 built-in agents；
5. 合并成 `allAgentsList`；
6. 用 `getActiveAgentsFromList()` 按 agentType 做覆盖；
7. 对 active agents 初始化颜色。

如果加载失败，仍然回退到 built-in agents。

## 3. 工具集装配：resolveAgentTools

`runAgent()` 并不直接使用父级全部工具，而是调用 `resolveAgentTools()`：

- 先用 `filterToolsForAgent()` 过滤一层全局禁用、custom agent 禁用、异步 agent 限制；
- 再根据 agent 的 `disallowedTools` 做二次剔除；
- 若 `tools` 未定义或仅为 `['*']`，则使用全部允许工具；
- 否则按声明的 tool spec 精确解析。

`resolveAgentTools()` 还会从 `Agent` tool 的 rule content 中提取 `allowedAgentTypes` 元数据。

#### 工具过滤规则的源码证据

- 所有 agent 都允许 MCP 工具（`tool.name.startsWith('mcp__')` 直接放行）
- 所有 agent 都受 `ALL_AGENT_DISALLOWED_TOOLS` 约束
- 非 built-in agent 额外受 `CUSTOM_AGENT_DISALLOWED_TOOLS` 约束
- async agent 仅允许 `ASYNC_AGENT_ALLOWED_TOOLS`，少量 in-process teammate 场景例外

### 4. permissionMode、allowedTools 与 session allow rules

`runAgent()` 中 `agentGetAppState()` 会在运行期重写子 agent 的 `toolPermissionContext`：

- 如果 agent 定义了 `permissionMode`，且父级不是 `bypassPermissions` / `acceptEdits` / 某些 `auto` 特例，则覆盖 mode；
- 如果传入了 `allowedTools`，则会重置 session 级 allow rules，仅保留 CLI 级显式允许与新的 session 列表；
- 异步 agent 默认避免 permission prompt，除非 bubble 或显式允许显示提示。

这说明：

- `permissionMode` 是 agent 级权限模式元数据；
- `allowedTools` 是运行某次 agent 时额外传入的 session 范围许可集合；
- 两者都在 `AppState.toolPermissionContext` 上生效。

### 5. Agent 如何附加 MCP 服务器

`initializeAgentMcpServers()` 处理 agent frontmatter/JSON 中的 `mcpServers`。它支持两种声明方式：

- **字符串**：引用现有 MCP server 名称
- **对象**：内联定义 `{ [name]: config }`

关键行为如下：

#### a. 插件-only MCP 策略限制

当 `isRestrictedToPluginOnly('mcp')` 为真时：

- 用户控制的 agent frontmatter MCP 会被跳过；
- plugin、built-in、policySettings agent 视为 admin-trusted，可继续使用。

这点通过 `isSourceAdminTrusted(agentDefinition.source)` 判断。

#### b. 连接与工具提取

对每个 MCP server spec：

- 字符串引用：`getMcpConfigByName(spec)` 取配置，再 `connectToServer()`；
- 内联配置：添加 `scope: 'dynamic'` 后直接 `connectToServer()`；
- 若 client 连接成功，则用 `fetchToolsForClient(client)` 拉取工具；
- 这些工具会被记入 `agentTools`。

#### c. 生命周期清理

- **字符串引用得到的 client** 可能是共享/memoized，不在 agent 退出时清理；
- **内联定义创建的新 client** 会记录到 `newlyCreatedClients`，在 finally 中执行 `client.cleanup()`。

因此 Agent frontmatter 的 MCP 是“在父 MCP 上附加”的，而不是完全替代。

### 6. Agent 如何合并工具集

在初始化完 agent 专属 MCP 后，`runAgent()` 把工具合并为：

```ts
const allTools =
  agentMcpTools.length > 0
    ? uniqBy([...resolvedTools, ...agentMcpTools], 'name')
    : resolvedTools
```

即：

- 基础工具来自 `resolveAgentTools()`；
- agent 自带 MCP server 暴露的工具再追加；
- 最终按工具名去重。

这是 Agent 工具装配最关键的一步：**Agent 的工具集 = 过滤后的普通工具 + agent 级 MCP 工具**。

### 7. Agent 如何预加载技能

AgentDefinition 中的 `skills` 会在启动时预加载。流程是：

1. `getSkillToolCommands(getProjectRoot())` 获取当前所有可用技能；
2. 对每个 skill 名称做 `resolveSkillName()` 解析；
3. 找不到则记 warning；
4. 找到后调用 `skill.getPromptForCommand('', toolUseContext)` 并发加载内容；
5. 结果作为带 metadata 的 meta user message 追加到 `initialMessages`。

#### skill 名称解析策略

`resolveSkillName()` 依次尝试：

1. 直接匹配 `hasCommand(skillName, allSkills)`
2. 对 plugin agent，用 `pluginPrefix:skillName` 再试一次
3. 后缀匹配任意 `:skillName`

这解释了“插件 Agent 可用 bare skill name 引用同插件技能”的机制。

### 8. Hook 的注册与生效范围

Agent 运行过程中有两类 Hook 介入：

#### a. SubagentStart hooks

`executeSubagentStartHooks()` 在 query 前执行，返回的 `additionalContexts` 会被包装成 `hook_additional_context` attachment message，再追加到初始消息。

#### b. agent frontmatter hooks

若 `agentDefinition.hooks` 存在，且未被 `plugin-only hooks` 策略阻止，则调用 `registerFrontmatterHooks()` 注册到当前 agent 生命周期中。

源码特别说明：

- 对 subagent，Stop hook 会转换成 `SubagentStop`；
- 插件-only hooks 策略下，仅 admin-trusted source 可注册这类 hooks。

### 9. system prompt / context / query

Agent system prompt 最终由 `getAgentSystemPrompt()` 生成：

- 先调用 agent 自身的 `getSystemPrompt(...)`
- 再经 `enhanceSystemPromptWithEnvDetails()` 加上模型、工作目录、启用工具等环境细节

query 调用时使用：

- `messages: initialMessages`
- `systemPrompt: agentSystemPrompt`
- `userContext`
- `systemContext`
- `toolUseContext: agentToolUseContext`
- `maxTurns: maxTurns ?? agentDefinition.maxTurns`

这表明 Agent 的 `maxTurns` 是定义层默认值，而调用层参数可覆盖。

### 10. memory / isolation / background 的实际作用点

#### memory

在 agent 定义解析阶段：

- 若开启 auto memory，且 agent 声明了 `memory`，则会自动把 Read/Edit/Write memory 所需工具补进工具列表；
- `getSystemPrompt()` 会把 `loadAgentMemoryPrompt()` 附加到 prompt 尾部。

此外，`getAgentDefinitionsWithOverrides()` 还会在特性开启时初始化 memory snapshot。

#### isolation

该字段被解析并挂到 `AgentDefinition` 上；`runAgent()` 本身不会直接创建 worktree/remote，而是接收外部传入的 `worktreePath` 用于 metadata 持久化。这说明 isolation 的具体隔离执行逻辑不在本文分析的两个核心文件中，但其元数据已进入运行链路。

#### background

字段会被解析并保留在 AgentDefinition 上。`runAgent()` 本身通过 `isAsync` 参数控制同步/异步行为；agent 的 `background` 值应由更上层调度器决定是否以后台任务方式启动。

---

## 技能 / 插件 / Agent 之间的关系

### 1. 插件可以提供技能，也可以提供 Agent，但二者是分别加载的

- 插件技能进入 `Command` / skill 系统；
- 插件 Agent 进入 `AgentDefinition` 系统；
- 两者都依赖插件启用状态，但各自由不同 loader 处理。

### 2. Agent 可以声明要预载哪些技能

AgentDefinition 的 `skills` 字段不是“安装技能”，而是在 Agent 启动时：

- 从现有技能集合中找技能；
- 把技能 prompt 内容作为 meta user message 注入上下文。

所以 Agent 与技能的关系是：

- **技能是可复用 prompt 片段/命令能力**
- **Agent 是运行实例**
- Agent 可选择在启动时把若干技能“预置进上下文”

### 3. 插件可通过 manifest 级 MCP 扩展系统，而 Agent 也可附加 MCP

二者的边界不同：

- **插件 MCP**：由插件系统加载，是安装/启用时就进入全局 MCP 配置的一部分；见 `src/services/mcp/config.ts`
- **Agent MCP**：是某个 Agent 运行时额外附加的 server，仅对该 Agent 生效

而且插件 Agent **不能**在 agent 文件里再声明 `mcpServers`，这是专门受限的；自定义 Agent 可以。

### 4. 技能也与工具权限相关

技能的 `allowedTools`：

- 一方面会进入 `Command.allowedTools` 元数据；
- 另一方面在文件系统技能执行 shell prompt 注入时，被用来构造该技能执行 shell 的 always-allow command 规则。

因此技能虽然不是 Agent，但也能声明一部分工具许可语义。

### 5. 与 slash commands / Tool / MCP 的关系

#### 与 slash commands

- 技能本身就是 prompt 型 slash command 的一部分；
- 但不是所有 slash command 都是技能，`source: 'builtin'` 的硬编码命令不是技能。

#### 与 Tool

- Agent 的 `tools` / `disallowedTools` 决定它最终能调哪些工具；
- 技能的 `allowedTools` 主要是 prompt 执行与权限辅助信息；
- Agent 启动时还会合并 agent 专属 MCP tools。

#### 与 MCP

- MCP 可作为全局配置来源，也可由插件注入；
- Agent 可在运行时引用或内联附加 MCP 服务器；
- MCP 服务器最终通过 `fetchToolsForClient()` 暴露为普通 `Tool`，和其他工具一起进入 agent 工具池。

---

## 扩展开发注意事项

以下事项都有明确源码证据，适合作为扩展开发时的约束清单。

### 1. 区分 bundled skill、built-in plugin skill、filesystem skill

- **bundled skill**：代码注册，始终随 CLI 存在。
- **built-in plugin skill**：定义仍是 `BundledSkillDefinition`，但是否生效受 built-in plugin 启停控制。
- **filesystem skill**：来自 `.claude/skills` / `commands` markdown，受 settings source、plugin-only policy、bare mode、动态发现等影响。

不要把 built-in plugin skill 误认为“普通 bundled skill”；它的启停由用户设置决定。

### 2. 插件 CLI wrapper 不等于插件逻辑本体

若要理解插件 install/enable/disable/update 的真实语义，应读：

- `src/services/plugins/pluginOperations.ts`

而不是只看：

- `src/services/plugins/pluginCliCommands.ts`

后者只是命令行包装层。

### 3. 自定义 Agent 与插件 Agent 的信任边界不同

插件 Agent 会忽略：

- `permissionMode`
- `hooks`
- `mcpServers`

如果需要这些高权限能力，应使用 `.claude/agents/` 定义自定义 Agent，而不是寄希望于插件 Agent frontmatter。

### 4. 注意 plugin-only policy 对 skills / agents / hooks / mcp 的影响

源码在多个位置都有类似限制：

- skills 可被 `isRestrictedToPluginOnly('skills')` 锁定
- agents 可被 `isRestrictedToPluginOnly('agents')` 锁定
- hooks 可被 `isRestrictedToPluginOnly('hooks')` 锁定
- mcp 可被 `isRestrictedToPluginOnly('mcp')` 锁定

而且不同对象的行为并不完全一致，例如：

- agent frontmatter 的 MCP / hooks 会按 source 是否 admin-trusted 决定是否允许；
- plugin 提供的能力通常被保留为“管理员批准面”。

### 5. 技能与 Agent 都支持 hooks，但作用方式不同

- 技能中的 `hooks` 只是技能命令元数据的一部分；
- Agent 的 `hooks` 会在运行实例生命周期里被真正注册，并在结束时清理。

如果需要 session-scoped 的生命周期 Hook，Agent 更直接。

### 6. memory 会隐式改变工具集

只要开启 auto memory，且 agent 声明 `memory`，系统就会自动补入：

- Read
- Edit
- Write

因此扩展作者在评估 agent 可用工具时，不能只看 frontmatter 中显式声明的 `tools`。

### 7. 动态技能与条件技能不是启动即全量可见

`.claude/skills` 中的某些技能可能：

- 因 `paths` 前置条件而先被挂起；
- 因目录尚未被文件操作触发而未被动态发现。

这意味着“目录里有技能”不等于“启动时立即出现在技能列表中”。

### 8. MCP 工具最终会被扁平化进工具池

无论是全局 MCP、插件 MCP，还是 Agent 运行时附加的 MCP：

- 最终都通过 client 获取 tool 列表；
- 再与本地工具集按名字去重后合并。

对 Agent 来说，MCP 并不是一套单独调用路径，而是工具池的一个来源。

---

## 小结

从源码可确认，这个项目的扩展机制具有明确分层：

1. **技能层**把 prompt 型能力统一为 `Command`，来源包括 bundled、文件系统、插件、MCP。
2. **插件层**负责扩展分发、安装、启停与组件装配，built-in plugin 和安装式 plugin 共用不少概念，但信任与生命周期不同。
3. **Agent 层**把多来源定义统一为 `AgentDefinition`，并在运行时进一步装配工具、技能、Hook、MCP、memory、permission mode 等资源。

其中最关键的实现事实是：

- 技能与 Agent 是两套不同的对象模型；
- 插件可以同时向两套模型供给内容；
- Agent 运行时会把技能、工具和 MCP 统一折叠到同一执行上下文中；
- 多数高权限能力都围绕 source、scope 与 plugin-only policy 做了显式边界控制。

如果要继续扩展系统，最值得优先理解的入口仍然是：

- 技能汇总：`src/commands.ts`
- 技能加载：`src/skills/loadSkillsDir.ts`
- Agent 定义汇总：`src/tools/AgentTool/loadAgentsDir.ts`
- Agent 运行装配：`src/tools/AgentTool/runAgent.ts`
- 插件启停逻辑：`src/services/plugins/pluginOperations.ts`
