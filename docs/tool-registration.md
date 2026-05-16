# 工具注册系统

## 概述

工具注册系统由三个层次组成：

```
tools/registry.py       ← 注册表核心（无外部依赖）
       ↑
tools/*.py              ← 各工具文件（模块加载时自注册）
       ↑
model_tools.py          ← 触发所有工具模块的导入
       ↑
run_agent.py / cli.py   ← 使用工具
```

## 核心组件

### `ToolRegistry`（[tools/registry.py](../tools/registry.py)）

模块级单例 `registry = ToolRegistry()`，线程安全（内部用 `RLock`）。

**主要方法：**

| 方法 | 说明 |
|------|------|
| `register(...)` | 注册一个工具（工具文件模块加载时调用） |
| `deregister(name)` | 注销工具（MCP 动态刷新时使用） |
| `get_definitions(tool_names)` | 返回 OpenAI 格式的工具 schema 列表 |
| `dispatch(name, args, **kwargs)` | 执行工具 handler，统一捕获异常 |

### `ToolEntry`

每个注册工具的元数据容器：

| 字段 | 说明 |
|------|------|
| `name` | 工具名称 |
| `toolset` | 所属工具集（如 `"clarify"`、`"terminal"`） |
| `schema` | OpenAI function-calling schema dict |
| `handler` | 可调用对象，签名 `(args: dict, **kwargs) -> str` |
| `check_fn` | 可选，返回 bool，判断工具是否可用（如检查 Docker 是否运行） |
| `requires_env` | 需要的环境变量列表 |
| `is_async` | handler 是否为协程 |
| `emoji` | UI 显示用 |
| `max_result_size_chars` | 结果截断上限 |
| `dynamic_schema_overrides` | 零参可调用，运行时覆盖 schema 字段 |

### `check_fn` 缓存

`check_fn` 结果缓存 30 秒（`_check_fn_cached`），避免每次 `get_definitions()` 都探测外部状态（Docker、Modal、Playwright 等）。调用 `invalidate_check_fn_cache()` 可立即清除。

## 注册一个工具

在工具文件末尾（模块级）调用 `registry.register()`：

```python
# tools/my_tool.py
from tools.registry import registry, tool_error

MY_SCHEMA = {
    "name": "my_tool",
    "description": "做某件事",
    "parameters": {
        "type": "object",
        "properties": {
            "input": {"type": "string", "description": "输入内容"},
        },
        "required": ["input"],
    },
}

def _handler(args: dict, **kwargs) -> str:
    value = args.get("input", "")
    if not value:
        return tool_error("input is required")
    return json.dumps({"result": value})

registry.register(
    name="my_tool",
    toolset="my_toolset",
    schema=MY_SCHEMA,
    handler=_handler,
    emoji="🔧",
)
```

然后将 `"my_tool"` 加入 [toolsets.py](../toolsets.py) 的 `_HERMES_CORE_TOOLS`（或对应工具集列表），工具才会暴露给 agent。

## 工具发现流程

`discover_builtin_tools()`（[tools/registry.py:57](../tools/registry.py#L57)）在导入时：

1. 扫描 `tools/*.py`，用 AST 静态检测哪些文件包含顶层 `registry.register(...)` 调用
2. 只 import 这些文件，跳过纯辅助模块
3. import 触发模块级 `registry.register()` 执行，完成注册

## 工具集（Toolset）

工具集是工具的逻辑分组。`toolsets.py` 中的 `_HERMES_CORE_TOOLS` 列表决定哪些工具名称会被传入 `get_definitions()`。

工具集可以有 `check_fn`：第一个注册到该 toolset 的工具的 `check_fn` 会被用作整个 toolset 的可用性检查。

## 工具 Handler 规范

- 必须返回 **JSON 字符串**
- 使用 `tool_error(msg)` 返回错误，`tool_result(**kwargs)` 返回成功结果
- 异步 handler 设 `is_async=True`，`dispatch()` 会自动桥接
- 额外上下文（如 `callback`、`session`）通过 `**kwargs` 传入，不在 schema 中声明

## 防冲突机制

- 同名工具来自不同 toolset → 注册被拒绝（日志 ERROR）
- 同名工具均来自 `mcp-*` toolset → 允许覆盖（MCP 服务器刷新场景）
