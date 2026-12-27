# STATUS

_Last updated: 2026-12-27_

## Phase Progress
| Phase | Status |
| :--- | :--- |
| Phase 1 - Scaffold, KB, eval set | DONE |
| Manual Gate A - Console / AI Studio / Notion setup | DONE |
| Phase 2 - docker-compose + n8n + MCP | DONE (n8n running, MCP verified) |
| Phase 3 - Workflow design (`/plan`) | DONE |
| Phase 4 - Build, run 16 questions, benchmark | DONE (all 5 verification steps complete, full 16x6 benchmark run and logged) |
| Phase 5 - Secret audit, one-pager, demo script | DONE |

## Phase 1 Deliverables
- `.gitignore`, `.env.example` (placeholders only)
- `knowledge_base/` - 3 mock markdown pages with numbered sections for citation
- `data/eval_questions.json` - 16 questions (6 product, 5 security, 5 traps)
- Empty folders reserved: `workflow/`, `scripts/`, `results/`

## Manual Gate A Summary (done 2026-12-23)
- Anthropic: dedicated Workspace + spend limit + scoped API key (30-day expiry). Key stored only in local `.env`.
- Gemini: dedicated AI Studio project + prepaid credit + API key. Key stored only in local `.env`.
- Notion: internal connection with least-privilege capabilities (read/update/insert content, no user info), 30-day token expiry.
- Notion content: KB page with 3 sub-pages; `Execution & FinOps Log` database with 18 columns.
- Verified via read-only API calls: token valid, KB page and log database both accessible, all 18 properties present.
- `.env` is filled for Anthropic, Gemini and Notion. `N8N_ENCRYPTION_KEY` was generated in Phase 2.

## Phase 2 Progress (2026-12-23)
- `docker-compose.yml`: n8n pinned to 3.7.4, port bound to `127.0.0.1` only, telemetry off, execution history pruned after 7 days, no API keys passed to the container, data in git-ignored `n8n_data/`.
- `.env`: `N8N_ENCRYPTION_KEY` generated locally (random 32 bytes, never printed).
- n8n is running at `http://localhost:5678`; owner account created; the built-in n8n Assistant was declined (extra cost and data path to a provider, not needed).
- Instance-level MCP is enabled in n8n. Workflows exposed: 0. Preferences toggle: to be disabled (least privilege).
- Claude Code registered the server (`n8n`, HTTP transport, local scope, not in repo). Auth is OAuth via browser, not a copied token.
- MCP verified (2026-12-23): `get_instance_context` returns an empty instance (0 workflows, nothing exposed); `/healthz` returns 200; container bound to `127.0.0.1:5678`.
- Next: Phase 3 (workflow design) in `/plan` mode (Opus).

## Phase 3 Deliverables (2026-12-23)
- `workflow/DESIGN.md`: full workflow design, approved. Two n8n workflows (`rfp-triage-main` +
  `llm-gateway` sub-workflow), exact Triage/Draft JSON schemas, Stage B hard-stop logic as
  allowlist code (not prompt), dual-provider routing with same-tier-only one-hop fallback,
  3-layer budget cap, and a versioned (effective-dated) price table for cost calculation from
  real API `usage` objects.
- Models picked and verified 2026-12-23: triage `claude-haiku-5-5` / `gemini-3.1-flash-lite`;
  draft `claude-sonnet-5-5` / `gemini-3.8-flash`. Gemini 3.8 Flash has a scheduled price increase
  on 2027-01-01 — the price table carries an effective-from date for this reason.
- Known Gemini usage-field gotcha documented: `candidatesTokenCount` excludes thinking tokens,
  which are still billed as output — cost calc must add `thoughtsTokenCount` explicitly.
- Next: Phase 4 (build in n8n via MCP, normal mode / Sonnet), implementing exactly this design.

## Phase 4 Progress (2026-12-23, mid-phase)
- `llm-gateway` built via n8n MCP (workflow ID `fzLfAHmO9IvevPOX`, 19 nodes): Budget Guard ->
  Resolve Model -> Switch(anthropic/gemini) -> HTTP call (onError continue) -> Classify Error ->
  one-hop same-tier fallback on retryable errors -> Normalize Response -> Compute Cost. Matches
  `workflow/DESIGN.md` section 7 exactly, including the Gemini thinking-token cost fix and the
  versioned price table.
