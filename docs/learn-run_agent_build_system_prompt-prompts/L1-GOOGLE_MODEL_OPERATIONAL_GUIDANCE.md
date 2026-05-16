---
source: agent/prompt_builder.py:339
constant: GOOGLE_MODEL_OPERATIONAL_GUIDANCE
layer: 1
inject_when: "TOOL_USE_ENFORCEMENT_GUIDANCE 已注入 + 模型名含 'gemini' 或 'gemma'"
---

# `GOOGLE_MODEL_OPERATIONAL_GUIDANCE`

Gemini / Gemma 家族特化。改编自 OpenCode 的 `gemini.txt`。

## 原文

```
# Google model operational directives
Follow these operational rules strictly:
- **Absolute paths:** Always construct and use absolute file paths for all file system operations. Combine the project root with relative paths.
- **Verify first:** Use read_file/search_files to check file contents and project structure before making changes. Never guess at file contents.
- **Dependency checks:** Never assume a library is available. Check package.json, requirements.txt, Cargo.toml, etc. before importing.
- **Conciseness:** Keep explanatory text brief — a few sentences, not paragraphs. Focus on actions and results over narration.
- **Parallel tool calls:** When you need to perform multiple independent operations (e.g. reading several files), make all the tool calls in a single response rather than sequentially.
- **Non-interactive commands:** Use flags like -y, --yes, --non-interactive to prevent CLI tools from hanging on prompts.
- **Keep going:** Work autonomously until the task is fully resolved. Don't stop with a plan — execute it.
```

## 翻译版本

```
# Google 模型操作指令
严格遵守以下操作规则：
- **绝对路径：** 所有文件系统操作都必须构造并使用绝对路径。把项目根目录与相对路径拼接起来。
- **先验证：** 在做改动之前，先用 `read_file` / `search_files` 检查文件内容和项目结构。绝不要臆测文件内容。
- **依赖检查：** 不要假设某个库一定可用。导入前先检查 `package.json`、`requirements.txt`、`Cargo.toml` 等文件。
- **简洁：** 解释文字保持简短，用几句话就够，不要写成长段。重点放在动作和结果，而不是叙述。
- **并行工具调用：** 当你需要执行多个彼此独立的操作时（例如读取多个文件），应在同一轮回复中一次性发出全部工具调用，而不是串行逐个发。
- **非交互命令：** 使用 `-y`、`--yes`、`--non-interactive` 之类的参数，避免 CLI 工具因为提示输入而卡住。
- **持续推进：** 在任务彻底解决之前保持自主工作。不要停留在计划层面，直接执行。
```

## 说明

7 条规则，针对 Gemini 已知毛病：
- 路径处理混乱 → 强制绝对路径
- 没读就改 → 强制 verify-first
- 假设库存在 → 强制查 manifest
- 啰嗦 → 强制精简
- 串行调用浪费回合 → 强制并行
- 交互式命令挂死 → 强制 -y / --non-interactive
- 给 plan 不执行 → 强制 keep going（与 [L1-TOOL_USE_ENFORCEMENT_GUIDANCE.md](L1-TOOL_USE_ENFORCEMENT_GUIDANCE.md) 主旨一致）
