---
name: frontend-backend-standards
description: 前后端开发统一规范（框架无关、语言无关）。命名规范、API接口设计、响应格式、字段命名、错误码、批量操作、文件上传、空值处理。开发新接口、新页面、新组件，或前后端联调时自动应用。
---

# 前后端开发统一规范

> 本规范与前端框架、后端语言无关，所有项目统一执行。

## 一、命名规范

### 1.1 前端命名

| 场景 | 规范 | 示例 |
|---|---|---|
| 变量 / 函数 | camelCase | `userId`, `getUserInfo()` |
| 类 / 接口 / 类型 | PascalCase | `UserInfo`, `OrderItem` |
| 常量 | UPPER_SNAKE_CASE | `MAX_PAGE_SIZE`, `API_BASE_URL` |
| 普通文件 | kebab-case | `user-list.ts`, `order-detail.ts` |
| 组件文件 | PascalCase | `UserCard.vue`, `OrderList.tsx` |
| 目录 | kebab-case | `user-management/`, `order-center/` |

> 前端内部逻辑可用 camelCase，**与后端交互的字段统一 snake_case**。

### 1.2 API 路径命名

| 场景 | 规范 | 示例 |
|---|---|---|
| 路径 | kebab-case | `/user/login`, `/assessment/submit-score` |
| RESTful 资源 | 复数名词 | `/api/v1/users`, `/api/v1/orders` |
| URL 查询参数 | snake_case | `?grade_id=1&subject_id=2` |

### 1.3 后端 / 数据层命名

| 场景 | 规范 | 示例 |
|---|---|---|
| 数据库表名 | snake_case | `vip_records`, `order_items` |
| 数据库字段 | snake_case | `user_name`, `created_at` |
| API 请求参数 | snake_case | `user_name`, `page_size` |
| API 响应字段 | snake_case | `user_name`, `created_at` |
| 后端结构体/类字段 | 各语言惯例，**JSON 标签必须 snake_case** | Go: `UserName` + `json:"user_name"` |

> 禁止在同一文件中混用不同命名风格（如同时出现 `paperId` 和 `paper_id`）。

### 1.4 布尔字段命名

布尔字段统一使用 **`is_` / `has_` / `can_`** 前缀，值为 `true` / `false`（禁止用 `0/1`、`"yes"/"no"`）：

| 前缀 | 语义 | 示例 |
|---|---|---|
| `is_` | 状态/属性 | `is_active`, `is_deleted`, `is_required` |
| `has_` | 拥有/包含 | `has_coupon`, `has_permission` |
| `can_` | 能力/许可 | `can_edit`, `can_delete`, `can_export` |

> **禁止**：`active`、`enabled`、`deleted` 等无前缀写法。

### 1.5 枚举 / 状态字段

- 状态字段统一命名为 `status`，值为 **int 类型**，并在后端维护常量映射表
- 前端 TS 中同步定义枚举，**禁止硬编码魔法数字**

```typescript
// ✅ 正确：前端维护映射
enum OrderStatus {
  PENDING   = 0,
  PAID      = 1,
  SHIPPED   = 2,
  CANCELLED = 3,
}

// ❌ 错误：直接硬编码
if (order.status === 1) { ... }
```

---

## 二、API 响应格式（强制）

### 2.1 统一响应结构

所有后端 API 接口必须返回以下 JSON 结构：

```json
{
  "code": 200,
  "message": "success",
  "data": {}
}
```

| 字段 | 类型 | 说明 |
|---|---|---|
| `code` | int | 业务状态码，200 = 成功，非 200 = 错误 |
| `message` | string | 提示信息 |
| `data` | any | 响应数据，失败时可为 `null` |

**错误响应示例：**

```json
{
  "code": 40001,
  "message": "用户名或密码错误",
  "data": null
}
```

### 2.2 分页响应格式

分页接口统一使用 `list` 字段（禁止用 `items` / `records`）：

```json
{
  "code": 200,
  "message": "success",
  "data": {
    "list": [],
    "total": 100,
    "page": 1,
    "page_size": 20
  }
}
```

| 字段 | 类型 | 说明 |
|---|---|---|
| `list` | array | 数据列表 |
| `total` | int | 总条数 |
| `page` | int | 当前页码 |
| `page_size` | int | 每页条数 |

**分页请求参数**：`{ "page": 1, "page_size": 20, ...filters }`

### 2.3 数据访问路径

| 场景 | 路径 |
|---|---|
| 分页列表 | `res.data.data.list` |
| 分页总数 | `res.data.data.total` |
| 全量/单对象 | `res.data.data` |
| 字段访问 | `row.created_at`, `row.user_name` |

### 2.4 其他约定

