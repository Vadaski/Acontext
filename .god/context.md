# Acontext 项目知识库

> 最后更新: 2024-12-19
> 项目路径: `/Users/brianwang/code/self/Acontext`

## 项目概述

**Acontext** 是一个上下文数据平台，用于构建自学习 AI 代理。核心能力包括：

- **存储** (Store): 上下文和工件持久化
- **观察** (Observe): 自动跟踪代理任务和用户反馈
- **学习** (Learn): 从完成任务中提取技能 SOP，存入长期记忆

### 核心价值

- 构建更可扩展的代理产品
- 提高代理成功率，减少运行步骤
- 让代理更稳定，为用户提供更大价值

## 架构概览

### 三层服务架构

```
┌─────────────────────────────────────────────────────────┐
│                   客户端层 (Client)                      │
│  Python SDK | TypeScript SDK | Go CLI                   │
└────────────────────┬────────────────────────────────────┘
                     │ HTTP/REST
┌────────────────────▼────────────────────────────────────┐
│                  Go API 层 (Gateway)                     │
│  端口: 8029 | Gin Framework | REST API                  │
│  - Project/Space/Session/Disk 管理                     │
│  - 消息和任务查询                                        │
│  - Block 操作                                           │
└────────────────────┬────────────────────────────────────┘
                     │ HTTP (内部调用)
┌────────────────────▼────────────────────────────────────┐
│              Python Core 层 (Business Logic)             │
│  端口: 8000 | FastAPI | 核心业务逻辑                     │
│  - Task Agent (任务提取)                                │
│  - SOP Agent (技能学习)                                 │
│  - Space Construct Agent (空间构建)                      │
│  - Space Search Agent (语义搜索)                         │
└────────────────────┬────────────────────────────────────┘
                     │
┌────────────────────▼────────────────────────────────────┐
│              基础设施层 (Infrastructure)                 │
│  PostgreSQL + pgvector | RabbitMQ | Redis | S3          │
└─────────────────────────────────────────────────────────┘
```

### 数据流

```
用户 → 代理 → Session (消息) 
              ↓
          Task Agent (提取任务)
              ↓
          任务完成 → SOP Agent (提取技能)
              ↓
          Space Construct Agent (构建到 Space)
              ↓
          Space (技能存储) → Space Search Agent (检索)
```

## 核心概念

### 1. Session (会话)
- **定义**: 对话线程，存储多模态消息
- **关联**: 可关联到 Space 启用学习
- **位置**: `src/server/core/acontext_core/schema/orm/session.py`

### 2. Task (任务)
- **定义**: 从会话中自动提取的任务
- **状态**: pending → running → success/failed
- **字段**: 
  - `task_description`: 任务描述
  - `progresses`: 进度更新列表
  - `user_preferences`: 用户偏好
  - `space_digested`: 是否已学习
- **位置**: `src/server/core/acontext_core/schema/orm/task.py`

### 3. Space (知识空间)
- **定义**: Notion 式结构，存储学习到的技能
- **结构**: folder → page → block (text/sop)
- **位置**: `src/server/core/acontext_core/schema/orm/space.py`

### 4. Block (块)
- **类型**: 
  - `folder`: 文件夹
  - `page`: 页面
  - `text`: 文本块
  - `sop`: 标准操作程序（技能）
  - `reference`: 引用块
- **位置**: `src/server/core/acontext_core/schema/orm/block.py`

### 5. Disk (磁盘)
- **定义**: 文件存储组，管理 artifacts
- **位置**: Go API 层处理

## 关键业务流程

### 消息处理流程

```
1. 用户发送消息 → Go API 接收
2. 消息存入数据库 (pending 状态)
3. 发送到 RabbitMQ (session.message.insert)
4. Python Core 消费消息
5. 检查消息缓冲区是否满
   - 未满: 等待 TTL 或更多消息
   - 已满: 触发 Task Agent
6. Task Agent 提取任务
7. 更新消息状态为 success/failed
```

**关键文件**:
- `src/server/core/acontext_core/service/session_message.py`
- `src/server/core/acontext_core/service/controller/message.py`
- `src/server/core/acontext_core/llm/agent/task.py`

### 任务学习流程

```
1. 任务完成 (status=success)
2. 检查 session.space_id 是否存在
3. 发送到 MQ (space_task.new_complete)
4. SOP Agent 提取技能
   - 分析任务描述、进度、用户偏好
   - 提取工具调用序列
   - 生成 SOP 数据
5. 发送到 MQ (space_task.sop_complete)
6. Space Construct Agent 构建到 Space
   - 创建/查找合适的 folder/page
   - 插入 SOP block
7. 标记 task.space_digested=true
```

**关键文件**:
- `src/server/core/acontext_core/service/digest_task_to_sop.py`
- `src/server/core/acontext_core/service/controller/space_task.py`
- `src/server/core/acontext_core/llm/agent/task_sop.py`
- `src/server/core/acontext_core/llm/agent/space_construct.py`
- `src/server/core/acontext_core/service/space_receive_sop.py`

