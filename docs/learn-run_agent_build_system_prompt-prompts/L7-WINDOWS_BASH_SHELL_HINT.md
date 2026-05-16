---
source: agent/prompt_builder.py:644
constant: _WINDOWS_BASH_SHELL_HINT
layer: 7
inject_when: "sys.platform == 'win32' and not is_wsl()（Windows 本地后端，且非 WSL）"
---

# `_WINDOWS_BASH_SHELL_HINT`

Windows 本地后端专属。告诉模型 `terminal` 工具实际跑的是 git-bash / MSYS（POSIX 语法），而不是 PowerShell——避免发出 `Get-ChildItem` 这种调用导致全部失败。

## 原文

```
Shell: on this Windows host your `terminal` tool runs commands through bash (git-bash / MSYS), NOT PowerShell or cmd.exe. Use POSIX shell syntax (`ls`, `$HOME`, `&&`, `|`, single-quoted strings) inside terminal calls. MSYS-style paths like `/c/Users/<user>/...` work alongside native `C:\Users\<user>\...` paths. PowerShell builtins (`Get-ChildItem`, `$env:FOO`, `Select-String`) will NOT work — use their POSIX equivalents (`ls`, `$FOO`, `grep`).
```

## 翻译版本

```
Shell：在这个 Windows 宿主机上，你的 `terminal` 工具会通过 bash（git-bash / MSYS）执行命令，而不是 PowerShell 或 `cmd.exe`。在终端调用中请使用 POSIX shell 语法（例如 `ls`、`$HOME`、`&&`、`|`、单引号字符串）。像 `/c/Users/<user>/...` 这样的 MSYS 风格路径，与原生的 `C:\Users\<user>\...` 路径都可以使用。PowerShell 内建命令（`Get-ChildItem`、`$env:FOO`、`Select-String`）不能工作，请改用它们的 POSIX 等价写法（`ls`、`$FOO`、`grep`）。
```

## 说明

明确替代关系：

| PowerShell | 不能用 → 用 POSIX |
|---|---|
| `Get-ChildItem` | `ls` |
| `$env:FOO` | `$FOO` |
| `Select-String` | `grep` |

路径格式两种都行：`/c/Users/<user>/...`（MSYS）或 `C:\Users\<user>\...`（原生）。
