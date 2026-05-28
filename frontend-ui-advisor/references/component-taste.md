# Component Taste：组件品位指南

前端页面最常见的 10 类组件——每类给出「AI slop 版 vs 真人设计师版」的对比，以及可复用的 CSS 模式。

**核心理念**：组件的品味不在于花哨，在于**克制、统一、有呼吸感**。

## 1. 按钮 Button

### ❌ AI slop 版
```css
.btn {
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  border-radius: 50px;
  padding: 12px 32px;
  box-shadow: 0 4px 15px rgba(102, 126, 234, 0.4);
  text-transform: uppercase;
  letter-spacing: 2px;
}
```
问题：渐变 + 胶囊圆角 + 大投影 + 全大写 = AI 味拉满。

### ✅ 品位版
```css
.btn-primary {
  background: var(--accent);
  color: white;
  border: none;
  border-radius: var(--radius-md);  /* 统一圆角 */
  padding: var(--space-2) var(--space-4); /* 8px 16px */
  font-weight: 500;
  font-size: 0.875rem;
  line-height: 1;
  cursor: pointer;
  transition: background 0.15s ease;
}
.btn-primary:hover {
  background: color-mix(in oklch, var(--accent) 85%, black);
}
.btn-primary:active {
  background: color-mix(in oklch, var(--accent) 75%, black);
}
.btn-primary:focus-visible {
  outline: 2px solid var(--accent);
  outline-offset: 2px;
}

/* 次要按钮——border 而非填色 */
.btn-secondary {
  background: transparent;
  color: var(--text-primary);
  border: 1px solid var(--border-default);
  /* 其余同 primary */
}
.btn-secondary:hover {
  background: var(--bg-subtle);
  border-color: var(--text-secondary);
}

/* Ghost 按钮——最小存在感 */
.btn-ghost {
  background: transparent;
  color: var(--text-secondary);
  border: none;
  /* hover 只改背景色 */
}
```

**原则**：
- 按钮层级通过**填色 → border → ghost** 递减，不通过颜色递减
- 圆角统一用 token，不要一个 `50px` 一个 `8px`
- 不用渐变做按钮（除非品牌 spec 要求）
- 大小用 padding 控制，不用固定 width/height

## 2. 卡片 Card

### ❌ AI slop 版
```css
.card {
  border-radius: 16px;
  border-left: 4px solid #3b82f6;
  padding: 24px;
  background: white;
  box-shadow: 0 10px 30px rgba(0,0,0,0.15);
}
```

### ✅ 品位版

**方案 A：Shadow 区分（适合亮底）**
```css
.card {
  background: var(--bg-base);
  border-radius: var(--radius-md);
  padding: var(--space-6);
  box-shadow: var(--shadow-sm);
  transition: box-shadow 0.2s ease;
}
.card:hover {
  box-shadow: var(--shadow-md);
}
```

**方案 B：背景色区分（适合暗底/灰底页面）**
```css
.card {
  background: var(--bg-subtle);
  border-radius: var(--radius-md);
  padding: var(--space-6);
  /* 无 shadow，用背景色差 + 圆角区分 */
}
```

**方案 C：Border 区分（适合高密度 Dashboard）**
```css
.card {
  background: var(--bg-base);
  border: 1px solid var(--border-subtle);
  border-radius: var(--radius-md);
  padding: var(--space-6);
}
```

**原则**：
- 全站卡片只用**一种**区分方式（shadow / 背景色 / border），不混用
- 不加 `border-left: 4px solid accent`——这是 AI slop 签名
- 卡片内间距统一：`var(--space-6)`
- 有图卡片图片紧贴顶部（`padding-top: 0` 或 `overflow: hidden`）

## 3. 表单 Form

### ❌ AI slop 版
```css
.input {
  border: 2px solid #e5e7eb;
  border-radius: 12px;
  padding: 16px 20px;
  font-size: 16px;
}
.input:focus {
  border-color: #3b82f6;
  box-shadow: 0 0 0 4px rgba(59, 130, 246, 0.3);
}
```
问题：border 太粗、圆角太大、focus ring 太亮太粗。

