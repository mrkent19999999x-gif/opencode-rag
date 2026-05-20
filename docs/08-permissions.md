# Permissions

Kiểm soát actions agent có thể thực hiện.

## Permission Levels

| Level | Behavior |
|-------|----------|
| `allow` | Cho phép không cần hỏi |
| `ask` | Hỏi user trước khi chạy |
| `deny` | Chặn hoàn toàn |

## Available Permission Keys

| Key | Tools it gates |
|-----|----------------|
| `read` | `read` |
| `edit` | `write`, `edit`, `apply_patch` |
| `glob` | `glob` |
| `grep` | `grep` |
| `list` | `list` |
| `bash` | `bash` |
| `task` | `task` |
| `webfetch` | `webfetch` |
| `websearch` | `websearch` |
| `skill` | `skill` |
| `question` | `question` |
| `todowrite` | `todowrite`, `todoread` |

## Global Config

```json
{
  "permission": {
    "edit": "ask",
    "bash": {
      "*": "ask",
      "git status *": "allow",
      "git log*": "allow"
    }
  }
}
```

## Per-Agent Override

```json
{
  "agent": {
    "plan": {
      "permission": {
        "edit": "deny",
        "bash": "deny"
      }
    },
    "build": {
      "permission": {
        "edit": "allow",
        "bash": "allow"
      }
    }
  }
}
```

## MCP Tool Patterns

Dùng wildcard pattern cho MCP tools:
```json
{
  "permission": {
    "mymcp_*": "deny",
    "mymcp_search": "ask"
  }
}
```

## Task Permissions

Kiểm soát subagent nào được gọi:
```json
{
  "agent": {
    "orchestrator": {
      "permission": {
        "task": {
          "*": "deny",
          "orchestrator-*": "allow",
          "code-reviewer": "ask"
        }
      }
    }
  }
}
```
