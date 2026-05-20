# OpenCode AI Overview

## Thông tin cơ bản

| Thuộc tính | Giá trị |
|---|---|
| **Tên** | OpenCode |
| **Loại** | AI Coding Agent (open source) |
| **GitHub** | https://github.com/anomalyco/opencode |
| **Stars** | 160K+ |
| **Contributors** | 900+ |
| **Monthly Users** | 7.5M+ |
| **License** | Apache 2.0 |

## Giao diện

- **Terminal UI (TUI)** - Giao diện chính trong terminal
- **Desktop App** - macOS, Windows, Linux (beta)
- **IDE Extension** - Tích hợp IDE
- **Web UI** - Giao diện web

## Tính năng chính

- LSP enabled - tự động load LSP cho LLM
- Multi-session - chạy nhiều agent song song
- Share links - chia sẻ session qua link
- GitHub Copilot / ChatGPT Plus/Pro login
- 75+ LLM providers qua Models.dev
- Any editor: terminal, desktop, IDE

## Core Concepts

| Concept | Mô tả |
|---------|-------|
| **Agent** | AI assistant chuyên biệt (Build, Plan, General, Explore, Scout) |
| **Skill** | SKILL.md - instructions load on-demand |
| **Rule** | AGENTS.md - instructions inject vào context |
| **MCP** | Model Context Protocol - kết nối tool/server bên ngoài |
| **Tool** | Các hành động agent có thể thực hiện (read, write, bash, ...) |
| **Permission** | Kiểm soát quyền của agent (allow/ask/deny) |
