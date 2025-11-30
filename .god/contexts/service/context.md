# Service 层 Context

> 业务逻辑层 - 控制器和数据访问

## 概述

Service 层负责业务逻辑处理，分为：
- **Controller**: 业务控制器，协调多个服务
- **Data**: 数据访问层，封装数据库操作

## Controller 层

### Message Controller (`controller/message.py`)

**功能**: 处理会话消息

**核心函数**:
```python
async def process_session_pending_message(
    project_config: ProjectConfig,
    project_id: asUUID,
    session_id: asUUID
) -> Result[None]
```

**流程**:
1. 获取待处理消息（pending 状态）
2. 更新消息状态为 running
3. 获取历史消息上下文
4. 调用 Task Agent 提取任务
5. 更新消息状态为 success/failed

### Space Task Controller (`controller/space_task.py`)

**功能**: 处理空间任务学习

**核心函数**:
```python
async def process_space_task(
    project_config: ProjectConfig,
    project_id: asUUID,
    space_id: asUUID,
    session_id: asUUID,
    task: TaskSchema
)
```

**流程**:
1. 检查任务状态（必须是 success）
2. 获取任务相关消息
3. 获取前置任务上下文
4. 调用 SOP Agent 提取技能
5. 发送到 MQ 进行后续处理

### Space SOP Controller (`controller/space_sop.py`)

**功能**: 处理 SOP 完成

**核心函数**:
```python
async def process_sop_complete(
    project_config: ProjectConfig,
    project_id: asUUID,
    space_id: asUUID,
    task_id: asUUID,
    sop_data: SOPData
)
```

**流程**:
1. 调用 Space Construct Agent
2. 将 SOP 构建到 Space
3. 标记任务为已学习

## Data 访问层

### Session Data (`data/session.py`)

**功能**: 会话数据访问

**关键函数**:
- `fetch_session()`: 获取会话
- `create_session()`: 创建会话
- `update_session()`: 更新会话

### Task Data (`data/task.py`)

**功能**: 任务数据访问

**关键函数**:
- `fetch_task()`: 获取任务
- `fetch_current_tasks()`: 获取当前任务列表
- `fetch_previous_tasks_without_message_ids()`: 获取前置任务
- `insert_task()`: 插入任务
- `update_task()`: 更新任务

### Space Data (`data/space.py`)

**功能**: 空间数据访问

**关键函数**:
- `fetch_space()`: 获取空间
- `create_space()`: 创建空间

### Block Data (`data/block.py`)

**功能**: 块数据访问

**关键函数**:
- `create_new_path_block()`: 创建路径块
- `fetch_block()`: 获取块
- `list_blocks_by_parent()`: 列出子块

### Block Write (`data/block_write.py`)

**功能**: 块写入操作

**关键函数**:
- `write_sop_block_to_parent()`: 写入 SOP 块
- `write_text_block_to_parent()`: 写入文本块

### Block Render (`data/block_render.py`)

**功能**: 块渲染

**关键函数**:
- `render_content_block()`: 渲染内容块
- 处理块引用、工具引用等

### Block Search (`data/block_search.py`)

**功能**: 块搜索

**关键函数**:
- `search_content_blocks()`: 搜索内容块（向量搜索）
- `search_path_blocks()`: 搜索路径块（向量搜索）

### Message Data (`data/message.py`)

**功能**: 消息数据访问

**关键函数**:
- `get_message_ids()`: 获取消息 ID 列表
- `fetch_messages_data_by_ids()`: 获取消息数据
- `fetch_previous_messages_by_datetime()`: 获取历史消息
- `update_message_status_to()`: 更新消息状态
- `session_message_length()`: 获取会话消息长度

### Tool Data (`data/tool.py`)

**功能**: 工具数据访问

**关键函数**:
- `get_tool_names()`: 获取工具名称列表
- `rename_tool()`: 重命名工具

## 消息处理服务

### Session Message Service (`session_message.py`)

**功能**: 会话消息处理服务

**MQ 消费者**:
1. `insert_new_message`: 新消息插入
   - 检查消息缓冲区
   - 缓冲区未满: 等待 TTL
   - 缓冲区已满: 触发处理

2. `buffer_new_message`: 缓冲区处理
   - IDLE 时处理消息
   - 使用 Redis 锁防止并发

**关键函数**:
- `flush_session_message_blocking()`: 阻塞式刷新会话消息

## 任务学习服务

### Digest Task to SOP (`digest_task_to_sop.py`)

**功能**: 任务学习服务

**MQ 消费者**:
- `space_complete_new_task`: 处理新完成的任务
  - 检查 session.space_id
  - 检查 task.space_digested
  - 调用 Space Task Controller

### Space Receive SOP (`space_receive_sop.py`)

**功能**: SOP 接收服务

**MQ 消费者**:
- `space_sop_complete_task`: 处理 SOP 完成
  - 使用 Redis 锁
  - 调用 Space SOP Controller

## 工具函数

### Utils (`utils.py`)

**功能**: 通用工具函数

**关键函数**:
- `check_redis_lock_or_set()`: 检查并设置 Redis 锁
- `release_redis_lock()`: 释放 Redis 锁

## 数据流

### 消息处理数据流

```
Message Insert
  → MQ: session.message.insert
  → Consumer: insert_new_message
  → Check Buffer
  → MQ: session.message.buffer.process
  → Consumer: buffer_new_message
  → Controller: process_session_pending_message
  → Task Agent
  → Update Message Status
```

### 任务学习数据流

```
Task Complete
  → MQ: space.task.new_complete
  → Consumer: space_complete_new_task
  → Controller: process_space_task
  → SOP Agent
  → MQ: space.task.sop_complete
  → Consumer: space_sop_complete_task
  → Controller: process_sop_complete
  → Space Construct Agent
  → Update Task.space_digested
```

## 关键设计模式

1. **Result 模式**: 所有函数返回 `Result[T]` 类型
2. **依赖注入**: 通过 DB_CLIENT 等全局实例
3. **异步处理**: 使用 MQ 解耦同步操作
4. **锁机制**: Redis 锁防止并发冲突

## 关键文件索引

- **控制器**: `service/controller/`
- **数据访问**: `service/data/`
- **消息处理**: `service/session_message.py`
- **任务学习**: `service/digest_task_to_sop.py`, `service/space_receive_sop.py`
- **工具**: `service/utils.py`

