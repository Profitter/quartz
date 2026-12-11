# Wiki Schema

> LLM Wiki for Hermes Agent — 知识库规范与约定
> 基于 Karpathy LLM Wiki 模式

## Domain

通用技术知识库，覆盖 AI/ML、DevOps、Homelab 运维、软件开发等领域。
由 Hermes Agent 维护，可在 Obsidian 中打开浏览。

## Conventions

- **文件名**: 小写 + 连字符, 无空格 (e.g. `transformer-architecture.md`)
- **每个 wiki 页面** 必须有 YAML frontmatter（见下方模板）
- **内部链接**: 使用 `[[wikilinks]]` 链接到其他页面（每页至少 2 个出站链接）
- **更新页面**: 必须更新 `updated` 日期字段
- **新建页面**: 必须添加到 `index.md` 对应分类下
- **所有操作**: 必须记录到 Changelog (`log.md`)
- **raw/ 目录**: 只读，原始资料不可修改。修正内容写在 wiki 页面中。

## Frontmatter Template

```yaml
---
title: 页面标题
created: YYYY-MM-DD
updated: YYYY-MM-DD
type: entity | concept | comparison | query | summary | workflow | blog
tags: [tag1, tag2]
sources: [raw/articles/source-name.md]
---
```

## Tag Taxonomy

| 标签 | 用途 |
|------|------|
| `model` | AI/ML 模型 |
| `architecture` | 系统/网络架构 |
| `benchmark` | 性能评测 |
| `training` | 训练方法 |
| `optimization` | 优化技术 |
| `fine-tuning` | 微调 |
| `inference` | 推理部署 |
| `alignment` | 对齐与安全 |
| `person` | 人物 |
| `company` | 公司/组织 |
| `tool` | 工具/软件 |
| `homelab` | 家庭实验室运维 |
| `network` | 网络相关 |
| `devops` | 运维/部署 |
| `database` | 数据库 |
| `container` | 容器/Docker |
| `comparison` | 对比分析 |
| `tutorial` | 教程/指南 |
| `troubleshooting` | 排错记录 |
| `reference` | 参考资料 |
| `workflow` | 操作工作流 |
| `blog` | 博客文章 |

**规则**: 所有页面标签必须来自此分类表。需要新标签时，先在此表中添加。

## Page Thresholds

- **创建页面**: 当某个实体/概念出现在 2+ 个资料中，或是某个资料的核心主题
- **追加内容**: 当资料提及已有页面的主题时，更新已有页面
- **不创建页面**: 顺便提及、次要细节、领域外内容
- **拆分页面**: 当页面超过 ~200 行时拆分为子主题并交叉链接
- **归档页面**: 当内容完全被取代时移至 `_archive/`，从 index 中移除

## Entity Pages

每个值得关注的实体一页。包含：
- 概述 / 是什么
- 关键事实和日期
- 与其他实体的关系（`[[wikilinks]]`）
- 来源引用

## Concept Pages

每个概念或主题一页。包含：
- 定义 / 解释
- 当前知识状态
- 开放问题或争议
- 相关概念（`[[wikilinks]]`）

## Comparison Pages

并排对比分析。包含：
- 对比对象和原因
- 对比维度（优先使用表格）
- 结论或综合
- 来源

## Blog Pages

技术文档风格的博客文章，存放在 `blog/` 目录，供 Quartz 发布。

- 文件名：`blog/<slug>.md`，小写 + 连字符
- `blog/index.md` 是 Blog 首页，列出全部文章
- frontmatter 使用 `type: blog`，`tags` 至少包含 `blog`
- 每篇至少 2 个出站 `[[wikilinks]]`
- 文章是叙述性内容，不替代 workflow / concept 页面；技术细节仍以对应 wiki 页面为准

## Workflow Pages

可复现的操作性工作流，存放在 `workflows/<name>/` 目录下。

### 目录规范

```
workflows/<workflow-name>/
├── <name>.md          ← 主文档（必需，与目录同名，folder note 约定）
├── scripts/           ← 可执行脚本（可选）
├── references/        ← 参考材料（可选）
└── assets/            ← 图表/截图（可选）
```

### 主文档模板（`<name>.md`）

- **一句话概述**: 这个 workflow 做什么
- **环境/前置条件**: 在哪运行、依赖什么
- **步骤**: 按 Phase 编号，每步有可执行的命令
- **常见坑**: 按频率排序，有症状+解法
- **验证**: 怎么确认做对了

### 命名规则

- 目录名: `小写-连字符` (e.g. `anime-ass-font-embed`)
- 主文档文件名必须与目录同名（folder note 约定），这样 `[[name]]` 在 Obsidian 和 Quartz 里都能解析
- `workflows/index.md` 是 workflows 目录的首页
- 不跟 concepts/entities 共用文件，每个 workflow 独立文件夹

### 参考资料

若 workflow 引用了外部文档（如工具 documentation），将所需的 `.md` 下载到 `references/`，并在文件头标注来源 URL：

```markdown
<!-- source: https://example.com/docs/xxx.md -->
```

## Update Policy

当新信息与已有内容冲突时：
1. 检查日期 — 新资料通常取代旧资料
2. 如果确实矛盾，同时记录两种观点并标注日期和来源
3. 在 frontmatter 中标记: `contradictions: [page-name]`
4. 在 lint 报告中标记供人工审核

## Maintenance

- **定期 lint**: 检查孤立页面、断链、过期内容
- **日志轮转**: log.md 超过 500 条时重命名为 `log-YYYY.md`
- **索引更新**: 每次新增页面必须更新 index.md

## 🔒 脱密规则

本仓库可能公开，所有页面必须遵守以下脱敏规则：

| 信息类型 | 替换为 | 示例 |
|---------|--------|------|
| 内网 IP 前缀 | `<LAN>.` | `192.168.100.77` → `<LAN>.77` |
| 外网域名后缀 | `<DOMAIN>` | `hermes.example.qzz.io` → `hermes.<DOMAIN>` |
| API 密钥 / Token | `<REDACTED>` | `sk-xxx` → `<REDACTED>` |

**不脱敏**：端口号（如 `:8787`）、邮箱、通用路径（如 `/mnt/smb/`）

**检测方式**: 提交前用 `grep -rn '192\\.168\\.100\\|qzz\\.io\\|sk-[a-zA-Z0-9]' workflows/ concepts/ entities/` 扫描。
