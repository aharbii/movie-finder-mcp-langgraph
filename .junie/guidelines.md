# JetBrains AI (Junie) — langgraph-inspector MCP guidelines

This is **`movie-finder-mcp-langgraph`** (`mcp/langgraph-inspector/`) — local DX MCP server for inspecting LangGraph state.
GitHub repo: `aharbii/movie-finder-mcp-langgraph` · Tracker: `aharbii/movie-finder`

> **Primary reference:** `CLAUDE.md` in this directory — read it for full context.

---

## What this server does

MCP server exposing LangGraph state machine introspection to AI agents via stdio.
Used during development to inspect graph node states, trace execution, and debug pipeline runs.

**Status: 🔧 Planned** — not yet deployed.

---

## Stack

- Python 3.13, FastMCP, Pydantic v2, `uv`
- Runs via `uv run` (stdio) — never deployed to production

---

## Quality gate

```bash
make check   # ruff + mypy --strict + pytest
```

---

## Key constraints

- `mypy --strict` must pass — no `type: ignore` without explanatory comment
- No bare `except:` — always catch specific types
- No `print()` — use logging
- Dependencies isolated in local `uv.lock` — do not pollute production workspace
- Must remain executable via `uv run` with no extra setup
