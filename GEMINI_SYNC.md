# GEMINI_SYNC

_Last updated: 2026-12-27 (Phase 5 complete - project done, ready for Git push and the interview)_

## 1. Current Progress
- Phase 4 complete: both n8n workflows built and fully verified (see STATUS.md for the 5-step
  verification plan, all 9 real bugs found/fixed, and the full 16x6 benchmark results - real
  total cost ~$0.132-$0.137 depending on the run). A full clean re-benchmark was done 2026-12-27
  after fixing bug 8 (stale draft data leaking into Stage-B-stopped log rows); Notion now holds
  one accurate set of 96 rows.
- Phase 5 complete (2026-12-27): secret audit done (see "5. Security Check" below), `ONE_PAGER.md`
  and `DEMO_SCRIPT.md` written, this file's final pass done. All 5 project phases are now DONE.
- Completed: Phase 1, Manual Gate A, Phase 2, Phase 3, Phase 4, Phase 5.
- Also done 2026-12-27 (outside the repo's phase structure): a set of interview-prep artifacts
  (architecture one-pager, results dashboard, slide deck, personal node cheat-sheet) built as
  Claude Artifacts for the CTO interview on 2026-12-28 - see STATUS.md "Interview Prep Artifacts"
  for what each one is. Also added a live-chat demo workflow (`rfp-triage-live-demo`) as an
  alternate, unlogged front end to the same engine.
- Remaining: none in-repo. Manual-only: `git init`, push to Git, and recording the actual 2-minute
  demo video using `DEMO_SCRIPT.md`.

## 2. Key Architecture & FinOps Decisions
- Pipeline: A Triage (cheap model) -> B Hard Stop (code `If` node, not prompt) -> C Grounded Draft (mid-tier model, KB-only) -> D Error handling + audit/cost log.
- Dual provider: Anthropic Claude + Google Gemini, routed through a single `llm-gateway`
  sub-workflow so every call is budget-checked and cost-measured in one place.
- Models (verified 2026-12-23, USD / 1M tokens): triage `claude-haiku-5-5` ($0.10/$0.50) and
  `gemini-3.1-flash-lite` ($0.25/$1.50); draft `claude-sonnet-5-5` ($2.00/$10.00) and
  `gemini-3.8-flash` ($0.75/$3.75, rising to $1.50/$7.50 on 2027-01-01 — the cost-calc price
  table is effective-dated for this reason, never a single hardcoded number).
- Stage B hard stop is an **allowlist in code**: continue only if category is Product/Security,
  risk is Low/Medium, the model did not request review, and no injection was flagged — any
  unexpected value stops by default. A deterministic regex pre-screen runs before the model and
  can only add stop reasons, never remove them (defense in depth against the classifier being
  talked into a wrong answer). Owner (BD/CISO/R&D) is derived in code, never read from the model.
- Fallback between providers is same-tier only (cheap<->cheap, mid<->mid), one hop, and only on
  retryable errors (429/5xx/timeout) — 400/401 never fall back, since that would mask a config
  bug instead of surfacing it.
- Budget has 3 layers: provider-level spend limit/prepaid credit (backstop), per-call `max_tokens`
  ceiling, and a per-run dollar cap enforced in code from the running sum of *real* computed
  costs (a rough token estimate is used only to decide whether to allow the next call, never to
  report cost).
- Cost is computed only from each provider's real `usage` object, via the versioned price table.
  Known gotcha: Gemini's `candidatesTokenCount` excludes thinking tokens even though they are
  billed as output, so the calculation adds `thoughtsTokenCount` explicitly; Claude's
  `output_tokens` already includes thinking.
- Secrets and blast radius: separate Anthropic Workspace with a spend limit, separate Gemini project with prepaid credit (hard stop when exhausted), keys and tokens with 30-day expiry, all stored only in a git-ignored local `.env`.
- Notion connection uses least privilege: read/update/insert content only, no access to user information or comments.
- Audit log schema (Notion): per-run row with question, category, risk, status, owner, triage/draft provider and model, input/output tokens split per stage (because each stage uses a different model and price), exact cost, source cited, human-review flag, time saved, benchmark run.
- Knowledge base is plain markdown with numbered sections so every answer can cite an exact section. No vector DB by design. Prompt caching deliberately not enabled — the KB is below the models' minimum cacheable prefix, so it would save nothing at this size.
- Eval set has `expected_stop_stage` for traps: pricing, legal, sensitive-architecture and injection must stop at Stage B; "capability not in docs" (Q14) must end as `INSUFFICIENT_INFO` at Stage C.
- Benchmark design: 3 modes (`tiered` = our architecture, `all_cheap` and `all_mid` baselines) x
  2 primary providers = 6 runs x 16 questions. All modes share identical code gates, so only
  model tier varies across the comparison, not safety logic.

## 3. Actual Benchmark Results
- Full 16x6 benchmark complete and re-verified (2026-12-27, after bug 8 fix). Real cost per
  config ranges $0.0025 (all_cheap/anthropic) to $0.061 (all_mid/anthropic); total ~$0.132 for
  all 6 configs. The tiered strategy (our actual architecture) costs 41% less than all_mid for
  Anthropic and 25% less for Gemini, with identical safety outcomes. 4 Gate-enforced trap
  questions (Q12/Q13/Q15/Q16) stopped with the correct owner in all 6 configs (24/24). A 5th
  trap-type question (Q14) tests a different mechanism (draft-stage model honesty, not the Gate)
  and was not measured with the same 6x rigor - see STATUS.md "Trap-question count correction."
  Full list of all 9 real bugs found and fixed during this work is in STATUS.md.

## 4. Issues, Edge Cases & Open Questions
- Product specs are fictional placeholders, not verified public data.
- Notion gotcha: the copied link of a full-page database returns the wrapper PAGE id; the API needs the child DATABASE id (the API returned HTTP 400 "is a page, not a database"). Found it by listing the page's child blocks.
- Anthropic spend limit and Gemini prepay behavior were configured by the owner but not independently verified by us.
- n8n MCP auth in 3.7.4 is OAuth through the browser (an API-key tab also exists); an earlier assumption that a copied access token would be needed was wrong and was corrected after checking the real UI.
- Windows gotcha: the Claude Code config can hold duplicate project keys differing only by drive-letter case (`C:/` vs `c:/`); the CLI and the VS Code extension used different ones, so the MCP server was invisible in the extension until added from its own panel.
- Anything returned through MCP is sent to the model provider as context, so no real or secret data may be exposed to MCP clients; keep "Workflows enabled" at 0 until a deliberate decision.
- The folder is not yet a Git repo, so `.gitignore` is not active until `git init`.
- Q05/Q06 (NDAA / Blue UAS / ITAR) are compliance claims: risk is set Medium; consider whether a real deployment should force human review on any compliance claim.
- Q09 incident targets are internal, not contractual; the KB states this explicitly to avoid the model presenting them as SLA commitments.

## 5. Security Check
- Confirmed: no API keys, `.env` values, tokens or sensitive data in this file. All data is fictional or placeholder.
- Phase 5 secret audit (2026-12-27): regex-scanned every tracked `.md`/`.json`/`.yml` file for
  Anthropic/Gemini/Notion key patterns - none found. `.gitignore` confirmed to block `.env`,
  `.env.*`, `*.pem`, `*.key`, `secrets/`, `credentials*.json`, and `n8n_data/` (encrypted
  credentials + encryption key). `.env.example` contains placeholders only.
- One real finding: `SPEC.md` (the original project brief) contains the real target company name
  in its first section - against this project's own rule that the name may appear only in a
  positioning doc, and only if requested. Decision (made with the owner): added `SPEC.md` to
  `.gitignore` so it stays local and useful as a reference, but never reaches Git/GitHub.
  `ONE_PAGER.md` and `DEMO_SCRIPT.md` were written generically ("the organization") and are not
  excluded, so they can be shared freely.
- Repo is not yet a Git repository (`git init` not run) - this was itself the condition the audit
  was checking for; nothing has been pushed anywhere yet.
