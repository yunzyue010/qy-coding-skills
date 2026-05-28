---
name: tech-stack-standards
description: 项目技术栈选型、环境变量管理、部署规范。支持多后端语言（Go/Python/Java/PHP）、多前端（Vue 3/原生小程序）、共享逻辑层（shared）、App端预留（Flutter/RN/uni-app）。当创建新项目、配置开发环境、搭建服务架构、初始化前后端项目、配置部署、发布上线时使用。
---

# 技术栈选型规范

## 〇、项目启动确认

创建新项目前，**必须先向用户确认以下选项**，确认后按对应方案初始化项目：

| 确认项 | 可选项 | 说明 |
|---|---|---|
| 后端语言 | Go / Python / Java / PHP | 决定框架、ORM、包管理、环境变量模板 |
| H5 前端 | Vue 3 | 统一使用 Vue 3 |
| 小程序 | 原生小程序 | 统一使用原生 |
| App（预留） | Flutter / React Native / uni-app / 暂不考虑 | 影响 shared 层设计 |

**执行流程：**

1. 向用户提问，确认以上选项
2. 用户确认后，按选择的后端语言和前端类型初始化项目
3. 按 [env-templates.md](env-templates.md) 创建对应环境变量文件
4. 创建 shared 目录结构（见第一章）

---

## 一、共享逻辑层（shared）规范

> **核心思想**：逻辑与 UI 分离，业务逻辑写一份，多端复用。

### 1.1 目录结构

```
project-root/
├── shared/              # 纯逻辑层（TypeScript）
│   ├── logic/           # 业务逻辑（校验、计算、状态机）
│   ├── types/           # TypeScript 类型定义
│   ├── constants/       # 常量、枚举
│   ├── api/             # API 请求定义（接口路径、参数、返回类型）
│   ├── interfaces/      # 平台能力抽象接口
│   ├── store/           # 纯 TS 状态容器（不依赖框架）
│   └── utils/           # 纯工具函数
│
├── h5/                  # H5 端（Vue 3）
├── miniprogram/         # 微信小程序（原生）
├── app/                 # App 端（预留）
└── backend/             # 后端服务
```

### 1.2 shared 层铁律

| 规则 | 说明 |
|---|---|
| **禁止引入平台 API** | 不得出现 `wx.xxx`、`document`、`window`、`this.setData` |
| **只允许纯函数** | 纯计算、纯校验、无副作用 |
| **禁止 UI 组件** | 不得引入任何 UI 库 |
| **禁止路由操作** | 路由跳转由各端自行处理 |
| **禁止平台状态管理** | 不得引入 Pinia/Vuex/MobX，使用纯 TS 状态容器 |

### 1.3 业务逻辑拆分示例

```typescript
// shared/logic/order.ts — 纯逻辑，多端复用
export function validateOrder(order: Order) {
  if (order.price <= 0) {
    return { ok: false, msg: '价格必须大于 0' }
  }
  return { ok: true }
}
```

各端调用：

```typescript
// 小程序调用
import { validateOrder } from '../../shared/logic/order'
const res = validateOrder(this.data.order)
if (!res.ok) wx.showToast({ title: res.msg })

// H5 (Vue) 调用
import { validateOrder } from '@/shared/logic/order'
const res = validateOrder(order.value)
if (!res.ok) showToast(res.msg)
```

### 1.4 平台能力抽象接口

对需要各端分别实现的平台能力，在 shared 中定义接口：

```typescript
// shared/interfaces/payment.ts
export interface PaymentService {
  pay(orderId: string, amount: number): Promise<PayResult>
}

// shared/interfaces/storage.ts
export interface StorageService {
  get(key: string): Promise<string | null>
  set(key: string, value: string): Promise<void>
  remove(key: string): Promise<void>
}

// shared/interfaces/auth.ts
export interface AuthService {
  getToken(): Promise<string | null>
  refreshToken(): Promise<string>
  logout(): Promise<void>
}
```

各端各自实现这些接口，shared 层逻辑只依赖接口，不关心具体实现。

### 1.5 状态管理规范

shared 中使用纯 TS 状态容器，不依赖任何框架：

```typescript
// shared/store/orderState.ts
export class OrderState {
  private _order: Order | null = null

  get order() { return this._order }

  setOrder(o: Order) { this._order = o }
  clearOrder() { this._order = null }
}
```

- Vue 端：用 Pinia 包裹
- 小程序端：同步到 Page data
- App 端：对接对应状态管理

---

## 二、前端技术栈

### 2.1 总览

| 端 | 框架 | UI 组件库 | 状态管理 | 备注 |
|---|---|---|---|---|
| H5 用户端 | Vue 3 | Vant | Pinia | 移动端 H5 |
| 微信小程序 | 原生小程序 | Vant Weapp | - | - |
| PC 用户端 | Vue 3 | Element Plus | Pinia | - |
| 管理后台 | Vue 3 | Element Plus | Pinia | - |
| App（预留） | Flutter / RN / uni-app | 见 App 章节 | 见 App 章节 | - |

