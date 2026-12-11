# Changelog

All notable changes to the Kaede Wiki.

---

## [2026-12-11]

### Added
- **Hermes 事件钩子** workflow (`workflows/hermes-event-hooks/`) — 四套 hook 体系、事件分级、配置与授权流程、常见坑
- **Impeccable 设计钩子** workflow (`workflows/impeccable-design-hooks/`) — 项目级 skill + 插件 hook 安装、5 个 hook 配方与验证
- **Blog 栏目** (`blog/`) — `blog/index.md` + 两篇技术博客
- **我给自己的 agent 装了五个 hook，然后它把我拦住了** (`blog/hermes-hooks.md`)
- **给 Obsidian 知识库选静态站点，我最后用了 Quartz 5** (`blog/quartz-wiki.md`)

### Changed
- `workflows/homelab-network/README.md`：网络概览与节点表更新为 ROS CHR + daed/honk 现状；新增「外部 VPS（LA）」与静态博客镜像恢复步骤
- 清理 homelab 页面中残留的字面量行号，修正 `clash.lan` / `op.lan` / 远程访问方式
- **workflow 主文档改为 folder-note 约定**：`<name>/<name>.md`，`workflows/README.md` → `workflows/index.md`，`[[name]]` 在 Obsidian / Quartz 均可解析

### Security
- 新增页面按脱敏规则处理（内网 IP → `<LAN>.`，域名 → `<DOMAIN>`，密钥 → `<REDACTED>`）

---

## [2026-06-03]

### Added
- **Wiki initialized** — SCHEMA.md, index.md, log.md, 目录结构
- **动漫 ASS 字体嵌入** workflow (`workflows/anime-ass-font-embed/`)
- **Homelab 内网拓扑** workflow (`workflows/homelab-network/`)
- **README.md** — 仓库入口 + workflows/ 目录索引
- **参考资料**: mkvmerge 命令、字幕语言码、cloudflared 参考、Caddy 参考

### Changed
- 动漫 ASS 字体嵌入 Workflow 精简：移除媒体库管理 + 隧道稳定性

### Refactored
- 引入 `workflows/` 目录规范，每个 workflow 一个独立文件夹
- `concepts/anime-workflow.md` → `workflows/anime-ass-font-embed/README.md`

### Security
- 全仓库脱密：IP 前缀 → `<LAN>.`，域名后缀 → `*.<DOMAIN>`，API Key → `<REDACTED>`
- SCHEMA.md 新增 🔒 脱密规则章节
- log.md 残留敏感信息二次清理
