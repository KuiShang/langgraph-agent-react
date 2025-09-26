# LangGraph React Agent App

一个基于LangGraph构建的AI代理应用程序，结合React前端和强大的后端代理系统，提供智能对话和工具使用能力。

## 项目简介

本项目是一个完整的AI代理应用框架，使用LangGraph构建可扩展的代理系统，并通过React前端提供直观的用户界面。代理系统采用ReAct（推理+行动）模式，能够根据用户需求进行推理并调用外部工具（如网络搜索）来完成任务。

## 技术栈

### 整体架构
- **Monorepo结构**：使用pnpm和turbo管理多项目
- **LangGraph**：构建代理系统的核心框架

### 前端（web）
- **React 19**：构建用户界面
- **TypeScript**：类型安全的JavaScript超集
- **Tailwind CSS**：实用优先的CSS框架
- **Vite**：快速的前端构建工具
- **Radix UI**：可访问性优先的UI组件库
- **Framer Motion**：动画库
- **React Router**：路由管理
- **LangGraph SDK**：与后端代理系统交互

### 后端/代理（agents）
- **LangGraph**：代理系统核心
- **LangChain**：LLM应用开发框架
- **多种LLM支持**：包括DeepSeek、Claude、OpenAI等
- **工具集成**：支持网络搜索等外部工具
- **TypeScript**：类型安全的开发

## 项目结构

```
├── apps/
│   ├── agents/      # 代理系统后端
│   │   └── src/     # 代理源码
│   └── web/         # React前端应用
│       └── src/     # 前端源码
├── .env             # 环境变量配置
├── langgraph.json   # LangGraph配置
└── package.json     # 根项目配置
```

## 快速开始

### 前提条件
- Node.js 20+ 
- pnpm 10+ 

### 安装依赖

```bash
# 安装所有项目依赖
pnpm install
```

### 配置环境变量

复制 `.env.example` 到 `.env` 并根据需要配置环境变量，包括API密钥等。

### 启动开发服务器

```bash
# 同时启动前端和代理后端
pnpm dev
```

这将启动：
- 前端开发服务器（通常在 http://localhost:5173）
- LangGraph代理服务器（在 http://localhost:2024）

### 构建生产版本

```bash
# 构建所有项目
pnpm build
```

## 代理系统功能

### ReAct代理模式

代理系统实现了ReAct（推理+行动）模式，能够：
1. 接收用户输入并进行推理
2. 决定是否需要使用工具来完成任务
3. 执行工具操作并处理结果
4. 生成最终响应

### 可用工具

目前集成的工具包括：
- **网络搜索**：通过Tavily API进行网络搜索，获取最新信息

## 配置选项

代理系统支持以下配置：
- **systemPromptTemplate**：系统提示模板，定义代理的基本行为
- **model**：使用的语言模型，默认为"deepseek/deepseek-chat"

## 开发指南

### 代码规范

```bash
# 格式化代码
pnpm format

# 检查代码规范
pnpm lint

# 自动修复代码规范问题
pnpm lint:fix
```

### 代理系统开发

代理系统位于 `apps/agents/src/react-agent/` 目录：
- `graph.ts`：定义代理的状态图和主要逻辑
- `tools.ts`：定义代理可用的工具
- `configuration.ts`：定义代理配置项
- `prompts.ts`：包含系统提示模板
- `utils.ts`：工具函数（如加载模型）

### 添加新工具

要为代理添加新工具：
1. 在 `tools.ts` 文件中创建新的工具实例
2. 将新工具添加到 `TOOLS` 数组中

## 许可证

[MIT](LICENSE)
