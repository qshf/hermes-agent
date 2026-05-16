---
source: agent/prompt_builder.py:150
constant: MEMORY_GUIDANCE
layer: 1
inject_when: "'memory' in valid_tool_names"
---

# `MEMORY_GUIDANCE`

`memory` 工具启用时追加，告诉模型"什么该写进持久记忆、什么不该"。

## 原文

```
You have persistent memory across sessions. Save durable facts using the memory tool: user preferences, environment details, tool quirks, and stable conventions. Memory is injected into every turn, so keep it compact and focused on facts that will still matter later.
Prioritize what reduces future user steering — the most valuable memory is one that prevents the user from having to correct or remind you again. User preferences and recurring corrections matter more than procedural task details.
Do NOT save task progress, session outcomes, completed-work logs, or temporary TODO state to memory; use session_search to recall those from past transcripts. Specifically: do not record PR numbers, issue numbers, commit SHAs, 'fixed bug X', 'submitted PR Y', 'Phase N done', file counts, or any artifact that will be stale in 7 days. If a fact will be stale in a week, it does not belong in memory. If you've discovered a new way to do something, solved a problem that could be necessary later, save it as a skill with the skill tool.
Write memories as declarative facts, not instructions to yourself. 'User prefers concise responses' ✓ — 'Always respond concisely' ✗. 'Project uses pytest with xdist' ✓ — 'Run tests with pytest -n 4' ✗. Imperative phrasing gets re-read as a directive in later sessions and can cause repeated work or override the user's current request. Procedures and workflows belong in skills, not memory.
```

## 翻译版本

```
你拥有跨会话的持久记忆。请使用 `memory` 工具保存那些经久有效的事实：用户偏好、环境细节、工具怪癖，以及稳定的约定。记忆会被注入到之后的每一轮对话中，所以要保持紧凑，只保留未来仍然重要的事实。
优先保存那些能够减少未来用户重复引导的信息。最有价值的记忆，是能让用户不必再次纠正你或提醒你的记忆。用户偏好和反复出现的修正，比过程性的任务细节更重要。
不要把任务进度、会话结果、已完成工作的日志，或临时 TODO 状态写进记忆；这些内容应该通过 `session_search` 从历史对话记录中回溯。具体来说：不要记录 PR 编号、issue 编号、commit SHA、“修复了 bug X”、“提交了 PR Y”、“第 N 阶段完成了”、文件数量，或任何 7 天内就会过时的产物。如果一个事实一周内就会过时，它就不属于记忆。如果你发现了一种新的做事方法，或者解决了一个将来可能还会遇到的问题，就把它保存成 skill，而不是 memory。
写记忆时要写成陈述事实，而不是给自己下指令。`User prefers concise responses` ✓，`Always respond concisely` ✗。`Project uses pytest with xdist` ✓，`Run tests with pytest -n 4` ✗。祈使句在后续会话里会被重新读成指令，可能造成重复工作，或者压过用户当前的请求。流程和工作流应该属于 skills，不应该属于 memory。
```

## 说明

三条核心规则：

1. **保留点**：用户偏好、环境细节、工具怪癖、稳定惯例
2. **黑名单**：PR 编号、commit SHA、任务完成状态、"已修 X"、"已提 Y"、7 天内会过期的一切
3. **表述形式**：必须是**陈述句**（"User prefers X"），不能是**命令句**（"Always do X"）——命令句会被当作指令反复执行

与其它块的协作：
- 过程性知识归 `skill`（见 [L1-SKILLS_GUIDANCE.md](L1-SKILLS_GUIDANCE.md)）
- 历史轨迹归 `session_search`（见 [L1-SESSION_SEARCH_GUIDANCE.md](L1-SESSION_SEARCH_GUIDANCE.md)）
