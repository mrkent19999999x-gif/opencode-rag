# Rules & Agents

## Rules (AGENTS.md)

Rules là instructions trong file `AGENTS.md`, được inject vào context LLM.

### Types

| Type | Path | Mục đích |
|------|------|----------|
| **Project** | `./AGENTS.md` | Rules riêng cho project |
| **Global** | `~/.config/opencode/AGENTS.md` | Rules toàn cục |
| **Claude Compat** | `~/.claude/CLAUDE.md` | Fallback nếu không có AGENTS.md |

### Precedence

1. Local `AGENTS.md` (traverse từ cwd lên)
2. Global `~/.config/opencode/AGENTS.md`
3. `~/.claude/CLAUDE.md`

### Nội dung AGENTS.md

```markdown
# Project Rules
## Build
npm run build
## Test  
npm run test
## Conventions
- Dùng TypeScript strict mode
- Import shared từ packages/core/
```

## Agents

### Built-in Primary Agents

| Agent | Mode | Mô tả |
|-------|------|-------|
| **Build** | primary | Default - full tools |
| **Plan** | primary | Planning only - restricted permissions |

### Built-in Subagents

| Agent | Mode | Mô tả |
|-------|------|-------|
| **General** | subagent | Đa năng, có thể modify files |
| **Explore** | subagent | Read-only, tìm kiếm code |
| **Scout** | subagent | Research external docs |

### Custom Agents

**JSON format (opencode.json)**:
```json
{
  "agent": {
    "code-reviewer": {
      "description": "Reviews code",
      "mode": "subagent",
      "model": "anthropic/claude-sonnet-4-20250514",
      "prompt": "{file:./prompts/review.txt}",
      "permission": { "edit": "deny", "bash": "deny" }
    }
  }
}
```

**Markdown format** (`.opencode/agents/review.md`):
```markdown
---
description: Code review without edits
mode: subagent
permission:
  edit: deny
  bash: deny
---
You are in code review mode...
```

### Agent Options

| Option | Mô tả |
|--------|-------|
| `description` | (required) Mô tả agent |
| `mode` | `primary`, `subagent`, `all` |
| `model` | Override model riêng |
| `temperature` | 0.0-1.0 (mặc định 0) |
| `steps` | Max iterations |
| `prompt` | `{file:./path.txt}` |
| `permission` | allow/ask/deny per tool |
| `color` | Hex color (#FF5733) |
| `hidden` | Ẩn khỏi @ menu |