### 2.2 Vue 3 规范（H5/PC/管理后台）

| 项目 | 规范 |
|---|---|
| 框架 | Vue 3 Composition API + `<script setup>` |
| 构建 | Vite |
| 语言 | TypeScript |
| 状态管理 | Pinia |
| UI 组件库 | H5 用 Vant，PC/管理后台用 Element Plus |
| 路由 | Vue Router 4 |
| 请求 | Axios |
| 移动端适配 | H5 项目使用 rem 或 vw 方案 |

> **Vant 按需引入**：Vant 4 在 Vue 3 中需安装 `unplugin-vue-components` + `@vant/auto-import-resolver` 才能实现按需引入，否则组件会找不到。Element Plus 同理，需 `unplugin-vue-components` + `unplugin-auto-import`。

### 2.3 原生小程序规范

| 项目 | 规范 |
|---|---|
| 框架 | 微信原生小程序 |
| UI 组件库 | Vant Weapp |
| 请求 | 封装 `wx.request` |
| 状态 | Page data + shared 状态容器 |
| 样式 | WXSS，使用 rpx 单位 |

---

## 三、后端技术栈

> 根据用户确认的后端语言，选择对应方案。

### 3.1 Go 后端（默认推荐）

| 类别 | 技术选型 | 版本要求 | 备注 |
|---|---|---|---|
| Web 框架 | Gin | ≥1.9 | RESTful API |
| 数据库 | MySQL | 8.0+ | 字符集 utf8mb4 |
| 缓存 | Redis | ≥6.0 | - |
| ORM | GORM | - | - |
| 包管理 | Go Modules | - | `go mod tidy` |
| JWT | golang-jwt | ≥v5 | - |

> **注意**：Go 编译不允许未使用的 import，写入口文件时确保每个 import 都有被引用，否则编译直接报错。

项目结构：

```
backend/
├── cmd/server/        # 入口
├── internal/
│   ├── handler/       # 路由处理
│   ├── service/       # 业务逻辑
│   ├── repository/    # 数据访问
│   ├── model/         # 数据模型
│   ├── middleware/     # 中间件
│   └── router/        # 路由注册
├── pkg/               # 公共包
├── migrations/        # 数据库迁移
└── .env / .env.production
```

### 3.2 Python 后端

| 类别 | 技术选型 | 版本要求 | 备注 |
|---|---|---|---|
| Web 框架 | FastAPI | ≥0.100 | 异步，自动生成文档 |
| 数据库 | MySQL | 8.0+ | 字符集 utf8mb4 |
| 缓存 | Redis | ≥6.0 | - |
| ORM | SQLAlchemy 2.0 | ≥2.0 | 异步模式 |
| 包管理 | Poetry 或 uv | - | 统一用 `requirements.txt` 导出 |
| JWT | PyJWT | ≥2.8 | - |
| 运行时 | Python | ≥3.11 | - |

> **注意**：`redis` 包（≥4.2）已内置异步支持，**不要**单独安装 `aioredis`，否则会安装过时版本导致冲突。

项目结构：

```
backend/
├── app/
│   ├── main.py            # 入口
│   ├── api/               # 路由处理
│   ├── services/          # 业务逻辑
│   ├── repositories/      # 数据访问
│   ├── models/            # 数据模型
│   ├── middleware/         # 中间件
│   └── core/              # 配置、安全、依赖注入
├── migrations/            # Alembic 迁移
├── pyproject.toml
└── .env / .env.production
```

### 3.3 Java 后端

| 类别 | 技术选型 | 版本要求 | 备注 |
|---|---|---|---|
| Web 框架 | Spring Boot | ≥3.2 | RESTful API |
| 数据库 | MySQL | 8.0+ | 字符集 utf8mb4 |
| 缓存 | Redis | ≥6.0 | Spring Data Redis |
| ORM | MyBatis-Plus 或 JPA | - | 推荐 MyBatis-Plus |
| 包管理 | Maven 或 Gradle | - | 统一用 Maven |
| JWT | jjwt | ≥0.12 | - |
| 运行时 | JDK | ≥17 | LTS 版本 |

项目结构：

```
backend/
├── src/main/java/com/xxx/
│   ├── controller/        # 路由处理
│   ├── service/           # 业务逻辑
│   ├── repository/        # 数据访问
│   ├── model/             # 数据模型（entity + dto）
│   ├── config/            # 配置类
│   ├── middleware/         # 拦截器/过滤器
│   └── common/            # 通用工具
├── src/main/resources/
│   ├── application.yml
│   └── application-prod.yml
├── migrations/
└── pom.xml
```

### 3.4 PHP 后端

