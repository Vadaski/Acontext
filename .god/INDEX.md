# Acontext 项目 Context 索引

> 快速导航索引

## 📚 主文档

- [项目总览](./context.md) - 项目整体架构和核心概念

## 🗂️ 模块文档

### 核心服务
- [Core 模块](./contexts/core/context.md) - Python Core 服务层
- [Service 层](./contexts/service/context.md) - 业务逻辑层
- [LLM Agent](./contexts/llm/context.md) - Agent 实现层

### API 和客户端
- [API 层](./contexts/api/context.md) - Go REST API 服务
- [客户端库](./contexts/client/context.md) - SDK 和 CLI

## 🔍 快速查找

### 按功能查找

#### 消息处理
- **入口**: [Core 模块 - 消息处理流程](./contexts/core/context.md#消息处理流程)
- **实现**: [Service 层 - Message Controller](./contexts/service/context.md#message-controller-controllermessagepy)
- **Agent**: [LLM Agent - Task Agent](./contexts/llm/context.md#1-task-agent-agenttaskpy)

#### 任务学习
- **入口**: [Core 模块 - 任务学习流程](./contexts/core/context.md#任务学习流程)
- **实现**: [Service 层 - Space Task Controller](./contexts/service/context.md#space-task-controller-controllerspace_taskpy)
- **Agent**: [LLM Agent - SOP Agent](./contexts/llm/context.md#2-sop-agent-agenttask_soppy)

#### 技能搜索
- **入口**: [Core 模块 - 技能搜索流程](./contexts/core/context.md#技能搜索流程)
- **API**: [API 层 - Core Client](./contexts/api/context.md#core-client)
- **Agent**: [LLM Agent - Space Search Agent](./contexts/llm/context.md#4-space-search-agent-agentspace_searchpy)

### 按技术栈查找

#### Python Core
- [Core 模块](./contexts/core/context.md)
- [Service 层](./contexts/service/context.md)
- [LLM Agent](./contexts/llm/context.md)

#### Go API
- [API 层](./contexts/api/context.md)

#### 客户端
- [Python SDK](./contexts/client/context.md#python-sdk)
- [TypeScript SDK](./contexts/client/context.md#typescript-sdk)
- [Go CLI](./contexts/client/context.md#go-cli)

### 按数据模型查找

#### Session (会话)
- **模型**: [Core 模块 - Session](./contexts/core/context.md#1-session-会话)
- **数据访问**: [Service 层 - Session Data](./contexts/service/context.md#session-data-datasessionpy)
- **API**: [API 层 - Session Handler](./contexts/api/context.md#session-handler-handlersessiongo)

#### Task (任务)
- **模型**: [Core 模块 - Task](./contexts/core/context.md#2-task-任务)
- **数据访问**: [Service 层 - Task Data](./contexts/service/context.md#task-data-datataskpy)
- **Agent**: [LLM Agent - Task Agent](./contexts/llm/context.md#1-task-agent-agenttaskpy)

#### Space (知识空间)
- **模型**: [Core 模块 - Space](./contexts/core/context.md#3-space-知识空间)
- **数据访问**: [Service 层 - Space Data](./contexts/service/context.md#space-data-dataspacepy)
- **Agent**: [LLM Agent - Space Construct Agent](./contexts/llm/context.md#3-space-construct-agent-agentspace_constructpy)

#### Block (块)
- **模型**: [Core 模块 - Block](./contexts/core/context.md#4-block-块)
- **数据访问**: [Service 层 - Block Data](./contexts/service/context.md#block-data-datablockpy)
- **API**: [API 层 - Block Handler](./contexts/api/context.md#block-handler-handlerblockgo)

## 🛠️ 开发指南

### 本地开发
- [项目总览 - 开发指南](./context.md#开发指南)

### 关键文件位置
- **Python Core 入口**: `src/server/core/api.py`
- **Go API 入口**: `src/server/api/go/cmd/server/main.go`
- **消息处理**: `src/server/core/acontext_core/service/session_message.py`
- **任务学习**: `src/server/core/acontext_core/service/digest_task_to_sop.py`
- **Task Agent**: `src/server/core/acontext_core/llm/agent/task.py`
- **SOP Agent**: `src/server/core/acontext_core/llm/agent/task_sop.py`

## 📊 架构图

```
┌─────────────────────────────────────────┐
│           客户端层 (Client)              │
│  Python SDK | TypeScript SDK | Go CLI   │
└──────────────────┬──────────────────────┘
                   │ HTTP/REST
┌──────────────────▼──────────────────────┐
│          Go API 层 (Gateway)            │
│  端口: 8029 | Gin Framework             │
└──────────────────┬──────────────────────┘
                   │ HTTP (内部调用)
┌──────────────────▼──────────────────────┐
│      Python Core 层 (Business Logic)    │
│  端口: 8000 | FastAPI                   │
│  - Task Agent | SOP Agent               │
│  - Space Construct | Space Search       │
└──────────────────┬──────────────────────┘
                   │
┌──────────────────▼──────────────────────┐
│        基础设施层 (Infrastructure)         │
│  PostgreSQL | RabbitMQ | Redis | S3     │
└─────────────────────────────────────────┘
```

## 🔄 数据流

### 消息处理
```
用户消息 → Go API → MQ → Python Core → Task Agent → 更新任务
```

### 任务学习
```
任务完成 → MQ → SOP Agent → Space Construct Agent → Space
```

### 技能搜索
```
用户查询 → Go API → Python Core → Space Search Agent → 返回技能
```

## 📝 更新日志

- 2024-12-19: 初始创建 Context 工程化文档

