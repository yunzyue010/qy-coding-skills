# CSS Craft：高品位 CSS 模式速查

高级 CSS 特性是"品味税"——用了就和 AI 默认产出拉开差距。这不是炫技，是让页面看起来像**真人设计师写的**。

## 色彩系统

### oklch——现代色彩的标准答案

```css
:root {
  /* oklch(亮度 色度 色相) */
  --accent: oklch(0.65 0.18 25);          /* 赤土橙 */
  --accent-light: oklch(0.85 0.08 25);    /* 同色系浅 */
  --accent-dark: oklch(0.45 0.20 25);     /* 同色系深 */
  --accent-subtle: oklch(0.95 0.03 25);   /* 极浅背景 */
  
  /* oklch 的优势：调亮度不漂移色相 */
  /* hsl 做不到这点——hsl 调 lightness 色相会偏 */
}
```

### color-mix——优雅的 hover/pressed 态

```css
.btn-primary {
  background: var(--accent);
}
.btn-primary:hover {
  /* 比 darken/lighten 更可控 */
  background: color-mix(in oklch, var(--accent) 85%, black);
}
.btn-primary:active {
  background: color-mix(in oklch, var(--accent) 75%, black);
}

/* 半透明变体 */
.badge {
  background: color-mix(in oklch, var(--accent) 15%, transparent);
  color: var(--accent-dark);
}
```

### 语义化色彩层级

```css
:root {
  /* 背景层级（从最深到最浅的"纸张"） */
  --bg-base: oklch(0.98 0.005 90);      /* 页面底色 */
  --bg-subtle: oklch(0.96 0.008 85);    /* 区块底色 */
  --bg-muted: oklch(0.93 0.01 80);      /* 更强的区分 */
  --bg-inverse: oklch(0.15 0.01 0);     /* 深底（footer / hero） */
  
  /* 文字层级 */
  --text-primary: oklch(0.15 0.01 0);   /* 主要文字 */
  --text-secondary: oklch(0.45 0.01 0); /* 次要文字 */
  --text-muted: oklch(0.60 0.005 0);    /* 辅助文字 */
  --text-inverse: oklch(0.95 0.005 0);  /* 深底上的白字 */
  
  /* 边界 */
  --border-default: oklch(0.88 0.005 80);
  --border-subtle: oklch(0.93 0.003 80);
  
  /* 状态色（保持一致的亮度/色度） */
  --color-success: oklch(0.65 0.20 145);
  --color-warning: oklch(0.75 0.15 85);
  --color-error: oklch(0.60 0.22 25);
  --color-info: oklch(0.65 0.15 245);
}
```

## 排版品味

### text-wrap——让标题不再尴尬换行

```css
/* 标题：balance 让两行字数接近 */
h1, h2, h3 { text-wrap: balance; }

/* 正文：pretty 避免孤儿寡妇行 */
p { text-wrap: pretty; }

/* 中文排版加强 */
body {
  text-spacing-trim: space-all;      /* 标点挤压 */
  hanging-punctuation: first;         /* 行首标点悬挂 */
}
```

### 字体加载策略

```css
/* 避免 FOIT（Flash of Invisible Text）*/
@font-face {
  font-family: 'Instrument Serif';
  src: url('/fonts/InstrumentSerif-Regular.woff2') format('woff2');
  font-display: swap; /* 先显示 fallback，字体加载后替换 */
}

/* 字体栈要有好的 fallback */
--font-display: 'Instrument Serif', 'Georgia', 'Noto Serif SC', serif;
--font-body: 'Geist Sans', system-ui, -apple-system, sans-serif;
--font-mono: 'JetBrains Mono', 'Fira Code', 'Cascadia Code', monospace;
```

### 中文专属排版

```css
/* 中文行高需要更大 */
:lang(zh) { line-height: 1.75; }

/* 中文正文不要用衬线做 body——屏幕阅读累 */
/* 衬线只做 display（标题/引语） */

/* 段落间距用 margin，不用空行 */
p + p { margin-top: 1.25em; }

/* 引号用「」不用 "" */
```

## 布局进阶

### CSS Grid named areas——可读性爆表

```css
.page-layout {
  display: grid;
  grid-template-areas:
    "header header"
    "sidebar main"
    "footer footer";
  grid-template-columns: 240px 1fr;
  grid-template-rows: auto 1fr auto;
  min-height: 100dvh;
}
.header { grid-area: header; }
.sidebar { grid-area: sidebar; }
.main { grid-area: main; }
.footer { grid-area: footer; }
```

### Subgrid——卡片内容对齐

```css
.card-grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(280px, 1fr));
  gap: 24px;
}
.card {
  display: grid;
  grid-template-rows: subgrid;
  grid-row: span 3; /* title + content + footer 三行对齐 */
}
```

### Container queries——组件级响应式

```css
/* 比 media query 更精确——组件响应自己的容器，不是 viewport */
.card-container { container-type: inline-size; }

@container (min-width: 400px) {
  .card { flex-direction: row; }
}
@container (max-width: 399px) {
  .card { flex-direction: column; }
}
```

### 动态 viewport 单位

```css
/* 移动端 100vh 会被地址栏影响——用 dvh */
.hero { min-height: 100dvh; }

/* svh = 小视口（地址栏展开），lvh = 大视口（地址栏收起） */
```

