# Wiki 索引

## 项目概述
- 项目定位：TypeScript Node.js CLI/TUI 应用
- 技术栈：TypeScript、React、Ink、Commander
- 构建特征：Bun bundling via `bun:bundle`
- 架构特点：模块化单体、插件/技能可扩展、终端 React UI、服务化内部层次
- 复杂度：高，含命令、工具、服务、桥接、插件、技能、远程等多子系统

## 文档导航
| 文档 | 摘要 | 路径 |
| --- | --- | --- |
| 项目总体架构与子系统地图 | 总览启动链路、子系统边界与控制流 | `.costrict/wiki/项目总体架构与子系统地图.md` |
| CLI 入口、启动流程与命令分发 | 说明 bootstrap、初始化与命令注册分发 | `.costrict/wiki/cli-bootstrap-and-command-dispatch.md` |
| 终端 UI、REPL 与交互体验架构 | 梳理 REPL、组件分层与交互机制 | `.costrict/wiki/终端 UI、REPL 与交互体验架构.md` |
| 工具系统、任务模型与执行编排 | 介绍工具注册、任务模型与编排策略 | `.costrict/wiki/工具系统、任务模型与执行编排.md` |
| 技能、插件与 Agent 扩展机制 | 总结技能、插件与 Agent 装配关系 | `.costrict/wiki/技能、插件与 Agent 扩展机制.md` |
| 服务层、远程能力与基础设施 | 归纳 API、MCP、同步与远程能力 | `.costrict/wiki/服务层、远程能力与基础设施.md` |
| 开发、调试与维护指南 | 面向维护者的入口、调试与扩展说明 | `.costrict/wiki/开发、调试与维护指南.md` |

## 推荐阅读顺序
1. 项目总体架构与子系统地图
2. CLI 入口、启动流程与命令分发
3. 终端 UI、REPL 与交互体验架构
4. 工具系统、任务模型与执行编排
5. 服务层、远程能力与基础设施
6. 技能、插件与 Agent 扩展机制
7. 开发、调试与维护指南

## 覆盖范围提示
- 文档依据 `.costrict/wiki/.staging/basic_analyze.json` 与已读取源码整理
- 未确认的部署、协议与测试流程未纳入索引结论
