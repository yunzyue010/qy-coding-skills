# Content Guidelines：前端页面反 AI slop 完整指南

AI 写前端代码时最容易掉进去的视觉陷阱。这是一份「不做什么」的清单，比「做什么」更重要——因为 AI slop 是默认值，你不主动避免就会发生。

## 为什么反 AI slop？

**AI slop = AI 训练语料里最常见的"视觉最大公约数"**。

反 slop 的逻辑链：
1. 用户的产品需要辨识度
2. AI 默认产出 = 训练语料的平均 = 所有品牌混合 = 零辨识度
3. 反 slop 不是审美洁癖，是**替用户保护产品识别度**
4. **服从品牌规范是反 slop 的正向方式**（做对的事），黑名单只是反向方式（不做错的事）

## AI Slop 完整黑名单

### 视觉陷阱

**❌ 激进渐变背景**
- 紫 → 粉 → 蓝全屏渐变（AI "科技感"万能公式）
- Rainbow gradient / Mesh gradient 铺满
- ✅ 如果要用渐变：subtle、单色系、有意图地点缀（如 button hover）

**❌ 圆角卡片 + 左 border accent 色**
```css
/* 这是 AI 味卡片的典型签名——避免 */
.card {
  border-radius: 12px;
  border-left: 4px solid #3b82f6;
  padding: 16px;
}
```
想做强调？用更有设计感的方式：
- 背景色对比（深底白卡 vs 白底深区块）
- 字重/字号对比
- 简洁分隔线
- 不分卡片，直接用间距区分

**❌ Emoji 装饰**
除非品牌本身用（Notion、Slack），否则不要在 UI 上放 emoji。**尤其不要**：
- 标题前的 🚀 ⚡️ ✨ 🎯 💡
- Feature 列表的 ✅
- CTA 按钮里的 emoji 箭头

没图标用真 icon 库（Lucide / Heroicons / Phosphor），或者留 placeholder。

**❌ SVG 画 imagery**
不要用 SVG 画人物/场景/设备/物品。**一个灰色矩形 + "插画位 1200×800" 文字标签，比一个拙劣的 SVG hero illustration 强 100 倍**。

SVG 只用于：真正的 icon（16-32px）、几何装饰、Chart。

**❌ 过多 iconography**
不是每个标题/feature/section 都需要 icon。滥用 icon 让界面像 toy。
- 有信息量的 icon（状态指示、类型区分）→ 保留
- 装饰性 icon（只为"不那么空"）→ 删除

**❌ "Data slop"**
编造的 stats 装饰：
- "10,000+ happy customers"
- "99.9% uptime"
- Mock metric cards 花里胡哨
没真数据就留 placeholder 或问用户要。

**❌ "Quote slop"**
编造的用户评价/名人名言。留 placeholder 问用户要真 quote。

**❌ Bento grid 泛滥**
每个 AI 落地页都想搞 bento。除非信息结构确实适合，否则用其他 layout。

**❌ 模板化 landing page**
`hero → 3-column features → testimonials → CTA` 被用烂了。根据内容结构来布局，不是套模板。

**❌ Card grid 里每张 card 一模一样**
Asymmetric、不同大小、有的带图有的纯文字、有的跨列——这才像真设计师做的。

### 字体陷阱

**❌ 避免这些做 display 字体**：
- Inter（AI 网页的默认）
- Roboto
- Arial / Helvetica（除非品牌走 Pentagram/Swiss 路线）
- Fraunces（AI 用滥了）
- Space Grotesk（AI 新宠）

**✅ 用有特点的 display + body 配对**：

| 组合 | 气质 | Google Fonts 可用 |
|------|------|:-:|
| Instrument Serif + Geist Sans | Editorial 文艺 | ✅ |
| Cormorant Garamond + Inter Tight | 古典现代 | ✅ |
| Noto Serif SC + system-ui | 中文高端 | ✅ |
| EB Garamond + Source Sans 3 | 学术严谨 | ✅ |
| JetBrains Mono + Geist Sans | Technical 工程 | ✅ |
| Bricolage Grotesque + system-ui | 现代大胆 | ✅ |
| Newsreader + system-ui | 新闻媒体 | ✅ |
| LXGW WenKai + Noto Sans SC | 中文温润 | ✅ |

### 色彩陷阱

**❌ 凭空发明颜色**
不要从头设计一套色彩。通常不和谐。