## 交互品味

### :has() 条件样式

```css
/* 有图片的卡片——去掉顶部 padding */
.card:has(img) { padding-top: 0; }

/* 有 error 的表单组——高亮 */
.form-group:has(.input:invalid) { border-color: var(--color-error); }

/* 空列表——显示 placeholder */
.list:not(:has(li)) { display: grid; place-items: center; }
.list:not(:has(li))::after { content: '暂无数据'; color: var(--text-muted); }
```

### 优雅的 focus 样式

```css
/* 键盘 focus 才显示 ring，鼠标不显示 */
:focus-visible {
  outline: 2px solid var(--accent);
  outline-offset: 2px;
}
:focus:not(:focus-visible) {
  outline: none;
}
```

### Scroll-driven animations（无 JS）

```css
/* 进入视口时渐现 */
@keyframes fade-in {
  from { opacity: 0; transform: translateY(20px); }
  to { opacity: 1; transform: translateY(0); }
}
.section {
  animation: fade-in linear both;
  animation-timeline: view();
  animation-range: entry 0% entry 30%;
}
```

### 有克制的 transition

```css
/* 全局默认——只做颜色和 opacity 的过渡 */
* {
  transition: color 0.15s ease, background-color 0.15s ease, 
              border-color 0.15s ease, opacity 0.15s ease;
}

/* 不要 transition: all——会导致布局属性也动画，卡顿 */
```

## 视觉效果

### 有品味的 shadow

```css
:root {
  /* 两级就够——不要每个组件一种 shadow */
  --shadow-sm: 0 1px 2px oklch(0 0 0 / 0.04), 0 1px 3px oklch(0 0 0 / 0.06);
  --shadow-md: 0 4px 6px oklch(0 0 0 / 0.04), 0 12px 24px oklch(0 0 0 / 0.08);
  
  /* 彩色 shadow（用于 accent 按钮，克制使用） */
  --shadow-accent: 0 4px 14px color-mix(in oklch, var(--accent) 30%, transparent);
}
```

### Glassmorphism（克制使用）

```css
/* 只在确实需要透出底层内容时用——不是装饰 */
.glass-panel {
  backdrop-filter: blur(16px) saturate(150%);
  background: color-mix(in oklch, white 70%, transparent);
  border: 1px solid color-mix(in oklch, white 50%, transparent);
}
```

### 有质感的滚动条

```css
/* 全局——让滚动条不那么突兀 */
* {
  scrollbar-width: thin;
  scrollbar-color: oklch(0.70 0 0) transparent;
}
/* Webkit */
::-webkit-scrollbar { width: 6px; }
::-webkit-scrollbar-thumb { 
  background: oklch(0.70 0 0); 
  border-radius: 3px; 
}
```

## 间距系统

### 4 的倍数 spacing scale

```css
:root {
  --space-1: 4px;   /* 紧凑内部间距 */
  --space-2: 8px;   /* 标准内部间距 */
  --space-3: 12px;  /* 舒适内部间距 */
  --space-4: 16px;  /* 标准组件间距 */
  --space-6: 24px;  /* 组件组间距 */
  --space-8: 32px;  /* Section 内间距 */
  --space-12: 48px; /* Section 间距 */
  --space-16: 64px; /* 大 Section 间距 */
  --space-24: 96px; /* 页面级留白 */
  --space-32: 128px;/* Hero 级留白 */
}
```

### 间距原则

1. **组件内部**用小间距（4-16px）
2. **组件之间**用中间距（16-32px）
3. **Section 之间**用大间距（48-128px）
4. **永远不要用奇数** px 或不在 scale 里的值
5. 间距越大 = 越重要 / 越需要呼吸

## 响应式策略

### 断点建议

```css
/* 移动优先 */
/* 手机：默认 */
@media (min-width: 640px)  { /* 平板竖屏 */ }
@media (min-width: 768px)  { /* 平板横屏 */ }
@media (min-width: 1024px) { /* 笔记本 */ }
@media (min-width: 1280px) { /* 桌面 */ }
@media (min-width: 1536px) { /* 大屏 */ }
```

### clamp() 做流式字号

```css
/* 字号随视口平滑缩放——不需要写 3 个断点 */
h1 { font-size: clamp(1.875rem, 1.5rem + 2vw, 3rem); }
h2 { font-size: clamp(1.5rem, 1.25rem + 1.5vw, 2.25rem); }
p { font-size: clamp(0.9375rem, 0.875rem + 0.3vw, 1.0625rem); }
```

## 反模式速查

| 反模式 | 问题 | 正解 |
|--------|------|------|
| `transition: all` | 布局属性也动画，卡顿 | 指定具体属性 |
| `!important` 满天飞 | 特异性混乱 | 用 CSS Layers / 更好的选择器 |
| 每个组件不同 shadow | 视觉不统一 | 全局 2-3 级 shadow token |
| 硬编码色值 | 改色改不动 | CSS 变量 / Design Token |
| `px` 做字号 | 不尊重用户偏好 | `rem` 做字号（间距可以用 px） |
| z-index: 9999 | z-index 混战 | z-index scale（1/10/100/1000） |
| `height: 100vh` 在移动端 | 被地址栏影响 | `100dvh` |
| 字体没 fallback | 加载失败页面一片空白 | 完整 font stack |
