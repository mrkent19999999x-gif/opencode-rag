# Configuration (opencode.json)

File cấu hình chính: `opencode.json` trong project root.

## Schema

```json
{
  "$schema": "https://opencode.ai/config.json",
  "name": "project-name",
  "version": "1.0.0",
  "description": "...",
  "instructions": ["docs/*.md"],
  "agent": { ... },
  "permission": { ... },
  "tools": { ... },
  "mcpServers": { ... }
}
```

## Instructions (RAG)

Load file `.md` vào context - đây là cách tạo RAG trong opencode:

```json
{
  "instructions": [
    "docs/development-standards.md",
    "test/testing-guidelines.md",
    "packages/*/AGENTS.md",
    "https://raw.githubusercontent.com/org/docs/main/style.md"
  ]
}
```

- Hỗ trợ glob pattern (`docs/*.md`)
- Hỗ trợ remote URL
- Kết hợp với AGENTS.md

## Config Locations

| Scope | Path |
|-------|------|
| **Project** | `./opencode.json` |
| **Global** | `~/.config/opencode/opencode.json` |
| **CLI** | `~/.opencode/package.json` (plugin config) |

## Key Fields

| Field | Mô tả |
|-------|-------|
| `instructions` | Load file markdown vào context (RAG) |
| `agent` | Định nghĩa custom agents |
| `permission` | Global permissions |
| `tools` | Cấu hình tools |
| `mcpServers` | MCP server configs |