### ✅ 品位版
```css
.input {
  background: var(--bg-base);
  border: 1px solid var(--border-default);
  border-radius: var(--radius-sm);  /* 4-6px，不用 12px */
  padding: var(--space-2) var(--space-3); /* 8px 12px */
  font-size: 0.9375rem; /* 15px */
  line-height: 1.5;
  color: var(--text-primary);
  transition: border-color 0.15s ease;
}
.input::placeholder {
  color: var(--text-muted);
}
.input:hover {
  border-color: var(--text-muted);
}
.input:focus {
  border-color: var(--accent);
  outline: none;
  box-shadow: 0 0 0 2px color-mix(in oklch, var(--accent) 20%, transparent);
}

/* Label */
.label {
  display: block;
  font-size: 0.8125rem; /* 13px */
  font-weight: 500;
  color: var(--text-secondary);
  margin-bottom: var(--space-1); /* 4px */
}

/* Error 状态 */
.input[aria-invalid="true"] {
  border-color: var(--color-error);
}
.input[aria-invalid="true"]:focus {
  box-shadow: 0 0 0 2px color-mix(in oklch, var(--color-error) 20%, transparent);
}
.error-message {
  font-size: 0.8125rem;
  color: var(--color-error);
  margin-top: var(--space-1);
}
```

**原则**：
- Border 1px 不是 2px（2px 太重）
- Focus ring 用 accent 色的 20% 透明度，不用 30%+
- 圆角 4-6px，不用 12px
- Label 在 input 上方，不做 floating label（复杂且无障碍差）

## 4. 导航 Navigation

### ❌ AI slop 版
```css
.nav {
  background: linear-gradient(to right, #1a1a2e, #16213e);
  padding: 20px 40px;
  box-shadow: 0 4px 20px rgba(0,0,0,0.3);
}
.nav-link {
  color: #8892b0;
  text-transform: uppercase;
  letter-spacing: 2px;
  font-size: 14px;
}
.nav-link:hover {
  color: #64ffda; /* 霓虹绿 */
}
```

### ✅ 品位版
```css
.nav {
  background: var(--bg-base);
  border-bottom: 1px solid var(--border-subtle);
  padding: 0 var(--space-6);
  height: 56px;
  display: flex;
  align-items: center;
  position: sticky;
  top: 0;
  z-index: 10;
}
.nav-link {
  color: var(--text-secondary);
  font-size: 0.875rem;
  font-weight: 450;
  padding: var(--space-2) var(--space-3);
  border-radius: var(--radius-sm);
  transition: color 0.15s, background 0.15s;
}
.nav-link:hover {
  color: var(--text-primary);
  background: var(--bg-subtle);
}
.nav-link[aria-current="page"] {
  color: var(--text-primary);
  font-weight: 550;
}
```

**原则**：
- 导航用 `border-bottom` 分隔，不用 shadow（更干净）
- 高度固定（48-56px），用 `align-items: center` 垂直居中
- 当前页链接用 font-weight + color 区分，不用背景色/下划线
- 不用 `text-transform: uppercase`（尤其中文场景）

## 5. 表格 Table

### ✅ 品位版
```css
.table {
  width: 100%;
  border-collapse: collapse;
  font-size: 0.875rem;
}
.table th {
  text-align: left;
  font-weight: 500;
  font-size: 0.75rem;
  text-transform: uppercase;
  letter-spacing: 0.05em;
  color: var(--text-muted);
  padding: var(--space-3) var(--space-4);
  border-bottom: 1px solid var(--border-default);
}
.table td {
  padding: var(--space-3) var(--space-4);
  border-bottom: 1px solid var(--border-subtle);
  color: var(--text-primary);
}
.table tbody tr:hover {
  background: var(--bg-subtle);
}

/* 数字列右对齐 */
.table td.numeric {
  text-align: right;
  font-variant-numeric: tabular-nums;
}
```

**原则**：
- 表头用小号 + 大写 + muted 色——和数据拉开层级
- `font-variant-numeric: tabular-nums`——数字等宽对齐
- 行 hover 用极浅背景色
- 不用 zebra striping（交替色行）——用 hover 更现代

## 6. Modal / Dialog

### ✅ 品位版
```css
.overlay {
  position: fixed;
  inset: 0;
  background: oklch(0 0 0 / 0.4);
  backdrop-filter: blur(4px);
  display: grid;
  place-items: center;
  z-index: 50;
}
.modal {
  background: var(--bg-base);
  border-radius: var(--radius-lg);  /* 12-16px */
  padding: var(--space-8);
  max-width: 480px;
  width: calc(100% - var(--space-8));
  box-shadow: var(--shadow-md);
  animation: modal-enter 0.2s ease;
}
@keyframes modal-enter {
  from { opacity: 0; transform: translateY(8px) scale(0.98); }
  to { opacity: 1; transform: translateY(0) scale(1); }
}
```

