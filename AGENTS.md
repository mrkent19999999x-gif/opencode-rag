# OpenCode RAG Knowledge Base

Project này chứa **Knowledge Base (RAG)** đầy đủ về OpenCode AI.

## Cấu trúc

```
opencode-rag/
├── opencode.json        # Config với instructions load docs
├── AGENTS.md            # Rules này
├── docs/                # Tài liệu RAG chính
│   ├── 01-overview.md
│   ├── 02-installation.md
│   ├── 03-configuration.md
│   ├── 04-rules-agents.md
│   ├── 05-skills.md
│   ├── 06-mcp-servers.md
│   ├── 07-providers-models.md
│   ├── 08-permissions.md
│   └── 09-tools-commands.md
├── rag/                 # Context structured cho AI
│   ├── context.json
│   └── rules.yaml
└── .opencode/skills/    # Skill để load on-demand
    └── opencode-rag/
        └── SKILL.md
```

## Cách dùng

1. Mở opencode trong project này để tự động load RAG
2. Hoặc copy `instructions` trong opencode.json sang project khác
3. Dùng `@rag-query` để tra cứu (subagent)

## RAG là gì?

RAG = Retrieval-Augmented Generation.
- **Retrieval**: Lấy tài liệu liên quan (các file .md trong docs/)
- **Augmented**: Thêm vào context của AI
- **Generation**: AI trả lời dựa trên tài liệu đó

Trong opencode: dùng `opencode.json` `instructions` field để load file `.md` vào context.
