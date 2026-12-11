---
title: Hermes 事件钩子（Event Hooks）
created: 2026-12-11
updated: 2026-12-11
type: workflow
tags: [devops, tool, workflow]
sources: []
---

# Hermes 事件钩子（Event Hooks）

> 在 agent 生命周期的固定节点插入自定义逻辑：拦截工具调用、自动格式化、审计日志、注入上下文、改写回复。
> 本文是 [[impeccable-design-hooks]] 的底层机制说明，也是 [[homelab-network]] 运维自动化的扩展点。

## 环境 / 前置

- Hermes Agent（CLI / Gateway / Desktop 均可）
- Shell hook 需要脚本可执行；Python 插件 hook 需要 `~/.hermes/plugins/<name>/`
- 配置写入 `config.yaml`，**agent 不能直接改**（安全策略拒绝写 config 文件），必须用 `hermes config set`
- Profile 级路径：`~/.hermes/profiles/<profile>/plugins`、`hooks`、`agent-hooks`

## 四套体系

| 系统 | 定义位置 | 语言 / 生效范围 |
|---|---|---|
| Shell hooks | `config.yaml` 的 `hooks:` 块 → 脚本路径 | 任意语言；CLI + Gateway + Desktop/TUI/dashboard |
| Plugin hooks | `plugins/<name>/plugin.yaml` 的 `provides_hooks:` + `__init__.py` 的 `register(ctx)` | Python，进程内 |
| Gateway hooks | `hooks/<name>/HOOK.yaml` + `handler.py` 的 `handle(event_type, context)` | Python，仅 Gateway |
| Outbound webhooks | `config.yaml` 的 `hooks.outbound:` | 推送 HTTP 端点 |

四者最终都走同一个 `invoke_hook(name, **kwargs)` 调度器。

## 事件分级

| 级别 | 事件 | 能做什么 |
|---|---|---|
| 否决 / 改写 | `pre_tool_call` | 阻断（exit 2 / `decision:block`）、改参数（`action:modify`）、放行 |
| 否决（非工具） | `pre_llm_call`、`pre_gateway_dispatch`、`pre_verify` | 拦本轮推理、丢弃/改写来信、要求继续验证 |
| 变换 | `transform_tool_result`、`transform_llm_output`、`transform_terminal_output` | 替换内容（第一个非 None 生效） |
| 纯观察 | `post_tool_call`、`on_session_*`、`agent:step`、`subagent_*` | 返回值被忽略，只能记日志/发通知 |

## Shell hook 协议

```yaml
hooks:
  pre_tool_call:
    - matcher: "terminal|write_file"   # 仅工具类事件支持
      command: "~/.hermes/agent-hooks/guard.sh"
      timeout: 10                       # 默认 60，上限 300
      fail_closed: true                 # 仅 pre_tool_call；脚本失败即阻断
```

- stdin 收 JSON：`{hook_event_name, tool_name, tool_input, session_id, cwd, profile, extra}`
- stdout 回 JSON：`{"decision":"block","reason":...}`、`{"action":"modify","args":{...}}`、`{"context":...}`
- **exit code 2 = 阻断**，只对 `pre_tool_call` 生效（Claude Code / Cursor 方言）
- 首次运行按 `(event, command)` 征求同意，记在 `~/.hermes/profiles/<profile>/shell-hooks-allowlist.json`
- 脚本以主人完整用户权限运行；默认 fail-open，只有 `pre_tool_call` + `fail_closed` 才把失败当阻断

## 实战配方

### 1. 危险命令护栏

```bash
#!/usr/bin/env bash
set -u
payload=$(cat)
tool=$(jq -r '.tool_name // empty' <<<"$payload")
cmd=$(jq -r '.tool_input.command // empty' <<<"$payload")
[ "$tool" = "terminal" ] || exit 0

block() { printf '%s\n' "$1" >&2; exit 2; }

[[ "$cmd" =~ mkfs(\.[a-z0-9]+)?[[:space:]] ]] && block "拒绝 mkfs"
[[ "$cmd" =~ dd[[:space:]].*of=/dev/(sd|nvme|hd|vd) ]] && block "拒绝 dd 写裸盘"
[[ "$cmd" =~ (qm|pct)[[:space:]]+destroy[[:space:]] ]] && block "销毁操作需人工确认"
exit 0
```

