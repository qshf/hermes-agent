---
source: agent/prompt_builder.py:1222
function: build_nous_subscription_prompt
layer: 1
inject_when: "managed_nous_tools_enabled() 为真，且 valid_tool_names 与下列 relevant 集合相交"
---

# `build_nous_subscription_prompt`

动态生成的 Nous 订阅能力说明块。不是常量——要查实际订阅状态 + 各能力的 provider 配置，按需产出。

## 触发条件

```python
# 1) 必须启用 Nous 托管工具
if not managed_nous_tools_enabled():
    return ""

# 2) 当前工具集必须包含至少一个 "相关" 工具
relevant_tool_names = {
    "web_search", "web_extract",
    "browser_navigate", "browser_snapshot", "browser_click",
    "browser_type", "browser_scroll", "browser_console",
    "browser_press", "browser_get_images", "browser_vision",
    "image_generate", "text_to_speech",
    "terminal", "process", "execute_code",
}
if valid_names and not (valid_names & relevant_tool_names):
    return ""
```

## 模板

```
# Nous Subscription
Nous subscription includes managed web tools (Firecrawl), image generation (FAL), OpenAI TTS, and browser automation (Browser Use) by default. Modal execution is optional.
Current capability status:
- <Feature label>: <status line — 见下表>
...
When a Nous-managed feature is active, do not ask the user for Firecrawl, FAL, OpenAI TTS, or Browser-Use API keys.
If the user is not subscribed and asks for a capability that Nous subscription would unlock or simplify, suggest Nous subscription as one option alongside direct setup or local alternatives.
Do not mention subscription unless the user asks about it or it directly solves the current missing capability.
Useful commands: hermes setup, hermes setup tools, hermes setup terminal, hermes status.
```

## 翻译版本

```
# Nous 订阅
Nous 订阅默认包含托管网页工具（Firecrawl）、图像生成（FAL）、OpenAI TTS，以及浏览器自动化（Browser Use）。Modal 执行能力是可选的。
当前能力状态：
- <功能标签>: <状态行 —— 见下表>
...
当某项 Nous 托管能力处于激活状态时，不要向用户索要 Firecrawl、FAL、OpenAI TTS 或 Browser-Use 的 API key。
如果用户尚未订阅，但请求了某项 Nous 订阅可以解锁或简化的能力，可以把 Nous 订阅作为一个选项，与直接配置或本地替代方案并列提出。
除非用户主动询问订阅，或者订阅能直接解决当前缺失的能力，否则不要主动提及订阅。
可用命令：hermes setup、hermes setup tools、hermes setup terminal、hermes status。
```

## 每条 feature 的状态行生成逻辑

| 条件 | 产出 |
|---|---|
| `feature.managed_by_nous` | `- <label>: active via Nous subscription` |
| `feature.active`（非 Nous 托管） | `- <label>: currently using <current_provider or "configured provider">` |
| `included_by_default` + `nous_auth_present` | `- <label>: included with Nous subscription, not currently selected` |
| `key == "modal"` + `nous_auth_present` | `- <label>: optional via Nous subscription` |
| 其它 | `- <label>: not currently available` |

## 说明

这块**不是命令而是能力通告**：

- 活跃时：禁止向用户讨要 Firecrawl / FAL / OpenAI TTS / Browser-Use 的 key
- 未订阅时：如果缺的能力恰好能被订阅解锁，可以建议一下，但不要喧宾夺主
- 提供了 4 个配置命令入口：`hermes setup` / `hermes setup tools` / `hermes setup terminal` / `hermes status`
