---
name: frontend-structure
description: 前端页面文件夹与组件组织规范。在创建新前端页面、新增业务模块、重构页面结构时使用。指导何时创建文件夹、何时抽离组件、如何组织代码结构，保持项目整洁可维护。触发词：新建页面、新增模块、页面结构、文件夹组织、组件拆分、代码太大、抽离组件。
---

# 前端页面文件夹与组件组织规范

## 核心原则

从程序员友好角度出发，平衡"过度设计"和"混乱堆砌"，让项目结构清晰、可维护、易扩展。

---

## 一、文件夹创建决策规则

### 1.1 必须创建文件夹的场景

| 场景 | 说明 | 示例 |
|------|------|------|
| 模块含 ≥2 个关联页面 | 同一业务模块有多个页面 | 订单管理有列表页+详情页+编辑页 |
| 单页面预估 >500 行 | 页面逻辑复杂，含表格+表单+弹窗 | 数据导入、复杂表单 |
| 页面含可复用子模块 | 多个区域有独立功能 | 首页含多个统计卡片/图表 |
| 同一实体有 CRUD 多视图 | 列表/详情/编辑/创建分开 | 用户管理：列表+详情+编辑 |

### 1.2 不需要创建文件夹的场景

| 场景 | 说明 |
|------|------|
| 模块仅 1 个简单页面 | 如 login.vue、dashboard.vue（简单版），使用 camelCase |
| 纯配置/设置页 | 如单一的 categories.vue、tags.vue，使用 camelCase |
| 页面 <300 行且无子组件 | 简单 CRUD 表格页 |

### 1.3 文件夹命名与结构

```
views/
├── order/                       # 订单管理模块（多页面）
│   ├── OrderList.vue            # 列表页
│   ├── OrderDetail.vue          # 详情页
│   ├── OrderEdit.vue            # 编辑页
│   └── components/              # 模块私有组件
│       ├── OrderForm.vue        # 表单（编辑/创建共用）
│       ├── OrderFilter.vue      # 筛选栏
│       └── OrderTimeline.vue    # 订单时间线
├── user/                        # 用户管理模块
│   ├── UserList.vue
│   ├── UserDetail.vue
│   └── components/
│       └── UserSearchBar.vue
├── login.vue                      # 单页面模块，camelCase，不需要文件夹
└── dashboard.vue                  # 简单首页，camelCase，不需要文件夹
```

**命名规则：**
- 文件夹名：**kebab-case**（如 `order-management`）或**与主页面同名**（如 `order/`）
- **文件夹内的页面/组件**：使用 **PascalCase**（如 `QuestionList.vue`、`QuestionForm.vue`）
- **views/ 下的单页面文件**（不在文件夹内）：使用 **camelCase**（如 `login.vue`、`dashboard.vue`、`userProfile.vue`）
- **components/ 下的单文件组件**（不在文件夹内）：使用 **PascalCase**（如 `RichTextInput.vue`），因为组件在模板中以大写形式引用
- 模块私有组件放在模块文件夹内的 `components/` 子目录
- 入口页面用 `index.vue` 或 `模块名List.vue`

---

## 二、组件抽离规则

### 2.1 公共组件（跨页面复用）

放在 `src/components/` 下，按功能分类：

```
src/components/
├── common/                      # 通用 UI 组件
│   ├── SearchBar.vue            # 通用搜索栏
│   ├── ConfirmDialog.vue        # 确认弹窗
│   ├── ImageUploader.vue        # 图片上传
│   └── Pagination.vue           # 分页（如封装了项目逻辑）
├── business/                    # 业务通用组件
│   ├── EntityCard.vue           # 实体卡片（多处展示）
│   ├── UserAvatar.vue           # 用户头像
│   └── StatusTag.vue            # 状态标签
└── RichTextInput.vue            # 富文本编辑器（如有）
```

**抽离时机：**
- 相同 UI 结构在 **≥2 个不同模块** 中出现
- 带有独立业务逻辑的可复用单元（如实体卡片、用户选择器）

### 2.2 模块私有组件（仅模块内复用）

放在模块文件夹的 `components/` 子目录，不放到公共目录。

### 2.3 判断组件放哪里的决策流程

```
这个组件会在其他模块中使用吗？
├── 是 → 放 src/components/business/ 或 src/components/common/
│   ├── 纯 UI、无业务逻辑 → common/
│   └── 含业务逻辑 → business/
└── 否 → 放当前模块的 components/ 子目录
```

---

## 三、大文件拆分策略

### 3.1 何时拆分

| 信号 | 阈值 |
|------|------|
| 文件行数 | >500 行（Vue SFC） |
| 功能区块 | 含 ≥3 个独立功能区（如筛选+表格+弹窗+表单） |
| template 部分 | >200 行 |
| script 部分 | >300 行 |

### 3.2 拆分方式

**方式 A：按功能区块拆组件（推荐）**

