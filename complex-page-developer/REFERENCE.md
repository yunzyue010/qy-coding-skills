# 技术实现参考

## 布局方案选择

### CSS Grid vs Flexbox

| 场景 | 推荐方案 | 示例 |
|------|---------|------|
| 二维布局 (行列同时控制) | Grid | 成员卡片网格、仪表盘 |
| 一维布局 (单行或单列) | Flex | 导航栏、按钮组 |
| 重叠元素 | Grid + z-index | 头像徽章、提示气泡 |
| 自适应宽度 | Flex | 响应式列表 |

### Grid 常用模板

```scss
// 3列等宽网格
.grid-3col {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 16px;
}

// 自适应列数
.grid-auto {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(200px, 1fr));
  gap: 16px;
}

// 固定+自适应混合
.grid-mixed {
  display: grid;
  grid-template-columns: 280px 1fr; // 侧边栏固定 + 主内容自适应
  gap: 24px;
}
```

### Flex 常用模式

```scss
// 水平居中
.flex-center {
  display: flex;
  align-items: center;
  justify-content: center;
}

// 两端对齐
.flex-between {
  display: flex;
  align-items: center;
  justify-content: space-between;
}

// 垂直堆叠
.flex-column {
  display: flex;
  flex-direction: column;
  gap: 12px;
}
```

## 响应式断点

### 项目标准断点

```scss
// breakpoints.scss
$breakpoints: (
  'xs': 0,        // 超小屏 (< 576px)
  'sm': 576px,    // 小屏 (≥ 576px)
  'md': 768px,    // 中屏 (≥ 768px)
  'lg': 992px,    // 大屏 (≥ 992px)
  'xl': 1200px,   // 超大屏 (≥ 1200px)
);

// Mixin
@mixin respond-to($breakpoint) {
  @media (min-width: map-get($breakpoints, $breakpoint)) {
    @content;
  }
}

// 使用
.member-card {
  width: 100%;
  
  @include respond-to('md') {
    width: 48%;
  }
  
  @include respond-to('lg') {
    width: 32%;
  }
}
```

### 移动端优先策略

```vue
<!-- 默认移动端样式,逐步增强 -->
<template>
  <div class="layout">
    <aside class="sidebar">侧边栏</aside>
    <main class="content">主内容</main>
  </div>
</template>

<style lang="scss" scoped>
.layout {
  // 移动端: 垂直堆叠
  display: flex;
  flex-direction: column;
  
  .sidebar {
    display: none; // 移动端隐藏侧边栏
  }
  
  // 桌面端: 左右布局
  @include respond-to('lg') {
    flex-direction: row;
    
    .sidebar {
      display: block;
      width: 280px;
    }
    
    .content {
      flex: 1;
    }
  }
}
</style>
```

## 组件拆分原则

### 何时抽离组件

**应该抽离**:
- ✅ 组件可复用 (在多个页面使用)
- ✅ 组件逻辑复杂 (> 200 行)
- ✅ 组件职责单一 (符合单一职责原则)
- ✅ 组件有独立状态

**不应抽离**:
- ❌ 仅在当前页面使用一次的简单结构
- ❌ 高度耦合的子结构
- ❌ 抽离后反而降低可读性

### 组件文件结构

```vue
<!-- 标准组件模板 -->
<template>
  <div class="component-name">
    <!-- 内容 -->
  </div>
</template>

<script setup lang="ts">
// Props 定义
interface Props {
  title: string
  count?: number
}

const props = withDefaults(defineProps<Props>(), {
  count: 0
})

// Emits 定义
interface Emits {
  (e: 'update', value: string): void
  (e: 'click', item: any): void
}

const emit = defineEmits<Emits>()

// 逻辑代码
const handleClick = () => {
  emit('click', props.title)
}
</script>

<style lang="scss" scoped>
.component-name {
  // 样式
}
</style>
```

## 状态管理方案

### 何时使用 Pinia

**使用 Pinia**:
- 跨组件共享状态
- 状态需要持久化
- 多个页面依赖同一数据

**使用组件内状态**:
- 仅当前组件使用
- 临时状态 (表单输入)
- UI 状态 (展开/收起)

### Pinia Store 示例

```typescript
// stores/teamPK.ts
import { defineStore } from 'pinia'

export const useTeamPKStore = defineStore('teamPK', {
  state: () => ({
    roomInfo: null as RoomInfo | null,
    members: [] as Member[],
    loading: false,
    error: null as string | null
  }),
  
  getters: {
    isReady: (state) => state.members.every(m => m.ready),
    memberCount: (state) => state.members.length
  },
  
  actions: {
    async fetchRoomInfo(roomId: string) {
      this.loading = true
      try {
        const res = await getRoomInfo(roomId)
        this.roomInfo = res.data
      } catch (err) {
        this.error = err.message
      } finally {
        this.loading = false
      }
    }
  }
})
```

