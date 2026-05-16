# `_build_system_prompt` 用到的提示词原文（附录）

> 配套文档：[../learn-run_agent_build_system_prompt.zh-CN.md](../learn-run_agent_build_system_prompt.zh-CN.md)
> 原始来源：[agent/prompt_builder.py](../../agent/prompt_builder.py)

这里把 7 层 system prompt 拼装过程中所有**静态文本常量**和**动态生成函数**逐个抽出来，按 `层号-常量名.md` 单独存档，方便直接对照原文 / 复用 / Diff。

除结构说明外，各子文档现在统一尽量提供两部分：
- `原文`：源码里的英文提示词或模板
- `翻译版本`：面向中文阅读的对应译文，便于快速理解语义与约束

## 为什么只有层 ①⑥⑦？

因为只有这三层是**静态文本常量**——可以从源码里抽出来作为"原文"归档。其余几层的内容是**运行时拼出来的**，没有可冻结的模板：

| 层 | 内容来源 | 为什么没单独文件 |
|---|---|---|
| ② `system_message` | 调用方传进来的字符串 | 由调用 `_build_system_prompt` 的代码决定（CLI / gateway / 子 agent 各自不同），不是 `prompt_builder.py` 里的常量 |
| ③ 记忆块 | `_memory_store` / `_memory_manager` 当下读出的用户记忆条目 | 内容是用户数据，每个 session 不同，没有"模板原文"可抽 |
| ④ Skills 索引 | `build_skills_system_prompt()` 按 frontmatter 过滤后拼接 SKILL.md 文件内容 | 文本就是 `~/.hermes/skills/<name>/SKILL.md` 自身——直接看原 skill 文件即可，复制到这里只会变成镜像 |
| ⑤ 上下文文件 | `build_context_files_prompt()` 读 SOUL.md / AGENTS.md / .cursorrules / CLAUDE.md 等 | 内容是用户工作区里的文件——同上，归档成附录会立刻和源文件不同步 |

层 ①⑥⑦ 的内容写死在 `agent/prompt_builder.py` / `run_agent.py` 里，配什么模型 / 什么平台 / 什么工具集才决定**注入哪一段**，但每段文本本身是固定的——所以值得单独归档。层 ②③④⑤ 想看实际注入了什么，需要直接查运行期数据，不在本附录范围。

## 索引

### 层 ① 身份 + 静态引导块

| 文件 | 注入条件 | 源码 |
|---|---|---|
| [L1-DEFAULT_AGENT_IDENTITY.md](L1-DEFAULT_AGENT_IDENTITY.md) | 没有 `~/.hermes/SOUL.md` 时使用 | [prompt_builder.py:134](../../agent/prompt_builder.py#L134) |
| [L1-HERMES_AGENT_HELP_GUIDANCE.md](L1-HERMES_AGENT_HELP_GUIDANCE.md) | 无条件追加 | [prompt_builder.py:144](../../agent/prompt_builder.py#L144) |
| [L1-MEMORY_GUIDANCE.md](L1-MEMORY_GUIDANCE.md) | `memory` 工具启用 | [prompt_builder.py:150](../../agent/prompt_builder.py#L150) |
| [L1-SESSION_SEARCH_GUIDANCE.md](L1-SESSION_SEARCH_GUIDANCE.md) | `session_search` 工具启用 | [prompt_builder.py:173](../../agent/prompt_builder.py#L173) |
| [L1-SKILLS_GUIDANCE.md](L1-SKILLS_GUIDANCE.md) | `skill_manage` 工具启用 | [prompt_builder.py:179](../../agent/prompt_builder.py#L179) |
| [L1-KANBAN_GUIDANCE.md](L1-KANBAN_GUIDANCE.md) | `kanban_show` 工具启用（Kanban dispatcher 子进程） | [prompt_builder.py:188](../../agent/prompt_builder.py#L188) |
| [L1-COMPUTER_USE_GUIDANCE.md](L1-COMPUTER_USE_GUIDANCE.md) | `computer_use` 工具启用 | [prompt_builder.py:362](../../agent/prompt_builder.py#L362) |
| [L1-TOOL_USE_ENFORCEMENT_GUIDANCE.md](L1-TOOL_USE_ENFORCEMENT_GUIDANCE.md) | `auto` 模式 + 模型名命中（gpt/codex/gemini/gemma/grok）；或显式 `force` | [prompt_builder.py:254](../../agent/prompt_builder.py#L254) |
| [L1-OPENAI_MODEL_EXECUTION_GUIDANCE.md](L1-OPENAI_MODEL_EXECUTION_GUIDANCE.md) | 模型名含 `gpt` / `codex` 时追加 | [prompt_builder.py:277](../../agent/prompt_builder.py#L277) |
| [L1-GOOGLE_MODEL_OPERATIONAL_GUIDANCE.md](L1-GOOGLE_MODEL_OPERATIONAL_GUIDANCE.md) | 模型名含 `gemini` / `gemma` 时追加 | [prompt_builder.py:339](../../agent/prompt_builder.py#L339) |
| [L1-build_nous_subscription_prompt.md](L1-build_nous_subscription_prompt.md) | `managed_nous_tools_enabled()` 为真，且工具列表与 Nous 托管能力相交 | [prompt_builder.py:1222](../../agent/prompt_builder.py#L1222) |

### 层 ⑥ 时间戳

| 文件 | 注入条件 | 源码 |
|---|---|---|
| [L6-timestamp.md](L6-timestamp.md) | 无条件追加（首次构建时冻结） | [run_agent.py:5762](../../run_agent.py#L5762) |

### 层 ⑦ 环境 / 平台提示

| 文件 | 注入条件 | 源码 |
|---|---|---|
| [L7-build_environment_hints.md](L7-build_environment_hints.md) | 无条件调用，按运行环境产出文本 | [prompt_builder.py:736](../../agent/prompt_builder.py#L736) |
| [L7-WSL_ENVIRONMENT_HINT.md](L7-WSL_ENVIRONMENT_HINT.md) | `is_wsl()` 为真 | [prompt_builder.py:599](../../agent/prompt_builder.py#L599) |
| [L7-WINDOWS_BASH_SHELL_HINT.md](L7-WINDOWS_BASH_SHELL_HINT.md) | Windows 本地后端，且非 WSL | [prompt_builder.py:644](../../agent/prompt_builder.py#L644) |
| [L7-PLATFORM_HINTS-messaging.md](L7-PLATFORM_HINTS-messaging.md) | `platform_key` 命中 messaging 平台键 | [prompt_builder.py:411](../../agent/prompt_builder.py#L411) |
| [L7-PLATFORM_HINTS-workspace.md](L7-PLATFORM_HINTS-workspace.md) | `platform_key` 命中 workspace / 其他平台键 | [prompt_builder.py:411](../../agent/prompt_builder.py#L411) |

## 命名规则

- `L<层号>-<常量名>.md`：直接对应 7 层结构里的某个常量
- 函数（`build_*`）按函数名同样命名为 `L<层号>-<函数名>.md`
- `PLATFORM_HINTS` 字典条目较多，按 messaging / workspace 拆成两个文件

## 维护提示

源码改了 → 这里要同步。检查清单：

1. `agent/prompt_builder.py` 顶部新增/重命名常量 → 增加同名文件 + 在本 README 表格里加一行
2. `PLATFORM_HINTS` 增删平台 → 改对应的 messaging/workspace 文件
3. `run_agent.py::_build_system_prompt` 拼装顺序变化 → 父文档 [learn-run_agent_build_system_prompt.zh-CN.md](../learn-run_agent_build_system_prompt.zh-CN.md) 同步
