---
name: dart-mcp
description: Manages active VM connections to Dart Tooling Daemon (DTD) for triggering hot reload, hot restart, and listing available tooling service URIs.
---

# Dart MCP Tooling Skill

Use this skill when developing locally with a running simulator/emulator and you want to apply edits dynamically.

## Connection Flow
1. Call `dtd` tool with command `listDtdUris` via `dart-mcp-server`.
2. Connect to the WebSocket URI returned by the list command.
3. Apply changes using:
   - `hot_reload` for UI styling adjustments.
   - `hot_restart` for changes in DI, routes, or initial application state.
