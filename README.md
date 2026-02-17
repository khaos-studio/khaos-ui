# khaos-ui: Web UI Layer for Khaos Ecosystem

**The web interface sibling to khaos-tui.**

Local web apps spawned from CLI/daemons. Flexible, scalable, delegated UI development.

## Vision

```
khaos-tools (headless engine)
    ├─ CLI (go binary)
    ├─ Daemons (services)
    ├─ khaos-tui (terminal UI)
    └─ khaos-ui (web UI layer) ← you are here
         ├─ Scene analysis dashboard
         ├─ Character builder
         ├─ Story graph explorer
         └─ [any team can add more]
```

## Current Phase

**Phase 1: Research & Framework Selection**

We're evaluating modern web frameworks to find the best fit for:
- Lightweight, fast interfaces
- Easy to spawn on localhost
- Scalable for multiple, independent apps
- Clear patterns for team delegation

**See:** `RESEARCH.md` for framework comparison matrix and recommendation.

## Status

- 🔬 **Research phase** — Framework decision in progress
- 📊 **Decision matrix** — Complete (Vue+Nuxt recommended)
- 🚀 **Next:** Prototype phase (port TUI view to web, validate communication)

## Getting Started (When Ready)

```bash
# TBD: Scaffold a new khaos-ui app
khaos-ui create my-dashboard

# TBD: Spin it up
npm run dev

# Web app runs on localhost:3000
# Connected to khaos-tools services
```

## Architecture

- **Framework:** Vue 3 + Nuxt (research-recommended)
- **Communication:** HTTP API routes + WebSocket (real-time)
- **Service:** Each spawned app talks to khaos-tools backend
- **Deployment:** Local development first, scale as needed

## Contributing

All teams welcome. See `RESEARCH.md` for context and decision rationale.

---

**Learn more:** See `RESEARCH.md` for framework analysis and decision matrix.

**Questions?** Open a discussion in the Development gear repo.
