# Core 模块 Context

> 核心服务层 - Python FastAPI 服务

## 模块概述

Core 模块是 Acontext 的核心业务逻辑层，负责：
- Agent 执行（任务提取、技能学习、搜索）
- 消息处理
- 数据持久化
- 异步任务处理

## 目录结构

```
src/server/core/acontext_core/
├── api.py                    # FastAPI 应用入口
├── di.py                     # 依赖注入
├── env.py                    # 环境配置
├── constants.py              # 常量
├── schema/                   # 数据模型
│   ├── orm/                  # ORM 模型
│   ├── api/                  # API 请求/响应
│   ├── session/              # 会话相关
│   ├── block/                # 块相关
│   └── config.py             # 配置模型
├── service/                  # 业务逻辑
│   ├── controller/           # 控制器
│   ├── data/                 # 数据访问
│   ├── session_message.py    # 消息处理
│   ├── digest_task_to_sop.py # 任务学习
│   └── space_receive_sop.py  # SOP 接收
├── llm/                      # LLM Agent
│   ├── agent/                # Agent 实现
│   ├── complete/             # LLM 调用
│   ├── embeddings/           # 向量嵌入
│   ├── prompt/               # Prompt 模板
│   └── tool/                 # Agent 工具
├── infra/                    # 基础设施
│   ├── db.py                 # 数据库客户端
│   ├── async_mq.py           # 消息队列
│   ├── redis.py              # Redis 客户端
│   └── s3.py                 # S3 客户端
└── util/                     # 工具函数
```

## 核心组件

### 1. API 入口 (`api.py`)

FastAPI 应用，提供以下端点：

- `GET /api/v1/project/{project_id}/space/{space_id}/semantic_grep`: 语义搜索内容块
- `GET /api/v1/project/{project_id}/space/{space_id}/semantic_glob`: 语义搜索路径块
- `GET /api/v1/project/{project_id}/space/{space_id}/experience_search`: 经验搜索（fast/agentic）
- `POST /api/v1/project/{project_id}/space/{space_id}/insert_block`: 插入块
- `POST /api/v1/project/{project_id}/session/{session_id}/flush`: 刷新会话
- `POST /api/v1/project/{project_id}/tool/rename`: 重命名工具
- `GET /api/v1/project/{project_id}/tool/name`: 获取工具名称
- `GET /api/v1/project/{project_id}/session/{session_id}/get_learning_status`: 获取学习状态

### 2. 依赖注入 (`di.py`)

初始化顺序：
1. 数据库
2. Redis
3. S3
4. 消息队列

### 3. 数据模型 (`schema/`)

#### ORM 模型 (`schema/orm/`)
- `session.py`: Session 模型
- `task.py`: Task 模型
- `space.py`: Space 模型
- `block.py`: Block 模型
- `message.py`: Message 模型
- `project.py`: Project 模型

#### API 模型 (`schema/api/`)
- `request.py`: 请求模型
- `response.py`: 响应模型

### 4. 服务层 (`service/`)

#### Controller (`service/controller/`)
- `message.py`: 消息处理控制器
- `space_task.py`: 空间任务控制器
- `space_sop.py`: SOP 处理控制器

#### Data Access (`service/data/`)
- `session.py`: 会话数据访问
- `task.py`: 任务数据访问
- `space.py`: 空间数据访问
- `block.py`: 块数据访问
- `message.py`: 消息数据访问
- `tool.py`: 工具数据访问

### 5. LLM Agent (`llm/agent/`)

#### Task Agent (`task.py`)
- 功能: 从消息中提取和更新任务
- 工具:
  - `insert_task`: 插入新任务
  - `update_task`: 更新任务
  - `append_messages_to_task`: 追加消息到任务
  - `finish`: 完成处理

#### SOP Agent (`task_sop.py`)
- 功能: 从任务中提取技能 SOP
- 工具:
  - `submit_sop`: 提交 SOP
  - `report_thinking`: 报告思考过程

#### Space Construct Agent (`space_construct.py`)
- 功能: 将 SOP 构建到 Space
- 工具:
  - `create_folder`: 创建文件夹
  - `create_page`: 创建页面
  - `insert_candidate_data_as_content`: 插入候选数据
  - `finish`: 完成构建

#### Space Search Agent (`space_search.py`)
- 功能: 语义搜索 Space 中的技能
- 工具:
  - `search_title`: 搜索标题
  - `search_content`: 搜索内容
  - `read_blocks`: 读取块
  - `attach_related_block`: 附加相关块
  - `finish`: 完成搜索

### 6. 基础设施 (`infra/`)

#### 数据库 (`db.py`)
- 使用 SQLAlchemy async
- 连接池管理
- 自动表创建
- pgvector 扩展支持

#### 消息队列 (`async_mq.py`)
- RabbitMQ 客户端
- 消费者注册
- 自动重连
- 死信队列支持

#### Redis (`redis.py`)
- 锁机制
- 缓存支持

#### S3 (`s3.py`)
- 文件存储
- 预签名 URL

## 关键流程

### 消息处理流程

1. **消息插入** (`session_message.py`)
   - 消息存入数据库 (pending)
   - 发送到 MQ: `session.message.insert`
   - 消费者检查缓冲区
   - 缓冲区满时触发处理

2. **消息处理** (`controller/message.py`)
   - 获取待处理消息
   - 调用 Task Agent
   - 更新消息状态

### 任务学习流程

1. **任务完成通知** (`digest_task_to_sop.py`)
   - 监听 `space.task.new_complete`
   - 检查 session.space_id
   - 调用 SOP Agent

2. **SOP 提取** (`controller/space_task.py`)
   - 获取任务消息
   - 调用 SOP Agent 提取技能
   - 发送到 MQ: `space.task.sop_complete`

3. **SOP 构建** (`space_receive_sop.py`)
   - 监听 `space.task.sop_complete`
   - 调用 Space Construct Agent
   - 构建到 Space

## 配置

### CoreConfig
- 数据库连接
- MQ 连接
- Redis 连接
- S3 配置
- Agent 参数

### ProjectConfig
- 消息缓冲区大小
- Agent 迭代次数
- 学习相关配置

## 关键文件索引

- **入口**: `api.py`
- **消息处理**: `service/session_message.py`, `service/controller/message.py`
- **任务学习**: `service/digest_task_to_sop.py`, `service/controller/space_task.py`
- **Agent**: `llm/agent/task.py`, `llm/agent/task_sop.py`, `llm/agent/space_construct.py`
- **数据访问**: `service/data/`
- **基础设施**: `infra/`

