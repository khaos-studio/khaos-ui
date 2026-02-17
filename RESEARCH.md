# khaos-ui Research: Web UI Layer for Khaos Ecosystem

**Objective:** Identify the best framework for building flexible, scalable web app interfaces that complement khaos-tools CLI and daemon ecosystem.

**Research Lead:** Khaos Team  
**Date Started:** Feb 17, 2026  
**Status:** Phase 1 - Framework Evaluation

---

## Problem Statement

The Khaos ecosystem currently has:
- **khaos-tools**: Headless engine (CLI + daemons)
- **khaos-tui**: Terminal UI orchestrator

We need a **third option**: Local web apps that:
- Spawn from CLI commands or daemons
- Run on localhost with their own backing service
- Provide flexible, context-specific UIs for different use cases
- Share common patterns but allow UI diversity

**Key Constraint:** This must not be locked to a single framework. We want **scalable, delegated UI development** where different teams/developers can build interfaces in their preferred stack.

---

## Candidate Frameworks

### 1. SvelteKit
**Category:** Full-stack meta-framework (Svelte)

**Strengths:**
- Smallest bundle sizes (compiler-driven)
- Excellent DX (simple, readable component syntax)
- Built-in routing, SSR, API routes
- Fast build times
- Great for interactive dashboards

**Weaknesses:**
- Smaller ecosystem than React/Vue
- Less community depth (potential hiring challenge)
- Fewer UI component libraries

**Best for:** Lightweight, bespoke interfaces; internal tools

---

### 2. Vue + Nuxt
**Category:** Full-stack meta-framework (Vue 3)

**Strengths:**
- Excellent balance: simple syntax + powerful ecosystem
- Larger community than Svelte, smaller than React
- Strong component library ecosystem (PrimeVue, Headless UI, etc.)
- File-based routing, SSR, API routes
- Progressive enhancement possible

**Weaknesses:**
- Slightly larger bundles than Svelte
- Less TypeScript-first than modern alternatives

**Best for:** Production apps; rich UI ecosystems; team scalability

---

### 3. Solid.js
**Category:** Fine-grained reactivity framework

**Strengths:**
- Extremely performant (fine-grained reactivity, no virtual DOM)
- Small bundle size
- Excellent TypeScript support
- Fast compilation

**Weaknesses:**
- Newer, smaller community
- Fewer pre-built components/UI libraries
- Steeper learning curve for Vue/React developers

**Best for:** Performance-critical interfaces; technical teams

---

### 4. Astro
**Category:** Framework-agnostic static site generator + islands

**Strengths:**
- Mix and match UI frameworks (Svelte + React + Vue in same app)
- Excellent for multi-interface pattern
- Zero JS by default (excellent performance)
- Great DX with file-based routing

**Weaknesses:**
- Best for static/static-heavy content
- Less ideal for highly interactive apps
- Adds complexity if mixing frameworks

**Best for:** Content-driven interfaces; multi-framework teams

---

### 5. Go-based (Templ + htmx)
**Category:** Server-rendered + hypertext-driven

**Strengths:**
- Aligns with khaos-tools tech stack (already Go)
- Minimal JavaScript (htmx for interactivity)
- Fast server rendering
- Single-language development

**Weaknesses:**
- Different paradigm from modern SPAs
- Limited ecosystem vs JS frameworks
- Less suitable for complex interactive UIs

**Best for:** Server-centric architectures; minimal frontend complexity

---

## Decision Matrix

### Scoring: 1 (Poor) to 5 (Excellent)

