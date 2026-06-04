# What is Jarvis — and what are we building

## The problem

Every productivity app, AI assistant, and focus tool operates in a silo. Your calendar doesn't know what you're working on. Your AI assistant doesn't know your schedule. Your screen time app doesn't know if the YouTube video you're watching is actually research. Your code editor doesn't know you have a client call in 20 minutes.

They all have a slice of your life. None of them have the full picture.

The result: tools that feel dumb. Interrupts that don't respect what you're doing. AI that can't actually help because it has no context. Screen time guilt with no useful redirect.

The deeper problem is that every device and app on the market is optimized to extract your attention. Not to build you. Not to protect your time. Not to help you become the person you're trying to become.

---

## What Jarvis is

Jarvis is not an app. It's an agent.

It runs on your machine, in the background, all the time. It observes everything — what you're working on, what you're consuming, who's emailing you, what's on your calendar. It listens when you speak. It remembers everything, permanently, without ever blowing up your storage.

And it acts. Not when you open it. Proactively. Based on what it knows about you right now and what it knows about you over time.

The best analogy isn't a productivity app. It's a chief of staff who sits next to you, watches what you're doing, and speaks up exactly when it's useful — and stays completely silent when it isn't.

---

## The core idea

Most personal AI tools are reactive. You open them, you type something, you get a response. They're fancy search boxes.

Jarvis is the inverse. It maintains a continuous, real-time model of your state:

- What you're doing right now (Accessibility API reading your screen)
- What you should be doing right now (your calendar and task context)
- What you've been doing (episodic memory, searchable semantic history)
- What's waiting for you (Gmail Pub/Sub, calendar push)

It makes decisions based on all of this, without you asking.

That's the gap nobody has filled. Not Notion AI. Not ChatGPT. Not Siri. Not Rewind. Not Cursor. Each of them is excellent at one layer. None of them are ambient.

---

## What we are building — phase by phase

### Phase 1 — The core loop (Stages 1–4)

The minimum version of Jarvis that feels alive.

A Go process that monitors your active window using the OS Accessibility API, runs Whisper in a subprocess for continuous voice input, and calls Claude with your current context whenever you ask it something or it detects you going off-track.

At the end of Phase 1, Jarvis can:
- Know what app you're in and what's on screen
- Hear your voice and respond to direct questions
- Roast you when you open Instagram mid-work session
- Answer questions about what you're working on using screen context

This is the version that will make you feel something the first time you run it.

### Phase 2 — Memory (Stages 5–6)

Jarvis stops being a stateless responder and becomes something that knows you.

The ring buffer keeps the last 50 events in RAM. A background goroutine compresses sessions into SQLite every hour. Another goroutine embeds summaries and stores them in Qdrant. All writes are non-blocking — the agent never waits.

At the end of Phase 2, Jarvis can:
- Remember what you worked on last Tuesday without you telling it
- Notice long-term patterns ("you always get distracted around 3pm")
- Give context-aware responses that reference your history

### Phase 3 — Integrations (Stages 7–9)

Jarvis connects to the services that hold your external world.

Gmail Pub/Sub means Jarvis has your email context loaded before you ask. Google Calendar means it knows your schedule and adjusts its interrupt behavior accordingly. Spotify means voice commands actually do something tangible.

At the end of Phase 3, Jarvis is a genuine assistant:
- "What do I have after this?" → instant answer
- "Play something to focus" → Spotify fires
- "Any urgent emails?" → summary from context already loaded

### Phase 4 — Codebase intelligence (Stage 10)

For developers, this is the phase that makes Jarvis indispensable at work.

tree-sitter parses your active project. Summaries are embedded into Qdrant. When you're in a coding session, Jarvis has indexed your entire codebase and is ready to answer questions about it without you copy-pasting files into a chat window.

This is the always-on Cursor that knows your whole project, not just the open file.

---

## Why open source

Every ambient agent that has been attempted is a cloud product. Rewind stores your screen recordings on their servers. Most AI assistants send your context to third-party APIs for processing.

The nature of what Jarvis does — watching your screen, listening to your voice, reading your emails — makes this a product that should only ever run on your own hardware, under your own control.

Open source also means the codebase can be inspected, forked, and extended. Jarvis with a Notion integration. Jarvis with a local LLM instead of the Claude API. Jarvis with a custom roast personality. All of this should be possible and straightforward.

---

## The long vision

Phase 1–4 builds the foundation: a local ambient agent that genuinely knows your context and acts on it.

Beyond that, Jarvis becomes a platform. Any tool you use regularly — your task manager, your note-taking app, your calendar, your communication tools — should be able to plug in as a perception source or an action target.

The agent brain gets more sophisticated over time. It learns your patterns. It knows that you do your best code work between 9am and 12pm. It knows that you always burn time on Twitter when you're avoiding something hard. It knows what "urgent" means for you specifically.

The roast mechanic that makes people laugh the first week becomes the accountability system they depend on by month three. The voice commands that feel like a party trick become faster than any keyboard shortcut. The memory that surfaces what you worked on two weeks ago becomes the tool you can't imagine not having.

Jarvis isn't trying to compete with any single app. It sits above all of them — the intelligence layer that makes every tool you already use work better for you specifically.

---

## Current status

This project is in early development. The architecture is designed. The build order is defined. Stage 1 (window monitor + Accessibility API) is the active focus.

If you want to contribute or follow along, watch this repo.
