# JuneBug — Agent Notes

JuneBug is a FastMCP server that lets an LLM drive a Python debugger across conversational turns: it launches or attaches to Python processes under `debugpy`, speaks DAP (Debug Adapter Protocol) to them over TCP, and tracks the protocol state DAP never lets you query back. It's designed to run persistently in the system tray while an agent debugs in the background.

## Python Toolchain

The project's Python environment is a direnv-managed venv at `.direnv/python-3.15/`:

- Use `.direnv/python-3.15/` **exactly**. There is no `.direnv/bin/`, and don't glob `.direnv/python-*`.
- Run tests from the repository root:

```bash
./.direnv/python-3.15/bin/python -m pytest -q
```

- Install deps with `./.direnv/python-3.15/bin/pip install -r requirements.txt`.

## Main Code

JuneBug exposes 14 debugger tools over MCP at `http://127.0.0.1:20561/mcp`. See `README.md` for the motivation and user-facing features.

### Architecture Overview

The code flows in four layers, top to bottom:

1. **`main.py`** — Entry point. Creates the server (`FastMCP("JuneBug MCP Server")`), registers all 14 tools via `mcp.tool()`, and runs it on HTTP transport (`stateless_http=True`, CORS open) inside a daemon `Thread`. The main thread then runs a `pystray` tray icon (using `PIL` and `pyperclip`) so the app works as a double-clickable, tray-resident process. On Windows there is no console, so `main.py` stubs out `sys.stdout`/`sys.stderr` before anything else — don't remove that guard.
2. **`tools/`** — 14 individual tool modules (one function per file, named after the tool). Each is an `async` function with `Annotated` parameters (from `annotations.py`) and a Pydantic model return type. Tools delegate to `session_service` or `Session`.
3. **`session.py`** — Central orchestrator. Owns a `DAPClient`, manages session state (`SessionState` enum), handles breakpoints/threads/variables/stepping, and processes DAP messages via `_handle_message()`. All session methods are `async`.
4. **`dap/`** — Custom DAP client implementation. `dap/client.py` contains `DAPClient` — an async TCP client that speaks DAP directly. It manages the asyncio `StreamReader`/`StreamWriter` lifecycle and auto-handles the initialize/attach handshake. All methods are `async` and use the send-then-pull pattern (`_send_request()` + `_pull_until()`) for every DAP command. `dap/parser.py` handles DAP's `Content-Type` header framing (`parse_messages()` et al.). DAP Messages returned from the client are plain `dict[str, Any]` typed as `Message` (defined in `constants.py`).

### Packaging

The app ships as a double-clickable binary via PyInstaller: `JuneBug-macos.spec`, `JuneBug-windows.spec`, `JuneBug-linux.spec` (plus `entitlements.plist` for macOS). If you change dependencies or add resources (icons, data files), check the relevant spec file.

### Core Modules

