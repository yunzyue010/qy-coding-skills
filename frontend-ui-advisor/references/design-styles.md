# 设计哲学风格库：20种体系（前端页面版）

> 每种风格从「做原型 Demo」适配为「开发真实前端页面」——提供 CSS 变量模板、组件模式、布局策略。
> 组合公式：`[风格哲学] + [页面类型] + [框架实现]`

## 风格×页面类型 适配表

| 风格 | 官网/落地页 | Dashboard | 后台管理 | 内容/博客 | 电商 | 移动端 | 最适合的产品气质 |
|------|:---------:|:---------:|:-------:|:--------:|:---:|:-----:|---------------|
| 01 Pentagram | ★★★ | ★★☆ | ★☆☆ | ★★★ | ★☆☆ | ★★☆ | 专业/企业/咨询 |
| 02 Stamen Design | ★★☆ | ★★★ | ★★☆ | ★★☆ | ★☆☆ | ★★☆ | 数据产品/地图/分析 |
| 03 Information Architects | ★★☆ | ★☆☆ | ★☆☆ | ★★★ | ★☆☆ | ★★★ | 阅读工具/写作/编辑器 |
| 04 Fathom | ★★☆ | ★★★ | ★★★ | ★★☆ | ★☆☆ | ★★☆ | 数据分析/BI/报表 |
| 05 Locomotive | ★★★ | ★☆☆ | ★☆☆ | ★★☆ | ★★☆ | ★★☆ | 创意机构/作品集/品牌 |
| 06 Active Theory | ★★★ | ★☆☆ | ★☆☆ | ★☆☆ | ★☆☆ | ★☆☆ | 技术展示/AI产品/实验 |
| 07 Field.io | ★★☆ | ★★☆ | ★☆☆ | ★☆☆ | ★☆☆ | ★☆☆ | 算法产品/生成艺术 |
| 08 Resn | ★★★ | ★☆☆ | ★☆☆ | ★★☆ | ★★☆ | ★★☆ | 游戏/教育/叙事产品 |
| 09 Experimental Jetset | ★★☆ | ★☆☆ | ★☆☆ | ★★☆ | ★☆☆ | ★★☆ | 艺术/文化/学术 |
| 10 Müller-Brockmann | ★★☆ | ★★★ | ★★★ | ★★☆ | ★★☆ | ★★☆ | 金融/法律/政府 |
| 11 Build | ★★★ | ★★☆ | ★☆☆ | ★★★ | ★★★ | ★★★ | 奢侈品/高端SaaS/品牌 |
| 12 Sagmeister & Walsh | ★★★ | ★☆☆ | ★☆☆ | ★★☆ | ★★☆ | ★★☆ | 生活方式/社交/创意 |
| 13 Zach Lieberman | ★☆☆ | ★☆☆ | ★☆☆ | ★★☆ | ★☆☆ | ★☆☆ | 开发者工具/创意编码 |
| 14 Raven Kwok | ★☆☆ | ★★☆ | ★☆☆ | ★☆☆ | ★☆☆ | ★☆☆ | 算法/数学/可视化 |
| 15 Ash Thorp | ★★☆ | ★★☆ | ★☆☆ | ★☆☆ | ★☆☆ | ★☆☆ | 影视/游戏/科幻产品 |
| 16 Territory Studio | ★☆☆ | ★★★ | ★★☆ | ★☆☆ | ★☆☆ | ★☆☆ | 监控/指挥中心/IoT |
| 17 Takram | ★★★ | ★★★ | ★★☆ | ★★★ | ★☆☆ | ★★★ | 日本市场/概念产品/研究 |
| 18 Kenya Hara | ★★★ | ★☆☆ | ★☆☆ | ★★★ | ★★☆ | ★★★ | 生活美学/茶/文化品牌 |
| 19 Irma Boom | ★★☆ | ★☆☆ | ★☆☆ | ★★★ | ★☆☆ | ★★☆ | 出版/杂志/编辑 |
| 20 Neo Shen | ★★☆ | ★☆☆ | ★☆☆ | ★★☆ | ★★☆ | ★★★ | 中国风/文创/新国潮 |

---

## 一、信息建筑派（01-04）
> 哲学：「数据不是装饰，是建筑材料」

### 01. Pentagram - Michael Bierut 风格
**哲学**：字体即语言，网格即思想
**前端页面特征**：
- 极度克制的颜色（黑白 + 1 个品牌色）
- 瑞士网格系统的 CSS Grid 实现
- 字体排印作为主要视觉语言——大字号标题、精确行高
- 负空间 60%+（padding / margin 大胆留白）

