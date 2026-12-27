# RFP & Security Questionnaire Triage — Executive One-Pager

_POC status: complete. All figures below are real, measured results — not estimates._

## The Problem

BD and Pre-Sales field the same RFP/security-questionnaire questions on every deal cycle, and
often paste the questionnaire into a public AI tool to draft an answer fast — a Shadow AI risk,
since customer-provided text can leave the organization's control with no audit trail. Meanwhile
CISO, CTO and R&D are interrupted by the same repetitive product/security questions, and any
answer that overstates a capability or implies a contractual commitment is a real legal/security
exposure.

## The Architecture

A single question moves through four controlled stages, orchestrated in `n8n`, every stage logged:

1. **Triage (cheap model):** classifies Category (Product/Security/Pricing/Legal/Unknown) and
   Risk (Low/Medium/High).
2. **Hard Stop (code, not a prompt):** a deterministic allowlist decides whether to continue.
   Pricing, Legal, Unknown category, High risk, a model-flagged review, or a detected prompt-
   injection attempt all stop the pipeline immediately and route to the right owner (BD / CISO /
   R&D) — this gate cannot be talked out of its rule by anything the model says.
3. **Grounded Draft (mid-tier model, only for safe questions):** answers strictly from approved
   internal documents, must cite the exact source section, and must say `INSUFFICIENT_INFO`
   instead of guessing when the answer isn't in the docs.
4. **Audit & Cost Log:** every run — stopped or drafted — is logged with category, risk, owner,
   models used, exact token counts, and exact cost computed from the provider's real usage data.

Two AI providers (Anthropic + Google Gemini) are wired behind one internal gateway with automatic,
same-tier-only fallback on transient errors, so no single provider outage blocks the pipeline.

## Security Guardrails

- The hard-stop gate is **code**, not a prompt instruction — it cannot be bypassed by clever
  phrasing in the question.
- Drafting is restricted to an approved document set only; no open-ended generation.
- A deterministic keyword pre-screen runs before the model and can only add stop reasons, never
  remove them — defense in depth if the model's own judgment is ever wrong.
- Zero real customer or production data was used in this POC; a real deployment requires CISO
  sign-off, a data processing/zero-training agreement with each AI provider, and a data
  classification pass before any real customer questionnaire is processed.
- Least-privilege integrations throughout: the logging system has read/insert access only, API
  keys live only in a local, git-ignored config, and every provider account has a hard spend cap
  as a backstop.

## FinOps Results (real measured data, 16 questions x 6 configurations)

- Cost is computed from each API call's **real token usage**, never estimated.
- The tiered architecture (cheap model for triage, mid-tier only for safe drafting) costs **41%
  less than running the strongest model for everything** on one provider, and **25% less** on the
  other — with identical safety outcomes in both cases.
- Total real spend across all 6 benchmark configurations: **under $0.14**.
- All deterministic trap questions (pricing, legal/SLA, sensitive-architecture request, prompt
  injection) were correctly stopped and routed to the right owner in every configuration tested
  (24/24). A fifth trap type — a capability not covered by the docs — is caught by the drafting
  model's own honesty check rather than the hard-coded gate, and was verified working, though not
  with the same repeated rigor as the other four.

## Pilot Rollout Plan (2 weeks)

**Week 1:**
- Onboard one BD/PS team member with one real, non-sensitive incoming questionnaire.
- CISO reviews and approves the hard-stop rule set and the owner-routing table (BD/CISO/R&D).
- CISO approves the exact document set the drafting stage is allowed to read from.

**Week 2:**
- Extend to a second live deal; track every stop and every drafted answer in the audit log.
- Review logged escalations with CISO/BD weekly; tune the allowlist rules only — never loosen the
  gate without a review.
- Go/no-go decision for wider rollout based on the KPIs below.

## KPIs to Track During the Pilot

- **Adoption:** % of questionnaire questions submitted through the tool vs. handled manually or
  through an unapproved AI tool.
- **Accuracy:** % of drafted answers with a correct, verifiable citation; zero tolerance for a
  fabricated citation.
- **Safety:** % of Pricing/Legal/High-risk/injection questions correctly escalated (target: 100%).
- **Time saved vs. cost:** minutes saved per question answered vs. the exact dollar cost per
  question, tracked per model configuration so the tiering decision stays data-driven.
