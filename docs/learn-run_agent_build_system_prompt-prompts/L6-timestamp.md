---
source: run_agent.py:5762
layer: 6
inject_when: 无条件追加
---

# 层 ⑥ 时间戳块

不是常量，是用 `_hermes_now()` + 配置项动态拼接的字符串。**首次构建时冻结**，整个 session 内不变（这是 prefix cache 命中的前提）。

## 生成代码

```python
now = _hermes_now()
timestamp_line = f"Conversation started: {now.strftime('%A, %B %d, %Y %I:%M %p')}"
if self.pass_session_id and self.session_id:
    timestamp_line += f"\nSession ID: {self.session_id}"
if self.model:
    timestamp_line += f"\nModel: {self.model}"
if self.provider:
    timestamp_line += f"\nProvider: {self.provider}"
prompt_parts.append(timestamp_line)
```

## 模板

```
Conversation started: <Weekday>, <Month> <DD>, <YYYY> <HH>:<MM> <AM|PM>
Session ID: <uuid>           # 可选：pass_session_id 为真且 session_id 非空
Model: <model name>          # 可选：self.model 非空
Provider: <provider name>    # 可选：self.provider 非空
```

## 翻译版本

```
会话开始时间：<星期>, <月份> <DD>, <YYYY> <HH>:<MM> <上午|下午>
Session ID: <uuid>           # 可选：pass_session_id 为真且 session_id 非空
Model: <model name>          # 可选：self.model 非空
Provider: <provider name>    # 可选：self.provider 非空
```

## 示例输出

```
Conversation started: Wednesday, May 14, 2026 09:42 AM
Session ID: 550e8400-e29b-41d4-a716-446655440000
Model: claude-opus-4-7
Provider: anthropic
```

## 示例翻译

```
会话开始时间：星期三，2026 年 5 月 14 日 上午 09:42
Session ID: 550e8400-e29b-41d4-a716-446655440000
Model: claude-opus-4-7
Provider: anthropic
```

## Alibaba 模型修正（同层附加）

源码 [run_agent.py:5776](../../run_agent.py#L5776)。Alibaba Coding Plan API 不论请求什么模型都返回 `glm-4.7`，需要附加一段"你真实的模型是 X"修正自我认知。条件触发 + 仅当真实模型与 API 返回不一致时追加。

## 说明

为什么时间戳要冻结？

- Anthropic / OpenAI 的 prompt cache 要求 system prompt 字节级一致才能命中前缀
- 如果每轮重建，时间戳会变 → cache 永远 miss
- 所以 `_build_system_prompt` 只在 session 开始 + context 压缩后才跑，其余轮次直接用 `_cached_system_prompt`
