# God System Context 文档

> 非隐身模式 - 此分支允许将神系统文件提交到 git

## 说明

在 `god-cli` 分支上，神系统使用**非隐身模式**，所有 context 文档都可以提交到 git 仓库中。

## 文档结构

```
.god/
├── README.md              # 本文件
├── context.md             # 项目总览
├── INDEX.md               # 快速索引
└── contexts/              # 模块文档
    ├── core/context.md
    ├── service/context.md
    ├── llm/context.md
    ├── api/context.md
    └── client/context.md
```

## 使用方式

这些文档是 Acontext 项目的完整 context 工程化文档，包含：

- **项目架构**: 三层服务架构详解
- **核心概念**: Session、Task、Space、Block 等
- **业务流程**: 消息处理、任务学习、技能搜索
- **技术实现**: Agent 实现、API 设计、客户端库

## 分支说明

- **main 分支**: 使用隐身模式，神系统文件不提交到 git
- **god-cli 分支**: 使用非隐身模式，神系统文件可以提交到 git

## 更新

文档会随着项目发展持续更新，保持与代码同步。