| Criteria | Weight | SvelteKit | Vue+Nuxt | Solid.js | Astro | Go+Templ |
|----------|--------|-----------|----------|----------|-------|----------|
| **Bundle Size** | 5% | 5 | 4 | 5 | 5 | 5 |
| **Developer Experience** | 15% | 5 | 5 | 3 | 4 | 3 |
| **Learning Curve (team)** | 10% | 4 | 5 | 2 | 4 | 3 |
| **Component Ecosystem** | 15% | 2 | 5 | 2 | 4 | 1 |
| **TypeScript Support** | 10% | 5 | 4 | 5 | 4 | 5 |
| **Scalability (team)** | 15% | 3 | 5 | 2 | 4 | 2 |
| **Production Maturity** | 10% | 4 | 5 | 3 | 4 | 5 |
| **Deployment (localhost)** | 10% | 5 | 5 | 5 | 4 | 5 |
| **Extensibility** | 10% | 4 | 5 | 3 | 5 | 2 |
| **Community Support** | 0% | 3 | 4 | 2 | 4 | 3 |
| | | | | | | |
| **WEIGHTED TOTAL** | 100% | **4.0** | **4.7** | **3.3** | **4.1** | **3.3** |

---

## Recommendation Summary

### Primary Choice: **Vue + Nuxt**
- **Score: 4.7/5.0**
- Best overall balance for khaos-ui ecosystem
- Strong component ecosystem enables diverse interface patterns
- Scalable for team growth
- Production-proven

**Why Vue over Svelte:**
- Larger ecosystem (critical for delegated UI development)
- Stronger community depth (hiring/knowledge sharing)
- More component libraries available
- Equal DX with better scalability

**Why Nuxt specifically:**
- File-based routing out of box
- Built-in API routes (perfect for talking to khaos-tools)
- SSR + static generation options
- Composable architecture

---

### Secondary Choice: **SvelteKit**
- **Score: 4.0/5.0**
- Strong alternative if team prefers maximum simplicity
- Better for bespoke, lightweight interfaces
- Lower operational overhead

**Use when:** Individual apps need extreme performance or minimal bundle

---

### Experimental: **Astro + Framework Mix**
- **Score: 4.1/5.0**
- Consider if multiple teams want different frameworks
- Astro allows Vue for some views, Svelte for others in same repo

---

## Recommendation: Start with Nuxt

**Phase 1 Strategy:**
1. **Template + scaffolding** using Nuxt
2. **Proto one interface** (port TUI scene-analysis view to web)
3. **Document patterns** for extending/creating new apps
4. **Enable delegation** — other teams can build Nuxt apps independently

**Why Nuxt enables ecosystem growth:**
- Clear conventions (everyone knows where routes, services, components go)
- API routes talk directly to khaos-tools services
- Component library ready (PrimeVue, Headless UI, etc.)
- Strong docs and community

---

## Architecture: How Apps Talk to Services

```
localhost:3000 (Nuxt app spawned by CLI)
    ├─ Frontend: Interactive UI (Vue components)
    ├─ API routes: /api/... → call khaos-tools services
    └─ Service connection:
         ├─ HTTP (simplest)
         ├─ WebSocket (real-time)
         └─ IPC (if co-located)
```

**Service comm recommendation:** Start with HTTP, allow WebSocket for real-time updates.

---

## Next Steps

1. **Prototype Phase:**
   - [ ] Create Nuxt starter template
   - [ ] Port one TUI view (e.g., Scene Analysis panel)
   - [ ] Verify service communication pattern
   - [ ] Document component patterns

2. **Team Feedback:**
   - [ ] Get feedback on DX from team
   - [ ] Validate framework choice
   - [ ] Adjust if needed

3. **Documentation:**
   - [ ] Write "Creating a New khaos-ui App" guide
   - [ ] Document API route patterns
   - [ ] Component architecture guide

4. **Scaling:**
   - [ ] Enable teams to create independent Nuxt apps
   - [ ] Define CLI spawning mechanism
   - [ ] Service mesh / daemon coordination

---

## References & Resources

**Vue/Nuxt Docs:**
- https://vuejs.org
- https://nuxt.com

**Component Libraries:**
- https://primevue.org
- https://headlessui.com

**Comparison Resources:**
- https://github.com/sorrycc/awesome-javascript
- https://2024.stateofjs.com

---

**Decision Owner:** K  
**Approved:** [pending]  
**Finalized:** [pending]