**CSS 变量模板**：
```css
:root {
  --color-bg: #FFFFFF;
  --color-text: #1A1A1A;
  --color-accent: /* 品牌色 */;
  --color-muted: #999999;
  --font-display: 'Helvetica Neue', 'Arial', sans-serif;
  --font-body: 'Helvetica Neue', sans-serif;
  --grid-columns: 12;
  --grid-gap: 24px;
  --space-section: 120px;
}
```

**布局策略**：12列 CSS Grid，大量留白，标题占 8 列内容占 6 列。

---

### 02. Stamen Design - 数据诗学
**哲学**：让数据成为可触摸的风景
**前端页面特征**：
- 地图学思维的信息分层（z-index 层级管理）
- 温暖的数据色调（赭石、鼠尾草绿、深蓝）
- 交互式图表作为核心组件
- 有机形状与精确数据的对比

**CSS 变量模板**：
```css
:root {
  --color-bg: #FAF8F4;
  --color-text: #2C3E50;
  --color-data-1: oklch(0.60 0.12 50);  /* 赭石 */
  --color-data-2: oklch(0.65 0.10 150); /* 鼠尾草绿 */
  --color-data-3: oklch(0.40 0.15 250); /* 深蓝 */
  --font-display: 'Source Serif 4', serif;
  --font-body: 'Source Sans 3', sans-serif;
  --font-mono: 'Source Code Pro', monospace;
}
```

---

### 03. Information Architects - 内容优先
**哲学**：设计不是装饰，是内容的建筑
**前端页面特征**：
- 极端的内容层级清晰度——只用字号/字重区分
- 系统字体（性能即美学）
- 蓝色超链接传统
- 66字符最佳行宽

**CSS 变量模板**：
```css
:root {
  --color-bg: #FFFFFF;
  --color-text: #333333;
  --color-link: #0000EE;
  --color-link-visited: #551A8B;
  --font-body: system-ui, -apple-system, sans-serif;
  --line-length: 66ch;
  --line-height: 1.65;
}
```

**布局策略**：单列内容，最大宽度 `var(--line-length)`，居中。

---

### 04. Fathom - 科学叙事
**哲学**：每一个像素都必须承载信息
**前端页面特征**：
- 科学期刊的严谨 + 设计的优雅
- 精确的数据可视化组件
- 冷静专业色调（灰、海军蓝、单个高亮色）
- 注释/脚注系统

**CSS 变量模板**：
```css
:root {
  --color-bg: #FAFAFA;
  --color-text: #1A1A2E;
  --color-accent: #2563EB;
  --color-muted: #6B7280;
  --color-border: #E5E7EB;
  --font-display: 'GT America', 'Inter Tight', sans-serif;
  --font-body: 'Graphik', system-ui, sans-serif;
  --font-mono: 'JetBrains Mono', monospace;
}
```

---

## 二、运动诗学派（05-08）
> 哲学：「技术本身就是一种流动的诗」

### 05. Locomotive - 滚动叙事
**哲学**：滚动不是浏览，是旅程
**前端页面特征**：
- 视差滚动 + scroll-driven animations
- 电影化分镜：每个 section 100vh
- 深色背景 + 大胆字体从暗处浮现
- 精确编排的滚动触发动画

**CSS 变量模板**：
```css
:root {
  --color-bg: #0A0A0A;
  --color-text: #F5F5F5;
  --color-accent: oklch(0.75 0.15 60); /* 温暖金 */
  --color-text-muted: rgba(255,255,255,0.5);
  --font-display: 'Bricolage Grotesque', sans-serif;
  --font-body: system-ui, sans-serif;
  --section-height: 100vh;
}
```

**布局策略**：全屏 section 堆叠，`scroll-snap-type: y mandatory`。

---

### 06. Active Theory - WebGL 诗人
**哲学**：让技术可见化
**前端页面特征**：
- Three.js / WebGL 背景作为核心视觉
- 悬浮 UI 面板（glassmorphism 有节制地用）
- 鼠标交互驱动的视觉变化
- 霓虹 accent + 深空背景

**适用**：AI 产品 hero section、技术展示页。不适合全站。

---

### 07. Field.io - 算法美学
**哲学**：代码即设计师
**前端页面特征**：
- Canvas/SVG 生成的动态背景图形
- 每次加载不同的随机种子
- 数学精确的间距（黄金比例）
- 单色基底 + 一个鲜艳 accent

---

### 08. Resn - 叙事驱动
**哲学**：每个点击都推进故事
**前端页面特征**：
- 游戏化的用户旅程设计
- 非标准导航（进度条/地图/故事线代替传统 nav）
- 插画风格 + UI 元素融合
- 温暖色调的科技产品

