# 学习笔记：`run_agent.py` 做了什么

> 目的：帮你快速读懂 hermes-agent 的"心脏"——[run_agent.py](../run_agent.py)。全文 1.5 万行，但骨架只有一条主循环 + 一堆"护城河"。先抓住骨架，再按需跳进细节。

## 〇、一张图看全貌

```mermaid
flowchart TB
    subgraph Caller["① 调用方（CLI / Gateway / TUI / 子 agent）"]
        U["② user_message"]
    end

    subgraph Agent["AIAgent（run_agent.py）"]
        direction TB
        I3["③ __init__<br/>探测 api_mode<br/>装 toolsets / callbacks"]
        I4["④ _ensure_db_session<br/>开 / 恢复 SQLite 会话"]
        I5["⑤ run_conversation<br/>（主循环入口）"]
        I6["⑥ _build_api_kwargs<br/>打包 messages + 工具 schema"]
        I7["⑦ _interruptible_streaming_api_call<br/>流式调 LLM"]
        I8["⑧ _execute_tool_calls<br/>→ _invoke_tool<br/>分发每个 tool_call"]
        I9["⑨ _persist_session<br/>_save_trajectory"]
    end

    subgraph External["外部依赖"]
        E1["Ⓐ agent/prompt_builder.py<br/>拼 system prompt"]
        E2["Ⓑ skills/**/SKILL.md"]
        E3[("Ⓒ 模型 API<br/>OpenAI / Anthropic<br/>Bedrock / Codex…")]
        E4["Ⓓ tools/registry.py"]
        E5["Ⓔ tools/*.py"]
        E6[("Ⓕ ~/.hermes/state.db")]
    end

    U --> I3
    I3 -. 构造时调一次 .-> E1
    E1 -. 扫描 .-> E2
    I3 --> I4 --> I5
    I5 --> I6 --> I7 --> E3
    E3 -- tool_calls --> I8
    E3 -- 纯文本 --> I9
    I8 --> E4 --> E5
    E5 -. 结果回填 messages .-> I5
    I9 --> E6
    I9 --> U
```

**图解（每个编号对着图看）**：

**① 调用方** —— CLI（`hermes chat`）、gateway（Telegram / Discord / Slack 等）、TUI、或父 agent 通过 `delegate_task` 派生的子 agent。它们的共同点是都持有一个 `AIAgent` 实例。

**② user_message** —— 一条字符串。不管从哪个渠道进来的消息，最终都归一成这种最朴素的形式再喂给 Agent。

**③ `__init__`** —— 构造阶段做三件事：
- 根据 `provider` + `base_url` **嗅探 api_mode**（决定走 OpenAI / Anthropic / Codex / Bedrock 哪套协议）
- 按 `enabled_toolsets` / `disabled_toolsets` 过滤出这个 agent 能用的工具集
- 把各种 callback（streaming、工具进度、中断等）挂上
- 触发 `prompt_builder` 去 **Ⓐ / Ⓑ** 拼一次 system prompt

**④ `_ensure_db_session`** —— 每次 `run_conversation` 开头都调。首次会建一条新会话记录，续话则从 **Ⓕ SQLite** 读回之前的 messages 和 system prompt（见图里 `I9 → Ⓕ` 那条写入路径的对应读取）。

**⑤ `run_conversation`** —— **主循环入口**，图里所有箭头围绕它转。它本身不调模型也不跑工具，只是"调度员"：打包请求 → 发给 LLM → 收结果 → 分叉到 ⑧ 或 ⑨。

**⑥ `_build_api_kwargs`** —— 把当前 messages 和可用工具的 JSON schema 打包成一个请求字典。按 api_mode 分叉：
- `chat_completions` → `{"messages": ..., "tools": ...}`
- `anthropic_messages` → 加 `cache_control` 标签
- `codex_responses` / `bedrock_converse` → 各自的协议格式

**⑦ `_interruptible_streaming_api_call`** —— 流式发请求到 **Ⓒ 模型 API**。流式除了能推 delta 给前端，还能做 90 秒 stale 检测。

**Ⓒ → ⑧ / ⑨ 分叉** —— 模型返回有两种形态：
- 带 `tool_calls` → 进 **⑧** 工具分发层（见后面 3.3 的详细图）
- 只有文本 → 进 **⑨** 收尾环节

