# Jarvis

> An ambient desktop agent that knows what you're doing, remembers everything, and acts on your behalf — in real time.

Jarvis is an open-source, always-on personal AI agent that runs on your machine. It observes your screen through the OS Accessibility API, listens to your voice, reads your emails and calendar, and takes action — all without ever leaving your laptop.

No SaaS. No subscription. No cloud storing your life. Your machine, your agent.

---

## What it does

| Mode | What Jarvis does |
|---|---|
| **Coding session** | Reads your active file and codebase, answers questions, suggests fixes without you switching context |
| **Reading news / YouTube** | Detects what you're consuming, does a web search, surfaces deeper context or related material |
| **Distracted** | Notices you opened Instagram mid-deep-work block. Roasts you. Redirects you. |
| **Voice command** | "Open Spotify, play X" → plays. "Check my emails" → summarises. "What does this error mean?" → answers. |
| **Calendar-aware** | Knows your schedule for the day. Reminds you 15 minutes before calls. Changes interrupt tolerance based on whether you're in a focus block. |
| **Idle / thinking** | Stays quiet. Only speaks when it has something worth saying. |

---

## Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                     PERCEPTION LAYER                        │
│   Accessibility API  │  Voice (Whisper)  │  Browser ext     │
│   Gmail Pub/Sub      │  Google Calendar  │  Window monitor  │
└──────────────────────────────┬──────────────────────────────┘
                               │  event stream (Go channels)
┌──────────────────────────────▼──────────────────────────────┐
│                      MEMORY LAYER                           │
│  L1 Ring buffer (RAM, 50 events, instant)                   │
│  L2 Episodic log (SQLite, session summaries, <5ms)          │
│  L3 Semantic store (Qdrant local, vector search, 20-50ms)   │
│  L4 Cold archive (flat files, auto-pruned after 30d)        │
└──────────────────────────────┬──────────────────────────────┘
                               │  context inject
┌──────────────────────────────▼──────────────────────────────┐
│                      AGENT BRAIN                            │
│   Context classifier  │  Intent detector  │  Action planner │
│                   Claude API                                │
└──────────────────────────────┬──────────────────────────────┘
                               │  action dispatch
┌──────────────────────────────▼──────────────────────────────┐
│                      ACTION LAYER                           │
│  Spotify API  │  Web search (Tavily)  │  Codebase RAG       │
│  Voice out (Piper/ElevenLabs)  │  Gmail MCP  │  Calendar    │
└─────────────────────────────────────────────────────────────┘
                               │  feedback loop
                               └──────► PERCEPTION LAYER
```

---

## How the memory works

Jarvis never blows up your storage or RAM. The memory system is surgical.

**L1 — Ring buffer (RAM)**
A fixed 50-slot circular buffer. Every new event overwrites the oldest. ~25KB in memory. Never grows. This is the agent's "right now" context.

**L2 — Episodic log (SQLite)**
Every hour, a background goroutine compresses the ring buffer into a single structured summary and writes it to SQLite. One session = one row. ~5MB per year. Queried in milliseconds.

**L3 — Semantic memory (Qdrant local)**
Episode summaries, email summaries, and codebase file summaries are embedded using `nomic-embed-text` via Ollama and stored in a local Qdrant instance. Similarity search in 20–50ms. ~21MB per year.

**L4 — Cold archive (flat files)**
Raw event logs and full transcripts. Never loaded into context. Pruned automatically after 30 days. Audit trail only.

**Full storage budget: ~1GB after year one.**

---

## How it sees your screen

Jarvis uses the OS Accessibility API — the same API screen readers use. It reads the semantic structure of your UI without taking screenshots.

- **macOS** — AX API via CGo bindings to ApplicationServices
- **Windows** — UI Automation via `go-ole`
- **Linux** — AT-SPI2 via D-Bus (`godbus`)

This means Jarvis knows: active app, window title, exact text content on screen, focused element, URL in the browser — all without a single screenshot. Screenshots are reserved as a fallback for edge cases where the accessibility tree is ambiguous.

---

## How it listens

Whisper (base/small model) runs as a subprocess. Two modes:

- **Hotword mode** — always listening at low compute for a trigger phrase, then activating full transcription
- **Hotkey mode** — push-to-talk via a global keyboard shortcut (lower compute, simpler)

Response is via local TTS (Piper) or ElevenLabs for higher quality.

---

## Tech stack

| Component | Technology |
|---|---|
| Orchestrator | Go |
| Screen reading | Accessibility API (CGo / go-ole / godbus) |
| Voice input | Whisper (subprocess) |
| Voice output | Piper TTS / ElevenLabs |
| Embeddings | nomic-embed-text via Ollama |
| Vector store | Qdrant (local instance) |
| Episodic store | SQLite |
| Agent brain | Claude API (claude-sonnet) |
| Web search | Tavily API |
| Music | Spotify Web API |
| Email | Gmail Pub/Sub webhook |
| Calendar | Google Calendar API |
| Codebase parsing | tree-sitter |

---

## Build order

The project is built in stages. Each stage is independently useful.

- [ ] **Stage 1** — Window monitor + Accessibility API reader
- [ ] **Stage 2** — Voice input loop (Whisper subprocess + hotkey)
- [ ] **Stage 3** — Agent brain (Claude API + context injection)
- [ ] **Stage 4** — Terminal output and basic voice response
- [ ] **Stage 5** — L1/L2 memory (ring buffer + SQLite episodic log)
- [ ] **Stage 6** — L3 semantic memory (Qdrant + nomic embeddings)
- [ ] **Stage 7** — Gmail Pub/Sub webhook listener
- [ ] **Stage 8** — Spotify integration
- [ ] **Stage 9** — Google Calendar integration
- [ ] **Stage 10** — Codebase RAG (tree-sitter + Qdrant)

---

## Hardware requirements

Jarvis is designed to run comfortably on a mid-range laptop. Tested configuration:

- CPU: Ryzen 7 7840HS (or equivalent)
- GPU: RTX 3050 6GB VRAM (used for Whisper + embeddings only)
- RAM: 16GB
- Storage: 512GB SSD (~1GB consumed after year one)

The agent process itself consumes approximately 1.2GB RAM total at steady state.

---

## Contributing

This is an open-source project. Contributions welcome — especially:

- Platform-specific Accessibility API bindings
- Additional action integrations (Notion, Linear, etc.)
- Local LLM support as an alternative to Claude API
- Better hotword detection

Open an issue before starting large changes.

---

## License

MIT
