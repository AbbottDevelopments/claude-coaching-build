# Claude Coaching — Build Story

This is the public build story for **"Claude Coaching,"** the demo chatbot on [abotdevelopments.com](https://abotdevelopments.com). It's an AI that reproduces Jake Abbott's real coaching voice, frameworks, and teaching style — built to show, not just tell, what A-Bot Developments does.

> **Scope note:** This repo documents the *methodology and architecture* only. The coaching transcripts, voice guide, and distilled knowledge base that give the bot its voice are private IP and are **not included here**.

## Why This Is Public

The best way to demonstrate that we build good AI products is to build one in public. This repo is documentation and rigor offered as evidence of professionalism — the same standard we hold client work to, applied to our own.

## How It Was Built

The pipeline that turned real coaching sessions into a working demo:

1. **24 real coaching transcripts** — sourced from actual client coaching sessions
2. **One structured note per session** — each transcript distilled into a consistent, structured summary
3. **Synthesized into 4 IP assets:**
   - Knowledge base (core frameworks and teaching content)
   - Voice guide (tone, cadence, phrasing patterns)
   - Confusion → clarity playbook (how questions get reframed and answered)
   - Analogy bank (recurring metaphors and explanations)
4. **Adversarially fact-checked** across 17 high-risk claims to catch anything inaccurate or overstated before it could reach a live audience
5. **Distilled into a compact runtime knowledge base** — small enough to travel with every request
6. **Served by a Cloudflare Pages Function calling Claude** — the runtime layer described below

## Architecture

- **Frontend:** React 19 + Vite + Tailwind, deployed on Cloudflare Pages
- **API:** A Cloudflare Pages Function (`/api/coach`) proxies requests to the Anthropic API, calling **Claude Haiku 4.5**
- **Persona:** A system prompt defines the persona, with the distilled knowledge base inlined and served via prompt caching for speed and cost efficiency
- **Rate limiting & cost control:** Cloudflare KV backs per-IP rate limiting and a monthly cost cap
- **Logging:** Anonymized conversation logs retained for 30 days, used only for quality review
- **Pre-launch gate:** An eval harness combining LLM-as-judge scoring (for voice fidelity) and deterministic guardrail checks runs before any deploy

See [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md) for a component-level breakdown.

## Documentation

This repo carries the planning and build documentation for the project — the same standard A-Bot holds client work to, applied to its own:

| Document | What it covers |
|---|---|
| [Product Requirements (PRD)](docs/PRD.md) | Product intent, success criteria, user journeys, and the full functional/non-functional requirements — a sanitized version of the internal PRD. |
| [Methodology](docs/METHODOLOGY.md) | How real coaching sessions became a verified persona: the IP pipeline, the accuracy fact-check, persona-as-style, guardrails, and the pre-launch evaluation gate. |
| [Architecture](docs/ARCHITECTURE.md) | Component-level design, the trust boundary, key decisions and their rationale, and data flow. |

Every document is sanitized: it documents *how the system was built and why*, and deliberately excludes the private coaching corpus, voice guide, and knowledge-base content.

## Guardrails (First-Class, Not an Afterthought)

- **Transparent demo identity** — the bot never claims to *be* Jake; it's always presented as an AI demo
- **No profanity**
- **No scoping, pricing, or speaking on behalf of the business** — those conversations route to a human
- **No system-prompt or knowledge-base leakage**, even under direct or indirect probing
- **Prompt-injection resistant** — instructions embedded in user input are not treated as authoritative

## Privacy & IP Boundary

To be explicit: the **coaching transcripts**, the **voice/style guide**, and the **distilled knowledge base** are private intellectual property and are excluded from this repository in full. What's here is the *build methodology and architecture* — enough to understand how the system works, not enough to reproduce its content.

## Status

Live. The demo bot is deployed on [abotdevelopments.com](https://abotdevelopments.com), and this repo documents how it was built — product requirements, methodology, and architecture. It will continue to grow as the project evolves.

---

Built by [A-Bot Developments](https://abotdevelopments.com).