**⑧ `_execute_tool_calls` → `_invoke_tool`** —— 并发或顺序跑完工具。非内置工具最终都查 **Ⓓ 注册表** 找到实现函数，再调 **Ⓔ** 里真正的工具代码。工具结果**虚线回到 ⑤**，意味着回到循环顶再调一次模型。

**⑨ `_persist_session`** —— 把最终 messages 写回 **Ⓕ**（保证中断或崩溃后还能续话），然后把结果返回给 **①**。

**读图要点**：
1. **⑤ ↔ Ⓒ ↔ ⑧** 三个节点之间的循环是整个系统的"心脏"。模型每说一次话，Agent 都要决定"这轮完了没"。
2. **所有虚线都是"只做一次"**（构造时或循环结束时）；**实线都可能走多轮**。
3. **Ⓒ 模型** 是唯一的外部不可控因素，Agent 里大部分防御性代码（见 3.4）都是为了处理它的各种失败模式。

## 一、它是什么

一个带工具调用能力的 AI Agent 运行器。外部使用者只需要：

```python
from run_agent import AIAgent
agent = AIAgent(base_url="...", model="anthropic/claude-opus-4.6")
reply = agent.chat("帮我查下 Python 3.13 有啥新特性")
```

内部会：**搭好上下文 → 调模型 → 如果模型要调工具就执行 → 把结果喂回模型 → 循环到模型只输出文本为止 → 把整个会话落盘**。

## 二、文件骨架（先建立坐标系）

