# QY Coding Skills

Qoder AI 编程助手的技能库（Skills），为开发工作流提供结构化指导。每个 Skill 是一个独立的 Markdown 文件，可被 Qoder 自动加载并在合适的时机触发。

## Skills 列表

| Skill | 说明 |
|-------|------|
| [complex-page-developer](./complex-page-developer/) | 复杂前端页面开发工作流，强制"分析→规划→确认→执行"分步模式，减少返工 |
| [db-ops](./db-ops/) | Windows PowerShell 中执行 MySQL 数据库操作（SQL 脚本、查询、DDL/DML、备份导入） |
| [frontend-backend-standards](./frontend-backend-standards/) | 前后端统一开发规范：命名、API 设计、响应格式、错误码、空值处理 |
| [frontend-structure](./frontend-structure/) | 前端页面文件夹与组件组织规范，指导何时建文件夹、何时抽离组件 |
| [frontend-ui-advisor](./frontend-ui-advisor/) | 前端 UI 设计顾问，提供反 AI slop 的高级 UI 决策，含 20 种设计哲学风格库 |
| [product-logic-thinker](./product-logic-thinker/) | 产品逻辑深度思考助手，从 9 个维度梳理功能设计，发现边界与盲区 |
| [qwen-model-integration](./qwen-model-integration/) | 阿里云通义千问（Qwen）模型集成指南，覆盖 DashScope API、SSE 流式、多模态 |
| [sql-executor](./sql-executor/) | 在 PowerShell 中执行 MySQL SQL 文件的精简指南 |
| [tech-stack-standards](./tech-stack-standards/) | 技术栈选型、环境变量管理、多端架构与部署规范 |

## 使用方式

1. 在 Qoder 中，将本仓库克隆到本地：

   ```bash
   git clone https://github.com/yunzyue010/qy-coding-skills.git
   ```

2. 将 Skill 文件夹放置到 Qoder 可识别的 Skills 目录中，Qoder 会自动加载 `SKILL.md` 并在对话中匹配触发词。

## 目录结构

```
skills-base/
├── complex-page-developer/
│   ├── SKILL.md
│   └── REFERENCE.md
├── db-ops/
│   ├── SKILL.md
│   ├── templates.md
│   ├── exec-read.md
│   ├── exec-write.md
│   ├── reference.md
│   └── lessons-learned.md
├── frontend-backend-standards/
│   └── SKILL.md
├── frontend-structure/
│   └── SKILL.md
├── frontend-ui-advisor/
│   ├── SKILL.md
│   └── references/
│       ├── component-taste.md
│       ├── content-guidelines.md
│       ├── css-craft.md
│       ├── design-context.md
│       ├── design-styles.md
│       └── workflow.md
├── product-logic-thinker/
│   └── SKILL.md
├── qwen-model-integration/
│   └── SKILL.md
├── sql-executor/
│   └── SKILL.md
└── tech-stack-standards/
    ├── SKILL.md
    └── env-templates.md
```

## License

MIT
