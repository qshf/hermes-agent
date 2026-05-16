---
source: agent/prompt_builder.py:173
constant: SESSION_SEARCH_GUIDANCE
layer: 1
inject_when: "'session_search' in valid_tool_names"
---

# `SESSION_SEARCH_GUIDANCE`

`session_search` 工具启用时追加。补足 `MEMORY_GUIDANCE` 黑名单留出的"历史轨迹检索"通道。

## 原文

```
When the user references something from a past conversation or you suspect relevant cross-session context exists, use session_search to recall it before asking them to repeat themselves.
```

## 翻译版本

```
当用户提到过去对话中的某件事，或者你怀疑存在相关的跨会话上下文时，应先用 `session_search` 把它找回来，再去要求用户重复说明。
```

## 说明

- 一句话规则，篇幅最小的引导块
- 与 [L1-MEMORY_GUIDANCE.md](L1-MEMORY_GUIDANCE.md) 互补：memory 存"长期事实"，session_search 翻"历史会话"
