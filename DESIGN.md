# Design

## World

技术索引页（technical index sheet）。首页像一张排版严谨的索引表：左侧是窄栏，右侧是标题、节点连线图和分层索引；所有分隔靠细线、留白和字号，不用圆角卡片、投影或渐变。

## Tokens

| Token | Light | Dark |
|---|---|---|
| paper | `#f2f4ef` | `#121614` |
| ink | `#151a16` | `#edf1e9` |
| muted | `#5b665d` | `#9aa69b` |
| rule | `#ccd4ca` | `#2c352e` |
| accent | `#bf3f1d` | `#ff6b3d` |

字体：

- Display：`"Songti SC", "Noto Serif CJK SC", "Source Han Serif SC", "SimSun", Georgia, serif`
- Body：`"PingFang SC", "Noto Sans CJK SC", "Source Han Sans SC", "Microsoft YaHei", system-ui, sans-serif`
- 日期 / 代码：Quartz 的 `--codeFont`

间距以 0.5rem 为步进；hero 上下 4.5rem / 4rem，索引区 2.5rem，行间 1rem。

## Structure

- 首页使用 Quartz 的 left rail 作为品牌与搜索，右侧 sidebar 在首页隐藏。
- 主区两栏：hero（标题 + 说明 + 两个动作 + 节点连线图），下方索引（工作流 4 条、博客 2 篇）与最近更新 / 关于。
- 正文页面保持 Quartz 默认布局；`article-title` 关闭，避免与正文 H1 重复。

## Components

- **Link map**：手写 SVG，节点是页面（hook / agent / Quartz / homelab / blog / wiki / kaede），线是 wikilink；节点可点击。
- **Index row**：标题 + 一句话说明，行间细线；hover 只改变标题颜色，不做位移或阴影。
- **Primary action**：实心 ink 底、paper 字；hover 切 accent。
- **Footer**：三列元信息，顶部一条 ink 细线；隐藏 Quartz 默认 footer。

## Motion

首屏文案与连线图各一次 rise 入场（0.7s / 0.9s，`cubic-bezier(0.16, 1, 0.3, 1)`）。遵守 `prefers-reduced-motion`，没有滚动触发的重复动画。

## Accessibility

- 正文与 muted 文本对比度 ≥ 4.5:1（light / dark 均按 token 计算）。
- 所有交互元素有 `:focus-visible` 2px accent 外框。
- 导航与索引均为语义化 `<nav>` / `<ul>` / `<a>`，不依赖 hover 才能阅读。

## Files

- `content/index.md` — 首页内容与结构
- `quartz/styles/custom.scss` — 首页 token、布局、组件、响应式
- `quartz.config.yaml` — `pageTitle: Kaede Wiki`、`locale: zh-CN`、`article-title` 关闭、忽略 `raw/_archive/_meta`