## Vant 组件适配

### 常用 Vant 组件映射

| 需求 | Vant 组件 | 说明 |
|------|----------|------|
| 列表展示 | `van-cell` / `van-list` | 列表项 / 滚动加载 |
| 按钮 | `van-button` | 支持多种尺寸和样式 |
| 表单 | `van-field` | 输入框、选择器 |
| 弹窗 | `van-popup` / `van-dialog` | 弹层 / 确认框 |
| 标签 | `van-tag` | 状态标签 |
| 头像 | `van-image` | 图片加载 |
| 导航 | `van-tabbar` / `van-tabs` | 底部导航 / 标签页 |
| 空状态 | `van-empty` | 空数据展示 |
| 加载 | `van-loading` | 加载动画 |

### 自定义主题

```scss
// styles/vant-override.scss
:root {
  // 覆盖 Vant 默认变量
  --van-primary-color: #1890ff;
  --van-danger-color: #ff4d4f;
  --van-success-color: #52c41a;
  
  // 自定义圆角
  --van-cell-border-radius: 8px;
  --van-button-border-radius: 4px;
}
```

## 常见布局模式

### 模式 1: 卡片网格

```vue
<template>
  <div class="card-grid">
    <MemberCard 
      v-for="member in members" 
      :key="member.id"
      :member="member"
    />
    <AddMemberButton v-if="canAdd" />
  </div>
</template>

<style lang="scss" scoped>
.card-grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(180px, 1fr));
  gap: 16px;
  padding: 16px;
}
</style>
```

### 模式 2: 左右布局

```vue
<template>
  <div class="layout">
    <aside class="sidebar">
      <!-- 侧边栏内容 -->
    </aside>
    <main class="main-content">
      <!-- 主内容 -->
    </main>
  </div>
</template>

<style lang="scss" scoped>
.layout {
  display: grid;
  grid-template-columns: 280px 1fr;
  min-height: 100vh;
  
  .sidebar {
    border-right: 1px solid var(--van-border-color);
    background: var(--van-background-2);
  }
}
</style>
```

### 模式 3: 头部+内容+底部

```vue
<template>
  <div class="page">
    <header class="page-header">头部</header>
    <main class="page-content">内容</main>
    <footer class="page-footer">底部</footer>
  </div>
</template>

<style lang="scss" scoped>
.page {
  display: flex;
  flex-direction: column;
  min-height: 100vh;
  
  .page-content {
    flex: 1;
    overflow-y: auto;
  }
}
</style>
```

## 性能优化

### v-for key 规范

```vue
<!-- ✅ 正确: 使用唯一 ID -->
<div v-for="item in list" :key="item.id">
  {{ item.name }}
</div>

<!-- ❌ 错误: 使用索引 -->
<div v-for="(item, index) in list" :key="index">
  {{ item.name }}
</div>
```

### 条件渲染优化

```vue
<!-- 频繁切换: 使用 v-show -->
<div v-show="isVisible">内容</div>

<!-- 初始不显示: 使用 v-if -->
<div v-if="hasData">内容</div>
```

### 异步组件懒加载

```typescript
// router/index.ts
const routes = [
  {
    path: '/team-pk',
    component: () => import('@/views/team-pk/index.vue')
  }
]
```

## 边界情况处理

### 空状态

```vue
<template>
  <div v-if="loading" class="loading">
    <van-loading type="spinner" />
  </div>
  
  <van-empty 
    v-else-if="!members.length" 
    description="暂无成员"
  >
    <van-button type="primary" @click="invite">邀请成员</van-button>
  </van-empty>
  
  <MemberList v-else :members="members" />
</template>
```

### 错误处理

```vue
<template>
  <div v-if="error" class="error">
    <van-empty 
      image="error" 
      :description="error"
    >
      <van-button @click="retry">重试</van-button>
    </van-empty>
  </div>
</template>

<script setup lang="ts">
const error = ref<string | null>(null)

const fetchData = async () => {
  error.value = null
  try {
    // 请求数据
  } catch (err: any) {
    error.value = err.message || '加载失败'
  }
}
</script>
```

## Git 提交规范

### 提交类型

- `feat`: 新功能
- `fix`: 修复 bug
- `style`: 样式调整
- `refactor`: 重构
- `perf`: 性能优化
- `chore`: 构建/工具变更

### 示例

```bash
feat(team-pk): 实现组队房间页面

- 实现 3x2 网格布局
- 添加成员卡片组件
- 实现准备/开始按钮交互
- 适配移动端响应式

Closes #123
```
