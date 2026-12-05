# Go AI Toolkit

Production-ready AI building blocks for Go.

Four packages. One toolkit. Everything you need to build AI-powered applications in Go.

## The Toolkit

| Package | What It Does | |
|---------|-------------|---|
| [**LangRails**](https://github.com/promptrails/langrails) | Unified LLM provider — 13 providers, streaming, tool calling, chain, graph, MCP, A2A, semantic cache, batch, files | [![Go](https://img.shields.io/github/v/tag/promptrails/langrails)](https://github.com/promptrails/langrails) |
| [**GuardRails**](https://github.com/promptrails/guardrails) | Content safety — 19 scanners, output guards, reversible PII anonymization, semantic (BYO-model) scanners | [![Go](https://img.shields.io/github/v/tag/promptrails/guardrails)](https://github.com/promptrails/guardrails) |
| [**MemoryRails**](https://github.com/promptrails/memoryrails) | Agent memory — embeddings, vector stores, semantic search, consolidation, scoping, knowledge graph | [![Go](https://img.shields.io/github/v/tag/promptrails/memoryrails)](https://github.com/promptrails/memoryrails) |
| [**MediaRails**](https://github.com/promptrails/mediarails) | AI media generation — speech, image, video; streaming, retry/fallback, async webhooks, 10 providers | [![Go](https://img.shields.io/github/v/tag/promptrails/mediarails)](https://github.com/promptrails/mediarails) |

## Demo: AI Chat TUI

This repo includes a terminal chat application that demonstrates all four packages working together.

![AI Chat TUI Demo](docs/demo.gif)

### How It Works

```
User Input
  │
  ├─→ GuardRails: block injection; anonymize PII to vault placeholders
  │                (the model never sees real PII); strip secrets
  │
  ├─→ MemoryRails: recall relevant memories from past conversations
  │
  ├─→ LangRails: send to LLM with context + memory + tools
  │     │
  │     └─→ MediaRails: generate images/audio/video (via tool calling),
  │          retried with backoff on transient failures
  │
  ├─→ GuardRails: restore the user's PII in the reply, scan output
  │
  └─→ MemoryRails: store the (redacted) conversation for future recall
```

The PII handling uses GuardRails' **reversible anonymization** (v0.4): the model
works on placeholders like `[EMAIL_1]`, and the real values are restored in the
reply — so the user sees their own data while the LLM, memory and history never
hold raw PII.

The header shows live **token usage and estimated cost** for the session. Per-model
pricing is pulled from the [models.dev](https://models.dev) catalog via
[`modelsdotdev-go`](https://github.com/promptrails/modelsdotdev-go); if pricing is
unavailable (offline or an unknown model), token counts are still tracked and the
cost is simply omitted.

### Try It

**Via Go:**

```bash
go install github.com/promptrails/go-ai-toolkit/cmd/chat@latest
export OPENAI_API_KEY=sk-...
ai-chat
```

**Via GitHub Release:**

Download the latest binary from [Releases](https://github.com/promptrails/go-ai-toolkit/releases), extract, and run:

```bash
export OPENAI_API_KEY=sk-...
./ai-chat
```

**From source:**

```bash
git clone https://github.com/promptrails/go-ai-toolkit
cd go-ai-toolkit
cp .env.example .env  # edit with your API key
make run
```

### Configuration

| Variable | Required | Default | Description |
|----------|----------|---------|-------------|
| `OPENAI_API_KEY` | Yes | — | OpenAI API key (LLM + DALL-E image gen) |
| `AI_MODEL` | No | `gpt-4o-mini` | Model to use |
| `AI_MEMORY` | No | `true` | Enable semantic memory |
| `AI_DATA_DIR` | No | `~/.ai-chat` | Data directory for SQLite |
| `ELEVENLABS_API_KEY` | No | — | ElevenLabs key (enables text-to-speech tool) |
| `FAL_API_KEY` | No | — | Fal AI key (enables video generation tool) |

### Media Tools

The chat supports AI media generation via tool calling. The LLM decides when to use these tools based on your request:

| Tool | Provider | Requires | Example |
|------|----------|----------|---------|
| `generate_image` | OpenAI DALL-E 3 | `OPENAI_API_KEY` (always available) | "Create an image of a sunset" |
| `text_to_speech` | ElevenLabs | `ELEVENLABS_API_KEY` | "Read this text aloud" |
| `generate_video` | Fal AI | `FAL_API_KEY` | "Generate a video of ocean waves" |

Tools are automatically registered when their API key is set. If no key is provided, the tool is simply not available.

### Commands

| Command | Description |
|---------|-------------|
| `/help` | Show available commands |
| `/memory` | List stored memories |
| `/forget` | Clear all memories |
| `/clear` | Clear chat history |
| `/quit` | Exit |

## Using the Toolkit in Your App

```go
import (
    "github.com/promptrails/langrails"
    "github.com/promptrails/langrails/llm"
    "github.com/promptrails/guardrails"
    "github.com/promptrails/guardrails/scanners"
    "github.com/promptrails/memoryrails"
    oaiEmbed "github.com/promptrails/memoryrails/embedders/openai"
    "github.com/promptrails/memoryrails/stores/inmemory"
)

// 1. LLM Provider (via registry)
provider, _ := llm.New(llm.OpenAI, "sk-...")

// 2. Safety Guard
guard := guardrails.New(
    guardrails.WithScanner(scanners.NewPromptInjection(), guardrails.ActionBlock),
    guardrails.WithScanner(scanners.NewPII(), guardrails.ActionRedact),
)

// 3. Agent Memory
memory := memoryrails.NewManager(
    oaiEmbed.New("sk-..."),
    inmemory.New(),
)

// Wire them together
input := guard.Scan(ctx, userInput)
if !input.Passed { /* blocked */ }

memories, _ := memory.Recall(ctx, input.Content, memoryrails.RecallOptions{Limit: 5})
resp, _ := provider.Complete(ctx, &langrails.CompletionRequest{
    Model:    "gpt-4o",
    Messages: buildMessages(input.Content, memories),
})

output := guard.Scan(ctx, resp.Content)
memory.Remember(ctx, input.Content, memoryrails.TypeConversation, nil)
```

## Documentation

| Package | Docs | Go Reference |
|---------|------|-------------|
| LangRails | [promptrails.github.io/langrails](https://promptrails.github.io/langrails) | [pkg.go.dev](https://pkg.go.dev/github.com/promptrails/langrails) |
| GuardRails | [promptrails.github.io/guardrails](https://promptrails.github.io/guardrails) | [pkg.go.dev](https://pkg.go.dev/github.com/promptrails/guardrails) |
| MemoryRails | [promptrails.github.io/memoryrails](https://promptrails.github.io/memoryrails) | [pkg.go.dev](https://pkg.go.dev/github.com/promptrails/memoryrails) |
| MediaRails | [promptrails.github.io/mediarails](https://promptrails.github.io/mediarails) | [pkg.go.dev](https://pkg.go.dev/github.com/promptrails/mediarails) |
| models.dev | [github.com/promptrails/modelsdotdev-go](https://github.com/promptrails/modelsdotdev-go) | [pkg.go.dev](https://pkg.go.dev/github.com/promptrails/modelsdotdev-go) |

## License

MIT — [PromptRails](https://promptrails.com)
