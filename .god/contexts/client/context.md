# 客户端库 Context

> SDK 和 CLI 工具

## 概述

Acontext 提供三种客户端：
1. **Python SDK**: 同步和异步客户端
2. **TypeScript SDK**: TypeScript/JavaScript 客户端
3. **Go CLI**: 命令行工具

## Python SDK

### 位置
`src/client/acontext-py/`

### 结构
```
acontext-py/
├── src/acontext/
│   ├── client.py              # 同步客户端
│   ├── async_client.py        # 异步客户端
│   ├── resources/             # 资源 API
│   │   ├── sessions.py
│   │   ├── spaces.py
│   │   ├── disks.py
│   │   ├── blocks.py
│   │   └── tools.py
│   ├── types/                 # 类型定义
│   └── messages.py            # 消息处理
└── examples/                  # 示例代码
```

### 核心 API

#### 初始化
```python
from acontext import AcontextClient

client = AcontextClient(
    api_key="sk-ac-xxx",
    base_url="http://localhost:8029/api/v1"
)
```

#### Sessions API
```python
# 创建会话
session = client.sessions.create(space_id=space.id)

# 发送消息
client.sessions.send_message(
    session_id=session.id,
    blob={"role": "user", "content": "Hello"},
    format="openai"
)

# 获取消息
messages = client.sessions.get_messages(session.id)

# 获取任务
tasks = client.sessions.get_tasks(session.id)

# 刷新会话
client.sessions.flush(session.id)
```

#### Spaces API
```python
# 创建空间
space = client.spaces.create()

# 经验搜索
results = client.spaces.experience_search(
    space_id=space.id,
    query="password reset",
    mode="agentic",  # 或 "fast"
    limit=10
)
```

#### Disks API
```python
# 创建磁盘
disk = client.disks.create()

# 上传文件
artifact = client.disks.artifacts.upsert(
    disk.id,
    file=FileUpload(filename="test.md", content=b"content"),
    file_path="/docs/"
)

# 获取文件
file = client.disks.artifacts.get(
    disk.id,
    file_path="/docs/",
    filename="test.md",
    with_content=True
)
```

#### Blocks API
```python
# 列出块
blocks = client.blocks.list(space_id=space.id)

# 获取块
block = client.blocks.get(space_id=space.id, block_id=block_id)
```

### 异步客户端

```python
from acontext import AcontextAsyncClient

async with AcontextAsyncClient(api_key="...") as client:
    session = await client.sessions.create()
    await client.sessions.send_message(session.id, {...})
```

## TypeScript SDK

### 位置
`src/client/acontext-ts/`

### 结构
```
acontext-ts/
├── src/
│   ├── client.ts              # 客户端
│   ├── resources/             # 资源 API
│   ├── types/                 # 类型定义
│   └── messages.ts            # 消息处理
└── tests/                     # 测试
```

### 核心 API

#### 初始化
```typescript
import { AcontextClient } from '@acontext/acontext';

const client = new AcontextClient({
  apiKey: 'sk-ac-xxx',
  baseUrl: 'http://localhost:8029/api/v1'
});
```

#### Sessions API
```typescript
// 创建会话
const session = await client.sessions.create({
  spaceId: space.id
});

// 发送消息
await client.sessions.sendMessage(session.id, {
  role: 'user',
  content: 'Hello'
}, { format: 'openai' });

// 获取消息
const messages = await client.sessions.getMessages(session.id);

// 获取任务
const tasks = await client.sessions.getTasks(session.id);
```

#### Spaces API
```typescript
// 创建空间
const space = await client.spaces.create({});

// 经验搜索
const results = await client.spaces.experienceSearch(space.id, {
  query: 'password reset',
  mode: 'agentic',
  limit: 10
});
```

## Go CLI

### 位置
`src/client/acontext-cli/`

### 功能

#### Docker 管理
```bash
# 启动 Acontext 服务
acontext docker up

# 停止服务
acontext docker down
```

#### 项目创建
```bash
# 创建项目模板
acontext create my-proj --template-path "python/openai-basic"
```

### 模板

支持的模板路径：
- `python/openai-basic`: OpenAI 基础示例
- `python/openai-agent-basic`: OpenAI Agent 自学习示例
- `python/agno-basic`: Agno 框架示例
- `python/openai-agent-artifacts`: 文件处理示例
- `typescript/openai-basic`: TypeScript 基础示例
- `typescript/vercel-ai-basic`: Vercel AI SDK 示例

## 消息格式支持

### OpenAI 格式
```python
{
    "role": "user",
    "content": "Hello"
}
```

### Anthropic 格式
```python
{
    "role": "user",
    "content": [
        {"type": "text", "text": "Hello"}
    ]
}
```

### Acontext 格式
```python
{
    "role": "user",
    "parts": [
        {"type": "text", "text": "Hello"},
        {"type": "image", "image_url": {...}}
    ]
}
```

## 错误处理

### Python SDK
```python
from acontext.errors import APIError, TransportError

try:
    session = client.sessions.create()
except APIError as e:
    print(f"API Error: {e.status_code} - {e.message}")
except TransportError as e:
    print(f"Network Error: {e}")
```

### TypeScript SDK
```typescript
try {
  const session = await client.sessions.create({});
} catch (error) {
  if (error instanceof APIError) {
    console.error(`API Error: ${error.statusCode} - ${error.message}`);
  } else if (error instanceof TransportError) {
    console.error(`Network Error: ${error}`);
  }
}
```

## 关键文件索引

- **Python SDK**: `src/client/acontext-py/src/acontext/`
- **TypeScript SDK**: `src/client/acontext-ts/src/`
- **Go CLI**: `src/client/acontext-cli/`

