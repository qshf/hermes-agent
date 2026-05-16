---
source: agent/prompt_builder.py:599
constant: WSL_ENVIRONMENT_HINT
layer: 7
inject_when: "is_wsl() 为真（运行在 WSL 下）"
---

# `WSL_ENVIRONMENT_HINT`

WSL 环境专属。告诉模型 Windows 宿主机文件通过 `/mnt/` 可访问，帮助模型把用户说的"C 盘 / 桌面 / 下载"等路径翻译到 WSL 下的正确位置。

## 原文

```
You are running inside WSL (Windows Subsystem for Linux). The Windows host filesystem is mounted under /mnt/ — /mnt/c/ is the C: drive, /mnt/d/ is D:, etc. The user's Windows files are typically at /mnt/c/Users/<username>/Desktop/, Documents/, Downloads/, etc. When the user references Windows paths or desktop files, translate to the /mnt/c/ equivalent. You can list /mnt/c/Users/ to discover the Windows username if needed.
```

## 翻译版本

```
你当前运行在 WSL（Windows Subsystem for Linux）中。Windows 宿主机文件系统挂载在 `/mnt/` 下，例如 `/mnt/c/` 对应 C 盘，`/mnt/d/` 对应 D 盘，等等。用户的 Windows 文件通常位于 `/mnt/c/Users/<username>/Desktop/`、`Documents/`、`Downloads/` 等目录下。当用户提到 Windows 路径或桌面文件时，请把它转换成对应的 `/mnt/c/` 路径。必要时，你可以列出 `/mnt/c/Users/` 来确认 Windows 用户名。
```

## 说明

- 由 `build_environment_hints()` 在检测到 WSL 后追加
- 同时满足"WSL"和"Windows 本地后端"的情况下，**优先走 WSL 分支**——不会同时注入 [L7-WINDOWS_BASH_SHELL_HINT.md](L7-WINDOWS_BASH_SHELL_HINT.md)
