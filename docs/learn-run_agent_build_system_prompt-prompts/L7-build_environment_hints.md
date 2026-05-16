---
source: agent/prompt_builder.py:736
function: build_environment_hints
layer: 7
inject_when: 无条件调用，文本根据后端动态生成
---

# `build_environment_hints()`

层 ⑦ 入口函数。**总是被调用**，但产出的文本内容随**终端后端**变化。

## 决策树

```
build_environment_hints()
├── 后端是 _REMOTE_TERMINAL_BACKENDS 之一？
│   （docker / singularity / modal / managed_modal / daytona / ssh / vercel_sandbox）
│   ├── 是 → 走"远程后端分支"
│   │       探测后端内部环境（OS/$HOME/cwd/user）
│   │       探测成功 → 注入完整后端状态
│   │       探测失败 → 注入静态 fallback + 让模型自己 probe
│   └── 否 → 走"本地后端分支"
│           注入 Host / User home / cwd
│           Windows 非 WSL → 加 _WINDOWS_BASH_SHELL_HINT
└── is_wsl() → 追加 WSL_ENVIRONMENT_HINT
```

## 本地后端：Host 信息块

```python
host_lines = []
if is_wsl():
    host_lines.append("Host: WSL (Windows Subsystem for Linux)")
elif sys.platform == "win32":
    host_lines.append(f"Host: Windows ({platform.release()})")
elif sys.platform == "darwin":
    host_lines.append(f"Host: macOS ({mac_ver or platform.release()})")
else:
    host_lines.append(f"Host: {platform.system()} ({platform.release()})")

host_lines.append(f"User home directory: {os.path.expanduser('~')}")
host_lines.append(f"Current working directory: {os.getcwd()}")

if sys.platform == "win32" and not is_wsl():
    host_lines.append(
        "Note: on Windows, the machine hostname (e.g. from `hostname` "
        "or uname) is NOT the username. Use the 'User home directory' "
        "above to construct paths under C:\\Users\\<user>\\, never the "
        "hostname."
    )
```

### 输出翻译

```
Host: 宿主环境类型与版本
User home directory: 用户 home 目录
Current working directory: 当前工作目录
```

输出形如：

```
Host: macOS (15.4)
User home directory: /Users/alice
Current working directory: /Users/alice/projects/foo
```

## 远程后端：探测成功

```
Terminal backend: <backend>. Your `terminal`, `read_file`, `write_file`, `patch`, and `search_files` tools all operate inside this <backend> environment — NOT on the machine where Hermes itself is running. The host OS, home, and cwd of the Hermes process are irrelevant; only the following backend state matters:
  OS: Linux 6.1.0
  User: root
  Home: /root
  Working directory: /workspace
```

### 翻译版本

```
终端后端：<backend>。你的 `terminal`、`read_file`、`write_file`、`patch` 和 `search_files` 工具都运行在这个 <backend> 环境中，而不是运行 Hermes 本身的那台机器上。Hermes 进程所在主机的操作系统、home 目录和当前工作目录都无关紧要；真正重要的是下面这些后端状态：
  OS: Linux 6.1.0
  User: root
  Home: /root
  Working directory: /workspace
```

## 远程后端：探测失败 fallback

```python
_BACKEND_FALLBACK_DESCRIPTIONS = {
    "docker": "a Docker container (Linux)",
    "singularity": "a Singularity container (Linux)",
    "modal": "a Modal sandbox (Linux)",
    "managed_modal": "a managed Modal sandbox (Linux)",
    "daytona": "a Daytona workspace (Linux)",
    "vercel_sandbox": "a Vercel sandbox (Linux)",
    "ssh": "a remote host reached over SSH (likely Linux)",
}
```

输出形如：

```
Terminal backend: <backend>. Your `terminal`, `read_file`, `write_file`, `patch`, and `search_files` tools all operate inside <fallback description> — NOT on the machine where Hermes itself runs. The backend probe didn't respond at prompt-build time, so the sandbox's current user, $HOME, and working directory are unknown from here. If you need them, probe directly with a terminal call like `uname -a && whoami && pwd`.
```

### 翻译版本

```
终端后端：<backend>。你的 `terminal`、`read_file`、`write_file`、`patch` 和 `search_files` 工具都运行在 <fallback description> 中，而不是 Hermes 自己运行所在的机器上。后端探测在构建提示词时没有返回结果，因此当前沙箱的用户、`$HOME` 和工作目录在这里都未知。如果你需要这些信息，请直接通过终端调用探测，例如运行 `uname -a && whoami && pwd`。
```

## 探测命令

```bash
printf 'os=%s\nkernel=%s\nhome=%s\ncwd=%s\nuser=%s\n' \
  "$(uname -s 2>/dev/null || echo unknown)" \
  "$(uname -r 2>/dev/null || echo unknown)" \
  "$HOME" "$(pwd)" \
  "$(whoami 2>/dev/null || id -un 2>/dev/null || echo unknown)"
```

- 4 秒超时
- 结果按 `(env_type, cwd_hint)` 缓存到 `_BACKEND_PROBE_CACHE`，进程内只跑一次

## 说明

设计要点：

- **本地后端**：host 等于 tool 跑的机器 → 直接报 host 信息
- **远程后端**：host **是误导**（用户提问的是 sandbox 状态）→ host 信息抑制掉，只报 backend
- 远程探测失败时不编造细节（cwd / user / $HOME 不写默认值），让模型自己 probe

附属常量见 [L7-WSL_ENVIRONMENT_HINT.md](L7-WSL_ENVIRONMENT_HINT.md) 和 [L7-WINDOWS_BASH_SHELL_HINT.md](L7-WINDOWS_BASH_SHELL_HINT.md)。