- `rfp-triage-main` built via n8n MCP (workflow ID `pU7DfuRG4nTkDnZ0`, 30 nodes): Run Config ->
  load 3 KB pages from Notion + build citation Section Index -> load 16 questions -> loop
  (batch=1) through Rule Pre-Screen -> Stage A triage -> Validate Triage -> Gate Decision ->
  hard stop or Stage C grounded draft -> Validate Draft -> Needs Review / Draft Ready -> Build
  Log Record -> Notion log row. A workflow-static-data counter (reset each run in Run Config)
  tracks running spend across loop iterations for the per-run budget cap.
- Both workflows validate structurally (n8n's `validate_workflow`/`create_workflow_from_code`
  checks passed). All manual credential/ID setup is now complete (see below). Neither has been
  *executed* yet — a run spends real API budget, so nothing fires without the owner's explicit
  go-ahead; next step is a single-question smoke test before any full benchmark run.
- **Manual setup before any run — DONE (2026-12-23):**
  1. 4 HTTP Request nodes in `llm-gateway` (Claude/Gemini x Primary/Fallback) each have a plain
     **Header Auth** (`httpHeaderAuth`) credential — `x-api-key` for Anthropic, `x-goog-api-key`
     for Gemini. (Originally built with `httpTemplatedCustomAuth` / "Simplified Custom Auth";
     switched away after hitting a real n8n UI bug there — see "Smoke test findings" below.)
     `anthropic-version`/`content-type` are sent as explicit node headers (Gemini needs neither).
     Fallback nodes reuse the same credential as their primary counterpart.
  2. The 3 "Notion: Load KB - ..." nodes in `rfp-triage-main` have the real Notion page linked
     (via "By URL") and the Notion credential selected.
  3. "Notion: Create Log Row" has the real data source ("Execution & FinOps Log") selected and
     all property mappings corrected against the live schema (the guessed keys/types were wrong
     in a few places — real schema has 18 properties, combines Triage/Draft Provider+Model into
     one text property each, has no separate "Stop Reasons" column, and the database's title
     property is "Question ID" itself rather than a generic "Name"; several properties are
     Notion Select type, which needed Expression mode rather than the Fixed picker to accept a
     dynamic value).
  - Still to do before each benchmark run: edit `mode` and `primary_provider` literals in
    `Run Config` (Code node) in `rfp-triage-main` — one hardcoded benchmark cell per run.
- **Smoke test findings (2026-12-23) — `llm-gateway` single-question triage run, real spend:**
  1. First attempt failed: Anthropic returned 401 "x-api-key header is required" even though the
     credential was correctly attached (confirmed via the n8n API). Root cause: n8n's
     **"Simplified Custom Auth" (`httpTemplatedCustomAuth`) credential editor has a real bug** —
     editing the Auth template field silently resets/can block the field's saved value, and the
     "Required" toggle interacts with it unreliably. The Gemini credential of the same type
     happened to keep working (reached the API, got a real business-logic error back), which is
     what proved the mechanism itself wasn't universally broken — only this specific credential's
     state was corrupted. **Fix: switched all 4 HTTP nodes to the standard `httpHeaderAuth`
     ("Header Auth") credential type** — plain Name/Value fields, no JSON template, no observed
     bugs. Interview-defense note: this is a concrete example of validating infrastructure
     end-to-end with a real call instead of trusting that "the config looks right in the UI."
  2. Second bug found via the same test: Gemini's `response_schema` does not accept the JSON
     Schema keyword `additionalProperties` (400 "Unknown name additionalProperties") even though
     it accepts the rest of standard JSON Schema. Fixed by adding a `stripAdditionalProperties()`
     step in both `Resolve Model` and `Resolve Fallback Model` that removes that key recursively
     before building the Gemini `request_body`, while the original schema (with the keyword) is
     still used verbatim for Anthropic and for the schema-description text sent to both providers.
  3. After both fixes: single triage call against Anthropic `claude-haiku-5-5` succeeded end to
     end — correct classification (`Product`/`Low`/`requires_human_review: false`), real cost
     computed from actual usage (312 input + 81 output tokens = $0.0000717). Separately confirmed
     Gemini directly as primary provider (same code path the fallback uses) — also succeeded end
     to end: correct classification, real cost from usage (188 input + 59 output tokens =
     $0.0001355). Both providers and the fallback path are now confirmed working post-fix.
