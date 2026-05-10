# Memo

> *Your hands are covered in flour. The recipe is open in your browser. You say "Memo" — and it tells you exactly how much you need. No unlocking. No tapping. Just a conversation.*

**Memo** is an open-source AI companion for mobile that lives in your life, not just your phone. It knows your context, remembers what matters to you, and responds the moment you call its name — through AirPods, Apple Watch, or your phone screen.

---

## The Problem

Siri, Alexa, Google Assistant — they all answer questions. But they don't *know* you. Every conversation starts from zero. They can't see your open tabs, don't remember what you said yesterday, and certainly don't understand what's actually going on in your life right now.

We have powerful AI in our pockets, but it still feels like talking to a stranger every single time.

---

## What Memo Does Differently

**Always listening, never intrusive.**
Say Memo's name — through your AirPods, Apple Watch, or phone — and it wakes up. No button. No unlock. No waiting.

**Context that actually matters.**
Memo sees your open browser tabs, knows your calendar, remembers your habits and ongoing tasks. When you ask something, it answers based on what's actually happening in your world.

**A personality you define.**
Choose how Memo speaks to you. Warm and casual. Direct and sharp. Playful. Professional. It's not a generic assistant — it's *your* assistant.

**Memory across conversations.**
Told Memo you're allergic to gluten last week? It remembers. Working on a project for months? It knows the full story. No re-explaining. No starting over.

**Modular by design.**
Every feature is a toggle. Want proactive check-ins? Turn it on. Prefer it only speaks when spoken to? That's fine too. Memo adapts to you, not the other way around.

---

## Real-World Examples

- 🍞 **Cooking** — hands dirty, recipe open in browser. *"Memo, how much flour does this need?"* — it reads the tab and answers.
- 📅 **Morning** — walking out the door. *"Memo, what's my day?"* — calendar, weather, unread priorities.
- 🧠 **Deep work** — stuck on a problem. *"Memo, where did I leave off yesterday?"* — it knows.
- 💬 **Anytime** — you just need someone to think out loud with. Memo is there.

---

## Architecture

```
memo/
├── core/               # Memory engine, context manager, personality layer
├── integrations/       # Browser extension, calendar, OS hooks
├── voice/              # Wake word detection, audio pipeline
├── mobile/             # iOS & Android app (React Native)
└── sdk/                # Public SDK for third-party integrations
```

Memo is built as a clean SDK at its core. The memory layer, context system, and personality engine are all modular and open — so other developers can build their own companions on top of it.

Users bring their own API keys. No data leaves your device without your permission. No vendor lock-in.

---

## Roadmap

| Phase | Focus |
|-------|-------|
| **v0.1** | Core memory engine + Claude integration |
| **v0.2** | Wake word detection on iOS & Android |
| **v0.3** | Browser extension for tab context |
| **v0.4** | AirPods & Apple Watch support |
| **v0.5** | Calendar, reminders, habits integration |
| **v1.0** | Personality customization + public SDK |

---

## Tech Stack

- **Mobile** — React Native (iOS + Android)
- **AI** — Claude API (Anthropic) for reasoning and memory
- **Wake Word** — on-device detection, no cloud required
- **Storage** — local-first, encrypted
- **Browser Extension** — Chrome / Safari for tab context

---

## Contributing

Memo is early. If this idea resonates with you — whether you're a developer, designer, or someone who's just tired of talking to assistants that forget everything — you're welcome here.

Open issues, share ideas, or just star the repo to follow along.

---

## Why Open Source?

Because a companion that knows this much about your life should never be owned by a corporation. Memo is yours. The code is yours. The data is yours.

---

*Built by [@Nyraxi](https://github.com/Nyraxi)*