### 技能搜索流程

```
1. 用户查询 → Space Search API
2. 模式选择:
   - fast: 直接向量搜索
   - agentic: Space Search Agent 探索
3. Agent 模式:
   - 使用工具搜索 title/content
   - 读取相关 blocks
   - 递归探索相关 blocks
   - 返回最相关的 SOP blocks
4. 返回结果: SOP blocks 列表
```

**关键文件**:
- `src/server/core/api.py` (experience_search endpoint)
- `src/server/core/acontext_core/llm/agent/space_search.py`

## 技术栈

### 后端
- **Python Core**: FastAPI, SQLAlchemy (async), aio-pika, asyncpg
- **Go API**: Gin, GORM, zap
- **数据库**: PostgreSQL + pgvector (向量搜索)
- **消息队列**: RabbitMQ (异步处理)
- **缓存**: Redis (锁和缓存)
- **存储**: S3 (文件存储)

### 前端
- **UI**: Next.js, React, TypeScript
- **Dashboard**: 查看会话、任务、技能

### 客户端
- **Python SDK**: httpx, pydantic
- **TypeScript SDK**: fetch API
- **Go CLI**: cobra

## 关键目录结构

```
Acontext/
├── src/
│   ├── server/
│   │   ├── core/              # Python Core 服务
│   │   │   └── acontext_core/
│   │   │       ├── schema/    # 数据模型
│   │   │       ├── service/    # 业务逻辑
│   │   │       ├── llm/        # Agent 实现
│   │   │       ├── infra/      # 基础设施
│   │   │       └── api.py      # FastAPI 入口
│   │   ├── api/go/            # Go API 服务
│   │   │   └── internal/
│   │   │       ├── modules/handler/  # HTTP handlers
│   │   │       └── router/          # 路由
│   │   └── ui/                # Next.js Dashboard
│   └── client/
│       ├── acontext-py/       # Python SDK
│       ├── acontext-ts/        # TypeScript SDK
│       └── acontext-cli/       # Go CLI
├── docs/                      # 文档
└── README.md
```

## 配置系统

### 核心配置 (CoreConfig)
- 位置: `src/server/core/acontext_core/util/config.py`
- 包含: 数据库、MQ、Redis、S3 连接配置

### 项目配置 (ProjectConfig)
- 位置: `src/server/core/acontext_core/schema/config.py`
- 包含: Agent 参数、消息缓冲区配置

## Agent 架构

所有 Agent 都基于 LLM + Function Calling 模式：

1. **Task Agent**: 提取和更新任务
   - 工具: insert_task, update_task, append_messages_to_task, finish
   - 位置: `src/server/core/acontext_core/llm/agent/task.py`

2. **SOP Agent**: 从任务中提取技能
   - 工具: submit_sop, report_thinking
   - 位置: `src/server/core/acontext_core/llm/agent/task_sop.py`

3. **Space Construct Agent**: 构建技能到 Space
   - 工具: create_folder, create_page, insert_candidate_data_as_content, finish
   - 位置: `src/server/core/acontext_core/llm/agent/space_construct.py`

4. **Space Search Agent**: 语义搜索技能
   - 工具: search_title, search_content, read_blocks, attach_related_block, finish
   - 位置: `src/server/core/acontext_core/llm/agent/space_search.py`

## 消息队列设计

### Exchanges
- `session.message`: 会话消息处理
- `space.task`: 空间任务处理

### 关键队列
- `session.message.insert.entry`: 新消息插入
- `session.message.buffer.process`: 缓冲区处理
- `space.task.new_complete`: 新完成任务
- `space.task.sop_complete`: SOP 完成

## 数据库设计

### 核心表
- `projects`: 项目
- `sessions`: 会话
- `messages`: 消息
- `tasks`: 任务
- `spaces`: 知识空间
- `blocks`: 块
- `block_embeddings`: 块向量
- `tool_references`: 工具引用
- `tool_sops`: 工具 SOP

### 索引
- 向量索引: `block_embeddings.embedding` (pgvector)
- 业务索引: session_id, space_id, project_id 等

## 开发指南

### 本地开发

1. **启动依赖**:
```bash
cd src/server
sh scripts/local_dev_deps.sh
```

2. **启动 Core**:
```bash
cd src/server/core
uv sync
cp config.yaml.example config.yaml
uv run -m fastapi dev
```

3. **启动 Go API**:
```bash
cd src/server/api/go
make run
```

### 测试
- Python: `uv run -m pytest`
- Go: `go test ./...`

## 相关文档

- [核心模块 Context](./contexts/core/context.md)
- [服务层 Context](./contexts/service/context.md)
- [Agent Context](./contexts/llm/context.md)
- [API Context](./contexts/api/context.md)
- [客户端 Context](./contexts/client/context.md)