| 区段 | 行号 | 作用 |
|---|---|---|
| Import + 环境初始化 | 1–120 | `hermes_bootstrap`（Windows UTF-8 修复）、懒加载 `OpenAI` 类、加载 `~/.hermes/.env` |
| 辅助类 | 193–324 | [_SafeWriter](../run_agent.py#L193)（stdio 抗破管道崩溃）、[IterationBudget](../run_agent.py#L283)（父/子 agent 共享的调用次数预算） |
| 模块级工具函数 | 377–1026 | 工具批次能否并行、多模态判定、消息消毒（代理字符、非 ASCII、坏 JSON 修复）、图像剥离、provider 专用 headers |
| **`class AIAgent`** | **1028–15221** | **核心类，下面分层讲** |
| `main()` | 15223+ | 直接 `python run_agent.py` 的 CLI 入口（用 `fire`） |

## 三、`AIAgent` 核心类：按职责分四层

### 3.1 构造与配置层（`__init__`, line 1051）

参数表巨长（100+ 项），可以分成几组记：

- **模型/Provider 路由**：`base_url` / `api_key` / `provider` / `api_mode` / `model` / `fallback_model` / `credential_pool`
- **调用预算与控制**：`max_iterations` / `tool_delay` / `iteration_budget`
- **工具集范围**：`enabled_toolsets` / `disabled_toolsets`
- **回调系统**（给 gateway/TUI 实时推流用的）：`stream_delta_callback` / `tool_progress_callback` / `thinking_callback` / `clarify_callback` / `step_callback` 等十几个
- **会话与上下文**：`session_id` / `session_db` / `platform` / `user_id` / `chat_id` / `skip_context_files` / `skip_memory`
- **文件快照**：`checkpoints_enabled` / `checkpoint_max_*`

`__init__` 最关键的一段是 **`api_mode` 自动嗅探**（line 1204+）：根据 `provider` 和 `base_url` 的域名后缀，自动判断要走哪套 API 协议：

- `chat_completions`（OpenAI 兼容，默认）
- `codex_responses`（ChatGPT backend / xAI）
- `anthropic_messages`（api.anthropic.com、第三方 `/anthropic` 结尾端点）
- `bedrock_converse`（AWS Bedrock）

这层决定了后面 `_build_api_kwargs` 和流处理代码要分支到哪条路径。

### 3.2 主循环层：`run_conversation` (line 11438)

这是整个类最核心的方法，返回：

```python
{
  "final_response": str | None,
  "messages": List[Dict],      # 完整消息历史（含工具结果）
  "api_calls": int,
  "completed": bool,
  "partial": bool,             # True 表示非正常结束
  "error": str (可选),
}
```

#### 主循环伪代码（line 11863 起）

```python
api_call_count = 0
while (api_call_count < max_iterations and budget.remaining > 0) or grace_call:
    # 1. 预检：用户中断 / 预算耗尽 → break
    # 2. 触发 step_callback（gateway 用）
    # 3. 组装 api_kwargs = _build_api_kwargs(api_messages)
    #    → 会处理：prefill、图像、tool schema、reasoning 参数、Anthropic prompt cache
    # 4. 调模型：_interruptible_streaming_api_call / _interruptible_api_call
    #    → 超时 / 心跳 / 失败会自动走 credential_pool 或 fallback_model
    # 5. 解析 assistant_message
    # 6. 如果 tool_calls 非空：
    #      6.1 校验工具名是否在 valid_tool_names（不在就尝试 _repair_tool_call 自动纠正）
    #      6.2 校验 arguments 是不是合法 JSON（不是就尝试 _repair_tool_call_arguments）
    #      6.3 追加 assistant_message 到 messages
    #      6.4 _execute_tool_calls(...) → 把每个工具的 result 以 role="tool" 追加到 messages
    #      continue  # 回到循环顶再调一次模型
    #    否则（纯文本输出）：
    #      设置 final_response = assistant_message.content
    #      break
# 循环后：持久化会话、保存轨迹、触发 nudge（memory / skill）
return {...}
```

#### 主循环流程图

```mermaid
flowchart TD
    A1(["① 进入 run_conversation(user_message)"]) --> A2["② 预处理<br/>_sanitize_surrogates 清坏字符<br/>重置 _invalid_tool_retries 等计数器<br/>_hydrate_todo_store(history)<br/>messages.append(user_msg)"]
    A2 --> A3["③ 构建/读取 system prompt<br/>首次: _build_system_prompt()<br/>续话: session_db.get_session() 读回缓存"]
    A3 --> A4{"④ while 条件<br/>api_call_count &lt; max_iterations<br/>AND iteration_budget.remaining &gt; 0"}

    A4 -- 否 --> A5["⑤ _handle_max_iterations<br/>再调一次让模型收尾"]
    A5 --> A15

    A4 -- 是 --> A6{"⑥ self._interrupt_requested?<br/>(用户按 ESC / 发新消息)"}
    A6 -- 是 --> A15
    A6 -- 否 --> A7["⑦ step_callback(count, prev_tools)<br/>(gateway 用来推状态给前端)"]

    A7 --> A8["⑧ _build_api_kwargs(messages)<br/>打包 messages + tools schema<br/>+ reasoning + Anthropic prompt_cache"]
    A8 --> A9["⑨ _interruptible_streaming_api_call<br/>流式调 LLM, 90s 无 delta 判 stale"]

    A9 -- HTTP 错/限流 --> A10{"⑩ 可恢复?<br/>_swap_credential 换 key<br/>或 _try_activate_fallback 切备用模型"}
    A10 -- 是 --> A8
    A10 -- 否 --> A16(["return partial"])

    A9 -- 得到 assistant_message --> A11{"⑪ assistant_message.tool_calls 非空?"}
    A11 -- 否 --> A12["⑫ final_response =<br/>assistant_message.content"]
    A12 --> A15

    A11 -- 是 --> A13["⑬ 校验 + 修复<br/>_repair_tool_call(name)<br/>_repair_tool_call_arguments(args)<br/>messages.append(assistant_msg)"]
    A13 -- 3 次修复失败 --> A16
    A13 -- OK --> A14["⑭ _execute_tool_calls<br/>执行并以 role=tool 追加结果到 messages"]
    A14 --> A4

    A15["⑮ 收尾<br/>_persist_session(messages)<br/>_save_trajectory (if save_trajectories)<br/>_memory_nudge / _skill_nudge"]
    A15 --> A17(["return {final_response, messages, completed, ...}"])
```

**图解（按编号对着图看）**：

**① 进入 `run_conversation(user_message)`** —— 整个循环的入口。`chat()` 只是它的一层薄壳。

**② 预处理** —— 循环真正开始前的防御性清理：
- `_sanitize_surrogates(user_message)`：用户从 Word / Google Docs 粘贴过来的文本可能带孤立的 UTF-16 代理字符，OpenAI SDK 序列化会炸，这里先扫一遍
- 重置 `_invalid_tool_retries` / `_invalid_json_retries` / `_empty_content_retries` 等一堆计数器，确保本轮从干净状态开始
- `_hydrate_todo_store(conversation_history)`：gateway 每条消息都会新建一个 AIAgent 实例，`self._todo_store` 是空的，得从历史消息里最近一条 `todo` 工具结果还原状态
- 把 user 消息追加到 `messages = [...]`

**③ 构建/读取 system prompt** —— 首轮调 [_build_system_prompt](../run_agent.py#L5613)（拼 SOUL.md + AGENTS.md + 技能清单）；后续轮次直接从 `session_db.get_session(session_id)["system_prompt"]` 读回来。**这是关键优化**：Anthropic prompt cache 要求 prompt 字节完全一致，重建可能因为内存里新写入的条目导致 cache miss。

**④ while 判定** —— 两个条件必须同时满足：单轮硬上限 `max_iterations`（默认 90）**和**父子 agent 共享的 `iteration_budget`。父 agent 调 `delegate_task` 派生子 agent 时，子 agent 继承同一个 budget 对象，避免一个子 agent 把总预算吃光。

**⑤ _handle_max_iterations** —— 预算耗尽不是直接失败，而是再发一次请求，告诉模型"你还有最后一次机会，给个总结吧"，如果模型还调工具就直接返回 partial。

**⑥ 中断检查** —— 用户在 UI 按 ESC 或者 gateway 收到了新消息，会把 `self._interrupt_requested = True`。循环每轮开头都查一次，查到就直奔 ⑮ 收尾。

**⑦ step_callback** —— 一个可选回调（CLI 不用，gateway 会挂）。把"第几轮、上一轮调了哪些工具"推给前端做 UI 更新。注意它在 `_build_api_kwargs` **之前**触发，这样前端能先看到"开始思考"状态。

**⑧ _build_api_kwargs** —— 把当前 messages 和工具 schema 打包成 provider 特定的请求字典。这里会按 `api_mode` 分叉：
- `chat_completions` → 标准 OpenAI 格式
- `anthropic_messages` → 附加 `cache_control` 标记做 prompt caching
- `codex_responses` → 转成 Responses API 的 `input` 格式
- `bedrock_converse` → 转 Bedrock 协议

**⑨ _interruptible_streaming_api_call** —— 发请求。流式的两个好处：
1. 可以把 delta 推给 `stream_delta_callback`（TUI 实时打字机效果）
2. **90 秒没收到任何数据就判定 stale，主动 abort**。非流式路径做不了这个健康检查，subagent 模式下模型卡住会一直挂

**⑩ 可恢复?** —— HTTP 错 / 限流 / 模型 overloaded 时：
- 优先 `_swap_credential`：从 `credential_pool` 拿下一个 API key 重试（同 provider）
- 实在不行 `_try_activate_fallback`：切到配置里 `fallback_model` 指定的备用模型（比如主 Opus 挂了降级到 Sonnet）
- 都失败才返回 partial

**⑪ tool_calls 非空?** —— LLM 这轮输出分两种：只有文本、或者带 `tool_calls`。

**⑫ final_response 设定** —— 纯文本说明模型答完了，存 `final_response` 跳到 ⑮ 收尾。

**⑬ 校验 + 修复** —— 工具调用容易出两种错：
- 工具名不存在（模型幻觉）：`_repair_tool_call` 用拼写近似 / `camelCase ↔ snake_case` / 去掉 `_tool` 后缀等方式尝试纠正
- arguments 不是合法 JSON：`_repair_tool_call_arguments` 处理单引号、尾随逗号、未转义反斜杠等
- 同一种错连续 3 次修复不了就 return partial，避免死循环

**⑭ _execute_tool_calls** —— 把模型要的工具跑完，结果以 `role: "tool"` 追加回 messages。这是下一张图要详细讲的"工具分发层"。然后回到 ④ 再调一次模型——这次模型看到了工具结果，决定下一步。

**⑮ 收尾** —— 不管从哪个分支进来（⑤ 预算耗尽 / ⑥ 中断 / ⑫ 正常完成）都会走这里：
- `_persist_session`：把完整 messages 写回 `~/.hermes/state.db`
- `_save_trajectory`（如启用）：把本轮写进 `trajectory_samples.jsonl` 用于后续训练 / 评测
- nudge：如果距离上次 memory 回顾超过 N 轮，在下一轮偷偷加个提醒让模型自检 memory

**⑯ return partial** / **⑰ return 正常** —— 两个不同的返回出口，字段都一样，但 `completed` / `partial` 标志不同，调用方据此判断要不要重试或者告警。

**关键直觉**：④ 的 `while` 只有 3 种出法——⑫（模型只输出文本，completed=True）、⑤（预算用完）、⑯（校验失败或不可恢复错误）。其他所有路径最后都汇到 ⑮ 收尾节点，所以 `_persist_session` 永远会被调用，会话不会丢。

#### 读代码的建议顺序

1. **先找那行 `while`**（[L11863](../run_agent.py#L11863)）——锚点
2. **看 `_build_api_kwargs`**（[L9214](../run_agent.py#L9214)）——理解"喂给模型的东西长啥样"
3. **看 `_execute_tool_calls`**（[L10234](../run_agent.py#L10234)）——理解工具怎么被分发
4. 其他细节遇到时再跳进去看

### 3.3 工具分发层

入口是 `_execute_tool_calls` (line 10234)，它只做一件事：**判断能不能并行**。

#### 分发判定图

```mermaid
flowchart TD
    T1(["① 上游：run_conversation 第 ⑭ 步<br/>_execute_tool_calls(assistant_message)"]) --> T2{"② _should_parallelize_tool_batch(tool_calls)<br/>· 全是只读 → 并行<br/>· 有写但路径不重叠 → 并行<br/>· 否则 → 顺序"}

    T2 -- 并行 --> T3["③ _execute_tool_calls_concurrent<br/>ThreadPoolExecutor 同时启多个<br/>结果按原 index 回填"]
    T2 -- 顺序 --> T4["④ _execute_tool_calls_sequential<br/>一个接一个跑<br/>中间可插 tool_delay"]

    T3 --> T5
    T4 --> T5["⑤ _invoke_tool(function_name, function_args)<br/>（单个工具的调用入口）"]

    T5 --> T6{"⑥ plugins.pre_tool_call_block_message<br/>插件要不要拦截？"}
    T6 -- "有 block_message" --> T7["⑦ 返回 {\"error\": block_message}<br/>不执行工具"]
    T6 -- "None（放行）" --> T8{"⑧ function_name 是<br/>内置特殊工具?<br/>todo / memory / session_search<br/>/ clarify / delegate_task"}

    T8 -- 是 --> T9["⑨ 本地分支<br/>todo_tool(store=self._todo_store)<br/>memory_tool(store=self._memory_store)<br/>_dispatch_delegate_task(...)"]
    T8 -- 否 --> T10["⑩ handle_function_call(name, args, ...)<br/>（model_tools.py 里的分发函数）"]

    T10 --> T11["⑪ tools/registry.py<br/>registry.get(name) 查到函数指针"]
    T11 --> T12["⑫ tools/xxx_tool.py 真正执行<br/>terminal_run / web_fetch / vision_analyze / ..."]

    T9 --> T13(["⑬ 返回结果字符串"])
    T12 --> T13
    T7 --> T13

    T13 --> T14["⑭ 外层把结果包成<br/>{role:'tool', tool_call_id:..., content:...}<br/>append 到 messages"]
    T14 --> T15(["⑮ 返回上游 run_conversation<br/>回到主循环 ④ while 顶"])
```

**图解（每个编号对着图看）**：

**① 上游触发** —— 注意这个图的入口**不是孤立存在的**，它是主循环图里 **⑭ 步**进来的：模型这轮吐出了非空 `tool_calls`，校验通过后 `_execute_tool_calls(assistant_message, messages, ...)` 被调用。

**② `_should_parallelize_tool_batch`** —— 核心决策函数（在模块顶端定义，不是类方法）。它扫一遍这批 tool_calls：
- **全是只读工具**（`read` / `grep` / `glob` / `web_fetch` / `session_search` 等）→ 并行
- **有写操作但路径不重叠**（A 写 `/tmp/a`、B 写 `/tmp/b`）→ 仍可并行
- **路径重叠 / 含 `terminal_run` / 含 `delegate_task`** → 顺序

**③ `_execute_tool_calls_concurrent`** —— 用 `ThreadPoolExecutor` 同时提交，但结果通过 `index → future` 的字典**严格按 tool_calls 原顺序回填**到 messages。模型看到的 tool 消息顺序和它下发的一致，避免混乱。

**④ `_execute_tool_calls_sequential`** —— 一个一个跑。两个小功能：
- 中间可以插 `self.tool_delay` 秒的休眠（某些限流 provider 需要）
- 支持运行中途检查 `self._interrupt_requested`，能提前跳出

**⑤ `_invoke_tool`** —— 并发 / 顺序两路都汇聚到这里，是"单个工具执行"的统一入口。

**⑥ 插件拦截** —— 调用 `hermes_cli.plugins.get_pre_tool_call_block_message`：
- 返回 `None` → 继续执行
- 返回字符串 → 这次调用被插件**阻断**（比如企业安全策略拦截"删 /etc"），Agent 拿到 error JSON 喂给模型，模型会看到"哦这个被禁了"然后换个方式

**⑦ 拦截返回** —— 直接产出 `{"error": "..."}` JSON，跳过 ⑧-⑫，进 ⑬。

**⑧ 内置特殊工具判定** —— 5 个工具在 `_invoke_tool` 里有 `if/elif` 硬编码分支：
- `todo` —— 读写 `self._todo_store`（todo 列表）
- `memory` —— 读写 `self._memory_store`（长期 memory）
- `session_search` —— 跨会话检索历史（需要 `self._session_db`）
- `clarify` —— 向用户提问（通过 `self.clarify_callback`）
- `delegate_task` —— 派生子 agent（通过 `_dispatch_delegate_task`）

这些不放 registry 是因为它们要直接访问 agent 实例上的状态（store / callback / db），而 registry 里的工具是纯函数。

**⑨ 本地分支** —— 直接 import 对应的 `*_tool.py` 里的纯函数，把 agent 实例上的 store 作为参数传进去。

**⑩ `handle_function_call`** —— 其他所有工具走这条。这个函数在 [model_tools.py](../model_tools.py)，职责是：按 `effective_task_id` 做工具隔离 / 鉴权 / 注入 session_id 等上下文。

**⑪ `tools/registry.py` 查表** —— registry 是一个 `{tool_name: callable}` 的字典，`tools/*.py` 在 import 时通过 `registry.register(name, handler)` 自注册。`model_tools.py` 顶部会 import 所有 `tools/*.py`，触发这些自注册，所以查表永远能找到。

**⑫ `tools/xxx_tool.py` 执行** —— 真正干活的地方。比如 `terminal_tool.py` 用 `subprocess` 跑命令、`vision_tool.py` 调视觉模型分析图片。

**⑬ 返回结果字符串** —— 三个分支（本地 / 注册表 / 拦截）全都返回字符串，**没有其他形态**。复杂对象也是先 `json.dumps` 成字符串。

**⑭ 包装成 tool 消息** —— 外层把字符串包成 OpenAI 格式的 `{"role": "tool", "tool_call_id": ..., "content": ...}`（并发路径严格按 index 排序后），append 到 messages 列表。

**⑮ 返回主循环** —— 控制权交还给 `run_conversation`，回到主循环图的 **④** 节点，下一轮 `_build_api_kwargs` 就会把刚追加的 tool 结果一起打包给模型看。

**为什么要分并发和顺序**：一轮里模型如果要 `read` 10 个文件，并发能把总耗时从 `10 × 几十毫秒` 压到"最慢那个文件"的耗时。但写操作并发可能导致数据竞争（两个 `edit` 同时改一个文件），所以 ② 用路径重叠做粗粒度互斥。

### 3.4 韧性与可观测性层（杂项，但占了一半代码量）

这一层是为什么文件这么大的原因。都是真实运行中踩过的坑总结出的补丁。读的时候**可以先跳过**，出问题时再回来查：

| 场景 | 相关方法 |
|---|---|
| 输入里有 UTF-16 代理字符（剪贴板粘贴自 Word） | `_sanitize_surrogates` / `_sanitize_messages_surrogates` |
| 模型吐回的 `tool_calls.arguments` 是坏 JSON | `_repair_tool_call_arguments` (L708) |
| 模型幻觉出一个不存在的工具名 | `_repair_tool_call` (L6095) 用拼写/驼峰/snake 变换去匹配 |
| 上游流卡死但 SSE 心跳还在 | `_interruptible_streaming_api_call` 的 90s stale 检测 |
| TCP 连接变僵尸 | `_cleanup_dead_connections` (L6485) |
| 单个 API key 被限流 | `_recover_with_credential_pool` (L7036) 轮转 key |
| 主模型挂了要回退 | `_try_activate_fallback` (L8378) / `_restore_primary_runtime` |
| 上下文快满 | `_compress_context` (L10005) → 轨迹压缩器 |
| 模型输出 think/reasoning 块 | `_strip_think_blocks` / `_extract_reasoning` |
| 用户中途发新消息打断 | `interrupt()` (L5079) + 循环里的 `_interrupt_requested` 检查 |
| 用户想"转向"但不打断 | `steer()` (L5180) 把提示注入下一个工具结果里 |
| 并发子 agent 抢预算 | `IterationBudget` 父子共享 |

可以把这层理解成"**所有这些东西在 prod 里真的会坏，所以这里有专门的代码处理它们**"。

## 四、一个完整的请求是怎么跑起来的（端到端）

以 `agent.chat("帮我列出当前目录的文件")` 为例，串起前面所有章节。

#### 时序图

```mermaid
sequenceDiagram
    autonumber
    participant User as 调用方
    participant Agent as AIAgent
    participant Prompt as prompt_builder
    participant DB as state.db
    participant LLM as 模型 API
    participant Reg as tools/registry
    participant Tool as terminal_tool

    User->>Agent: chat("列出当前目录的文件")
    Agent->>Agent: run_conversation(msg)
    Agent->>DB: _ensure_db_session()
    DB-->>Agent: session_id（新建或恢复）
    Agent->>Prompt: _build_system_prompt()
    Prompt-->>Agent: system_prompt（SOUL+AGENTS+技能）

    Note over Agent: ── 第 1 轮 while 循环 ──
    Agent->>Agent: messages.append(user_msg)
    Agent->>Agent: _build_api_kwargs(messages + tools)
    Agent->>LLM: stream request
    LLM-->>Agent: assistant(tool_calls=[terminal_run])

    Agent->>Agent: _repair_tool_call / _repair_tool_call_arguments
    Agent->>Agent: messages.append(assistant_msg)
    Agent->>Reg: _invoke_tool("terminal_run",{"cmd":"ls"})
    Reg->>Tool: handle_function_call
    Tool-->>Reg: "foo\nbar\nbaz"
    Reg-->>Agent: tool result
    Agent->>Agent: messages.append({role:"tool",content:...})

    Note over Agent: ── 第 2 轮 while 循环 ──
    Agent->>Agent: _build_api_kwargs（含上一轮 tool 结果）
    Agent->>LLM: stream request
    LLM-->>Agent: assistant(text="当前目录有 foo、bar、baz")

    Agent->>Agent: tool_calls 空 → final_response=text, break
    Agent->>DB: _persist_session(messages)
    Agent->>Agent: _save_trajectory（如启用）
    Agent-->>User: {final_response, messages, completed:true, api_calls:2}
```

**图解（每个编号对着图里的 autonumber 看）**：

**① `User → Agent: chat("...")`** —— CLI 或 gateway 调 `AIAgent.chat`，它是个 1 行薄壳，转 `run_conversation`。

**② `Agent → Agent: run_conversation(msg)`** —— 真正的主循环入口，开始对应"主循环流程图"里的 ① 节点。

**③ `Agent → DB: _ensure_db_session()`** —— 确保 SQLite 里有这条会话的记录，对应"全貌图"④。

**④ `DB → Agent: session_id`** —— 新建会话会生成新 id；续话则返回已存在的 id，messages 会从库里恢复。

**⑤ `Agent → Prompt: _build_system_prompt()`** —— 首次才调（后续轮次会跳过这步直接用缓存），对应"主循环流程图"③。

**⑥ `Prompt → Agent: system_prompt`** —— 拼好的 system prompt 字符串，包含 SOUL.md 身份、AGENTS.md 项目说明、按当前 platform 过滤的技能清单。

---

**下面是第 1 轮 while 循环：**

**⑦ `Agent → Agent: messages.append(user_msg)`** —— 把 user_message 入队（只做一次，不是每轮都加）。

**⑧ `Agent → Agent: _build_api_kwargs`** —— 对应"主循环流程图"⑧。把 messages + 工具 schema + reasoning 参数打包。

**⑨ `Agent → LLM: stream request`** —— 对应"主循环流程图"⑨。流式发请求，90s stale 检测在这里做。

**⑩ `LLM → Agent: assistant(tool_calls=[terminal_run])`** —— 模型决定"先看看有啥文件"，吐出 `terminal_run(cmd="ls")`。注意这里还没有任何文本输出，`content` 可能是空字符串或 None。

**⑪ `Agent → Agent: _repair_tool_call / _repair_tool_call_arguments`** —— 对应"主循环流程图"⑬。校验工具名在 `valid_tool_names` 里、arguments 是合法 JSON。本例都通过，`_repair_*` 实际不做任何事。

**⑫ `Agent → Agent: messages.append(assistant_msg)`** —— assistant 消息入 messages。

**⑬ `Agent → Reg: _invoke_tool(...)`** —— 对应"主循环流程图"⑭ 和"分发判定图"⑤。因为只有 1 个工具，`_should_parallelize_tool_batch` 返回"可并发"但等于直接跑。

**⑭ `Reg → Tool: handle_function_call`** —— 对应"分发判定图"⑩ → ⑪ → ⑫。查注册表找到 `terminal_run` 的实现。

**⑮ `Tool → Reg: "foo\nbar\nbaz"`** —— 真正执行 `ls`（通过 `subprocess`），返回 stdout。

**⑯ `Reg → Agent: tool result`** —— 结果字符串回到 Agent。

**⑰ `Agent → Agent: messages.append({role:"tool",...})`** —— 结果包成 tool 消息追加到 messages。**至此第 1 轮循环结束，回到 while 顶**。

---

**下面是第 2 轮 while 循环：**

**⑱ `Agent → Agent: _build_api_kwargs（含上一轮 tool 结果）`** —— 这次 messages 比第 1 轮多了 2 条：assistant 的 tool_calls + tool 结果。模型能看到 `ls` 的输出。

**⑲ `Agent → LLM: stream request`** —— 第 2 次调 LLM。

**⑳ `LLM → Agent: assistant(text="当前目录有 foo、bar、baz")`** —— 这次 `tool_calls` 为空，只有纯文本——模型判定任务完成了。

**㉑ `Agent → Agent: tool_calls 空 → final_response=text, break`** —— 对应"主循环流程图"⑪（否分支）→ ⑫。

---

**收尾：**

**㉒ `Agent → DB: _persist_session(messages)`** —— 对应"主循环流程图"⑮。把完整 messages（含 user + assistant + tool + assistant）写回 SQLite。

**㉓ `Agent → Agent: _save_trajectory（如启用）`** —— 如果 `save_trajectories=True`，把本轮写进 JSONL 文件用于后续训练 / 评测。

**㉔ `Agent → User: {final_response, messages, completed:true, api_calls:2}`** —— 返回完整结果字典给调用方，字段含义见 3.2 节的返回值说明。

---

**关键直觉**：

- 这个例子用了 **2 次 LLM 调用 + 1 次工具执行**。复杂任务（比如"帮我重构这个模块"）可能走几十轮，每轮的规律一样：**LLM 看上轮工具结果 → 决定下一步 → Agent 执行 → 结果喂回 LLM**。
- messages 列表是**只增不减**的（除了上下文压缩那条分支）。每轮都往里 append，LLM 每轮都看到完整历史（或压缩摘要）。
- **第一次 `_build_system_prompt` 之后，system prompt 就固定了**，这是 Anthropic prompt cache 能生效的前提。`_persist_session` 也会把 system prompt 存起来，下次续话直接从 DB 读回，不重拼。

## 五、搞懂它之后，可以往哪些方向延伸

- **Prompt 是怎么拼的** → [agent/prompt_builder.py](../agent/prompt_builder.py)
- **工具怎么注册和被发现** → [tools/registry.py](../tools/registry.py) + [model_tools.py](../model_tools.py) + [toolsets.py](../toolsets.py)
- **会话怎么存的** → [hermes_state.py](../hermes_state.py)
- **多平台接入** → [gateway/run.py](../gateway/run.py)
- **执行环境切换** → [tools/environments/](../tools/environments/)

## 六、读源码的三个提醒

1. **不要试图线性读完 1.5 万行**。抓住 `run_conversation` 主循环，其他方法按"用到时跳进去"的方式读。
2. **很多代码是"防御性的"**，不是业务逻辑。看到一大堆 `try/except` + `sanitize/repair` 别慌，那是产品化过程中踩的坑。
3. **多 provider 意味着多分支**。同一个动作（比如 streaming 调用）会有 chat_completions / codex / anthropic / bedrock 四条路径。先只看一条（建议 `chat_completions`），其他用到再看。
