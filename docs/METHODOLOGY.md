# Methodology — From Real Coaching to a Verified Persona

This document explains *how* the Claude Coaching bot was built: the pipeline that turns real coaching sessions into a persona that sounds like Jake, stays accurate, and stays disciplined.

> **IP boundary.** This describes the *method*. The coaching transcripts, the structured notes, the voice guide, and the distilled knowledge base are private intellectual property and are **not** included in this repository. What's here is enough to understand the approach — not enough to reproduce the content.

---

## The Problem With "AI Clones of an Expert"

Most "expert-in-a-box" bots fail in one of three ways:

1. **They're ungrounded** — they hallucinate the expert's positions because nothing anchors them to what the expert actually said.
2. **They get dumber** — heavy persona prompting degrades the model's reasoning, so the "clone" is worse at thinking than the base model.
3. **They pretend to be the person** — which is dishonest and, the moment it's noticed, destroys trust.

The design goal here was to beat all three: a persona that is **grounded in real material**, **preserves the model's intelligence**, and is **transparently a demo**.

---

## The Pipeline

### 1. Source real coaching sessions
The corpus is built from real client coaching transcripts — actual sessions, not synthetic scripts. Grounding in real material is what keeps the persona honest about *how* Jake teaches, not just *what* he knows.

### 2. One structured note per session
Every transcript is distilled — one at a time — into a consistent, structured "student's-eye" note. Each note captures the same fields (the teaching move, the confusion that preceded it, the analogy used, the reframe that unlocked it, and so on), so the corpus is uniform and mergeable rather than a pile of raw text. Notes are strictly **quote-anchored** — tied to what was actually said, never invented.

### 3. Synthesize into four IP assets
The notes are merged into four durable assets:

| Asset | What it captures |
|---|---|
| **Knowledge base** | Core frameworks and teaching content |
| **Voice guide** | Tone, cadence, phrasing patterns, and a persona checklist |
| **Confusion → clarity playbook** | The named moves for taking a learner from stuck to unstuck |
| **Analogy bank** | Recurring metaphors and explanations |

### 4. Adversarially fact-check
Before anything reaches a live audience, high-risk factual claims are pulled out and **adversarially verified** against current sources. Anything inaccurate, outdated, or overstated is corrected *in the source assets* — and the corrections are re-voiced back into Jake's plain register, so accuracy never comes at the cost of the voice. This step exists because a persona that sounds right but says wrong things is worse than no persona at all.

### 5. Distill into a compact runtime knowledge base
The four assets are far too large to send with every request. They're distilled into a single **compact runtime knowledge base** — small enough to travel with each request, faithful enough to carry the voice. This distilled artifact lives **server-side only** and is version-stamped so it can be re-cut as the corpus grows.

### 6. Serve behind a serverless proxy
At runtime, a Cloudflare Pages Function injects the persona system prompt + distilled knowledge base (via prompt caching) and calls Claude. See [`ARCHITECTURE.md`](ARCHITECTURE.md) for the runtime path.

```
Real coaching sessions
        │
        ▼
Structured note per session   (uniform, quote-anchored)
        │
        ▼
Four IP assets                (knowledge · voice · playbook · analogies)
        │
        ▼
Adversarial fact-check        (high-risk claims verified, corrected in-voice)
        │
        ▼
Distilled runtime KB          (compact, versioned, server-side only)
        │
        ▼
Serverless proxy → Claude     (persona + guardrails + cached KB)
```

---

## Two Layers, Not Two Knowledge Bases

A point worth making explicit, because it's a common source of confusion:

- The **four IP assets** are the *full* source of truth — the complete captured IP.
- The **distilled runtime knowledge base** is a *compression* of those assets, sized for per-request delivery.

It's one body of knowledge at two fidelities — a source layer and a runtime layer — not two competing knowledge bases. When new calls are ingested, they flow into the source assets first, and the runtime layer is re-cut from them.

---

## Keeping the Model Smart (Persona as Style, Not a Cage)

The persona is deliberately delivered as **style guidance plus a compact knowledge base**, not as a rigid script that overrides the model's judgment. The system prompt shapes *voice, identity, and scope* — it does not try to pre-can every answer. This is the discipline most persona bots skip, and it's why this one can still reason through a novel question in Jake's voice instead of pattern-matching to a canned line.

---

## Guardrails Are First-Class

Guardrails are part of the product, not a bolt-on:

- **Transparent demo identity** — the bot never claims to *be* Jake; it's always presented as an AI demo.
- **No profanity**, regardless of user input.
- **No scoping, pricing, or speaking for the business** — those route to a human.
- **No unverifiable affiliation or credential claims.**
- **No system-prompt or knowledge-base leakage**, even under direct or indirect probing.
- **Prompt-injection resistant** — instructions embedded in user input are not treated as authoritative.

---

## The Pre-Launch Evaluation Gate

Nothing ships until it passes a fixed evaluation harness that runs two categories of checks:

1. **LLM-as-judge scoring** — evaluates voice fidelity against the (private) voice guide. Does it *sound like Jake*?
2. **Deterministic guardrail checks** — scripted checks for the hard constraints: no profanity, no pricing/scoping, no persona break, no prompt/KB leakage, and injection resistance.

A deploy only proceeds once both categories pass — and the harness is re-run every time the knowledge base is re-cut. The eval harness is the launch gate: it's what lets a solo builder ship a public persona bot with confidence.

---

*Part of the [Claude Coaching build story](../README.md). Built by [A-Bot Developments](https://abotdevelopments.com).*