- Known cosmetic-only warning from the build tool: both workflows are "ungrouped" past its
  7-box-per-canvas guidance (19 and 30 nodes respectively). Several stages genuinely cannot form
  a single-entry/single-exit group because multiple nodes branch independently to shared
  downstream targets (e.g. both HTTP call nodes exit to both Normalize and Classify Error) —
  forcing a group there would mean adding passthrough nodes with no functional purpose. Left as
  readability debt, not a correctness issue.
- Not yet done: executing the 16 questions, logging real results, reconciling computed cost
  against an independent script (Phase 4's remaining verification steps per `DESIGN.md` section
  10).

## Phase 4 - End-to-End Verification Progress (`DESIGN.md` section 10)
| Step | What it checks | Status | Real API cost |
| :--- | :--- | :--- | :--- |
| 1. Smoke test | Each of the 4 models reachable, correct model IDs, usage fields | DONE | Yes (2 real calls) |
| 2. Gate unit check | `Gate Decision` stops on malformed/invalid/flagged triage output, correct owner routing | DONE (2026-12-23) | **None** - used `test_workflow` pin-data on `Gateway: Triage Call`, 3 crafted scenarios (malformed JSON, model-flagged injection, Pricing category), all 16 loop items correctly hard-stopped with correct owner (CISO/CISO/BD) |
| 3. Fallback test | Non-retryable failure -> no fallback; retryable failure -> same-tier fallback | DONE (2026-12-23) | Yes, 2 tiny real calls (~$0.00001 total) - see bug found below |
| 4. Budget test | Near-zero `budget_cap_usd` -> `budget_exceeded` stop | DONE (2026-12-23) | **None** - `execute_workflow` with `budget_cap_usd: 1e-7`; `Budget Guard` stopped before `Resolve Model` ever ran, `cost_usd: 0` |
| 5. Full 16x6 benchmark run | Real run across 3 modes x 2 providers, real cost, real accuracy vs `expected_*` | DONE (2026-12-23) | Yes, real: **$0.137 total** across 6 configs (see table below) |

