---
title: Impeccable 设计钩子（design hooks）
created: 2026-12-11
updated: 2026-12-11
type: workflow
tags: [devops, tool, workflow]
sources: []
---

# Impeccable 设计钩子

> 给编码 agent 装一套「设计 lint」：改 UI 文件时自动检测对比度、图片裂链、设计系统漂移，并把发现回灌给模型。
> 机制说明见 [[hermes-event-hooks]]；本文记录在本机的落地方式与验证结果。

## 环境 / 前置

- Node.js ≥ 18（本机 v24）
- Hermes 项目级 skill **只在 git 仓库里加载**：目标目录必须先 `git init`，再 `hermes skills trust <path>`
- 插件装到 profile：`~/.hermes/profiles/<profile>/plugins/impeccable-design-hook`
- 安装器支持 `--providers=hermes`，项目内落地 `.hermes/skills/impeccable`

## 安装步骤

```bash
mkdir -p ~/design && cd ~/design
git init -q

npx impeccable install --providers=hermes --scope=project --yes
npx impeccable hooks on                 # 写 .impeccable/config.json
hermes skills trust ~/design            # 项目 skill 需要信任才会加载
hermes plugins enable impeccable-design-hook
npx impeccable doctor --json            # 无 findings 即通过
```

- 装完项目里会多出 `.hermes/skills/impeccable/`（SKILL.md + reference）和 `.impeccable/`（config）
- Hermes 没有 command-hook manifest，安装器用插件形式接入，声明两个钩子：
  - `transform_tool_result`：`write_file` / `patch` 后跑检测器，把 findings 附到工具结果
  - `pre_verify`：回合结束前深扫本会话改过的所有 UI 文件
- 引擎二进制在 `~/.impeccable/bin/<version>/impeccable`，插件 fail-open（报错/超时都不挡路）

## 本机同时装的 5 个 hook

| # | 功能 | 位置 | 事件 |
|---|---|---|---|
| 1 | 危险命令护栏 | `agent-hooks/guard.sh` | `pre_tool_call`（fail_closed） |
| 2 | 自动格式化 | `agent-hooks/format.sh` | `post_tool_call`（write_file\|patch） |
| 3 | 工具审计日志 | `agent-hooks/audit.sh` | `post_tool_call`（全部工具） |
| 4 | 回复脱敏 | `plugins/secret-redact/` | `transform_llm_output` + hold_stream |
| 5 | 环境事实注入 | `agent-hooks/context.sh` | `pre_llm_call` |

### guard.sh 要点

- `qm stop 444` 直接拦（群晖必须 `qm shutdown`）
- `rm -rf /`、`mkfs`、`dd of=/dev/sd*`、`qm/pct destroy`、`curl | sh` 拦截
- 放行 `/root/xxx` 这类具体路径；exit 2 + stderr 作为原因回给 agent

### format.sh 要点

- 按扩展名分流：`.py` → `black`；前端文件 → `prettier`
- 工具不存在时静默 exit 0；不处理 `.md` / `.yaml`，避免文档被重排

### audit.sh 要点

- JSONL 追加，`umask 077`，输入截断 2000 字符
- 落盘路径 `~/.hermes/profiles/<profile>/logs/tool-audit.jsonl`

### secret-redact 要点

- `hold_stream=True`，保证用户不会先看到未脱敏原文
- 覆盖 `sk-*`、GitHub token、AWS key、`key=value` 形式、`Authorization: Bearer`、私钥块
- 未命中返回 `None`，交给下一个订阅者

### context.sh 要点

- 每轮注入「北京时间 + 默认网关 + profile」，避免模型靠记忆猜当前出口
- 只读 `ip route`，不访问网络

## 常见坑

1. **项目级 skill 需要 git + trust**：没有 `.git` 时 Hermes 不会加载 `.hermes/skills`，表现为 `/impeccable` 命令不存在。
2. **`hooks on` 可能提示 "No design harness is wired"**：那是在找 Claude 的 `.claude/skills`，Hermes 看的是 `hooks status` 里的 `wiring .hermes: wired`。
3. **agent 不能直接改 config.yaml**：用 `hermes config set` 写 `hooks:` 块，授权用 `_record_approval`（详见 [[hermes-event-hooks]]）。
4. **格式化工具需预装**：`black`（uv tool）与 `prettier`（npm -g），否则 format.sh 是空操作。
5. **审计日志会一直增长**：`tool-audit.jsonl` 需要定期轮转/清空。
6. **fail_closed 的护栏脚本要简单**：脚本自身出错会导致所有 terminal 调用被拒；改坏时先 `hermes hooks revoke` 解围。
7. **护栏的 matcher 匹配整条命令文本**：自测命令里包含被拦字符串会被误伤，改成脚本文件执行。

## 验证

```bash
# 护栏
printf '%s' '{"tool_name":"terminal","tool_input":{"command":"qm stop 444"}}' | guard.sh; echo $?   # 2
printf '%s' '{"tool_name":"terminal","tool_input":{"command":"rm -rf /root/foo"}}' | guard.sh; echo $? # 0

# 格式化：写一个乱格式的 .py，几秒后读回应已重排
# 脱敏：导入插件模块调 _redact()，检查 sk-*/Bearer 被替换

hermes hooks doctor          # 四条 shell hook 全绿
hermes plugins list | grep secret-redact
```

## 维护

```bash
hermes hooks revoke <脚本路径>        # 撤销授权
hermes plugins disable impeccable-design-hook
hermes plugins disable secret-redact
# 项目内关闭检测：.impeccable/config.json → hook.enabled = false
```

## 参考

- 官方：`https://impeccable.style/`（安装器 `npx impeccable`）
- 本机 skill：`~/.hermes/profiles/<profile>/skills/devops/hermes-event-hooks/`
- 相关：[[hermes-event-hooks]]、[[homelab-network]]