- **`session_service.py`** — Global session registry. Maintains `SESSIONS: dict[str, Session]` (shared in-memory across threads). Functions: `get_session()` (sync, auto-selects if only one exists), `get_sessions()` (sync, by project path), `attach_session()` (async, connect to existing process), `launch_session()` (async, spawns a debugpy subprocess via `subprocess.Popen`). Enforces a 100-session cap by dropping the least recently created session.
- **`breakpoints.py`** — `Breakpoints` class mirrors DAP's invisible internal indexes. Two dicts: files-by-path and breakpoints-by-id. DAP only exposes `setBreakpoints` and never lets you query back, so we track everything ourselves. `File` class holds breakpoints per-file, sorted by line. `refresh()` updates IDs from DAP `Message` responses.
- **`threads.py`** — `Threads` class mirrors DAP's thread state. Tracks threads by ID, manages state via `refresh()` from `threads` requests and `update()` from thread messages (started/paused/exited). Handles `allThreadsStopped`/`allThreadsContinued` broadcasts.
- **`models.py`** — Pydantic `BaseModel` classes with detailed `Field` descriptions. All use `Annotated` with `Field` for MCP schema generation.
- **`enums.py`** — All project-wide Enums, collected here to avoid circular dependencies: `Action`, `SessionState`, `StepDirection`, `ThreadState`.
- **`exceptions.py`** — Custom exceptions with descriptive messages: `AbsolutePathError`, `DAPError` (wraps a `Message` dict from DAP), `DebugpyInstallationFailed`, `DirectoryNotFound`, `FileNotFound`, `FrameNotFound`, `LineNotFound`, `MissingSessionId`, `NoActiveSessions`, `SessionNotFound`, `SessionStateError`, `SessionStoppedError`, `ThreadNotFound`. These bubble up through FastMCP as `ToolError`.
- **`annotations.py`** — Shared `Annotated` parameter types reused across tools.
- **`constants.py`** — `TEMP_DIR = Path(gettempdir())` for stdout/stderr temp files, and `Message = dict[str, Any]` type alias for DAP messages.
- **`utils.py`** — Shared helpers: `install_debugpy()`, `find_free_port()`, `connect_to_port()`, `normalize_file_path()`, `fetch_line_text()`, and `wait_for_timeout()` (generic async timeout wrapper used by every tool).

### Tool Pattern

Every tool in `tools/` follows the same pattern:

1. Import shared types from `annotations.py`, enums from `enums.py`, models from `models.py`, and `session_service`.
2. Define an `async` function with `Annotated` parameters and a Pydantic model return type.
3. Write a comprehensive docstring with sections: description, preconditions, behavior, next call guidance. These docstrings become the MCP tool descriptions — they're the only documentation the LLM client sees, so keep them accurate and complete.
4. Call `session_service.get_session(session_id)` to resolve the session.
5. Wrap their inner async logic with `wait_for_timeout()` (from `utils.py`) to enforce a timeout.
6. `await` the session method and return the result.

Tools that don't need a session (e.g., `list_debugger_sessions`) are also `async` and call `session_service` directly. Tools that create sessions (`launch_debugger_session`, `attach_debugger_session`) await the appropriate factory and then `await session.get_status()` to return.

### Key Design Decisions

- **Async throughout**: The entire codebase is async. `DAPClient` uses `asyncio` streams (`StreamReader`/`StreamWriter`), `Session` methods are all `async`, and all tool functions are `async`. This improves performance, and also allows for easier per-tool timeouts.
- **DAP Mirroring**: Both `Breakpoints` and `Threads` exist because DAP only gives you `setBreakpoints` and `threads()` — no way to query back. We maintain our own indexes and refresh on every DAP response.
- **Session State**: `Session` tracks `SessionState` (running/paused/stopped/unknown) and enforces it via `assert_state()` / `assert_not_stopped()` before operations that require a specific state.
- **Floating Breakpoints**: `Breakpoint.floating()` creates a temporary "you are here" marker used for pause/step operations. It's not a real DAP breakpoint.
- **`configuration_done()`**: Called exactly once per session (guarded by `has_configuration_done`), lazily from `resume()` and `wait_for_pause()`. It auto-resumes all threads. Calling `wait_for_pause()` before it would deadlock, which is why both entry points trigger it.
- **`we_own` flag**: Sessions launched by JuneBug own the debugee process. On `stop()`, they send `SIGTERM` via `psutil`. Attached sessions don't. Owned sessions also get stdout/stderr capture files in `TEMP_DIR`.
- **Stack trace timing**: `get_stack_trace()` is ~20ms on paused threads but ~600ms on running threads. The code avoids calling it on running threads unless necessary.

## Tests

This project uses `pytest` with `asyncio_mode = auto` and `addopts = -n auto` (see `pytest.ini`), so all test functions are plain `async def` — no `@pytest.mark.asyncio` decorator needed. The `-n auto` option (from `pytest-xdist`) runs tests in parallel across all available CPU cores. Run them with `pytest` (or target a file: `pytest tests/test_set_breakpoint.py`). Tests launch real debugpy subprocesses, so they're slow and flaky-prone under heavy load; don't be alarmed by a single failure until you've rerun it.