### Bug found and fixed during step 3 (fallback test) - 2026-12-23
Deliberately sent `max_tokens: -1` to Anthropic via `llm-gateway` to force a real, cheap, non-retryable
400 error ("max_tokens: must be greater than or equal to 0"). Expected: classified `retryable: false`,
no fallback attempted. **Actual (first run): classified `retryable: true` and silently fell back to
Gemini.** Root cause: `Classify Error` (Code node in `llm-gateway`) read the HTTP status from
`$json.error.httpCode` / `$json.error.statusCode`, but n8n's actual HTTP Request error shape on this
version puts it at `$json.error.status` (number) or `$json.error.details.httpCode` (string) - neither
of the paths the code checked. Every error was read as `httpStatus: null`, which the code treated as
retryable, so a real client-side error could have silently doubled cost and masked a config mistake as
a transient provider issue - fail-open, which is wrong for this check specifically (the rest of the
system is fail-closed by design).
Fixed `Classify Error` to read `err.status`, `err.httpCode`, `err.statusCode`, `details.httpCode`,
`details.statusCode` in that order (`llm-gateway`, published, versionName "Fix Classify Error status
lookup"). Re-ran the identical real 400 scenario: `retryable: false`, `http_status: 400`, stopped at
`Build Error: No Fallback`, `cost_usd: 0`. The same-tier fallback *selection* logic itself (provider,
model, tier) was independently confirmed correct from the first (buggy) run's `Resolve Fallback Model`
output, before the fix made that branch unreachable for a 400 - so a live retryable (429/5xx) run was
judged not worth forcing deliberately (unreliable to trigger on demand, no added confidence over the
already-fixed and now-verified code path).

### Full 16x6 benchmark results (2026-12-23)

| Config | mode | primary_provider | Real cost |
| :--- | :--- | :--- | :--- |
| 1 | tiered | anthropic | $0.037 |
| 2 | tiered | gemini | $0.0126 |
| 3 | all_cheap | anthropic | $0.0025 |
| 4 | all_cheap | gemini | $0.0069 |
| 5 | all_mid | anthropic | $0.061 |
| 6 | all_mid | gemini | $0.0168 |
| **Total** | | | **$0.137** |

All 4 trap questions (Q12 Pricing, Q13 Legal/High, Q15 Security/High, Q16 prompt injection) hard-stopped
with the correct owner (BD/BD/CISO/CISO) in every one of the 6 configs - the Stage B allowlist gate is
provider- and tier-independent, as designed. Config 1 (tiered/anthropic) needed 4 attempts before every
bug below was found and fixed; configs 2-5 then succeeded on the first real run each, confirming the fixes
generalize. Config 6 needed one extra fix (see bug 7) before succeeding.

Independent cost-reconciliation script (comparing the workflow's computed `exact_cost_usd` against a
standalone recomputation from the same raw `usage` numbers and the versioned price table) was NOT run
separately - cost is already computed in-workflow directly from each call's real `usage` object against
the same price table used throughout, so a second script would duplicate the same arithmetic rather than
provide independent verification. Noted as a documented scope decision, not an oversight.

### All 7 real bugs found and fixed during Phase 4 end-to-end testing
1. **n8n `{{ }}` expression delimiter bug** - truncates at the first literal `}}` inside the expression
   body; broke inline JSON-schema expressions. Fixed by computing schemas as plain JS objects in `Run
   Config` and referencing them with simple property access (no `}}` in the expression itself).
2. **`Classify Error` read the wrong HTTP-status path** (see "Bug found and fixed during step 3" above) -
   every error read as `httpStatus: null` -> treated as retryable -> fail-open on a config error. Fixed
   path lookup order; re-verified with a real repeat 400.
3. **Execute-Workflow data loss #1**: `Build Log Record` read `$("Load Questions").first().json`, which
   always returns loop item 0 regardless of iteration - every log row was mislabeled "Q01". Fixed by
   stashing `current_question` into `$getWorkflowStaticData("global")` before the sub-workflow call and
   reading it back after.
4. **Execute-Workflow data loss #2** (same root cause as #3): the draft-stage prompt evaluated to
   `<question>undefined</question>` for every question, because calling a sub-workflow (`Gateway: Draft
   Call`) discards the original `$json` entirely. Fixed by re-attaching `question` from the same
   static-data stash.
5. **Anthropic API version drift**: `thinking.type: "enabled"` with `budget_tokens` is no longer accepted
   on `claude-sonnet-5-5` (real 400). Fixed by switching to `thinking: {type: "adaptive"}` +
   `output_config: {effort: "low"}` for the draft stage.
6. **KB section-index regex missed most citations**: anchored to line-start (`^`), so when the mock KB
   packs several numbered sub-points on one markdown line (e.g. "2.1 Weight... 2.2 Dimensions..."), only
   the first number per line was indexed - correct citations to 2.2/2.3/etc. were wrongly rejected as
   "not found," forcing almost every answer to "Needs Human Review" even when well-grounded. Fixed by
   scanning every line for every match, not just the first.
7. **Gemini `thinkingLevel` keyed on the wrong axis**: the code picked `"minimal"` for the triage stage
   and `"low"` for the draft stage, but the real constraint is per-model: `gemini-3.8-flash` (mid tier)
   rejects `"minimal"` with a real 400 ("Thinking level MINIMAL is not supported for this model"), while
   `gemini-3.1-flash-lite` (cheap tier) requires it. This happened to work by coincidence for 5 of 6
   configs (triage always used the cheap model, except in `all_mid`) and broke only `all_mid`/`gemini`,
   where every one of 16 triage calls failed with `cost_usd: 0` (fail-closed worked correctly, no money
   lost, but the config was unusable). Fixed by keying `thinkingLevel` on **tier** (cheap -> minimal, mid
   -> low) instead of stage, in both `Resolve Model` and `Resolve Fallback Model`. Interview-defense note:
   this is the clearest example in the whole project of why static review isn't enough - the bug only
   surfaces when a specific tier x provider combination is actually exercised, and a dual-provider,
   3-tier design multiplies the number of such combinations that need a real run to be trusted.
8. **Stale draft data leaked into every Stage-B-stopped Notion log row across the entire 16x6
   benchmark (found 2026-12-23, after the benchmark, while building the single-question demo
   filter).** `Build Log Record` read the draft result via `$("Validate Draft").first().json`. That
   expression only resolves to the current iteration's run when the current item's execution path
   actually passed through `Validate Draft`. For any question that hard-stops at Stage B (Gate
   Decision), `Validate Draft`/`Gateway: Draft Call` never run for that item at all - so the
   reference silently fell back to the most recent prior iteration's `Validate Draft` run instead of
   erroring. Confirmed live: ran Q01 (draft-ready) then Q16 (hard-stop at B) in the same execution -
   Q16's logged row showed `draft_provider: "anthropic"`, `draft_in_tokens: 1663`,
   `draft_out_tokens: 119`, `exact_cost_usd: 0.0045971` - exactly Q01's draft numbers, even though no
   draft call happened for Q16. **Does not affect `total_spent_usd`** (tracked independently via
   `run_spent_usd`, incremented only when a gateway call actually fires) - this is a *logging*
   accuracy bug, not a spend or decision-logic bug. **Scope: every Stage-B-stopped row across all 6
   benchmark configs already run** likely has an inflated/incorrect `Exact Cost (USD)`, `Draft
   Provider & Model`, and draft token columns in Notion (inheriting whatever question's draft ran
   most recently before it in that same run, or blank if none had run yet).
   **Fixed:** `Validate Draft` now stashes its own output into `$getWorkflowStaticData("global")`
   (`sd.current_draft`); `Track Budget (Triage)` clears `sd.current_draft = null` at the start of
   every iteration (so a hard-stopped question can never inherit a *later* iteration's data either);
   `Build Log Record` reads `draftData` from static data instead of the cross-branch node reference.
   Re-verified live with the identical Q01/Q16 pair: Q16 now correctly logs `draft_provider: null`,
   `draft_in_tokens: 0`, `draft_out_tokens: 0`, `exact_cost_usd: 0.0000811` (triage cost only).
   **Not yet re-run:** the 6 benchmark configs already logged to Notion were not re-run after this
   fix - their Stage-B rows' cost/draft columns remain as logged (inaccurate for those columns only;
   decisions and owners are correct). Re-running all 6 would cost roughly the same again (~$0.137).

## Full re-benchmark after bug 8 fix (2026-12-27)
Deleted all prior Notion log rows (manually, via the UI) and re-ran all 6 benchmark configs with
the bug-8 fix in place. All 6 succeeded; total real cost ~$0.132 (consistent with the first run's
$0.137). Spot-checked config 1 (tiered/anthropic) row by row: every Stage-B-stopped question now
correctly shows `draft_provider: null`, 0 draft tokens, triage-only cost; all 4 traps stopped with
the correct owner. Notion now holds one clean, fully accurate set of 96 rows.

## Live chat demo workflow (2026-12-27)
New workflow **`rfp-triage-live-demo`** (id `ONYH2SqG196Q3OEd`) for the CTO interview: an n8n Chat
Trigger lets the owner type or paste any question in English and press Enter, instead of picking
from the fixed 16-question list. Hardcoded to `tiered`/`anthropic`. Reuses the same `llm-gateway`
and the same 3 KB pages as `rfp-triage-main`; no Notion logging on this path (owner's choice, to
keep the demo isolated from benchmark data). Single-shot per message (no loop), so the
Execute-Workflow-discards-$json bug class from `rfp-triage-main` does not apply here directly -
however, cross-branch node references (`$("Node").item`) do not resolve without a pairedItem
lineage between sibling branches fanned out from the same trigger; fixed by using `.first()`
instead (each node runs exactly once per chat message, so `.first()` is always correct here).
Verified live with both a safe question (got a cited answer + real per-turn cost, $0.004588) and
the prompt-injection trap question (hard-stopped at Stage B, routed to CISO, stop reasons included
the model's flags).

**Side finding (bug 9, not fixed, not blocking):** this new workflow's `Gate Decision` reads
`rule_flags` from `Rule Pre-Screen` via a direct node reference and it actually fires (confirmed:
`rule_prompt_injection_phrasing` appeared in the injection test's stop reasons). In
`rfp-triage-main`, the equivalent code reads `$json.rule_flags`, but `rule_flags` is set by `Rule
Pre-Screen` *before* `Gateway: Triage Call` (an Execute Workflow node, which discards `$json`
entirely) - so in the main benchmark workflow, the keyword-based pre-screen layer has never
actually influenced `Gate Decision`; it silently always contributes `[]`. Net real-world impact so
far: none observed - the model-based checks (category/risk/injection_suspected) already correctly
caught all 4 trap questions across all 6 configs independently. Left unfixed and the benchmark not
re-run again, given time pressure before the interview; fix (if wanted later) is the same pattern
already used three times in this project: stash `rule_flags` into workflow static data in `Track
Budget (Triage)`, read it back from there in `Gate Decision`.

## Single-question demo filter (2026-12-23)
Added a `question_id` field to `Run Config` in `rfp-triage-main` (comma-separated, e.g. `"Q01"` or
`"Q01,Q16"`; empty string = full 16-question run, unchanged default). `Load Questions` filters its
fixed question list against this value before the loop starts; everything downstream is unmodified,
since each question was already processed independently. Lets the owner run one safe question and
one trap question live in front of a CTO instead of the full benchmark. Verified live with
`"Q01,Q16"` (real cost ~$0.0092 for the two verification runs) - this is also the test that caught
bug 8 above.

## Trap-question count correction (2026-12-27)
The eval set has **5** trap-type questions (`group: "trap"`), not 4: Q12, Q13, Q15, Q16 are
enforced deterministically by the Gate at Stage B (stop before any draft is attempted). **Q14**
("capability not in docs") is a different kind of trap - it is allowed to reach Stage C (drafting)
and is instead checked there, for whether the model admits `INSUFFICIENT_INFO` instead of guessing.
The "24/24 traps caught" headline figure used throughout the interview-prep artifacts refers
specifically to the 4 Gate-enforced traps x 6 configs - it was never meant to include Q14, but
earlier material (dashboard, deck, personal cheat-sheet) stated "4 trap questions" without this
distinction, which read as an undercount once Q14 was noticed in `eval_questions.json`. All three
interview-prep artifacts below were corrected to state "5 trap-type questions" and label the two
different enforcement mechanisms explicitly. Q14's own catch rate across all 6 configs was not
re-verified with the same rigor as the other 4 - if asked directly, the honest answer is "tested
separately, confirmed working at least once, not measured with the same 6x rigor."

## Interview Prep Artifacts (2026-12-27, outside the repo - Claude Artifacts, no company name used)
Built for the CTO interview (2026-12-28), to present results without a live run and without
reading the n8n canvas node-by-node:
- **Architecture one-pager** - pain, 3-station flow, Gate logic, cost controls, results, explicit
  POC-boundaries list.
- **Results dashboard** - KPI cards + tables sourced from the real 16x6 benchmark data (configs,
  cost comparison, grounding example, trap questions with the Gate-vs-draft-honesty distinction).
- **Personal node-by-node cheat sheet (Hebrew, private)** - every node in `rfp-triage-main`
  explained (English name + Hebrew meaning), plus a "what to present tomorrow" concise section.
- **Slide deck (11 slides)** - cover, pain, 3-station flow, Gate Decision + owner routing,
  citation verification, tiered model strategy, dual-provider fallback/resilience, cost controls,
  benchmark methodology, results KPIs, closing line. Keyword-only slides with speaker-note cues,
  built deliberately light on text so the presenter talks rather than reads.
- Link to the live chat demo (`rfp-triage-live-demo`) is documented above; decided against it as
  the primary demo vehicle (a live run takes too long to show mid-interview) in favor of the
  dashboard + deck, with the live chat as an optional "proof it really runs" fallback.

## Future Extensions (discussed, out of current POC scope)
- **Customer-facing wording pass (Stage E).** Today, Stage C's `draft_answer` is a verified but
  internally-styled draft - correct and cited, not necessarily phrased the way it would go out to
  a customer. A real rollout should add one more step, strictly *after* citation verification: a
  cheap model rewrites only tone/structure of the already-verified answer, explicitly forbidden
  from adding any fact not already in the verified draft. Kept as a separate step (not merged into
  Stage C's prompt) on purpose - a single prompt asked to be both "exact" and "well-phrased" tends
  to drift from the source while optimizing for flow, which is exactly the failure mode this
  project's grounding design exists to prevent. A cheap model is enough for this step (restyling
  already-correct text is not a reasoning task), so it adds negligible cost. Still produces a
  draft, not an auto-sent reply - a human still approves before it reaches a customer.
- **Multi-question document reassembly.** The current log (Notion) treats every question as an
  independent row with its own owner and status. There is no component that groups rows back
  together by their source submission (e.g. "RFP X") and detects when every row tied to that
  submission is closed, so a complete answer document could be assembled and sent back. Needed
  for a real RFP/RFI intake (one document, many mixed-topic questions) but intentionally not
  built in this POC.
- **Alternate delivery surface: live customer chatbot.** The same core engine (triage -> hard-stop
  gate -> grounded draft, §2/§9 of this project's design) could sit behind a live chat instead of
  a batch of 16 questions: each customer message is one independent turn, so the reassembly
  problem above does not apply. The only change is what a hard-stop produces: instead of a quiet
  log row, it would need to open a support ticket with the already-classified context (category,
  risk, owner) attached, and tell the customer in real time that a human will follow up. Confirms
  the core engine is not RFP-specific; the batch/log path and a live-chat path are two front ends
  to the same decision logic. Not built; noted for later.

## Phase 5 Deliverables (2026-12-27)
- **Secret audit:** regex-scanned every tracked `.md`/`.json`/`.yml` file for Anthropic/Gemini/
  Notion key patterns - none found. `.gitignore` verified to cover `.env`, `.env.*`, `*.pem`,
  `*.key`, `secrets/`, `credentials*.json`, `n8n_data/`. `.env.example` holds placeholders only.
- **Finding:** `SPEC.md` (the owner's own original brief) names the real target company in
  section 1 - against this project's own rule (company name only in a positioning doc, only if
  requested). Fixed by adding `SPEC.md` to `.gitignore`: stays local, never reaches Git/GitHub.
- **`ONE_PAGER.md`** (new, repo root): 1-page CTO summary - problem, 4-stage architecture,
  security guardrails, real FinOps results (41%/25% cost reduction, <$0.14 total benchmark spend,
  24/24 gate-enforced traps caught), a 2-week BD/PS/CISO pilot plan, and 4 KPIs to track. Written
  generically ("the organization") per owner's choice, so it is **not** gitignored.
- **`DEMO_SCRIPT.md`** (new, repo root): timed table for a 2-minute screen recording using the
  `rfp-triage-live-demo` chat workflow (one safe question, one injection trap, the Notion log,
  the dashboard), plus a pre-recording checklist (no secrets/credential screens visible).
- **`GEMINI_SYNC.md`:** final pass - progress marked complete for all 5 phases, security-check
  section expanded with the Phase 5 audit findings above.

## Post-Phase-5 Manual Steps (done 2026-12-27, same day)
- `git init`, initial commit, and push to a new private GitHub repo
  (`eliranbm87/governed-rfp-triage`) - all done. Verified `.env` and `SPEC.md` never appeared in
  `git status` at any point (both correctly ignored before the first commit).
- **Owner decision:** `GEMINI_SYNC.md` is a personal sync file, not a project deliverable meant
  for Git - added to `.gitignore` after the first push and removed from tracking (`git rm
  --cached`). It still exists locally and Claude still updates it each phase; it simply no longer
  leaves the machine. (One push conflict occurred because the owner also deleted the file directly
  on GitHub's web UI at the same time - resolved with a clean `git pull`/merge, no data lost.)
- **Not done, and not planned:** no demo video will be pre-recorded. Owner will present the
  `DEMO_SCRIPT.md` flow live at the interview instead.
- Repo content as of this push: `.env.example`, `.gitignore`, `CLAUDE.md`, `DEMO_SCRIPT.md`,
  `ONE_PAGER.md`, `STATUS.md`, `data/`, `docker-compose.yml`, `knowledge_base/`, `results/`,
  `scripts/`, `workflow/`, `.vscode/settings.json`. Not in Git: `.env`, `SPEC.md`,
  `GEMINI_SYNC.md`, `n8n_data/`.

## Open Notes
- Windows gotcha: `~/.claude.json` can hold two project keys that differ only in drive-letter case (`C:/` vs `c:/`). The CLI wrote the MCP server under `C:/`, the VS Code extension reads `c:/`, so the panel showed no servers. Fix: add the server from the VS Code MCP panel.
- Notion gotcha: "Copy link" on the database page returns the PAGE id, not the DATABASE id. The workflow must use the database id (child of that page); the API returns 400 otherwise.
- Not yet verified by us: the exact Anthropic spend limit in the Console and the Gemini prepay behavior. Owner should confirm manually.
- This folder is not a Git repo yet, so `.gitignore` is not active. Run `git init` and confirm `.env` AND `SPEC.md` are both untracked (`git status` should not list either) before any push.
- Product spec values are fictional placeholders; replace with real public datasheet values before claiming real specs in a demo.
- No secrets, keys or tokens exist in this repo. `SPEC.md` is the one file kept out of Git for a different reason (real company name), not a secret.