### 2. 工具审计日志

```bash
#!/usr/bin/env bash
set -u; umask 077
payload=$(cat)
mkdir -p "$HOME/.hermes/profiles/<profile>/logs"
jq -c --arg ts "$(date -u +%FT%TZ)" \
  '{ts:$ts, tool:.tool_name, cwd:.cwd, input:((.tool_input//{})|tostring|.[0:2000])}' \
  <<<"$payload" >>"$HOME/.hermes/profiles/<profile>/logs/tool-audit.jsonl"
exit 0
```

### 3. 注入上下文（pre_llm_call）

```bash
#!/usr/bin/env bash
gw=$(ip route get 1.1.1.1 2>/dev/null | sed -n 's/.* via \([0-9.]*\).*/\1/p' | head -1)
now=$(TZ=Asia/Shanghai date '+%F %T')
jq -nc --arg c "[环境事实] 北京时间 $now；默认网关 ${gw:-未知}。" '{context:$c}'
```

### 4. 回复脱敏（插件）

```python
def register(ctx):
    ctx.register_hook("transform_llm_output", redact, hold_stream=True)
```

`hold_stream=True` 防止流式输出先露出原文；回调返回 `None` 表示不修改。

## 配置与授权（无 UI 时的做法）

```bash
export HERMES_PROFILE=<profile>

# 写配置：值是 JSON，经 yaml.safe_load 解析
hermes config set hooks.pre_tool_call \
  '[{"matcher":"terminal","command":"/abs/path/guard.sh","timeout":10,"fail_closed":true}]'

# 授权（没有 CLI approve 命令）：用 venv python 调内部函数
cd ~/.hermes/hermes-agent
.venv/bin/python -c "from agent.shell_hooks import _record_approval as r; r('pre_tool_call','/abs/path/guard.sh')"
```

## 常见坑

1. **事件名拼错不报错**：只在日志里打 `unknown hook event`，hook 静默不触发。以 `VALID_HOOKS` 为准。
2. **matcher 只对 `pre_tool_call` / `on_tool_start` / `post_tool_call` 有意义**，其他事件填了不会过滤。
3. **hook 会在当前活动会话里很快生效**，且 matcher 匹配整条命令文本——自测时写「包含被拦字符串」的命令会被自己的护栏拦住，改成脚本文件执行。
4. **`hermes hooks test` 的合成 payload 没有真实 `tool_input`**，依赖命令内容的 hook 会直接 exit 0，别误判为不生效。
5. **改脚本后 doctor 会报 mtime drift**：`revoke(cmd)` + `_record_approval(...)` 刷新，审批不会自动失效但会告警。
6. **`transform_llm_output` 不带 `hold_stream`**：流式下用户先看到原文再被替换；回调抛错会暂扣整条回复。
7. **transform 类是「取第一个非 None」**，不要假设只有自己一个订阅者。
8. **Gateway hooks 无沙箱、无首次授权**：把 `HOOK.yaml` 放进目录就是 opt-in，第三方来源先读 `handler.py`。
9. **`pre_command` 在 v1 是观察者**，返回值被忽略，不能用来阻断。

## 验证

```bash
hermes hooks list            # 配置 + matcher + 授权状态
hermes hooks test <event>    # 合成 payload 试跑
hermes hooks doctor          # 可执行位 / 授权 / mtime / JSON / 超时
hermes plugins list          # 插件型 hook
```

## 参考

- 权威事件表：`~/.hermes/hermes-agent/hermes_cli/plugins.py` → `VALID_HOOKS`
- 官方文档：`~/.hermes/hermes-agent/website/docs/user-guide/features/hooks.md`
- 相关：[[impeccable-design-hooks]]（插件型 hook 实例）、[[homelab-network]]（运维场景）
