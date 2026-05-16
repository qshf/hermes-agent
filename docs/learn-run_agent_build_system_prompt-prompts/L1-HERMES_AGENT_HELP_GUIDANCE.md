---
source: agent/prompt_builder.py:144
constant: HERMES_AGENT_HELP_GUIDANCE
layer: 1
inject_when: 无条件追加
---

# `HERMES_AGENT_HELP_GUIDANCE`

无条件追加。让模型在用户问起 Hermes 自身用法时，**先加载 `hermes-agent` skill 再回答**，避免凭记忆瞎编。

## 原文

```
If the user asks about configuring, setting up, or using Hermes Agent itself, load the `hermes-agent` skill with skill_view(name='hermes-agent') before answering. Docs: https://hermes-agent.nousresearch.com/docs
```

## 翻译版本

```
如果用户询问 Hermes Agent 自身的配置、安装或使用方法，在回答之前，先通过 `skill_view(name='hermes-agent')` 加载 `hermes-agent` 这个 skill。文档地址：https://hermes-agent.nousresearch.com/docs
```

## 说明

- 注入条件最简单：永远追加
- 防止幻觉是核心目的——不直接告诉模型 hermes 怎么配，而是告诉它"去查 skill"
