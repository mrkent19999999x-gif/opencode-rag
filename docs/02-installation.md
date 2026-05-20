# Installation

## Quick Install

```bash
curl -fsSL https://opencode.ai/install | bash
```

## Package Managers

| Manager | Command |
|---------|---------|
| **npm** | `npm install -g opencode-ai` |
| **bun** | `bun install -g opencode-ai` |
| **pnpm** | `pnpm install -g opencode-ai` |
| **yarn** | `yarn global add opencode-ai` |
| **brew** | `brew install anomalyco/tap/opencode` |
| **choco** | `choco install opencode` |
| **scoop** | `scoop install opencode` |
| **docker** | `docker run -it --rm ghcr.io/anomalyco/opencode` |

## Initialize Project

```bash
cd /path/to/project
opencode       # Start opencode
/init          # Tạo AGENTS.md tự động
```

## Configure Provider

1. Trong TUI, gõ `/connect`
2. Chọn opencode (Zen) hoặc provider khác
3. Dán API key