- **时间格式**：`YYYY-MM-DD HH:mm:ss`
- **时间字段名**：`created_at` / `updated_at` / `deleted_at`
- **全量集合 / 单个对象**：`data` 直接为数组或对象

### 2.5 错误码规范（推荐）

**基础段位**（所有项目统一）：

| 段位 | 含义 | 示例 |
|---|---|---|
| `200` | 成功 | — |
| `40001–40099` | 通用参数错误 | `40001` 参数缺失，`40002` 格式错误 |
| `40101–40199` | 认证/授权错误 | `40101` token 过期，`40102` 无权限 |
| `50001–50099` | 服务端内部错误 | `50001` 数据库异常，`50002` 第三方服务失败 |

**业务错误码按模块分段**（项目内约定）：

从 `40200` 起，每个业务模块分配一个连续段位（每段 100 个），在项目内维护错误码表：

| 段位 | 模块 | 示例 |
|---|---|---|
| `40200–40299` | 用户模块 | `40200` 用户不存在 |
| `40300–40399` | 订单模块 | `40300` 订单已取消 |
| `40400–40499` | 支付模块 | `40400` 余额不足 |
| ... | 按需扩展 | — |

> - 新模块开发时，先查项目错误码表，**禁止复用已占用段位**
> - 通用错误（参数/认证/服务端）用基础段位，业务错误用模块段位
> - `message` 必须给出**用户可读的中文提示**，禁止直接暴露技术细节

### 2.6 批量操作接口

批量删除 / 批量更新统一使用 `ids` 字段：

```json
// 请求
{ "ids": [1, 2, 3] }

// 响应
{ "code": 200, "message": "success", "data": { "success_count": 3 } }
```

| 字段 | 类型 | 说明 |
|---|---|---|
| `ids` | int[] | 待操作记录 ID 列表 |
| `success_count` | int | 成功处理条数（响应） |

> 批量接口必须做 **长度上限校验**（建议 `len(ids) <= 100`）。

### 2.7 文件上传接口

- 使用 `multipart/form-data`，文件字段统一命名为 **`file`**
- 多文件字段命名为 **`files`**
- 响应统一返回文件 URL 及元信息：

```json
{
  "code": 200,
  "message": "success",
  "data": {
    "file_url": "https://oss.example.com/xxx.png",
    "file_name": "avatar.png",
    "file_size": 102400
  }
}
```

### 2.8 排序参数

分页接口支持排序时，统一使用以下参数：

| 参数 | 类型 | 说明 | 示例 |
|---|---|---|---|
| `sort_by` | string | 排序字段（snake_case） | `"created_at"` |
| `sort_order` | string | `asc` 或 `desc`，默认 `desc` | `"desc"` |

```json
{ "page": 1, "page_size": 20, "sort_by": "created_at", "sort_order": "desc" }
```

### 2.9 空值处理约定

| 数据类型 | 无数据时返回 | 说明 |
|---|---|---|
| 字符串 | `""`（空字符串） | 禁止返回 `null` 替代空字符串 |
| 数字 | `0` | 禁止返回 `null` 替代 0 |
| 数组 | `[]` | 禁止返回 `null` 替代空数组 |
| 对象 | `null` | 单对象不存在时返回 `null` |
| 时间 | `null` | 时间未设置时返回 `null` |

> 前端渲染时只需对 `null` 做兜底，无需判断字段是否存在。

---

## 三、字段命名一致性（强制）

前后端字段名必须严格一致，统一使用 **snake_case**：

| 层级 | 示例 |
|---|---|
| 数据库字段 | `user_name`, `created_at` |
| API 请求参数 | `user_name`, `page_size` |
| API 响应字段 | `user_name`, `created_at` |
| 前端 TS 接口定义 | `user_name`, `page_size` |
| 后端 JSON 标签 | `json:"user_name"` |

> **禁止**：后端返回 `userName`，前端用 `user_name`，造成不一致。

前端 TS 接口定义示例：

```typescript
// ✅ 正确：与后端 JSON 一致
interface UserInfo {
  user_name: string
  phone_number: string
  created_at: string
}

// ❌ 错误：前端自行转成 camelCase
interface UserInfo {
  userName: string
  phoneNumber: string
  createdAt: string
}
```

---

## 四、开发流程

**后端**：定义 DB 模型（snake_case 字段）→ 定义响应结构体（snake_case JSON 标签）→ 实现逻辑 → 统一格式返回 → 写接口文档

**前端**：定义 TS 接口（snake_case 字段）→ 写 API 函数 → 调用 → 取数据 → 模板用 snake_case 访问字段

**联调**：前后端字段名必须完全一致（均为 snake_case），响应格式必须符合规范
