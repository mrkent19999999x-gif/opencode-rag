# Agent Skills

Skills cho phép agent load instructions on-demand qua `skill` tool.

## Cấu trúc

```
.opencode/skills/<name>/SKILL.md
~/.config/opencode/skills/<name>/SKILL.md
.claude/skills/<name>/SKILL.md  (Claude compatible)
```

## Format SKILL.md

```markdown
---
name: git-release
description: Create consistent releases and changelogs
license: MIT
compatibility: opencode
metadata:
  audience: maintainers
  workflow: github
---
## What I do
- Draft release notes from merged PRs
- Propose a version bump
```

## Frontmatter Rules

| Field | Required | Ghi chú |
|-------|----------|---------|
| `name` | ✅ | 1-64 chars, lowercase, hyphen-separated |
| `description` | ✅ | 1-1024 chars |
| `license` | ❌ | |
| `compatibility` | ❌ | |
| `metadata` | ❌ | string-to-string map |

## Permission Control

```json
{
  "permission": {
    "skill": {
      "*": "allow",
      "internal-*": "deny",
      "experimental-*": "ask"
    }
  }
}
```

| Permission | Behavior |
|------------|----------|
| `allow` | Load ngay |
| `deny` | Ẩn khỏi agent |
| `ask` | Hỏi user trước khi load |

## Discovery

OpenCode tìm skill theo thứ tự:
1. `.opencode/skills/*/SKILL.md` (walk up từ cwd)
2. `.claude/skills/*/SKILL.md`
3. `.agents/skills/*/SKILL.md`
4. Global `~/.config/opencode/skills/*/SKILL.md`
