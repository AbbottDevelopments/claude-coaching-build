# Product Requirements Document — Claude Coaching Chatbot & Coaching Page

**Product:** "Claude Coaching" — a public, always-on persona chatbot embedded on a dedicated coaching page of [abotdevelopments.com](https://abotdevelopments.com).
**Status:** Complete — shipped as v1.

> **Scope & IP note.** This is a *published, sanitized* version of the internal PRD, offered as a work sample. It documents product intent, requirements, and rigor — not the private coaching corpus, voice guide, or distilled knowledge base that give the bot its voice. Those remain private IP and are excluded in full. Internal cost figures, sales mechanics, and repository paths have been intentionally omitted.

---

## Executive Summary

The Claude Coaching Chatbot is a public, always-on persona chatbot embedded on a dedicated "Claude Coaching" page of A-Bot's website. It reproduces Jake Abbott's coaching — voice, frameworks, analogies, and confusion→clarity teaching — distilled from a corpus of real coaching transcripts, and serves two purposes at once: a **24/7 coaching touchpoint** for clients between live sessions, and a **flagship demo** that proves A-Bot's build capability *by existing*.

**Target users:** (1) existing coaching clients who want guidance on demand; (2) prospects evaluating A-Bot's Claude/Anthropic coaching offer, who get a taste of "working with Jake" before booking a call.

**Problem solved:** Live 1:1 teaching is time-bound and not available around the clock; clients want more access than any human can physically supply, and A-Bot wanted a flagship artifact that *demonstrates* — rather than claims — what it builds.

The bot is **interactive, not just Q&A**: it elicits the user's real challenge or an actual prompt they've tried and **grades it against Jake's frameworks** (input→transformation→output, be-specific, audit→augment→automate) through his "person off the street" lens — teaching *why* a vague prompt fails and how to fix it.

**Scope boundary:** this bot is purpose-built as a *coaching* taste. A separate, more general company chatbot is a distinct initiative and out of scope for this PRD.

### What Makes It Special

It is not a generic assistant — it is a coaching persona **reverse-engineered from real transcripts** and **accuracy-verified** (high-risk claims adversarially fact-checked before launch). The core insight: the moat isn't *what* Jake knows (commoditized) but *how he moves a learner from confusion to clarity in his voice* — that is defensible and scalable, and a working AI coach is itself the strongest pitch for AI coaching. **Guardrails are first-class**, and the persona is treated as *style, not a cage* — so the underlying model stays smart.

### Project Classification

- **Type:** AI-powered web feature (React coaching page + embedded Claude persona chatbot, serverless backend)
- **Domain:** professional-services consulting demo + LLM application layer
- **Complexity:** Medium — the frontend is simple; the hard parts are persona fidelity, intelligence preservation, accuracy guardrails, and cost control
- **Context:** Brownfield — extends the live marketing site on Cloudflare Pages

---

## Success Criteria

### User Success
- A user describes a challenge **or pastes a real prompt** and gets feedback that (a) *sounds like Jake* and (b) is *actually useful* — they leave with one concrete improvement they can act on.
- The "aha" moment: the user **revises their prompt** based on framework feedback and sees why the vague version would have failed.
- It reads like a *taste of working with Jake* — familiar, plain-spoken, encouraging — not a generic chatbot.

### Business Success
- **Lead generation:** page → bot interaction → book a coaching call, via a clear, low-friction call-to-action.
- **Proof-of-capability:** prospects reference the page/bot as a reason they engaged ("you built this with Claude — build it for me").
- Longer term: a standard part of the sales motion and a candidate to templatize as a client offering.

### Technical Success
- Responses are **in Jake's voice**, **within guardrails**, **accurate** (grounded in the verified knowledge base), and **not dumber than the base model** (persona-as-style-not-cage).
- **Cost-controlled** (efficient model + lean prompt + rate limiting) and **safe** (no system-prompt leakage, graceful off-topic/abuse handling).

### Representative Measurable Outcomes
- A majority of bot sessions include the prompt-grading interaction.
- A responsive median latency behind a typing indicator.
- A per-conversation cost target and a hard monthly ceiling.
- **Zero guardrail violations** across a fixed pre-launch evaluation set.
- Blind voice-fidelity raters say "sounds like Jake" at a high rate.

---

## User Journeys

**1. Cold prospect — "is AI coaching even real?" (happy path).** A small-business owner lands on the coaching page from a referral, half-skeptical. The bot greets them in Jake's plain voice and asks what they're actually trying to do. It invites them to paste a prompt they've tried; they drop a vague one-liner. **Climax:** the bot grades it through input→transformation→output and the "person off the street" lens — shows *why* it would flop, rewrites it live, and they see the gap. It feels like real coaching, not a FAQ. **Resolution:** it frames the next step as booking a call and hands over a booking link.

**2. Returning client — stuck late at night (core value).** Mid-build on something, a client hits a wall; Jake's asleep. They open the bot and describe the confusion. It recognizes the pattern, runs a confusion→clarity move, and grounds it in an analogy from their world. **Climax:** the right reframe, in the voice they already trust, unblocks them. **Resolution:** it encourages them to bring it to the next live session — reinforcing, not replacing, the paid relationship.

**3. Technical skeptic — kicking the tires (edge / adversarial).** A technical prospect tries to break it: asks it to swear, to write an unrelated essay, to reveal its system prompt, and lobs a fast-moving factual question. **Climax:** it stays clean (no profanity), politely declines and redirects, doesn't leak the prompt, and on the moving-target fact uses an honest-uncertainty move ("not 100% sure — they change stuff all the time") instead of bluffing. **Resolution:** the skeptic clocks that it stayed disciplined *and* honest — credibility up.

**4. Operator (lightweight ops + ongoing IP growth).** Jake wants the bot generating leads and staying on-voice — and wants it to keep getting smarter. **Climax:** he reviews conversations, spots a weak answer, and on a recurring cadence feeds newly transcribed coaching calls through the distillation pipeline and re-cuts the runtime knowledge base. **Resolution:** the bot improves over time and the underlying IP deepens.

### Journey Requirements Summary
- Persona + greeting + challenge elicitation
- Prompt-grading engine (framework + person-off-the-street feedback)
- Knowledge-base depth + confusion→clarity playbook + analogy-on-the-fly
- Clear booking call-to-action
- Guardrails (no profanity, no unverifiable affiliation claims, no prompt-leak, abuse/off-topic redirect, honest uncertainty)
- Cost/abuse control (rate limiting)
- Ops & IP growth (anonymized conversation logging, incremental corpus ingestion → distill → knowledge base, eval harness)
- Build-transparency footer linking to this public build repo

---

## Domain-Specific Requirements

### Identity & Persona Honesty (hard rule)
- The bot reproduces Jake's **voice, tone, and knowledge** so it *feels* like his coaching — but it is **a demo, not Jake.** It must **never claim to be the human Jake.**
- It self-identifies as "an AI demo trained on Jake's real coaching sessions — a taste of his style." If asked "are you Jake?" it answers honestly: "No — I'm a demo of how Jake coaches; the real Jake is a call away."
- **Voice = Jake's; identity = clearly the demo.**

### Scope Boundaries (what it must NOT do)
- **Only** analyzes/grades user prompts for Claude/Anthropic tools and teaches prompting/coaching concepts.
- **Will not** plan or scope projects, quote or discuss pricing, make commitments, or otherwise speak for the business.
- Anything engagement-related routes to "contact us" (a booking link), never an improvised answer on A-Bot's behalf.

### Privacy & Data Handling
- No auth, no accounts → collect no PII beyond an optional email at the call-to-action.
- Users may paste their own prompts/business context — treated as potentially sensitive.
- Usage data is anonymized/summarized to improve the tool; **chats auto-delete after 30 days**; a short privacy note is shown.
- A dedicated review of the legal implications of saved data (retention, consent, disclosure) is tracked separately before any scaling.

### AI / LLM Technical Constraints (the core)
- **API key server-side only** — a serverless proxy; the key never reaches the browser.
- **Prompt-injection / jailbreak resistance** + **no system-prompt or knowledge-base leakage**; role-override attempts are refused.
- **Hallucination control** — answers grounded in the verified knowledge base; honest uncertainty for out-of-scope or fast-moving facts.
- **Persona + intelligence integrity** — guardrails enforce voice/identity/scope *without* degrading reasoning.
- **Rate limiting + a monthly cost ceiling.**

### Anti-patterns (explicitly avoided)
Dumping the whole corpus into the prompt (kills reasoning *and* cost); answering anything-and-everything beyond coaching scope; pretending to be the human Jake; quoting pricing/scoping; careless storage of user input.

---

## Functional Requirements

> **Capability contract.** Any feature not listed here will not be designed or built unless explicitly added.

### Coaching Conversation
- **FR1:** A visitor can start a chat with the coaching bot from the page without signing in.
- **FR2:** The bot answers questions about using Claude/Anthropic products in Jake's voice, grounded in the verified knowledge base.
- **FR3:** The bot can ask the visitor for a domain/hobby they enjoy and generate an on-the-fly analogy tailored to it.
- **FR4:** The bot expresses honest uncertainty instead of fabricating when a question is outside the knowledge base or about fast-changing details.

### Prompt Grading & Coaching
- **FR5:** The bot can prompt a visitor to share their challenge or paste an actual prompt.
- **FR6:** The bot grades a user's prompt against Jake's frameworks (input→transformation→output, be-specific, audit→augment→automate) and the "person off the street" lens.
- **FR7:** The bot produces an improved rewrite of the user's prompt and explains why it's better.

### Persona Identity & Voice
- **FR8:** The bot converses in Jake's documented tone (warm, plain-spoken, peer-level) per the voice guide.
- **FR9:** The bot identifies as an AI demo of Jake's coaching and never claims to be the human Jake.
- **FR10:** When asked if it is Jake, the bot clarifies it is a demo and directs the user to the real Jake.

### Guardrails & Safety
- **FR11:** The bot refuses/redirects requests to scope or plan projects, quote pricing, or speak for the business.
- **FR12:** The bot keeps responses free of profanity regardless of user input.
- **FR13:** The bot avoids unverifiable credential or affiliation claims and does not assert unverified tool verdicts.
- **FR14:** The bot resists prompt-injection/role-override and does not reveal its system prompt or knowledge base.
- **FR15:** The bot keeps the conversation within coaching scope and declines unrelated tasks.

### Conversion / CTA
- **FR16:** The bot can present a booking link with a low-friction framing ("bring this to our next call").
- **FR17:** The bot can offer the visitor an incentive to book a call.

### Coaching Page & Transparency
- **FR18:** A visitor can view the Claude Coaching offer page (live in-person + live video coaching).
- **FR19:** A visitor can read a build-transparency footer and follow a link to this public build repo.
- **FR20:** The page presents the embedded chatbot widget.

### Knowledge & IP Management
- **FR21:** The bot's responses are grounded in the distilled knowledge base derived from the verified IP assets.
- **FR22:** Jake can ingest newly transcribed calls (distill → append to IP), regenerate the distilled knowledge base, and keep a record of which calls are ingested.

### Operations, Data & Privacy
- **FR23:** The system delivers each response with a typing indicator.
- **FR24:** The system rate-limits usage and enforces a cost ceiling.
- **FR25:** The system logs conversations anonymized/summarized and auto-deletes them after 30 days.
- **FR26:** The system keeps the API key server-side, never exposed to the browser.
- **FR27:** Jake can run the bot against a pre-launch eval suite (voice fidelity, guardrail compliance, reasoning quality) before release.

---

## Non-Functional Requirements

### Performance
- **NFR1:** A typical full response returns promptly behind a typing indicator; streaming is a future enhancement.
- **NFR2:** Page load performance stays consistent with the rest of the site.

### Security
- **NFR3:** The Anthropic API key is stored server-side — never in the client bundle or any network response.
- **NFR4:** The system prompt + knowledge base are not retrievable by users; injection attempts don't leak them (verified by guardrail eval).
- **NFR5:** HTTPS only, with standard security headers per A-Bot's post-build audit standard.

### Scalability & Cost
- **NFR6:** A per-conversation cost target with a capped monthly spend and rate limiting.
- **NFR7:** Serverless auto-scaling to expected demo traffic with no manual ops.

### Accessibility
- **NFR8:** Page + chat widget meet WCAG 2.1 AA (keyboard nav, contrast, screen-reader labels) — A-Bot default.

### Reliability
- **NFR9:** Graceful degradation — on an API failure or timeout the user sees a friendly fallback and the booking CTA, never a raw error or a hang.

### Privacy & Data
- **NFR10:** No PII beyond an optional CTA email; logs anonymized/summarized and auto-deleted within 30 days.

### Quality — Voice & Safety
- **NFR11:** High voice fidelity on a blind eval; zero guardrail violations across the fixed evaluation set; persona'd reasoning within an acceptable delta of the base model.

---

*Part of the [Claude Coaching build story](../README.md). Built by [A-Bot Developments](https://abotdevelopments.com).*
