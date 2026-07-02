# Architecture

High-level expansion of the architecture summarized in the main [README](../README.md). No secrets, credentials, or private content live in this document.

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

## What's Deliberately Not Here

- Coaching transcripts
- The voice/style guide
- The distilled knowledge base content
- Any credentials, API keys, or KV namespace bindings
