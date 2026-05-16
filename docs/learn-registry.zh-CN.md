# 学习笔记：registry.py 做了什么

> 目的：为 hermes-agent 提供线程安全的工具注册表——工具文件在 import 时自注册，agent 运行时通过注册表查询 schema、过滤可用性、分发调用。全文 563 行，骨架是 1 个核心类 `ToolRegistry` + 1 个数据类 `ToolEntry` + 2 个模块级辅助（AST 扫描 + TTL 缓存）。

---

## 〇、一张图看全貌

```mermaid
flowchart TB
    A["① tools/*.py\n模块加载时调用\nregistry.register()"] -->|"注册"| B["② ToolRegistry\n单例 registry"]
    C["③ discover_builtin_tools()\nAST 静态扫描 → import"] -->|"触发 import"| A
    D["④ model_tools.py\n调用 discover_builtin_tools()"] -->|"启动发现"| C
    B -->|"get_definitions(tool_names)"| E["⑤ OpenAI schema 列表\n传给 LLM"]
    B -->|"dispatch(name, args)"| F["⑥ handler 执行\n返回 JSON 字符串"]
    B -->|"check_fn 过滤"| G["⑦ _check_fn_cached()\n30s TTL 缓存"]
    H["Ⓐ toolsets.py\n_HERMES_CORE_TOOLS 列表"] -->|"提供 tool_names 集合"| E
    I["Ⓑ MCP 动态刷新\nderegister + register"] -->|"nuke-and-repave"| B
```

**图解（每个编号对着图看）**：

**① tools/\*.py** —— 每个工具文件在模块级调用 `registry.register()`，import 即注册，无需显式初始化步骤。这是"自注册"模式的核心：注册逻辑和工具定义放在同一文件，不会出现工具实现存在但忘记注册的情况。