### Test Structure

- Test files live in `tests/` and follow the naming convention `test_<tool_name>.py` (e.g., `test_set_breakpoint.py`), plus `test_session_service.py` and `test_stopped_session.py` for cross-cutting behavior.
- Each test is an `async def` function that takes the `client: Client` fixture (from `conftest.py`) as its first argument.
- Tests call MCP tools via `await client.call_tool("tool_name", {...})` and assert on `result.structured_content`.
- Read `tests/utils.py` before writing tests — it's short, and you should use the helpers in there to avoid repeating boilerplate:
  - `MatchAny(type)` / `MatchRegex(r"pattern")` — equality-matching placeholders (see Assertions).
  - `eventual_assert(checker, otherwise, ...)` — polls an async checker until true or timeout; use instead of raw sleeps when waiting for an observable effect.
  - `create_session(client, file_path, **kwargs)` — launches a session via `launch_debugger_session` and returns the full `structured_content` dict.
  - `move_to_next_breakpoint(client, session_id)` — resume + wait_for_pause back-to-back; only when you know the session is paused.

### Fixtures

- `client` — async fixture providing a `fastmcp.Client` connected to the local MCP server. Always inject it as a parameter.
- `_cleanup_test_processes` — autouse session-scoped fixture that kills orphaned debugee processes at teardown.

### Assertions

- Assert the **full** `structured_content` dict against an expected dict using `assert result.structured_content == {...}`.
- For values that are inherently unpredictable (PIDs, ports, UUIDs), use `MatchAny(type)` from `tests.utils` inside the expected dict — it implements `__eq__` to match any instance of the given type.
- For string values with variable parts (paths, ports), use `MatchRegex(r"pattern")` from `tests.utils` — it implements `__eq__` to match strings against a regex.
- For error/negative cases, use `pytest.raises(ToolError, match=r"regex pattern")` with a raw-string regex.

### Fake Modules

- `tests/fakes/` contains simple Python scripts that act as debugees: `fake_main.py`, `fake_main_multi_thread.py`, `fake_main_thread_handoff.py`, `fake_main_with_import.py`, `fake_main_with_loop.py`, `fake_main_with_variables.py`, and `fake_library.py`. There are also `python_that_cant_install_debugpy.sh`/`.bat` stand-ins for testing the `DebugpyInstallationFailed` path.
- Fakes use `print(..., flush=True)` so stdout is immediately visible. Tests verify behavior by checking `std_out_path` content via `Path(...).read_text()`.
- Add new fakes when a test scenario requires specific code patterns (imports, threads, loops).
- Fake module paths are imported from `tests.constants` (`FAKE_MAIN`, `FAKE_MAIN_MULTI_THREAD`, etc.) and are project-relative path strings computed from each fake module's `__file__`. `tests.constants` also holds `PROJECT_ROOT` and canned expectations like `MAIN_THREAD`.

### Process Verification

- Use `psutil.Process(pid)` to check debugee process state: `proc.is_running()`, `proc.cmdline()`, `proc.cwd()`, `proc.environ()`, `proc.status()`.
- Use `MatchRegex()` in `proc.cmdline()` assertions to handle symlink variations in the Python executable path.
- Prefer `eventual_assert()` over fixed sleeps when a race condition exists between an action and its observable effect; use `await asyncio.sleep(1)` only when polling genuinely doesn't help.

### Parametrization

- Use `@pytest.mark.parametrize` for testing multiple variants of the same scenario (e.g., different file path formats).

### Multi-Step Workflows

- Tests often chain multiple tool calls to verify a complete workflow (e.g., create session → set breakpoint → wait_for_pause → list_threads → resume → verify completion).
- Reuse intermediate results (session IDs, PIDs, paths) across chained calls within a single test function.
