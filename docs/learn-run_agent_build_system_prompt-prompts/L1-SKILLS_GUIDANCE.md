---
source: agent/prompt_builder.py:179
constant: SKILLS_GUIDANCE
layer: 1
inject_when: "'skill_manage' in valid_tool_names"
---

# `SKILLS_GUIDANCE`

`skill_manage` 工具启用时追加。定义了"什么时候该写 skill、什么时候该改 skill"。

## 原文

```
After completing a complex task (5+ tool calls), fixing a tricky error, or discovering a non-trivial workflow, save the approach as a skill with skill_manage so you can reuse it next time.
When using a skill and finding it outdated, incomplete, or wrong, patch it immediately with skill_manage(action='patch') — don't wait to be asked. Skills that aren't maintained become liabilities.
```

## 翻译版本

```
在完成复杂任务（5 次以上工具调用）、修复棘手错误，或发现一个非平凡工作流之后，用 `skill_manage` 把这套方法保存为 skill，方便下次复用。
如果你在使用某个 skill 时发现它已经过时、不完整或有错误，要立刻用 `skill_manage(action='patch')` 修补它，不要等别人来提醒。得不到维护的 skill 会变成负担。
```

## 说明

两条规则：

1. **新增时机**：完成复杂任务（5+ 工具调用）、修 tricky bug、发现非平凡工作流 → 落成 skill
2. **更新时机**：用 skill 时发现过时/不全/错 → **立即 patch**，不要等用户提醒

与 [L1-MEMORY_GUIDANCE.md](L1-MEMORY_GUIDANCE.md) 最后一句呼应："Procedures and workflows belong in skills, not memory."
