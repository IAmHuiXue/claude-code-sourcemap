# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What This Repository Is

This is a reconstructed source code repository for **Claude Code v2.1.88** (`@anthropic-ai/claude-code`), extracted from source maps in the published npm package (`cli.js.map`) via `extract-sources.js`. The 4,756 restored files (~1,884 TS/TSX sources) represent the original TypeScript source before compilation.

**This is not a buildable development repository** — there are no build scripts, test runners, or dev dependencies. It is intended for reading and understanding the Claude Code codebase.

## Entry Points & Core Files

- **`src/main.tsx`** (4,683 lines) — CLI initialization, argument parsing, model setup, entrypoint dispatch
- **`src/query.ts`** (~68KB) — Main query processing loop (message ↔ tool ↔ API)
- **`src/QueryEngine.ts`** (~46KB) — Tool execution orchestration and message flow
- **`src/Tool.ts`** (~29KB) — Tool interface definitions and tool matching logic
- **`cli.js`** — Compiled output (the actual executable; `bin: { "claude": "cli.js" }`)

## High-Level Architecture

### Request Flow
```
CLI Entry (main.tsx)
  → Bootstrap/Setup (bootstrap/, setup.ts)
  → Command Routing (commands/, commands.ts)
  → Query Processing (query.ts, QueryEngine.ts)
  → Tool Execution (tools/, services/tools/)
      ├─ BashTool, FileRead/Write/Edit, Glob, Grep
      ├─ Claude API calls (services/api/)
      ├─ MCP server calls (services/mcp/)
      └─ Plugin execution (plugins/)
  → State Update (state/AppState.tsx)
  → UI Render (components/, ink/)
```

### Key Directories

| Directory | Purpose |
|---|---|
| `src/commands/` | 101 slash commands (commit, review, init, config, mcp, skills, …) |
| `src/tools/` | 43 tool implementations (BashTool, AgentTool, TodoWriteTool, …) |
| `src/services/` | API client, MCP client, analytics, plugins, session memory (~2.2MB) |
| `src/components/` | React/Ink terminal UI components (~11MB) |
| `src/utils/` | Git, auth, config, models, messages, hooks helpers (~7.8MB) |
| `src/state/` | App-wide React state (AppState.tsx) |
| `src/types/` | TypeScript type definitions (~172KB) |
| `src/coordinator/` | Multi-agent coordination (COORDINATOR_MODE feature flag) |
| `src/bridge/` | IDE integration bridge (BRIDGE_MODE feature flag) |
| `src/assistant/` | KAIROS assistant mode |
| `src/skills/` | Skill system for specialized slash commands |
| `src/tasks/` | Task management and execution |
| `src/remote/` | Remote session support |

### UI Stack
Terminal UI is built with **React + [Ink](https://github.com/vadimdemedes/ink)** (React renderer for CLIs). Components live in `src/components/` and `src/ink/`.

### Feature Flags
Conditional feature compilation uses `feature('FLAG_NAME')` imported from `bun:bundle`. Major flags: `COORDINATOR_MODE`, `BRIDGE_MODE`, `VOICE_MODE`, `BUDDY`, `KAIROS`.

### Tool System
Each tool in `src/tools/` implements the `Tool` interface from `src/Tool.ts`. Tools are matched and dispatched by `QueryEngine.ts` during the agentic loop. MCP tools are dynamically registered via `src/services/mcp/`.

### Plugin & Skill System
- **Plugins** (`src/plugins/`): Dynamically loaded at runtime; extend tool and command capabilities
- **Skills** (`src/skills/`): Specialized operation sets invoked via slash commands; can be bundled or user-defined

### Session & Memory
- Session state persisted via `src/utils/sessionStorage.ts`
- Cross-session memory managed in `src/memdir/` and `src/services/SessionMemory/`
- Remote-managed settings synced via `src/services/RemoteManagedSettings/`
