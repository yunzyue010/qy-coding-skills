# Design Context：从已有上下文出发

**这是这个 skill 最重要的 one thing。**

好的前端 UI 一定是从已有 design context 长出来的。**凭空写样式是 last resort，一定产出 generic 的东西**。所以每次 UI 任务开始，先问：有没有可以参考的东西？

## 什么是 Design Context

按优先级从高到低：

### 1. 项目已有的 Design Token / Theme 文件

最完美的情况——项目里已经有色彩、字体、间距的定义。

**Tailwind 项目**：
```bash
# 读 tailwind.config.js/ts
cat tailwind.config.js
# 看有没有 extend 了什么
grep -A 20 "extend" tailwind.config.js
```

**CSS 变量项目**：
```bash
# 搜所有 CSS 变量定义
grep -r "\\-\\-" src/ --include="*.css" --include="*.scss" --include="*.less" | head -40
```

**组件库项目**：
```bash
# Element Plus / Antd / shadcn 的 theme override
find src/ -name "*theme*" -o -name "*token*" -o -name "*variables*"
```

### 2. 项目已有的组件实现

如果有现成的组件，里面就有活生生的视觉 vocabulary。读：
- `theme.ts` / `colors.ts` / `tokens.css` / `_variables.scss`
- 具体的组件（Button / Card / Modal）
- Layout scaffold（App.vue / MainLayout.tsx）
- Global stylesheets

**读代码抄 exact values**：hex codes、spacing scale、font stack、border radius。不凭记忆。

### 3. 用户已发布的产品

有线上产品但没给代码？打开看一下真实的视觉 vocabulary。

### 4. 品牌规范 / Logo / 已有素材

Logo 文件、品牌色规范、营销物料、Figma 链接——都是 context。

### 5. 竞品参考

用户说"像 XX 那样"——让他提供 URL 或截图。**不要凭训练数据里的模糊印象做。**

### 6. 已知的 Design System（最后的 fallback）

以上都没有，用公认的设计系统作为 base：
- Radix Colors（配色）
- shadcn/ui 或 Headless UI（组件 vocabulary）
- Tailwind 默认 palette（间距/色彩 scale）
- Apple HIG / Material Design 3（交互模式）

**明确告诉用户你用的什么，让他知道这是起点不是定稿。**

## 获取 Context 的流程

### Step 1：搜项目文件

不要等用户给——**主动去翻项目**：

```bash
# Tailwind config
find . -name "tailwind.config*" -not -path "*/node_modules/*"

# CSS 变量 / Theme 文件
find src/ -name "*theme*" -o -name "*token*" -o -name "*color*" -o -name "*variables*" | grep -v node_modules

# 全局样式
find src/ -name "global*" -o -name "index.css" -o -name "App.css" -o -name "main.css" | grep -v node_modules

# UI 库 theme override
find src/ -name "*el-*" -o -name "*antd*" -o -name "*shadcn*" | head -10
```

### Step 2：问用户

```markdown
开始前想跟你对齐几个 UI 相关的问题：

**Design Context**
1. 项目有 design system / 品牌规范 / Figma 吗？
2. 用什么 CSS 方案？（Tailwind / CSS Modules / CSS-in-JS / 原生 CSS / SCSS）
3. 有没有已有页面可以参考视觉风格？

如果以上都没有，我会推荐 3 个设计方向让你选。
```

### Step 3：Read 所有能找到的 context

找到文件后读取：
1. **先 list 文件结构**：找 style/theme/component 相关文件
2. **读 theme/token 文件**：lift 具体的 hex/px values
3. **读 2-3 个代表性组件**：看视觉 vocabulary（hover/shadow/border/padding）
4. **读 global stylesheet**：基础重置、font loading
5. **如果有 Figma 截图**：看图，但**更相信代码**

**重要**：不要看一眼就凭印象做。读下来有 30+ 个具体 values 才算真正 lift 到了。

### Step 4：Vocalize 你提炼的系统

```markdown
根据你的项目代码，我提炼的设计系统：

**色彩**
- Primary: #C27558（从 tokens.css）
- Background: #FDF9F0
- Text: #1A1A1A
- Muted: #6B6B6B

**字型**
- Display: Instrument Serif（从 global.css @font-face）
- Body: Geist Sans
- Mono: JetBrains Mono

**Spacing**（来自你的 scale）
- 4, 8, 12, 16, 24, 32, 48, 64

**Shadow**
- subtle: 0 1px 2px rgba(0,0,0,0.04)
- elevated: 0 10px 40px rgba(0,0,0,0.1)

**Border-radius**
- 小件 4px、卡片 12px、按钮 8px

**确认没问题我按这套系统开始做。**
```

用户确认后再动手。

## 没有 Context 时的 Fallback

**明确告诉用户**：

```markdown
项目没有 design context，我需要基于通用直觉做。
产出会是"看起来OK但缺乏独特性"的东西。
你愿意继续，还是先补一些参考材料？

或者——我可以推荐 3 个差异化设计方向让你选。
```

### Fallback 决策顺序

1. **选一个 aesthetic direction**（不是给 generic 结果）：
   - Kenya Hara 式东方极简
   - Build 式当代奢简
   - Pentagram 式信息建筑
   - Takram 式温柔科技
   - …从 20 种风格里选（见 `design-styles.md`）

2. **选 known 的配色系统作骨架**：
   - Radix Colors 做配色
   - Tailwind spacing scale（4 的倍数）

3. **选有特点的字体配对**（不用 Inter/Roboto）

4. **每个决策写 reasoning**：
```css
/* Design decisions:
 * - Primary: warm terracotta oklch(0.65 0.18 25) — editorial 方向
 * - Display: Instrument Serif — humanist literary feel
 * - Body: system-ui — clean contrast
 * - No gradients — committed to minimal
 * - Spacing: 8px base, 4的倍数
 */
```

## Import 策略（用户给了 Codebase）

### 小型（<50 文件）
全部读，把 context 内化。

### 中型（50-500 文件）
Focus 在：
- `src/styles/` 或 `src/assets/css/`
- 所有 theme/token/variable 文件
- 2-3 个代表性整页组件

### 大型（>500 文件）
让用户指明 focus：
- "我要做 settings 页面" → 读现有 settings 相关
- "新页面" → 读整体 shell + 最接近的参考
- 不求全，求准

## 最后的提醒

**一个项目的 UI 质量上限，由你拿到的 context 质量决定。**

花 10 分钟收集 context，比花 1 小时凭空写样式更有价值。

**遇到没 context 的情况，优先问用户要，而不是硬上。**
