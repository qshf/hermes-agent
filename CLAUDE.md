# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

```bash
# Setup (dev)
uv venv venv --python 3.11
export VIRTUAL_ENV="$(pwd)/venv"
uv pip install -e ".[all,dev]"

# Run
hermes              # interactive CLI
hermes doctor       # diagnose issues   
hermes chat -q "Hello"  # one-shot query

# Tests (preferred — matches CI)·
scripts/run_tests.sh
# Alternative (venv must be active)
pytest tests/ -v
# Single test
pytest tests/path/to/test_file.py::test_name -v

# Lint / type check
ruff check .
ty check

# Cross-platform safety check (run before PRs touching file I/O or process mgmt)
python scripts/check-windows-footguns.py
```

## Architecture

**Core loop:** `run_agent.py` (`AIAgent`) → builds system prompt (`agent/prompt_builder.py`) → calls OpenAI-compatible API → dispatches tool calls via `tools/registry.py` → loops until text response → persists session to SQLite (`hermes_state.py`).

**Tool system:** Tools self-register at import time via `registry.register()`. `model_tools.py` triggers discovery by importing all `tools/*.py` files. To expose a tool to the agent, also add its name to the appropriate list in `toolsets.py` (e.g. `_HERMES_CORE_TOOLS`).

**Skills vs Tools:** Almost everything new should be a skill (markdown instructions in `skills/<category>/<name>/SKILL.md`), not a Python tool. Tools are only for binary data, streaming, auth flows, or logic that must execute precisely every time.

**Skill loading:** `agent/prompt_builder.py::build_skills_system_prompt()` filters skills at prompt-build time based on `platforms`, `requires_toolsets`, and `fallback_for_toolsets` frontmatter fields.

**Gateway:** `gateway/run.py` (`GatewayRunner`) routes messages from Telegram/Discord/Slack/WhatsApp/Signal/etc. through platform adapters in `gateway/platforms/`. Each platform gets its own session context via `gateway/session.py`.

**Plugins:** `plugins/` contains optional extension points — memory providers, model-provider backends, context engines, kanban dispatchers, etc. Loaded at runtime, not bundled into core.

**Terminal backends:** `tools/environments/` — `local.py`, `docker.py`, `ssh.py`, `modal.py`, `daytona.py`, `singularity.py`. Selected via `config.yaml`.

**User config:** `~/.hermes/config.yaml` (settings), `~/.hermes/.env` (API keys), `~/.hermes/skills/` (active skills), `~/.hermes/state.db` (SQLite sessions).

## Key Conventions

- **Commit style:** Conventional Commits — `fix(cli): ...`, `feat(gateway): ...`, `test(tools): ...`
- **Cross-platform:** Never use `os.kill(pid, 0)` (silent killer on Windows — use `psutil.pid_exists()`). Always use `pathlib.Path`, `shutil.which()`, and `shlex.quote()`. Guard `termios`/`fcntl`/`os.setsid` with try/except or platform checks.
- **File encoding:** Always specify `encoding=` in `open()` calls (ruff rule PLW1514 enforces this). Use `encoding="utf-8-sig"` for files that may have Windows BOM.
- **Security:** Use `shlex.quote()` for shell interpolation. Resolve symlinks with `os.path.realpath()` before path-based access checks. Strip API keys from sandboxed subprocesses.
- **Tests:** Integration tests (requiring external services) are marked `@pytest.mark.integration` and excluded from default runs. Tests using POSIX-only syscalls need `@pytest.mark.skipif(sys.platform == "win32", ...)`.
