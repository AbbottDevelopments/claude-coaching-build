# Architecture

High-level expansion of the architecture summarized in the main [README](../README.md). No secrets, credentials, or private content live in this document.

## At a Glance

The coaching bot is a **brownfield extension of an existing marketing site** — not a greenfield app. That constraint shaped nearly every decision: reuse the deployed stack and an already-proven serverless proxy pattern rather than introduce new frameworks or infrastructure.

- **Stack:** React 19 + TypeScript + Vite (multi-page) + Tailwind CSS, on **Cloudflare Pages**
- **Backend:** a single Cloudflare Pages Function (serverless), no separate server, no database
- **Model:** Claude **Haiku 4.5** via the Anthropic Messages API
- **State:** Cloudflare KV (rate-limit counters + anonymized logs) — no relational DB in v1

## The Trust Boundary (the decision that matters most)

The single most important architectural rule: **the persona system prompt and the distilled knowledge base never reach the browser.**

- Everything in the frontend layer is **public** — it ships in the bundle a user can read.
- Everything in the serverless function is **server-side** — the system prompt, the knowledge base, and the API key live here and are never sent to the client.

The chat widget talks *only* to `/api/coach`. It never sees the knowledge base and never holds the API key. This boundary is what makes it safe to build a persona bot on private IP in public: the *method* is documented (this repo), while the *content* stays behind the function. Any change that would place knowledge-base or prompt content in the client bundle is treated as a defect.

## Components

**Frontend**
- React 19 + Vite + Tailwind CSS
- Deployed as a static site on Cloudflare Pages

**API layer**
- A single Cloudflare Pages Function at `/api/coach`
- Acts as a proxy between the frontend and the Anthropic API — the frontend never talks to Anthropic directly, and no API key is exposed client-side
- Calls **Claude Haiku 4.5**

**Persona & knowledge injection**
- A system prompt defines the assistant's persona and behavioral guardrails
- The distilled runtime knowledge base (derived from the private IP pipeline described in the README) is inlined into the system prompt
- Prompt caching is used so the (relatively static) persona + knowledge base payload isn't re-processed on every request, keeping latency and cost down

**Rate limiting & cost control**
- Cloudflare KV stores per-IP request counters for rate limiting
- A monthly cost cap is enforced at the function level to bound total spend regardless of traffic

**Logging**
- Anonymized conversation logs are written to storage for a 30-day retention window
- Used only for quality review and guardrail auditing — not for retraining or redistribution

**Pre-launch evaluation gate**
- Before any deploy, an eval harness runs two categories of checks:
  - **LLM-as-judge scoring** — evaluates voice fidelity against the (private) voice guide
  - **Deterministic guardrail checks** — scripted checks for the hard constraints (no profanity, no pricing claims, no persona break, no leakage, injection resistance)
- A deploy only proceeds once both categories pass

## Data Flow

1. User sends a message from the browser to `/api/coach`
2. The Pages Function attaches the cached system prompt (persona + distilled KB) and forwards the conversation to the Anthropic API
3. Claude Haiku 4.5 generates a response
4. The function checks the response against lightweight runtime guardrail logic before returning it to the browser
5. The exchange is anonymized and logged with a 30-day TTL
6. Rate-limit and cost-cap counters in Cloudflare KV are updated

## Key Design Decisions & Rationale

| Decision | Why |
|---|---|
| **Extend the existing site; no new starter** | The site already shipped a proven serverless-proxy pattern for a different bot. Reusing it removed framework risk and let the work concentrate on the hard parts (persona, knowledge base, evaluation). |
| **A new, sibling function — kept separate** | The site already had a general assistant. The coaching bot is a *distinct* function with its own persona and scope, so the two never bleed into each other. |
| **Inline distilled knowledge base + prompt caching** | Small enough to send with every request; caching means multi-turn conversations bill the large, static payload at the cached rate — this is what makes long teaching conversations affordable. |
| **Non-streaming + typing indicator (v1)** | Simpler and reliable for launch; streaming is a deliberate future enhancement, not a v1 requirement. |
| **Rate limiting + a monthly cost cap in code** | The real cost/abuse control. A conversation-length limit exists too, but it's a UX wrap device — the spend ceiling is what actually bounds cost. |
| **Cloudflare KV with a 30-day TTL for logs** | Anonymized logs expire automatically, so the privacy commitment (auto-delete within 30 days) is enforced by the storage layer itself — no cleanup job to forget. |
| **Eval harness as a hard launch gate** | Voice fidelity and guardrail compliance are verified before every deploy and after every knowledge-base re-cut. See [`METHODOLOGY.md`](METHODOLOGY.md). |

## What's Deliberately Not Here

- Coaching transcripts
- The voice/style guide
- The distilled knowledge base content
- Any credentials, API keys, or KV namespace bindings