---

## 三、极简主义派（09-12）
> 哲学：「删减到无法再删」

### 09. Experimental Jetset - 概念极简
**哲学**：一个想法 = 一个形式
**前端页面特征**：
- 原色系（红/蓝/黄 + 黑白）
- 字体即图形——超大字号+精确排列
- 无照片，只有字和几何
- 网格严谨但有刻意的打破

**CSS 变量模板**：
```css
:root {
  --color-red: #FF0000;
  --color-blue: #0000FF;
  --color-yellow: #FFD700;
  --color-black: #000000;
  --color-white: #FFFFFF;
  --font-display: 'Helvetica', 'Arial', sans-serif;
  --font-weight-bold: 900;
}
```

---

### 10. Müller-Brockmann - 瑞士网格纯粹主义
**哲学**：客观性即美
**前端页面特征**：
- 数学精确的 8pt 基线网格
- 绝对左对齐
- 最多双色（黑 + 1 个 accent）
- 功能主义至上——零装饰

**CSS 变量模板**：
```css
:root {
  --color-bg: #FFFFFF;
  --color-text: #000000;
  --color-accent: /* 单个 accent */;
  --grid-baseline: 8px;
  --font-display: 'Akzidenz-Grotesk', 'Helvetica', sans-serif;
  --font-body: 'Akzidenz-Grotesk', sans-serif;
}
```

**布局策略**：严格 8pt 基线，所有 margin/padding 是 8 的倍数。

---

### 11. Build - 当代极简品牌
**哲学**：精致的简单比复杂更难
**前端页面特征**：
- 奢侈品级留白（70%+）
- 微妙字重对比（200-600）
- 单一 accent 色的战略使用
- 黄金比例分割

**CSS 变量模板**：
```css
:root {
  --color-bg: #FAFAF8;
  --color-text: #1A1A1A;
  --color-accent: oklch(0.55 0.12 25); /* 温暖棕 */
  --color-muted: oklch(0.65 0.02 0);
  --font-display: 'Cormorant Garamond', serif;
  --font-body: 'Geist Sans', system-ui, sans-serif;
  --shadow-subtle: 0 1px 3px oklch(0 0 0 / 0.04);
  --shadow-elevated: 0 12px 40px oklch(0 0 0 / 0.08);
}
```

---

### 12. Sagmeister & Walsh - 快乐极简
**哲学**：美即功能的情感维度
**前端页面特征**：
- 意外的色彩爆发在极简基底上
- 手工感元素（hand-drawn border、imperfect shapes）
- 正能量视觉语言
- 实验性但可读

---

## 四、实验先锋派（13-16）
> 哲学：「打破规则即创造规则」

### 13. Zach Lieberman - 代码诗学
**哲学**：编程即绘画
**前端页面特征**：手绘感 Canvas 图形、黑白纯粹、过程可见。适合开发者工具/创意工具的 hero section。

### 14. Raven Kwok - 参数化美学
**哲学**：系统的美胜过个体的美
**前端页面特征**：分形/递归图形、高对比黑白、建筑化的数据结构。适合算法产品可视化。

### 15. Ash Thorp - 赛博诗意
**哲学**：未来不是冰冷的，是孤独的诗
**前端页面特征**：
- 电影级光影效果（CSS gradient + backdrop-filter）
- 温暖赛博朋克（橙/青，不是冷蓝）
- 工业美学的精致化
- 适合游戏/影视/科幻类产品

### 16. Territory Studio - 屏幕界面虚构
**哲学**：未来 UI 的今日想象
**前端页面特征**：
- HUD（抬头显示）风格界面
- 琥珀/青色单色调
- 多层叠加数据
- 适合监控/指挥中心/IoT Dashboard

**CSS 变量模板**：
```css
:root {
  --color-bg: #0A0C10;
  --color-text: #E8DCC8;
  --color-accent: oklch(0.75 0.15 80); /* 琥珀 */
  --color-grid: rgba(232, 220, 200, 0.08);
  --font-display: 'JetBrains Mono', monospace;
  --font-body: 'JetBrains Mono', monospace;
}
```

---

## 五、东方哲学派（17-20）
> 哲学：「留白即内容」

### 17. Takram - 日式思辨设计
**哲学**：技术是思考的媒介
**前端页面特征**：
- 柔和科技感（gentle shadow、rounded 但不圆角滥用）
- 图表即艺术——数据可视化精致化
- 中性自然色（米色、柔灰、柔绿）
- 谦逊的精致

