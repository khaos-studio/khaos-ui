# khaos-ui Decision Log

**Track framework and architectural decisions for the web UI layer.**

---

## Decision 1: Primary Framework

**Date:** Feb 17, 2026  
**Decision:** Vue 3 + Nuxt  
**Score:** 4.7/5.0

**Rationale:**
- Best balance of DX, ecosystem, and team scalability
- Strong component library ecosystem (PrimeVue, Headless UI, etc.)
- Production-proven
- File-based routing + API routes enable rapid app development
- Clear patterns for team delegation

**Alternatives Considered:**
1. SvelteKit (4.0/5.0) — Simpler but smaller ecosystem
2. Astro (4.1/5.0) — Multi-framework support, more complex
3. Solid.js (3.3/5.0) — High performance, steep learning curve
4. Go+Templ (3.3/5.0) — Aligns with khaos-tools, limited interactivity

**Approved by:** K  
**Date Approved:** [pending]  
**Status:** Pending team feedback on prototype

---

## Decision 2: Service Communication Pattern

**Date:** [pending prototype]  
**Decision:** [HTTP + optional WebSocket]

**To determine via prototype:**
- How does spawned web app talk to khaos-tools backend?
- HTTP API routes (Nuxt /api/) or direct IPC?
- WebSocket for real-time updates, or HTTP polling?
- Authentication/authorization between app and service?

---

## Decision 3: App Spawning Mechanism

**Date:** [pending prototype]  
**Decision:** [TBD]

**To research:**
- CLI command to spawn app: `khaos-ui serve <app-name>`?
- Or: Daemon that manages app lifecycle?
- How do multiple apps coexist on different ports?
- Port auto-assignment or explicit mapping?

---

## Decision 4: Component Library

**Date:** [pending prototype]  
**Decision:** [PrimeVue or Headless UI?]

**To evaluate:**
- PrimeVue: Rich, pre-built components (heavier)
- Headless UI: Lightweight, unstyled, composable (TailwindCSS)
- Hybrid approach?

---

## Decision 5: Deployment & Distribution

**Date:** [pending MVP]  
**Decision:** [TBD]

**To plan:**
- How are apps distributed to users?
- Part of khaos-foundation installer?
- Self-contained npm packages?
- GitHub releases?

---

## Process for New Decisions

1. **Open issue** in khaos-ui describing decision needed
2. **Research phase** if needed (spike, prototype, comparison)
3. **Document** in this log with rationale
4. **Get approval** from K
5. **Archive** old decisions with outcome

---

**Last Updated:** Feb 17, 2026  
**Next Review:** After prototype phase
