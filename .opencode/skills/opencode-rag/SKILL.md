---
name: opencode-rag
description: Knowledge Base (RAG) về OpenCode AI - cấu hình, agents, skills, MCP, permissions
license: MIT
compatibility: opencode
metadata:
  audience: developers
  type: knowledge-base
---
## OpenCode RAG Knowledge Base

Skill này cung cấp tài liệu RAG đầy đủ về OpenCode AI.

### Khi nào dùng

- Cần tra cứu cách cấu hình opencode.json
- Muốn tạo custom agent hoặc skill
- Cần hiểu về permissions, MCP servers
- Muốn biết RAG hoạt động thế nào trong opencode

### Cách load

Skill tự động được phát hiện khi ở trong project `opencode-rag/`.
Để dùng ở project khác, copy `instructions` field từ `opencode.json`.

### Nội dung

- `docs/01-overview.md` - Tổng quan OpenCode
- `docs/02-installation.md` - Cài đặt
- `docs/03-configuration.md` - Cấu hình opencode.json
- `docs/04-rules-agents.md` - Rules & Agents
- `docs/05-skills.md` - Skills
- `docs/06-mcp-servers.md` - MCP Servers
- `docs/07-providers-models.md` - Providers & Models
- `docs/08-permissions.md` - Permissions
- `docs/09-tools-commands.md` - Tools & Commands
