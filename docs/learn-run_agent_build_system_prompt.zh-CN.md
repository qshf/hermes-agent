# 学习笔记：`_build_system_prompt` 如何拼出 7 层 system prompt

> 对应源码：[run_agent.py:5613](../run_agent.py#L5613)
> 依赖工厂：[agent/prompt_builder.py](../agent/prompt_builder.py)（各 `build_*` 函数的实现见 [learn-prompt_builder.zh-CN.md](./learn-prompt_builder.zh-CN.md)）

## 〇、一张图看全貌

```mermaid
flowchart TD
    subgraph Entry["调用时机（3 处）"]
        E1["首次对话前\nrun_agent.py:10069"]
        E2["context 压缩后重建\nrun_agent.py:11684"]
        E3["其余所有轮次\n直接复用 _cached_system_prompt"]
    end

    subgraph Layers["prompt_parts 拼装顺序"]
        L1["① 身份\nSOUL.md → DEFAULT_AGENT_IDENTITY"]
        L1b["① 附加\nHERMES_AGENT_HELP_GUIDANCE（静态）"]
        L1c["① 附加\ntool_guidance 块（按 valid_tool_names）"]
        L1d["① 附加\nCOMPUTER_USE_GUIDANCE（可选）"]
        L2["② 用户/网关 system_message\n（调用方传入，可为 None）"]
        L3["③ 持久记忆\n_memory_store → memory + user 两块\n+ _memory_manager（外部插件）"]
        L4["④ Skills 索引\nbuild_skills_system_prompt()"]
        L5["⑤ 上下文文件\nbuild_context_files_prompt()"]
        L6["⑥ 时间戳\nnow + session_id + model + provider"]
        L6b["⑥ 附加\nalibaba model 修正（可选）"]
        L7["⑦ 平台提示\nbuild_environment_hints()\n+ PLATFORM_HINTS[platform]"]
    end

    subgraph Output["输出"]
        O["'\\n\\n'.join(p.strip() for p in prompt_parts if p.strip())"]
    end

    Entry --> Layers --> Output
    L1 --> L1b --> L1c --> L1d --> L2 --> L3 --> L4 --> L5 --> L6 --> L6b --> L7
```

**图解**：

**调用时机** — `_build_system_prompt` 不是每轮都跑。首次对话前调一次，结果缓存到 `self._cached_system_prompt`；只有 context 压缩事件（对话历史被压缩）才触发重建。这是 prefix cache 命中率的关键——system prompt 在整个 session 内保持字节级稳定。

**`prompt_parts`** — 一个普通 Python list，每层 `append` 一个字符串片段。最后 `"\n\n".join(p.strip() for p in prompt_parts if p.strip())` 把空块自动过滤掉。

---

## 一、7 层逐层详解

### 层 ① 身份 + 静态引导块（[L5630](../run_agent.py#L5630)）

```python
if self.load_soul_identity or not self.skip_context_files:
    _soul_content = load_soul_md()
    if _soul_content:
        prompt_parts = [_soul_content]
        _soul_loaded = True

if not _soul_loaded:
    prompt_parts = [DEFAULT_AGENT_IDENTITY]

prompt_parts.append(HERMES_AGENT_HELP_GUIDANCE)

tool_guidance = []
if "memory"        in self.valid_tool_names: tool_guidance.append(MEMORY_GUIDANCE)
if "session_search" in self.valid_tool_names: tool_guidance.append(SESSION_SEARCH_GUIDANCE)
if "skill_manage"  in self.valid_tool_names: tool_guidance.append(SKILLS_GUIDANCE)
if "kanban_show"   in self.valid_tool_names: tool_guidance.append(KANBAN_GUIDANCE)
if tool_guidance:
    prompt_parts.append(" ".join(tool_guidance))

if "computer_use" in self.valid_tool_names:
    prompt_parts.append(COMPUTER_USE_GUIDANCE)
```

**身份二选一**：优先 `~/.hermes/SOUL.md`（用户自定义人格），缺失则用硬编码的 `DEFAULT_AGENT_IDENTITY`。`_soul_loaded` 标志位会传给层 ⑤，避免 SOUL.md 被二次注入。

**`HERMES_AGENT_HELP_GUIDANCE`**：无条件追加，告诉模型"用户问 hermes 本身怎么用时，加载 `hermes-agent` skill，别瞎编"。

**`tool_guidance` 块**：按 `valid_tool_names` 有条件追加，4 个引导块拼成一个字符串一起 append（`" ".join`）。`KANBAN_GUIDANCE` 只在 kanban dispatcher 派生的子进程里出现（`HERMES_KANBAN_TASK` env var 控制）。

**`COMPUTER_USE_GUIDANCE`**：内容是多段落，单独 append 而不合并进 `tool_guidance`。

**`nous_subscription_prompt` + `TOOL_USE_ENFORCEMENT_GUIDANCE`**（[L5670](../run_agent.py#L5670)）：严格来说也属于层 ① 的"静态引导"范畴，但有各自的条件：
- `build_nous_subscription_prompt`：仅 Nous 托管工具启用时产出内容
- `TOOL_USE_ENFORCEMENT_GUIDANCE`：由 `config.yaml::agent.tool_use_enforcement` 控制（`auto` 模式只对 gpt/codex/gemini/gemma/grok 注入）；命中后还会按模型名追加 `GOOGLE_MODEL_OPERATIONAL_GUIDANCE` 或 `OPENAI_MODEL_EXECUTION_GUIDANCE`

---

### 层 ② 用户/网关 system_message（[L5710](../run_agent.py#L5710)）

```python
if system_message is not None:
    prompt_parts.append(system_message)
```

**唯一来自外部调用方的层**。CLI 直接传 `None`；gateway 平台（Telegram/Discord/Slack 等）会传平台级的 system prompt。`ephemeral_system_prompt` **不在这里**——它在 API 调用时才注入，不进缓存。

---

### 层 ③ 持久记忆（[L5713](../run_agent.py#L5713)）

```python
if self._memory_store:
    if self._memory_enabled:
        mem_block = self._memory_store.format_for_system_prompt("memory")
        if mem_block:
            prompt_parts.append(mem_block)
    if self._user_profile_enabled:
        user_block = self._memory_store.format_for_system_prompt("user")
        if user_block:
            prompt_parts.append(user_block)

if self._memory_manager:
    _ext_mem_block = self._memory_manager.build_system_prompt()
    if _ext_mem_block:
        prompt_parts.append(_ext_mem_block)
```

**三个子块**，各有独立开关：
- `memory`：用户的 memory 条目（`/memory` 工具写入的内容）
- `user`：USER.md 用户画像
- `_memory_manager`：外部 memory 插件（MemGPT 等），追加在内置 memory 之后

---

### 层 ④ Skills 索引（[L5733](../run_agent.py#L5733)）

```python
has_skills_tools = any(name in self.valid_tool_names
                       for name in ['skills_list', 'skill_view', 'skill_manage'])
if has_skills_tools:
    avail_toolsets = {toolset for toolset in
                      (get_toolset_for_tool(t) for t in self.valid_tool_names) if toolset}
    skills_prompt = build_skills_system_prompt(
        available_tools=self.valid_tool_names,
        available_toolsets=avail_toolsets,
    )
if skills_prompt:
    prompt_parts.append(skills_prompt)
```

**条件**：只有 skill 工具本身已加载才注入索引（没有工具就没必要列 skill 目录）。`build_skills_system_prompt` 内部有双层缓存（LRU + 磁盘 snapshot），详见 [learn-prompt_builder.zh-CN.md §3.2](./learn-prompt_builder.zh-CN.md)。

---

### 层 ⑤ 上下文文件（[L5751](../run_agent.py#L5751)）

```python
if not self.skip_context_files:
    _context_cwd = os.getenv("TERMINAL_CWD") or None
    context_files_prompt = build_context_files_prompt(
        cwd=_context_cwd, skip_soul=_soul_loaded)
    if context_files_prompt:
        prompt_parts.append(context_files_prompt)
```

**两个关键参数**：
- `cwd`：gateway 模式下用 `TERMINAL_CWD` 而非 `os.getcwd()`，避免把 hermes-agent 仓库自己的 AGENTS.md 注入进去（会白白浪费 ~10k token）
- `skip_soul=_soul_loaded`：层 ① 已加载 SOUL.md 时传 `True`，防止 SOUL 内容在 prompt 里出现两次

`build_context_files_prompt` 内部按优先级链加载：`.hermes.md` → `AGENTS.md` → `CLAUDE.md` → `.cursorrules`，首个命中即返回，详见 [learn-prompt_builder.zh-CN.md §3.3](./learn-prompt_builder.zh-CN.md)。

---

### 层 ⑥ 时间戳（[L5762](../run_agent.py#L5762)）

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

时间戳**冻结在 prompt 构建时刻**，不随对话轮次变化——这是 prefix cache 稳定的前提。

**alibaba 修正**（[L5776](../run_agent.py#L5776)）：alibaba Coding Plan API 无论请求什么模型都返回 `glm-4.7`，这里额外 append 一段"你真实的 model 是 X"来修正模型的自我认知。

---

### 层 ⑦ 平台提示（[L5787](../run_agent.py#L5787)）

```python
_env_hints = build_environment_hints()
if _env_hints:
    prompt_parts.append(_env_hints)

platform_key = (self.platform or "").lower().strip()
if platform_key in PLATFORM_HINTS:
    prompt_parts.append(PLATFORM_HINTS[platform_key])
elif platform_key:
    from gateway.platform_registry import platform_registry
    _entry = platform_registry.get(platform_key)
    if _entry and _entry.platform_hint:
        prompt_parts.append(_entry.platform_hint)
```

**两个子块**：
- `build_environment_hints()`：检测 WSL/Termux/Docker/SSH 等运行环境，注入路径和 shell 提示，详见 [learn-prompt_builder.zh-CN.md §3.1](./learn-prompt_builder.zh-CN.md)
- `PLATFORM_HINTS[platform_key]`：按 gateway 平台（whatsapp/slack/discord/telegram…）注入消息格式约束；内置字典未命中时走插件 `platform_registry`

---

## 二、拼装结果

```python
return "\n\n".join(p.strip() for p in prompt_parts if p.strip())
```

所有层用**双换行**分隔，空块自动跳过。典型 system prompt 长度 8–15k 字符，取决于 AGENTS.md 大小和已装 skill 数量。

---

## 三、缓存策略与 prefix cache

```mermaid
flowchart LR
    A["对话第 1 轮"] -->|"_cached_system_prompt 为空"| B["调用 _build_system_prompt()"]
    B --> C["结果存入 _cached_system_prompt"]
    C --> D["对话第 2–N 轮\n直接复用缓存"]
    D -->|"context 压缩事件"| B
```

**为什么要缓存**：Anthropic / OpenAI 的 prompt cache 要求 system prompt 在多轮对话中字节级不变才能命中缓存前缀。每轮重建会导致时间戳变化，cache 永远 miss。所以 `_build_system_prompt` 只在 session 开始和 context 压缩后才跑，其余轮次直接用 `_cached_system_prompt`。

**`ephemeral_system_prompt` 为什么不在这里**：它是每轮可变的（比如注入当前工具列表的动态描述），放进缓存会破坏 prefix cache。它在 `_build_api_kwargs` 里单独处理，不经过本函数。

---

## 四、快速定位各层代码

| 层 | 行号 | 关键符号 |
|---|---|---|
| ① 身份 | [L5630](../run_agent.py#L5630) | `load_soul_md` / `DEFAULT_AGENT_IDENTITY` / `tool_guidance` |
| ① 工具强制 | [L5670](../run_agent.py#L5670) | `build_nous_subscription_prompt` / `TOOL_USE_ENFORCEMENT_GUIDANCE` |
| ② system_message | [L5710](../run_agent.py#L5710) | `system_message is not None` |
| ③ 记忆 | [L5713](../run_agent.py#L5713) | `_memory_store` / `_memory_manager` |
| ④ Skills | [L5733](../run_agent.py#L5733) | `build_skills_system_prompt` |
| ⑤ 上下文文件 | [L5751](../run_agent.py#L5751) | `build_context_files_prompt` / `skip_soul` |
| ⑥ 时间戳 | [L5762](../run_agent.py#L5762) | `_hermes_now` / `timestamp_line` |
| ⑦ 平台提示 | [L5787](../run_agent.py#L5787) | `build_environment_hints` / `PLATFORM_HINTS` |
| 最终拼接 | [L5804](../run_agent.py#L5804) | `"\n\n".join(...)` |

---

## 附录：提示词原文

7 层拼装里所有**静态常量**与**动态函数**的原文 + 注入条件 + 说明，按"层号-常量名"逐个抽成了独立文件，放在 [learn-run_agent_build_system_prompt-prompts/](learn-run_agent_build_system_prompt-prompts/) 目录下。索引见 [learn-run_agent_build_system_prompt-prompts/README.md](learn-run_agent_build_system_prompt-prompts/README.md)。

按层快速跳转：

- **层 ①**
  - [L1-DEFAULT_AGENT_IDENTITY.md](learn-run_agent_build_system_prompt-prompts/L1-DEFAULT_AGENT_IDENTITY.md)
  - [L1-HERMES_AGENT_HELP_GUIDANCE.md](learn-run_agent_build_system_prompt-prompts/L1-HERMES_AGENT_HELP_GUIDANCE.md)
  - [L1-MEMORY_GUIDANCE.md](learn-run_agent_build_system_prompt-prompts/L1-MEMORY_GUIDANCE.md)
  - [L1-SESSION_SEARCH_GUIDANCE.md](learn-run_agent_build_system_prompt-prompts/L1-SESSION_SEARCH_GUIDANCE.md)
  - [L1-SKILLS_GUIDANCE.md](learn-run_agent_build_system_prompt-prompts/L1-SKILLS_GUIDANCE.md)
  - [L1-KANBAN_GUIDANCE.md](learn-run_agent_build_system_prompt-prompts/L1-KANBAN_GUIDANCE.md)
  - [L1-COMPUTER_USE_GUIDANCE.md](learn-run_agent_build_system_prompt-prompts/L1-COMPUTER_USE_GUIDANCE.md)
  - [L1-TOOL_USE_ENFORCEMENT_GUIDANCE.md](learn-run_agent_build_system_prompt-prompts/L1-TOOL_USE_ENFORCEMENT_GUIDANCE.md)
  - [L1-OPENAI_MODEL_EXECUTION_GUIDANCE.md](learn-run_agent_build_system_prompt-prompts/L1-OPENAI_MODEL_EXECUTION_GUIDANCE.md)
  - [L1-GOOGLE_MODEL_OPERATIONAL_GUIDANCE.md](learn-run_agent_build_system_prompt-prompts/L1-GOOGLE_MODEL_OPERATIONAL_GUIDANCE.md)
  - [L1-build_nous_subscription_prompt.md](learn-run_agent_build_system_prompt-prompts/L1-build_nous_subscription_prompt.md)
- **层 ⑥**
  - [L6-timestamp.md](learn-run_agent_build_system_prompt-prompts/L6-timestamp.md)
- **层 ⑦**
  - [L7-build_environment_hints.md](learn-run_agent_build_system_prompt-prompts/L7-build_environment_hints.md)
  - [L7-WSL_ENVIRONMENT_HINT.md](learn-run_agent_build_system_prompt-prompts/L7-WSL_ENVIRONMENT_HINT.md)
  - [L7-WINDOWS_BASH_SHELL_HINT.md](learn-run_agent_build_system_prompt-prompts/L7-WINDOWS_BASH_SHELL_HINT.md)
  - [L7-PLATFORM_HINTS-messaging.md](learn-run_agent_build_system_prompt-prompts/L7-PLATFORM_HINTS-messaging.md)
  - [L7-PLATFORM_HINTS-workspace.md](learn-run_agent_build_system_prompt-prompts/L7-PLATFORM_HINTS-workspace.md)

层 ②③④⑤ 的文本不是常量，而是**运行时拼接**（用户传的 `system_message`、memory block、filtered skills、SOUL/AGENTS/.cursorrules 内容），没有可归档原文——详见主文档对应章节。
