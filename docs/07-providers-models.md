# Providers & Models

## OpenCode Zen

Curated models tested bởi OpenCode team. Dễ dùng nhất.

```bash
/connect  # Trong TUI -> chọn opencode
```

## Provider Directory

| Provider | Format | Ghi chú |
|----------|--------|---------|
| **Anthropic** | `anthropic/claude-sonnet-4-20250514` | Claude models |
| **OpenAI** | `openai/gpt-5` | GPT models |
| **Google** | `google/gemini-3.1-flash` | Gemini models |
| **OpenRouter** | `openrouter/...` | Nhiều models |
| **GitHub Copilot** | Login qua GitHub | Dùng Copilot account |
| **ChatGPT Plus/Pro** | Login qua OpenAI | Dùng ChatGPT account |
| **Local** | Ollama, vllm, ... | Models local |

## Model ID Format

```
provider/model-id
```

Ví dụ:
- `anthropic/claude-sonnet-4-20250514`
- `opencode/gpt-5.1-codex`
- `openrouter/google/gemini-3.1-flash-free`

## Override Model per Agent

```json
{
  "agent": {
    "plan": {
      "model": "anthropic/claude-haiku-4-20250514"
    },
    "build": {
      "model": "anthropic/claude-sonnet-4-20250514"
    }
  }
}
```
