# API 层 Context

> Go REST API 服务层

## 概述

Go API 层提供 RESTful HTTP 接口，作为客户端和 Python Core 之间的网关。

## 技术栈

- **框架**: Gin
- **ORM**: GORM
- **日志**: zap
- **依赖注入**: samber/do
- **文档**: Swagger (swag)

## 目录结构

```
src/server/api/go/
├── cmd/server/
│   └── main.go              # 入口文件
├── internal/
│   ├── bootstrap/           # 依赖注入容器
│   ├── config/              # 配置
│   ├── modules/
│   │   └── handler/         # HTTP Handlers
│   ├── router/              # 路由
│   └── pkg/
│       └── tokenizer/       # Token 计数
└── docs/                    # Swagger 文档
```

## Handlers

### Space Handler (`handler/space.go`)

**端点**:
- `POST /api/v1/space`: 创建空间
- `GET /api/v1/space/{id}`: 获取空间
- `GET /api/v1/space`: 列出空间

### Session Handler (`handler/session.go`)

**端点**:
- `POST /api/v1/session`: 创建会话
- `GET /api/v1/session/{id}`: 获取会话
- `GET /api/v1/session`: 列出会话
- `POST /api/v1/session/{id}/messages`: 发送消息
- `GET /api/v1/session/{id}/messages`: 获取消息
- `GET /api/v1/session/{id}/tasks`: 获取任务

### Block Handler (`handler/block.go`)

**端点**:
- `GET /api/v1/space/{space_id}/block`: 列出块
- `GET /api/v1/space/{space_id}/block/{id}`: 获取块
- `POST /api/v1/space/{space_id}/block`: 创建块
- `PUT /api/v1/space/{space_id}/block/{id}`: 更新块
- `DELETE /api/v1/space/{space_id}/block/{id}`: 删除块

### Disk Handler (`handler/disk.go`)

**端点**:
- `POST /api/v1/disk`: 创建磁盘
- `GET /api/v1/disk/{id}`: 获取磁盘
- `GET /api/v1/disk`: 列出磁盘

### Artifact Handler (`handler/artifact.go`)

**端点**:
- `POST /api/v1/disk/{disk_id}/artifact`: 上传文件
- `GET /api/v1/disk/{disk_id}/artifact`: 列出文件
- `GET /api/v1/disk/{disk_id}/artifact/{file_path}`: 获取文件

### Task Handler (`handler/task.go`)

**端点**:
- `GET /api/v1/session/{session_id}/tasks`: 获取任务列表

### Tool Handler (`handler/tool.go`)

**端点**:
- `POST /api/v1/project/{project_id}/tool/rename`: 重命名工具
- `GET /api/v1/project/{project_id}/tool/name`: 获取工具名称

## 路由

### Router (`router/router.go`)

**中间件**:
- `zapLoggerMiddleware`: 日志记录
- `projectAuthMiddleware`: 项目认证

**路由组**:
- `/api/v1/project`: 项目相关（需要 root auth）
- `/api/v1/space`: 空间相关（需要 project auth）
- `/api/v1/session`: 会话相关（需要 project auth）
- `/api/v1/disk`: 磁盘相关（需要 project auth）

## 认证

### Root Auth
- Token: `ROOT_API_BEARER_TOKEN`
- 用途: 项目管理操作

### Project Auth
- Token: `sk-proj-{project_id}`
- 用途: 项目内操作

## 配置

### Config (`config/config.go`)

**配置项**:
- `App`: 应用配置（Host, Port, Env）
- `Database`: 数据库配置
- `Redis`: Redis 配置
- `RabbitMQ`: MQ 配置
- `S3`: S3 配置
- `Root`: Root 认证配置
- `Core`: Core 服务配置

## 依赖注入

### Bootstrap (`bootstrap/bootstrap.go`)

**初始化顺序**:
1. 配置
2. 日志
3. 数据库
4. Redis
5. RabbitMQ
6. S3
7. Core Client (HTTP 客户端)
8. Handlers

## Core Client

**功能**: HTTP 客户端，调用 Python Core 服务

**端点**:
- `/api/v1/project/{project_id}/space/{space_id}/experience_search`
- `/api/v1/project/{project_id}/space/{space_id}/semantic_grep`
- `/api/v1/project/{project_id}/space/{space_id}/semantic_glob`
- `/api/v1/project/{project_id}/space/{space_id}/insert_block`
- `/api/v1/project/{project_id}/session/{session_id}/flush`
- `/api/v1/project/{project_id}/tool/rename`
- `/api/v1/project/{project_id}/tool/name`
- `/api/v1/project/{project_id}/session/{session_id}/get_learning_status`

## 数据模型

### Go Models (`internal/models/`)

对应 Python Core 的 ORM 模型：
- `Project`
- `Space`
- `Session`
- `Message`
- `Task`
- `Block`
- `Disk`
- `Artifact`

## 关键文件索引

- **入口**: `cmd/server/main.go`
- **路由**: `internal/router/router.go`
- **Handlers**: `internal/modules/handler/`
- **配置**: `internal/config/`
- **依赖注入**: `internal/bootstrap/`

