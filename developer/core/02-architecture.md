# Understanding the Code Structure

## Two Process Boundaries

```text
React frontend
  ↕ Tauri IPC
Rust host
  ├─ Document storage
  ├─ Settings
  ├─ File watching
  ├─ Lua plugin host
  └─ System integration
```

The frontend cannot directly read or write arbitrary files. It calls Rust commands through `src/bridge/ipc.ts`.

## Main Directories

| Path | Responsibility |
|---|---|
| `src/bridge/` | Frontend-backend IPC contract |
| `src/editor/` | Milkdown, ProseMirror, source mode, and editing behavior |
| `src/ui/` | Menus, sidebar, editor area, settings, and dialogs |
| `src/styles/` | UI themes, document themes, and component styles |
| `src-tauri/src/document/` | Document model, saving, titles, and state |
| `src-tauri/src/settings/` | Settings structure and migration |
| `src-tauri/src/plugin/` | Plugin discovery, installation, loading, and signing |
| `src-tauri/src/lua/` | Lua sandbox and `nota.*` API |
| `src-tauri/src/commands/` | Tauri command entry points |

## Where a Change Begins

First determine which layer the problem belongs to:

- Typesetting and editor interaction: `src/editor/`
- UI layout and controls: `src/ui/`, `src/styles/`
- Files, system calls, and persistence: `src-tauri/src/`
- Plugin capabilities: `src-tauri/src/lua/api/`

Do not reimplement path, permission, or file logic in the frontend that the host already provides.
