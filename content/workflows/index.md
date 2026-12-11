# Kaede Wiki — Workflows

> 枫（Kaede）的操作工作流知识库。每个 workflow 一个目录，包含步骤、脚本、常见坑。

## 目录

| Workflow | 一句话 |
|----------|--------|
| [anime-ass-font-embed](anime-ass-font-embed/) | MKV + ASS 字幕 + 字体 → 单文件封装 |
| [hermes-event-hooks](hermes-event-hooks/) | Hermes 事件钩子：四套体系、事件分级、配置授权 |
| [homelab-network](homelab-network/) | 家庭实验室完整拓扑：节点、域名、运维操作 |
| [impeccable-design-hooks](impeccable-design-hooks/) | Impeccable 设计检测 + 5 个 Hermes hook 落地 |

## 结构

```
workflows/<name>/
├── <name>.md       ← 主文档（与目录同名，folder note 约定）
├── scripts/        ← 可执行脚本（可选）
├── references/     ← 参考材料（可选）
└── assets/         ← 图表/截图（可选）
```

## 规范

- **目录名**: 小写 + 连字符
- **每个 `<name>.md`**: 包含环境、步骤、常见坑、验证方法
- **提交身份**: Kaede `<hermes@rx98.qzz.io>`
- **脱密**: IP → `<LAN>.X`，域名 → `*.<DOMAIN>`，API Key → `<REDACTED>`
- 详见仓库根目录 `SCHEMA.md`