**② ToolRegistry 单例** —— 模块末尾 `registry = ToolRegistry()` 创建全局单例（[registry.py:518](../tools/registry.py#L518)）。所有工具文件 import `from tools.registry import registry` 拿到同一个对象。

**③ discover_builtin_tools()** —— 用 AST 静态扫描 `tools/*.py`，只 import 含顶层 `registry.register(...)` 调用的文件（[registry.py:57](../tools/registry.py#L57)）。纯辅助模块（如 `ansi_strip.py`）不会被误 import。

**④ model_tools.py** —— 上层入口，调用 `discover_builtin_tools()` 触发所有工具的注册，之后通过 `registry.get_definitions()` 获取 schema 传给 LLM。

**⑤ OpenAI schema 列表** —— `get_definitions(tool_names)` 返回 `[{"type": "function", "function": {...}}, ...]` 格式，直接传入 OpenAI API 的 `tools=` 参数。

**⑥ handler 执行** —— `dispatch(name, args)` 找到对应 `ToolEntry.handler`，同步/异步统一处理，所有异常捕获后返回 `{"error": "..."}` JSON 字符串。

**⑦ _check_fn_cached()** —— 工具的 `check_fn`（如"Docker 是否运行"）结果缓存 30 秒，避免每次 `get_definitions()` 都探测外部状态（[registry.py:126](../tools/registry.py#L126)）。

**Ⓐ toolsets.py** —— `_HERMES_CORE_TOOLS` 列表决定哪些工具名传入 `get_definitions()`，是"工具存在于注册表"和"工具暴露给 LLM"之间的开关。

**Ⓑ MCP 动态刷新** —— MCP 服务器发送 `notifications/tools/list_changed` 时，调用 `deregister()` + `register()` 做 nuke-and-repave，`_generation` 计数器递增使上层缓存失效。

**关键直觉**：注册表是被动容器，工具文件主动注册；`toolsets.py` 是过滤器，决定 LLM 能看到什么。

---

## 一、它是什么

`tools/registry.py` 是工具系统的中枢。工具文件 import 时向它注册 schema + handler，agent 运行时向它查询可用工具列表并分发调用。它不依赖任何其他 hermes 模块（循环导入安全），是整个工具链的最底层。

```python
# 工具文件末尾的典型用法
from tools.registry import registry, tool_error

registry.register(
    name="my_tool",
    toolset="my_toolset",
    schema=MY_SCHEMA,
    handler=lambda args, **kw: ...,
    check_fn=lambda: shutil.which("some-binary") is not None,
    emoji="🔧",
)
```

---

## 二、文件骨架（先建立坐标系）

| 区域 | 行范围 | 职责 |
|---|---|---|
| 模块文档 + imports | 1–26 | 说明导入链，声明无循环依赖 |
| `_is_registry_register_call()` | 29–39 | AST 辅助：判断节点是否为 `registry.register(...)` 调用 |
| `_module_registers_tools()` | 42–54 | AST 辅助：扫描文件顶层语句，判断是否需要 import |
| `discover_builtin_tools()` | 57–74 | 扫描 `tools/*.py`，import 自注册模块 |
| `ToolEntry` 数据类 | 77–106 | 单个工具的元数据容器（`__slots__`） |
| `check_fn` TTL 缓存 | 109–148 | 30s 缓存 + 线程锁 + `invalidate_check_fn_cache()` |
| `ToolRegistry` 核心类 | 151–535 | 注册、注销、查询、分发（见 §3） |
| `tool_error` / `tool_result` | 537–563 | handler 返回值序列化辅助函数 |
| 模块级单例 | 518 | `registry = ToolRegistry()` |

---

## 三、ToolRegistry：按职责分四层

### 3.1 构造与状态层（[registry.py:154](../tools/registry.py#L154)）

`__init__` 初始化三个核心数据结构：

- `_tools: Dict[str, ToolEntry]` — 工具名 → 元数据
- `_toolset_checks: Dict[str, Callable]` — toolset 名 → 可用性检查函数
- `_toolset_aliases: Dict[str, str]` — 别名 → 规范 toolset 名

加上一把 `RLock`（可重入，允许同线程嵌套加锁）和 `_generation: int`（单调递增，外层缓存用它判断注册表是否变化）。

所有读操作通过 `_snapshot_state()` / `_snapshot_entries()` 拿稳定快照，避免迭代时被其他线程修改。

### 3.2 注册与注销层

**Diagram B — register / deregister 流程**

```mermaid
flowchart TD
    A["① register(name, toolset, schema, handler, ...)"] --> B{"② 同名工具已存在？"}
    B -->|"否"| E["⑤ 写入 _tools[name]"]
    B -->|"是，同 toolset"| E
    B -->|"是，不同 toolset\n且非 mcp-* 对 mcp-*"| C["③ 拒绝注册\nlogger.error()"]
    B -->|"是，两者均 mcp-*"| D["④ 允许覆盖\nlogger.debug()"]
    D --> E
    E --> F["⑥ 若 check_fn 存在\n且 toolset 尚无 check\n→ 写入 _toolset_checks"]
    F --> G["⑦ _generation += 1"]

    H["⑧ deregister(name)"] --> I{"工具存在？"}
    I -->|"否"| J["直接返回"]
    I -->|"是"| K["⑨ 从 _tools 删除"]
    K --> L{"该 toolset 还有其他工具？"}
    L -->|"有"| G
    L -->|"无"| M["⑩ 清理 _toolset_checks\n和 _toolset_aliases"]
    M --> G
```

**图解**：

**① register()** —— 入口在 [registry.py:234](../tools/registry.py#L234)，工具文件模块加载时调用，参数包含工具的全部元数据。

**② 同名工具已存在？** —— 防冲突检查。同一工具名只能属于一个 toolset，防止插件或 MCP 覆盖内置工具。

**③ 拒绝注册** —— 跨 toolset 的同名冲突直接拒绝并打 ERROR 日志，不抛异常（避免 import 时崩溃影响其他工具）。

**④ 允许 MCP 覆盖** —— 两个 `mcp-*` toolset 之间允许同名覆盖，因为 MCP 服务器刷新时会 nuke-and-repave，这是合法场景。

**⑤ 写入 _tools** —— 创建 `ToolEntry` 对象存入字典，加锁保证线程安全。

**⑥ 写入 _toolset_checks** —— 每个 toolset 只保留第一个注册工具的 `check_fn`，作为整个 toolset 的可用性代理。

**⑦ _generation += 1** —— 每次变更都递增，外层（如 `model_tools.get_tool_definitions`）可以用它做 memoize 失效判断。

**⑧ deregister()** —— 入口在 [registry.py:290](../tools/registry.py#L290)，MCP 动态刷新时调用。

**⑨ 从 _tools 删除** —— `dict.pop(name, None)` 幂等，不存在时静默返回。

**⑩ 清理 toolset 元数据** —— 若该 toolset 下已无工具，同步清理 `_toolset_checks` 和 `_toolset_aliases`，避免悬空引用。

**关键直觉**：`_generation` 是注册表的"版本号"，所有外层缓存都应以它为 key，而不是时间戳。

### 3.3 查询与分发层

**Diagram C — get_definitions 与 dispatch 流程**

```mermaid
flowchart TD
    A["① get_definitions(tool_names)"] --> B["② _snapshot_entries()\n拿稳定快照"]
    B --> C["③ 遍历 tool_names（已排序）"]
    C --> D{"④ entry 存在？"}
    D -->|"否"| C
    D -->|"是"| E{"⑤ 有 check_fn？"}
    E -->|"否"| G
    E -->|"是"| F["⑥ _check_fn_cached(check_fn)\n30s TTL"]
    F -->|"False"| C
    F -->|"True"| G["⑦ 合并 dynamic_schema_overrides"]
    G --> H["⑧ 包装为\n{type: function, function: schema}\n追加到结果"]
    H --> C

    I["⑨ dispatch(name, args, **kwargs)"] --> J{"entry 存在？"}
    J -->|"否"| K["返回 {error: Unknown tool}"]
    J -->|"是"| L{"⑩ is_async？"}
    L -->|"是"| M["_run_async(handler(args, **kwargs))"]
    L -->|"否"| N["handler(args, **kwargs)"]
    M --> O["返回 JSON 字符串"]
    N --> O
    M -->|"异常"| P["⑪ 捕获 → {error: ...}"]
    N -->|"异常"| P
```

**图解**：

**① get_definitions()** —— 入口在 [registry.py:320](../tools/registry.py#L320)，接收工具名集合，返回 OpenAI 格式 schema 列表。

**② _snapshot_entries()** —— 加锁拷贝一份 `list(self._tools.values())`，后续遍历在快照上进行，不阻塞其他线程的写操作。

**③ 遍历 tool_names（已排序）** —— `sorted(tool_names)` 保证输出顺序稳定，方便上层做 hash 缓存。

**⑤⑥ check_fn 过滤** —— 同一 `check_fn` 在一次 `get_definitions()` 调用内只执行一次（`check_results` 局部 dict），跨调用走 30s TTL 缓存（`_check_fn_cached`）。双层缓存：内层防同次重复，外层防跨次重复。

**⑦ dynamic_schema_overrides** —— 零参可调用，每次 `get_definitions()` 都执行，用于运行时动态修改 schema 字段（如 `delegate_task` 的描述需反映当前 `max_concurrent_children` 配置）。

**⑨ dispatch()** —— 入口在 [registry.py:373](../tools/registry.py#L373)，是工具调用的唯一出口。`**kwargs` 传递平台上下文（`callback`、`session` 等），不在 schema 中声明。

**⑩ is_async 桥接** —— 异步 handler 通过 `model_tools._run_async()` 在同步上下文中执行，调用方无需感知。

**⑪ 统一异常捕获** —— 所有 handler 异常都被捕获并序列化为 `{"error": "..."}` 字符串，保证 agent 主循环不会因单个工具崩溃而中断。

**关键直觉**：`get_definitions` 决定 LLM 能看到什么，`dispatch` 决定 LLM 调用后发生什么——两者都经过注册表，工具文件本身对 agent 不可见。

### 3.4 韧性/辅助层（可先跳过）

| 场景 | 方法 | 位置 |
|---|---|---|
| 查询单个工具元数据 | `get_entry`, `get_schema`, `get_emoji`, `get_toolset_for_tool` | [396–428](../tools/registry.py#L396) |
| 批量查询 toolset 状态 | `check_toolset_requirements`, `get_available_toolsets`, `check_tool_availability` | [443–514](../tools/registry.py#L443) |
| 向后兼容 dict 格式 | `get_toolset_requirements`, `get_tool_to_toolset_map` | [474–431](../tools/registry.py#L474) |
| 别名管理 | `register_toolset_alias`, `get_registered_toolset_aliases`, `get_toolset_alias_target` | [208–228](../tools/registry.py#L208) |
| 缓存失效 | `invalidate_check_fn_cache()` | [144](../tools/registry.py#L144) |

---

## 四、端到端走一个真实请求

以 agent 启动后第一次调用 `clarify` 工具为例：

```mermaid
sequenceDiagram
    autonumber
    participant MT as model_tools.py
    participant R as registry (ToolRegistry)
    participant CT as tools/clarify_tool.py
    participant LLM as OpenAI API
    participant Agent as run_agent.py

    MT->>R: discover_builtin_tools()
    R->>CT: importlib.import_module("tools.clarify_tool")
    CT->>R: registry.register(name="clarify", toolset="clarify", ...)
    Note over R: _tools["clarify"] = ToolEntry(...)<br/>_generation = 1

    Agent->>MT: get_tool_definitions(tool_names)
    MT->>R: get_definitions({"clarify", ...})
    R->>R: _check_fn_cached(check_clarify_requirements) → True
    R-->>MT: [{"type":"function","function":{...}}]
    MT-->>Agent: schema 列表

    Agent->>LLM: messages + tools=schema列表
    LLM-->>Agent: tool_call {name:"clarify", args:{question:"..."}}

    Agent->>R: dispatch("clarify", {question:"..."}, callback=cb)
    R->>CT: handler(args, callback=cb)
    CT-->>R: '{"question":"...","user_response":"..."}'
    R-->>Agent: JSON 字符串
```

**图解（对应 autonumber）**：

**1–2 discover_builtin_tools** —— `model_tools.py` 调用 `discover_builtin_tools()`，后者 AST 扫描 `tools/clarify_tool.py` 发现顶层 `registry.register(...)` 调用，触发 import。

**3–4 自注册** —— `clarify_tool.py` 模块级代码执行 `registry.register(...)`，`ToolEntry` 写入 `_tools`，`_generation` 递增。此后 `clarify_tool.py` 对 agent 不可见，agent 只通过 `registry` 交互。

**5–8 get_definitions** —— `run_agent.py` 通过 `model_tools.get_tool_definitions()` 获取 schema。注册表过滤：`check_clarify_requirements()` 返回 `True`（无外部依赖），schema 进入结果列表。

**9–10 LLM 调用** —— schema 列表作为 `tools=` 参数传给 OpenAI API，LLM 决定调用 `clarify`，返回 `tool_call` 对象。

**11–14 dispatch** —— `run_agent.py` 调用 `registry.dispatch("clarify", args, callback=cb)`。注册表找到 `ToolEntry`，调用 `handler`（lambda 包装 `clarify_tool()`），平台回调 `cb` 通过 `**kwargs` 注入，handler 返回 JSON 字符串。

**关键直觉**：整个流程中 `run_agent.py` 从未直接 import `clarify_tool.py`——注册表是唯一的耦合点，这就是为什么新增工具只需写一个文件 + 加一行 `_HERMES_CORE_TOOLS`。

---

## 五、搞懂这个之后可以看什么

- [tools/clarify_tool.py](../tools/clarify_tool.py) —— 最简单的完整工具实现，schema + handler + `registry.register()` 三段式，适合作为新工具模板
- [toolsets.py](../toolsets.py) —— `_HERMES_CORE_TOOLS` 列表，控制哪些工具暴露给 LLM；`TOOLSETS` dict 定义平台/场景级工具集组合
- [model_tools.py](../model_tools.py) —— 调用 `discover_builtin_tools()` 的地方，也是 `get_tool_definitions()` 的实现，含上层 memoize 逻辑
- [run_agent.py](../run_agent.py) —— 主循环，`registry.dispatch()` 的调用方，理解工具调用如何嵌入 agent 迭代
- [tools/mcp_tool.py](../tools/mcp_tool.py) —— MCP 动态工具的注册方式，`deregister` + `register` nuke-and-repave 模式的实际使用者

---

## 六、读源码的几个提醒

1. **`_generation` 不是时间戳**：外层缓存（如 `model_tools` 的 memoize）以 `registry._generation` 为 key，不是 `time.time()`。看到缓存失效逻辑时先找 `_generation` 的变化点。

2. **`check_fn` 只代表 toolset，不代表单个工具**：同一 toolset 下第一个注册工具的 `check_fn` 被用作整个 toolset 的可用性代理（[registry.py:286](../tools/registry.py#L286)）。如果你的工具有独立的可用性条件，应该放在独立的 toolset 下。

3. **handler 的 `**kwargs` 是平台上下文，不是 schema 参数**：`callback`、`session`、`agent` 等通过 `**kwargs` 注入，不在 OpenAI schema 的 `parameters` 中声明。LLM 看不到它们，只有 `dispatch()` 调用方能传入。