| 类别 | 技术选型 | 版本要求 | 备注 |
|---|---|---|---|
| Web 框架 | Laravel | ≥11 | RESTful API |
| 数据库 | MySQL | 8.0+ | 字符集 utf8mb4 |
| 缓存 | Redis | ≥6.0 | Laravel 内置支持 |
| ORM | Eloquent | 内置 | - |
| 包管理 | Composer | ≥2.0 | - |
| JWT | tymon/jwt-auth | ≥1.0 | - |
| 运行时 | PHP | ≥8.2 | - |

项目结构：

```
backend/
├── app/
│   ├── Http/Controllers/  # 路由处理
│   ├── Services/          # 业务逻辑
│   ├── Repositories/      # 数据访问
│   ├── Models/            # 数据模型
│   └── Middleware/         # 中间件
├── database/migrations/   # 数据库迁移
├── routes/api.php
├── composer.json
└── .env / .env.production
```

---

## 四、环境变量管理

- **前后端**：提供 `.env` 和 `.env.production` 进行环境变量管理
- **小程序**：提供 `env.js`，手动切换开发和生产环境
- **各后端语言的环境变量模板**：见 [env-templates.md](env-templates.md)

---

## 五、构建约束

### 5.1 前端构建约束

| 约束项 | 规范 | 备注 |
|---|---|---|
| 包管理器 | **npm** | 禁止使用 pnpm / yarn |
| lock 文件 | `package-lock.json` | 必须提交到仓库 |
| 安装命令 | `npm install` | CI/CD 与本地统一 |
| 脚本执行 | `npm run <script>` | - |

### 5.2 后端构建约束

| 语言 | 包管理 | 构建命令 | 备注 |
|---|---|---|---|
| Go | Go Modules | `go build` | 交叉编译支持 |
| Python | Poetry / pip | `pip install -r requirements.txt` | 虚拟环境隔离 |
| Java | Maven | `mvn clean package` | JDK ≥17 |
| PHP | Composer | `composer install --no-dev` | 生产环境去掉 dev 依赖 |

> **PowerShell 目录创建**：PowerShell 的 `mkdir` 不支持嵌套路径（如 `mkdir a\b\c` 只会创建 `a`），需用 `New-Item -ItemType Directory -Force -Path` 或逐个创建。

---

## 六、部署规范

| 端 | 部署方式 | 备注 |
|---|---|---|
| 前端（H5/PC/管理后台） | 阿里云 OSS + CDN | 静态资源托管 |
| 后端（Go） | 阿里云函数计算 | Serverless，冷启动快（~50ms） |
| 后端（Python） | 阿里云函数计算 或 Docker | FastAPI 用 Uvicorn，冷启动较快（~200ms） |
| 后端（Java） | 阿里云函数计算（需开预留实例）或 ECS/Docker | JVM 冷启动慢（1-3s），必须开预留实例消除延迟；高频场景推荐 ECS/Docker |
| 后端（PHP） | 阿里云函数计算（精简配置）或 ECS + Nginx | Laravel 框架重，需 Session/Cache 全走 Redis；高频场景推荐 ECS + Nginx |
| 微信小程序 | 微信平台审核发布 | - |
| App（预留） | 各应用商店 | - |

---

## 七、App 端预留架构指南

> 当前不开发 App，但 shared 层设计要保证未来 App 能无缝接入。

### 7.1 三种 App 方案对比

| 方案 | shared 复用度 | UI 重写 | 适用场景 |
|---|---|---|---|
| Flutter | 逻辑翻译成 Dart | Dart 重写 | 性能要求高，团队有 Dart 经验 |
| React Native | JS/TS 几乎 100% 复用 | JSX 重写 | 前端团队为主，快速上线 |
| uni-app | shared 复用 + 部分 UI 复用 | Vue 语法 | 人少、多端快速覆盖 |

### 7.2 App 端选型建议

| 条件 | 推荐方案 |
|---|---|
| 团队以 Vue 为主 | uni-app |
| 团队以 React 为主 | React Native |
| 追求极致性能 | Flutter |
| 人手有限，多端覆盖 | uni-app |

### 7.3 预留规范（现在就做）

1. **shared 严格平台无关**：禁止 `if (wx)` / `if (window)` 等平台判断
2. **所有业务概念用 TypeScript interface 定义**：App 端直接照类型写
3. **平台能力用接口抽象**：支付、存储、推送等，App 端只需实现接口
4. **API 层统一**：App 端连接口文档都不用重新对

---

## 八、多端复用收益总结

| 层级 | 复用率 | 说明 |
|---|---|---|
| 业务逻辑（shared） | 100% | 校验、计算、状态机 |
| API 定义（shared） | 100% | 接口路径、参数、返回类型 |
| 类型定义（shared） | 100% | 所有业务实体的 TS 接口 |
| 常量/枚举（shared） | 100% | 业务规则、配置常量 |
| UI 层 | 0% | 各端独立实现 |
| 平台能力 | 0% | 各端实现 shared 定义的接口 |