**✅ 色彩策略**：
1. 有品牌色 → 用品牌色，缺的用 oklch 插值
2. 没有品牌色但有参考 → 从参考产品吸色
3. 完全从零 → 选一个 known 配色系统：
   - Radix Colors（radix-ui.com/colors）
   - Tailwind 默认 palette（换 accent 方向）
   - Open Color（yeun.github.io/open-color）

**oklch 定义色彩**是最现代的做法：
```css
:root {
  --primary: oklch(0.65 0.18 25);      /* 温暖赤土 */
  --primary-light: oklch(0.85 0.08 25); /* 同色系浅 */
  --primary-dark: oklch(0.45 0.20 25);  /* 同色系深 */
}
```
oklch 保证调亮度时色相不漂移。

**❌ 随手加 dark mode 反色**
好的 dark mode 需要重新调饱和度/对比度/accent。不想做就别做半吊子。

### Layout 陷阱

**❌ 所有页面都 `max-width: 1200px; margin: auto`**
不同内容需要不同宽度：
- 文章/阅读 → 660-720px（66ch）
- Dashboard → 全宽
- 落地页 → section 全宽，内容 960-1200px
- 表单 → 480-560px

**❌ 间距随机**
不要一会儿 `padding: 15px` 一会儿 `margin: 23px`。用 spacing scale：
- 4 的倍数：4 / 8 / 12 / 16 / 24 / 32 / 48 / 64 / 96 / 128
- 或黄金比例友好：8 / 13 / 21 / 34 / 55 / 89

## 内容准则

### 1. 每个元素都必须 earn its place

空白是设计问题，用**构图**解决（对比、节奏、留白），不是靠内容填满。

**判断 filler 的问题**：
- 去掉这段内容，页面会变差吗？不会 → 去掉
- 这个元素解决了什么真问题？如果是"让页面不空" → 删掉
- 这个 stats/quote/feature 有真数据吗？没有 → 不写

### 2. 先问再加

觉得多加一段/一个 section 会更好？先问用户。单方面加内容违反 Junior Designer 模式。

### 3. 先建系统再写样式

探索完 design context 后，**先告诉用户你要用的系统**：

```markdown
我的设计系统：
- 色彩：#1A1A1A 主体 + #F0EEE6 背景 + #D97757 accent
- 字型：Instrument Serif 做 display + system-ui 做 body
- 间距：8px base（8/12/16/24/32/48/64）
- 圆角：4px 小件、8px 卡片
- 阴影：最多 2 级

确认这个方向我再写 CSS。
```

## Scale 规范

### Web 端
- 正文最小 **14px**（推荐 16px）
- 移动端正文 **16px**（避免 iOS 自动缩放）
- Hit target（可点击元素）最小 **44×44px**
- 行高 1.5-1.7（中文 1.7-1.8）
- 段落最大宽度 **66ch**

### 对比度
- 正文 vs 背景 **至少 4.5:1**（WCAG AA）
- 大字 vs 背景 **至少 3:1**
- 用 Chrome DevTools Accessibility 检查

### 字号层级（建议）
```css
--text-xs: 0.75rem;   /* 12px · 辅助/标签 */
--text-sm: 0.875rem;  /* 14px · 次要文本 */
--text-base: 1rem;    /* 16px · 正文 */
--text-lg: 1.125rem;  /* 18px · 小标题 */
--text-xl: 1.25rem;   /* 20px · 标题 */
--text-2xl: 1.5rem;   /* 24px · 大标题 */
--text-3xl: 1.875rem; /* 30px · Hero 副标题 */
--text-4xl: 2.25rem;  /* 36px · Hero 标题 */
--text-5xl: 3rem;     /* 48px · 超大 Hero */
```

## 决策速查：当你犹豫时

- 想加个渐变？→ 大概率不加
- 想加个 emoji？→ 不加
- 想给卡片加圆角 + border-left accent？→ 不加
- 想用 SVG 画个 hero 插画？→ 不画，用 placeholder
- 想加一段 quote 装饰？→ 先问用户有没有真 quote
- 想加一排 icon features？→ 先问要不要 icon
- 用 Inter 做 display？→ 换一个更有特点的
- 用紫色渐变？→ 换一个有根据的配色
- 间距用了 15px？→ 改成 16px（4 的倍数）
- 想加个 badge/tag 装饰？→ 这个 tag 有信息量吗？

**当你觉得"加一下会更好看"——那通常是 AI slop 的征兆。** 先做最简版本，只在用户要求时加。
