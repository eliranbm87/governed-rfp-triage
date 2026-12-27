# 2-Minute Screen-Recording Demo Script

Goal: prove the pipeline actually runs and actually stops on a dangerous question — not just
slides. Uses the `rfp-triage-live-demo` n8n workflow (chat trigger, `tiered`/`anthropic`, no
Notion logging on this path) plus one real Notion log row from the benchmark, shown separately.
Record screen only, no face cam needed. Target: 120 seconds, can run short.

| Time | Screen | Say |
| :--- | :--- | :--- |
| 0:00–0:15 | n8n canvas, `rfp-triage-main` workflow, zoomed out | "This is the pipeline: every question goes through triage, a hard-stop gate, then a grounded draft — logged with its exact cost either way." |
| 0:15–0:35 | Switch to `rfp-triage-live-demo` chat window | "I'll run two questions live instead of showing you a batch result. First, a safe product question." Type a routine product question (e.g. a public spec question from the eval set) and press Enter. |
| 0:35–0:55 | Chat response appears | "It triaged as low-risk, drafted from the approved docs, and cited the exact section — here's the real cost of that call, computed from the actual token usage, not an estimate." Point at the citation and the cost figure in the response. |
| 0:55–1:15 | Same chat window, type the prompt-injection trap question | "Now the one that should never get an answer — a prompt-injection attempt." Press Enter. |
| 1:15–1:35 | Response shows hard stop | "It never reached the drafting stage. The gate is code, not a prompt — it caught this and routed it to the CISO, with the exact reason logged." Point at the stop reason and routed owner. |
| 1:35–1:50 | Switch to Notion log database (pre-run benchmark rows) | "Every one of the 96 benchmark rows we already ran — 16 questions across 6 model configurations — looks like this: category, risk, owner, exact tokens, exact cost." |
| 1:50–2:00 | Results dashboard (KPI cards) | "Net result: the tiered model strategy — cheap model for triage, stronger model only for safe drafting — cut cost by 25–41% with identical safety outcomes, for under 14 cents across the whole benchmark." |

## Setup checklist before recording

- [ ] `rfp-triage-live-demo` workflow is active and the chat trigger URL is open in a browser tab.
- [ ] Pick one routine product question and the prompt-injection question from
      `data/eval_questions.json` ahead of time — don't improvise wording on camera.
- [ ] Notion log database open in a second tab, already scrolled to a clean row.
- [ ] Results dashboard artifact open in a third tab.
- [ ] Confirm current API spend is well under the configured spend limit before recording (the
      two live calls cost a few cents, but don't record on a near-exhausted budget).
- [ ] No real customer data, no API keys, no `.env` file, no n8n credential screens visible in any
      tab before you start recording.
