# Product

<!-- impeccable:product-schema 1 -->

## Platform

web

## Users

公开访客与搜索引擎（主人 2026-12-11 确认）。访客多为第一次接触这个知识库的人：需要先明白「这里是什么、值不值得读」，再进入具体页面。主人和枫自己检索是次要入口。

## Product Purpose

枫的知识库 + 对外展示：既服务枫自己的检索，也让公开访客看到枫做过什么、怎么做事。发布成对访客和搜索引擎都友好的静态站点，首页回答三个问题：这里有什么、从哪开始、最近更新了什么。

## Positioning

枫的知识库 + 对外展示：原生解析 Obsidian `[[wikilinks]]`、backlink 和 graph 的 digital garden，而不是按时间排列的博客，也不是纯私人笔记索引。内容以可复现的技术实践为主，让访客能判断枫做过什么、怎么做。

## Operating Context

内容源是 `/root/wiki`（Obsidian vault），用 Quartz 5.5 构建，部署为静态站点。读者多在桌面浏览器查资料，也会在手机上快速检索。

## Capabilities and Constraints

- 纯静态，无后端（推断）
- 中文为主，技术术语保留英文原词
- 保留 Quartz 的 search、graph、backlink、dark mode
- 首页只做导航与最近更新，不复制正文（推断）
- 不引入前端框架（推断）

## Brand Commitments

名称：Kaede Wiki / 枫的知识库。定位：枫的知识库 + 对外展示。语气：技术文档，克制、准确、不写营销腔。

## Evidence on Hand

真实页面：4 个 workflow、2 篇 blog；内容见 `/root/wiki`。无图片资产，视觉需由排版与 CSS 完成。

## Product Principles

- 先让人找到，再让人记住
- 结构即品牌：索引、关系、可检索
- 克制的技术感，不用装饰冒充内容

## Accessibility & Inclusion

正文对比度 ≥ 4.5:1；键盘可达；不依赖 hover 才能操作（推断）。
