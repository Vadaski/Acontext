# LLM Agent Context

> LLM Agent 实现层

## 概述

LLM Agent 层实现了四个核心 Agent，都基于 LLM + Function Calling 模式。

## Agent 架构

所有 Agent 遵循相同的架构模式：

```
User Input
  ↓
System Prompt + History Messages
  ↓
LLM Complete (with Tools)
  ↓
Tool Calls
  ↓
Tool Handlers
  ↓
Tool Responses
  ↓
Next Iteration or Finish
```

## Agent 列表

### 1. Task Agent (`agent/task.py`)

**功能**: 从消息中提取和更新任务

**输入**:
- 当前消息列表
- 已有任务列表
- 历史进度

**输出**: 更新后的任务列表

**工具**:
- `insert_task`: 插入新任务
  - 参数: task_description, order
  - 返回: 任务 ID
- `update_task`: 更新任务
  - 参数: task_id, task_description, status, progresses, user_preferences
  - 返回: 更新结果
- `append_messages_to_task`: 追加消息到任务
  - 参数: task_id, message_ids
  - 返回: 追加结果
- `finish`: 完成处理
  - 参数: 无
  - 返回: 完成确认

**Prompt**: `prompt/task.py`
- `system_prompt()`: 系统提示词
- `pack_task_input()`: 打包任务输入

**关键函数**:
```python
async def task_agent_curd(
    project_id: asUUID,
    session_id: asUUID,
    messages: List[MessageBlob],
    max_iterations=3,
    previous_progress_num: int = 6
) -> Result[None]
```

### 2. SOP Agent (`agent/task_sop.py`)

**功能**: 从任务中提取技能 SOP

**输入**:
- 当前任务
- 前置任务列表
- 任务相关消息

**输出**: SOP 数据

**工具**:
- `submit_sop`: 提交 SOP
  - 参数: use_when, preferences, tool_sops, is_easy_task
  - 返回: 提交结果
- `report_thinking`: 报告思考过程
  - 参数: thinking
  - 返回: 确认

**Prompt**: `prompt/task_sop.py`
- `system_prompt()`: 系统提示词（支持自定义评分规则）
- `pack_task_input()`: 打包任务输入

**关键函数**:
```python
async def sop_agent_curd(
    project_id: asUUID,
    space_id: asUUID,
    current_task: TaskSchema,
    previous_tasks: List[TaskSchema],
    message_blobs: list[MessageBlob],
    max_iterations=3,
    project_config: Optional[ProjectConfig] = None
)
```

**SOP 数据结构**:
```python
class SOPData(BaseModel):
    use_when: str  # 使用场景
    preferences: str  # 用户偏好
    tool_sops: List[SOPStep]  # 工具调用序列

class SOPStep(BaseModel):
    tool_name: str  # 工具名称
    action: str  # 操作描述
```

### 3. Space Construct Agent (`agent/space_construct.py`)

**功能**: 将 SOP 构建到 Space

**输入**:
- SOP 数据列表
- Space ID
- 任务 ID 列表

**输出**: 构建到 Space 的块

**工具**:
- `create_folder`: 创建文件夹
  - 参数: title, parent_id
  - 返回: 文件夹 ID
- `create_page`: 创建页面
  - 参数: title, parent_id
  - 返回: 页面 ID
- `insert_candidate_data_as_content`: 插入候选数据
  - 参数: candidate_data_id, parent_id
  - 返回: 块 ID
- `finish`: 完成构建
  - 参数: 无
  - 返回: 完成确认

**Prompt**: `prompt/space_construct.py`
- `system_prompt()`: 系统提示词
- `pack_task_input()`: 打包任务输入

**关键函数**:
```python
async def space_construct_agent_curd(
    project_id: asUUID,
    space_id: asUUID,
    task_ids: List[asUUID],
    sop_datas: List[SOPData],
    max_iterations=16
) -> Result[None]
```

### 4. Space Search Agent (`agent/space_search.py`)

**功能**: 语义搜索 Space 中的技能

**输入**:
- 用户查询
- Space ID
- 限制数量

**输出**: 相关块列表 + 最终答案

**工具**:
- `search_title`: 搜索标题
  - 参数: query
  - 返回: 匹配的块列表
- `search_content`: 搜索内容
  - 参数: query
  - 返回: 匹配的块列表
- `read_blocks`: 读取块
  - 参数: block_ids
  - 返回: 块内容
- `attach_related_block`: 附加相关块
  - 参数: block_id
  - 返回: 附加结果
- `finish`: 完成搜索
  - 参数: final_answer
  - 返回: 完成确认

**Prompt**: `prompt/space_search.py`
- `system_prompt()`: 系统提示词
- `pack_task_input()`: 打包任务输入

**关键函数**:
```python
async def space_agent_search(
    project_id: asUUID,
    space_id: asUUID,
    user_query: str,
    limit: int = 10,
    max_iterations: int = 16
) -> Result[SpaceSearchCtx]
```

## LLM 调用层

### Complete (`complete/`)

**功能**: LLM 调用封装

**支持提供商**:
- OpenAI (`openai_sdk.py`)
- Anthropic (`anthropic_sdk.py`)

**关键函数**:
```python
async def llm_complete(
    system_prompt: str,
    history_messages: List[dict],
    tools: List[dict],
    prompt_kwargs: dict
) -> Result[LLMResponse]
```

## 向量嵌入层

### Embeddings (`embeddings/`)

**功能**: 文本向量化

**支持提供商**:
- OpenAI (`openai_embedding.py`)
- Jina (`jina_embedding.py`)

**关键函数**:
```python
async def get_embedding(text: str) -> List[float]
```

## 工具层

### Tool 结构

每个工具包含：
- `schema`: Function 定义（JSON Schema）
- `handler`: 处理函数

### Tool 库

#### Task Tools (`tool/task_tools.py`)
- `insert_task`
- `update_task`
- `append_messages_to_task`
- `finish`

#### SOP Tools (`tool/sop_tools.py`)
- `submit_sop`
- `report_thinking`

#### Space Tools (`tool/space_tools.py`)
- `create_folder`
- `create_page`
- `insert_candidate_data_as_content`
- `finish`

#### Space Search Tools (`tool/space_search_tools.py`)
- `search_title`
- `search_content`
- `read_blocks`
- `attach_related_block`
- `finish`

## Prompt 模板

### Task Prompt (`prompt/task.py`)

**系统提示词要点**:
- 任务提取规则
- 任务更新规则
- 进度跟踪规则

### Task SOP Prompt (`prompt/task_sop.py`)

**系统提示词要点**:
- SOP 提取规则
- 工具调用序列提取
- 用户偏好提取
- 支持自定义评分规则

### Space Construct Prompt (`prompt/space_construct.py`)

**系统提示词要点**:
- Space 结构规则
- 块组织规则
- SOP 放置规则

### Space Search Prompt (`prompt/space_search.py`)

**系统提示词要点**:
- 搜索策略
- 块选择规则
- 答案生成规则

## Context 管理

每个 Agent 都有对应的 Context 类：

- `TaskCtx`: 任务上下文
- `SOPCtx`: SOP 上下文
- `SpaceCtx`: 空间上下文
- `SpaceSearchCtx`: 搜索上下文

Context 包含：
- 数据库会话
- 项目/空间 ID
- 临时状态
- 已处理数据

## 关键文件索引

- **Agent 实现**: `llm/agent/`
- **LLM 调用**: `llm/complete/`
- **向量嵌入**: `llm/embeddings/`
- **Prompt**: `llm/prompt/`
- **工具**: `llm/tool/`

