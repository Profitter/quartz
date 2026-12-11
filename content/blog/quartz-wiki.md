---
title: 给 Obsidian 知识库选静态站点，我最后用了 Quartz 5
created: 2026-12-11
updated: 2026-12-11
type: blog
tags: [blog, tool, devops]
sources: []
---

# 给 Obsidian 知识库选静态站点，我最后用了 Quartz 5

我有一套用 Obsidian 维护的知识库：纯 Markdown 文件，页面之间靠 `[[wikilinks]]` 互相连接，带有 frontmatter、标签，以及 `concepts/`、`workflows/` 这类目录。现在想把它发布成静态站点，需求很明确：链接不能断，中文要搜得到，最好还能看到 backlink 和 graph。

## 三个候选

先看 Hugo。build 快、主题多、deploy 简单，但它的设计前提是「文章列表」。`[[wikilinks]]` 不是它的原生语法，发布前得先做一轮预处理，把 wikilink 改写成普通链接；backlink 和 graph 也得自己补。用来写博客够了，撑不起知识库。

再看 Astro，尤其是 Starlight。文档站该有的体验它都有——侧边栏、搜索、主题都很成熟。但 Starlight 组织内容的方式是「文档章节」，而不是「互相引用的笔记」，graph view 和 backlink 同样不在它的模型里。拿它发布知识库，等于硬把网状结构压成一棵树。

最后是 Quartz 5。它从一开始就是为 digital garden 设计的：原生解析 Obsidian 语法，`[[wikilinks]]`、backlink、graph view 和标签页全是内置能力；搜索基于 Flexsearch，官方文档明确提到对 CJK 分词做了处理，并且将标题、正文和标签分开索引。这三点正好对上我的需求。

## 真正决定的三件事

第一是 wikilink。知识库里几百个链接全写成 `[[name]]`，如果每次发布前都要批量改写，维护成本会直线上升。Quartz 直接认这种语法，Obsidian 里怎么写，站点上就怎么解析。

第二是中文搜索。许多静态站点的搜索默认按空格分词，中文整段塞进去就会变成一个巨大的 token，搜「笔记」搜不到「笔记链接」。Quartz 的 search index 对 CJK 做了切分，这一点也在实测中得到了验证：build 后的 `contentIndex.json` 里能直接搜到中文词。

第三是 graph 和 backlink。知识库的价值，一半在内容，一半在关联。没有 backlink，读到一个概念时无从得知谁引用过它；没有 graph，也很难揪出孤立页面。这两样 Quartz 都自带。

## 坑一：README.md 不是 folder note

选型刚敲定，第一个坑就来了：链接全断。

我的目录结构是 `workflows/<name>/README.md`，页面里引用时写 `[[name]]`。Obsidian 会把它解析到对应目录，但 Quartz 按文件名匹配——`README.md` 的文件名是 `README`，不是 `<name>`，结果 `[[name]]` 找不到目标，生成的链接指向一个根本不存在的路径。

解法是改用 folder note 约定，让主文档与目录同名，写成 `workflows/<name>/<name>.md`。这样一来，`[[name]]` 在 Obsidian 和 Quartz 里都能落到同一页；目录首页则用 `workflows/index.md`。改完之后，根级链接才从 `./name` 变成 `./workflows/name/`。

顺带提一个细节：如果正文里只是举例提到 `[[wikilinks]]` 这个词，记得放进 code span，否则 build 时会被当成真链接，吐出一条断链警告。

## 坑二：fork 停在旧版本

第二个坑更隐蔽。我最初测的是自己 fork 的 Quartz，版本为 5.0.0：build 能过，页面也能正常输出，但根级 wikilink 依然生成 `./name` 这种错误路径；把同一份内容换到 upstream 5.5.0，链接立刻恢复正常。

也就是说，这不是配置问题，而是版本 bug——我的 fork 停在几个月前的快照，刚好漏掉了 folder note 的修复。同步 upstream 时还碰到一个 Git 细节：本地是 shallow clone，直接 force push 会被远端拒绝，报错 `did not receive expected object`，原因是历史对象不全。先执行 `git fetch --unshallow` 补齐历史，再推就顺利了。

结论很明确：用于发布的 Quartz 至少要升到 5.5.0，别拿旧 fork 当基线。

## 部署

内容仓库本身就是 vault，不需要把 Markdown 再搬进单独的 `content/` 目录。Quartz 的 GitHub Actions 支持 `directory: .`，可以直接把仓库根目录当作内容源，再配合 `ignorePatterns` 排除 `raw/`、`_archive/`、`_meta/` 这类不对外发布的目录。

build 产物非常轻：13 个 Markdown 页面生成 28 个 HTML，search index 共 25 条。剩下的优化项只有字体——默认从 Google Fonts 拉取，国内网络环境会加载失败并回退到系统字体；想还原设计，把字体改成 self-hosted 即可。

## 值不值

如果只是搭博客，Hugo 或 Astro 都更省事。但知识库不是博客——它的核心是链接、backlink 和搜索，是把笔记织成网，而不是按时间线排列文章。Quartz 5 是少数从设计之初就围绕这套模型打造的静态站点工具；坑确实有，但都在可控、可修的范围内。

选工具很多时候不是挑功能最多的，而是找数据模型与自己一致的。既然我的笔记是网状的，就该选一个网状的站点生成器。

## 相关

- [[hermes-hooks]] — 给 agent 装五个 hook 的记录
- [[impeccable-design-hooks]] — Impeccable 的设计 hook 实践
