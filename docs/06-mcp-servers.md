# MCP Servers

Model Context Protocol - kết nối tools/services bên ngoài.

## Cấu hình trong opencode.json

```json
{
  "mcpServers": {
    "github": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-github"],
      "env": {
        "GITHUB_TOKEN": "${GITHUB_TOKEN}"
      }
    },
    "playwright": {
      "command": "npx",
      "args": ["-y", "@playwright/mcp"],
      "env": {}
    },
    "jadx": {
      "command": "jadx",
      "args": [],
      "env": {
        "JADX_WORKSPACE": "/path/to/jar"
      },
      "alwaysAllow": []
    }
  }
}
```

## Transport Types

| Type | Mô tả | Ví dụ |
|------|-------|-------|
| **stdio** | Subprocess | `npx ...` |
| **http** | HTTP endpoint | github, gitlab |
| **sse** | Server-Sent Events | asana |

## Env Variables

- Dùng `${VAR_NAME}` để tham chiếu biến môi trường
- Có thể dùng `.env` file

## alwaysAllow

Danh sách tools không cần xác nhận từ user. Mặc định rỗng.