**原则**：
- Overlay 用 `backdrop-filter: blur(4px)` + 半透明黑
- Modal 入场动画：微小的 translateY + scale，不超过 0.2s
- 不用 `transform: scale(0)` 或 bounce 弹跳——过度

## 7. Badge / Tag

### ❌ AI slop 版
```css
.badge {
  background: linear-gradient(135deg, #667eea, #764ba2);
  border-radius: 50px;
  padding: 4px 16px;
  color: white;
  font-size: 12px;
}
```

### ✅ 品位版
```css
.badge {
  display: inline-flex;
  align-items: center;
  font-size: 0.75rem;
  font-weight: 500;
  padding: 2px 8px;
  border-radius: var(--radius-sm);
  background: color-mix(in oklch, var(--accent) 12%, transparent);
  color: var(--accent-dark);
}
/* 状态变体 */
.badge-success {
  background: color-mix(in oklch, var(--color-success) 12%, transparent);
  color: oklch(0.40 0.15 145);
}
```

**原则**：
- 背景用 accent 的 10-15% 透明度，不用实色
- 不用胶囊圆角（`50px`），用统一的 `radius-sm`
- 不用渐变

## 8. Toast / Notification

### ✅ 品位版
```css
.toast {
  background: var(--bg-inverse);
  color: var(--text-inverse);
  border-radius: var(--radius-md);
  padding: var(--space-3) var(--space-4);
  font-size: 0.875rem;
  box-shadow: var(--shadow-md);
  animation: toast-in 0.25s ease;
}
@keyframes toast-in {
  from { opacity: 0; transform: translateY(100%); }
  to { opacity: 1; transform: translateY(0); }
}
```

## 9. 侧边栏 Sidebar

### ✅ 品位版
```css
.sidebar {
  width: 240px;
  background: var(--bg-subtle);
  border-right: 1px solid var(--border-subtle);
  padding: var(--space-4) 0;
  display: flex;
  flex-direction: column;
  overflow-y: auto;
}
.sidebar-item {
  display: flex;
  align-items: center;
  gap: var(--space-2);
  padding: var(--space-2) var(--space-4);
  font-size: 0.875rem;
  color: var(--text-secondary);
  border-radius: 0; /* 不加圆角 */
  transition: background 0.1s, color 0.1s;
}
.sidebar-item:hover {
  background: var(--bg-muted);
  color: var(--text-primary);
}
.sidebar-item[aria-current="page"] {
  background: color-mix(in oklch, var(--accent) 10%, transparent);
  color: var(--accent);
  font-weight: 500;
}
```

## 10. 空状态 Empty State

### ❌ AI slop 版
一个巨大的 SVG 插画 + "No data found" + 紫色渐变按钮。

### ✅ 品位版
```css
.empty-state {
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  padding: var(--space-16) var(--space-8);
  text-align: center;
}
.empty-state-icon {
  width: 48px;
  height: 48px;
  color: var(--text-muted);
  margin-bottom: var(--space-4);
  /* 用 Lucide/Heroicons 的线性图标，不画 SVG 插画 */
}
.empty-state-title {
  font-size: 1rem;
  font-weight: 500;
  color: var(--text-primary);
  margin-bottom: var(--space-1);
}
.empty-state-desc {
  font-size: 0.875rem;
  color: var(--text-muted);
  max-width: 320px;
  margin-bottom: var(--space-6);
}
```

**原则**：
- 不画 SVG 插画——用一个简单的线性图标
- 文案精简（标题 + 一句说明 + 可选 CTA）
- 大量留白，居中

---

## 组件品味速查表

| 组件 | 避免 | 采用 |
|------|------|------|
| Button | 渐变+胶囊圆角+大投影 | 实色+统一圆角+层级递减 |
| Card | 左border accent+过重shadow | 统一一种区分方式（shadow/背景/border） |
| Input | 2px border+12px圆角 | 1px border+4-6px圆角+微focus ring |
| Nav | 渐变背景+霓虹hover | 纯底色+border-bottom+subtle hover |
| Table | zebra striping | hover 高亮行 |
| Modal | bounce/scale(0)动画 | 微小 translateY+scale(0.98) |
| Badge | 渐变+胶囊 | accent 12%透明度+统一圆角 |
| Sidebar | 每项都圆角+icon | 无圆角+hover背景+当前项accent |
| Empty | SVG插画+渐变按钮 | 线性图标+精简文案+留白 |