**CSS 变量模板**：
```css
:root {
  --color-bg: oklch(0.97 0.008 90);     /* 温米 */
  --color-text: oklch(0.20 0.01 0);
  --color-accent: oklch(0.60 0.08 160); /* 柔绿 */
  --color-muted: oklch(0.60 0.01 0);
  --color-border: oklch(0.90 0.005 80);
  --font-display: 'Noto Sans JP', sans-serif;
  --font-body: 'Noto Sans JP', system-ui, sans-serif;
  --radius: 6px;
  --shadow: 0 2px 8px oklch(0 0 0 / 0.05);
}
```

---

### 18. Kenya Hara - 空的设计
**哲学**：设计不是填充，是清空
**前端页面特征**：
- 极致留白（80%+）
- 白色的层次（暖白、冷白、米白）
- 触觉感的数字化——纸张纹理 CSS
- 最少的颜色（如果有，极低饱和度）

**CSS 变量模板**：
```css
:root {
  --color-bg: oklch(0.98 0.005 90);       /* 暖白 */
  --color-bg-paper: oklch(0.96 0.01 80);  /* 米白纸张 */
  --color-text: oklch(0.18 0.005 0);
  --color-text-light: oklch(0.50 0.005 0);
  --color-accent: oklch(0.60 0.15 25);    /* 赤土 */
  --font-display: 'Noto Serif SC', 'Source Serif 4', serif;
  --font-body: 'Noto Sans SC', system-ui, sans-serif;
  --space-section: 160px;
}
```

**布局策略**：大量 margin，内容紧凑但被大留白包围。

---

### 19. Irma Boom - 书籍建筑师
**哲学**：信息的物理诗学
**前端页面特征**：
- 非线性信息架构——侧边栏/弹层/折叠组织复杂内容
- 边缘与边界的游戏（asymmetric padding、出血式布局）
- 意外色彩组合（粉+红、橙+棕）
- 编辑风格的网格

---

### 20. Neo Shen - 东方光影诗
**哲学**：技术需要人的温度
**前端页面特征**：
- 水墨晕染感的 CSS gradient
- 柔和光晕（box-shadow + filter: blur）
- 诗意留白
- 情感色彩（深蓝、暖灰、柔金）

**CSS 变量模板**：
```css
:root {
  --color-bg: oklch(0.15 0.02 250);      /* 深蓝夜 */
  --color-text: oklch(0.90 0.01 80);     /* 暖白 */
  --color-accent: oklch(0.75 0.10 85);   /* 柔金 */
  --color-ink: oklch(0.30 0.03 250);     /* 墨蓝 */
  --font-display: 'LXGW WenKai', serif;
  --font-body: 'Noto Sans SC', system-ui, sans-serif;
}
```

---

## 选型决策树

```
你的产品是什么类型？
├── SaaS / 工具产品
│   ├── 数据密集 → 04 Fathom / 10 Müller-Brockmann / 16 Territory
│   ├── 内容/写作工具 → 03 iA / 18 Kenya Hara
│   └── 通用 SaaS → 01 Pentagram / 11 Build / 17 Takram
├── 品牌官网 / 落地页
│   ├── 高端/奢侈 → 11 Build / 18 Kenya Hara
│   ├── 创意/前卫 → 05 Locomotive / 12 Sagmeister
│   └── 专业/企业 → 01 Pentagram / 10 Müller-Brockmann
├── AI / 技术产品
│   ├── 展示技术能力 → 06 Active Theory / 07 Field.io
│   └── 实用工具 → 17 Takram / 04 Fathom
├── 内容 / 媒体
│   ├── 博客/文章 → 03 iA / 19 Irma Boom
│   └── 杂志/编辑 → 09 Experimental Jetset / 19 Irma Boom
├── 中国市场 / 文化产品
│   ├── 新国潮 → 20 Neo Shen
│   ├── 生活美学 → 18 Kenya Hara
│   └── 日系 → 17 Takram
└── 游戏 / 娱乐
    ├── 叙事型 → 08 Resn
    └── 科幻型 → 15 Ash Thorp / 16 Territory
```

## 使用原则

1. **描述气质而非布局**：推荐风格时说「Kenya Hara 的留白感 + 赤土橙 accent」，不说「极简」
2. **CSS 变量是交付物**：每次选定方向后，产出完整的 `:root` 变量集
3. **3 个方向必须跨流派**：差异化不够用户看不出区别
4. **允许混搭**：「A 的配色 + C 的布局 + B 的字体」是合法操作
5. **品牌 spec override 风格库**：有品牌规范时，风格库只作参考不作约束