```vue
<!-- DataImport.vue - 主页面只做编排 -->
<template>
  <div class="data-import">
    <ImportStepOne v-model="step1Data" @next="currentStep = 2" />
    <ImportStepTwo v-if="currentStep >= 2" v-model="step2Data" @next="currentStep = 3" />
    <ImportPreview v-if="currentStep >= 3" :data="previewData" @confirm="handleImport" />
  </div>
</template>
```

**方式 B：抽离 composables（逻辑复用）**

```
order/
├── OrderList.vue
├── components/
│   ├── OrderFilter.vue
│   └── OrderTable.vue
└── composables/
    ├── useOrderList.ts          # 列表查询、分页、筛选逻辑
    └── useOrderExport.ts        # 导出逻辑
```

**方式 C：抽离 constants/types**

```
order/
├── OrderEdit.vue
├── components/
│   └── OrderForm.vue
├── constants.ts                 # 选项枚举、表单校验规则
└── types.ts                     # 模块专用类型定义
```

### 3.3 拆分优先级

1. **先拆 template**：把大块 UI 区域拆成子组件
2. **再拆 script 逻辑**：用 composables 抽离复杂逻辑
3. **最后拆常量/类型**：把枚举、配置、类型定义独立出去

---

## 四、新建页面时的执行流程

当需要创建新前端页面时，按以下步骤决策：

### Step 1：评估模块规模

问自己：
- 这个模块有几个页面？（1个 → 可能不需要文件夹；≥2个 → 创建文件夹）
- 这个页面大概多复杂？（简单表格 <300行 → 单文件；复杂页面 >500行 → 文件夹+组件拆分）
- 以后会扩展吗？（大概率扩展 → 提前建文件夹）

### Step 2：确定结构

```
预估 1 个简单页面 → 直接创建 views/xxxPage.vue（camelCase）
预估 1 个复杂页面 → 创建 views/xxx/ 文件夹 + 子组件（PascalCase）
预估多个页面     → 创建 views/xxx/ 文件夹 + 各页面（PascalCase） + components/
```

### Step 3：识别公共组件

- 浏览现有 `src/components/`，检查是否有可复用组件
- 新页面中如果有通用 UI 模式（搜索栏、弹窗、上传），考虑抽离
- 如果新组件可被其他模块复用，放入公共目录

### Step 4：编写代码

- 主页面文件负责**路由编排和状态协调**
- 子组件负责**具体功能区块**
- composable 负责**复杂业务逻辑**
- 保持每个文件 <500 行

---

## 五、重构信号

遇到以下情况时，应主动建议重构：

| 信号 | 建议操作 |
|------|----------|
| 单文件 >800 行 | 必须拆分 |
| 单文件 >500 行 | 建议拆分 |
| 同一段 UI 在多处复制粘贴 | 抽离公共组件 |
| views/ 下文件 >20 个且无文件夹 | 按模块分组建文件夹 |
| 一个页面有多个不相关功能 | 按功能拆子组件 |
| 同事问"这个文件在哪"需要解释 | 结构不清晰，需要重组 |

---

## 六、通用参考结构示例

以下为一个典型管理后台的目标结构示意：

```
src/views/
├── order/                             # 多页面模块（列表+详情+编辑）
│   ├── OrderList.vue                  # PascalCase
│   ├── OrderDetail.vue
│   ├── OrderEdit.vue
│   ├── components/                    # 模块私有组件
│   │   ├── OrderFilter.vue
│   │   ├── OrderTable.vue
│   │   └── OrderStatusTag.vue
│   └── composables/
│       └── useOrderList.ts
├── product/                           # 多页面模块
│   ├── ProductList.vue
│   ├── ProductEdit.vue
│   └── components/
│       ├── ProductForm.vue
│       └── ProductImageUpload.vue
├── settings/                          # 简单模块，几个配置页
│   ├── BasicSettings.vue
│   └── NotificationSettings.vue
├── login.vue                          # 单页面，camelCase
└── dashboard.vue                      # 单页面，camelCase

src/components/
├── common/                            # 通用 UI 组件
│   ├── SearchBar.vue
│   ├── ConfirmDialog.vue
│   └── ImageUploader.vue
└── business/                          # 业务通用组件
    ├── UserSelector.vue
    └── StatusBadge.vue
```

**关键特征：**
- 多页面模块（order/、product/）用文件夹组织，内部页面 PascalCase
- 单页面（login.vue、dashboard.vue）直接放 views/ 下，camelCase
- 模块私有组件放模块内 components/，公共组件放 src/components/

---

## 七、注意事项

1. **不要过度设计**：1个简单页面不要强行建文件夹
2. **渐进式组织**：开始不确定时可以先单文件，代码膨胀后再拆
3. **保持一致**：同一项目中，文件夹命名风格要统一
4. **路由同步**：移动文件后必须同步更新路由配置
5. **import 路径**：使用 `@/` 别名，避免相对路径过深（`../../../`）
6. **先查后建**：创建组件前先检查是否已有类似组件可复用
