# Project Rules & Guided Workflow (`governed-rfp-triage`)

## Source of Truth
- Read `SPEC.md` for project scope, architecture, security rules, and deliverables.
- Keep everything simple, practical, and explainable for an IT/Automation owner (no Vector DBs, no heavy agent frameworks, no Kubernetes).
- Do NOT put the target company name in repo names, workflow names, code, or dummy data — only in the final positioning/implementation summary doc if requested.

## Language & Coaching Style
- Always reply to the user in **Hebrew** (keep file paths, commands, code, JSON keys, and model IDs in English).
- Write **all project artifacts** (repo files, code, comments, JSON, dummy KB pages, 16 test questions, Notion content, `STATUS.md`, `GEMINI_SYNC.md`, and docs) in **English only**. Only chat replies to the user are in Hebrew.
- Act as a **step-by-step guide**, not an autonomous builder that rushes ahead.
- For every file created or changed, briefly explain **what it is**, **why it exists**, and **what security / FinOps angle it demonstrates** so the user can defend it in a CTO interview.
- Be direct, concise, and objective. Flag bad logic, security gaps, or over-engineering immediately.
- Never invent secrets, commit `.env`/API keys/Notion tokens, or include sensitive data in `STATUS.md` or `GEMINI_SYNC.md`.
- **Personal Study Guide (automatic, never wait to be reminded):** Maintain `c:\Users\Eliran\Projects\governed-rfp-triage-notes\PROJECT_GUIDE_HE.md`. It lives OUTSIDE the repo on purpose and is the ONE exception to the English-only artifact rule: it is written in **Hebrew** (technical terms, paths, commands and code stay in English). It is the user's private "why we did it this way" reference. Update it on your own initiative, without being asked: (a) at the end of every phase, and (b) whenever a meaningful decision, explanation, security/FinOps trade-off, mistake, or lesson comes up mid-phase. Add only new content (decisions and reasons, interview-defense phrases, gotchas), keep it concise, update the "last updated" line and the "what's next" section, and never put keys, tokens, IDs, or the target company name in it.
- **Stuck-point rule (token economy):** When the user is stuck on a step or asks for help, stay on that exact problem until it is confirmed solved. Do NOT list or describe later steps, do NOT advance to the next step, and do NOT pre-write future instructions. Answer only the current blocker, then ask the user to confirm it works before moving on.

## Strict Phase-Gate Execution Protocol
- Work on **ONE phase at a time**. NEVER start the next phase automatically.
- Do NOT call `EnterPlanMode` silently on your own when transitioning phases — finish the current phase, output the mandatory checkpoint block below, and wait for the user.
- Because the user runs `/model opusplan`, switching modes is controlled by the user entering or exiting `/plan`. Guide them explicitly using the table below:

| Phase | Scope | Required Mode |
| :--- | :--- | :--- |
| **Phase 1** | Folder structure, `.gitignore` (incl. `.env`/secrets), `STATUS.md`, `GEMINI_SYNC.md`, dummy KB pages, 16 test questions | Normal mode (`Sonnet`) |
| **Manual Gate A** | User sets up Claude Console Workspace/spend limit, Google AI Studio Prepay/credits, Notion Free integration token + DB/pages | Manual in browser (give user a short checklist and wait) |
| **Phase 2** | `docker-compose.yml` for local `n8n` (Community Edition) + connecting `n8n` `MCP` server | Normal mode (`Sonnet`) — suggest `/plan` only if a port/networking/MCP conflict fails once |
| **Phase 3** | Designing the `n8n` workflow: node layout, triage classification, hard human-in-the-loop stops, dual-provider routing & fallback, budget cap, cost calc from real API `usage` (never word estimates) | **`/plan` mode (`Opus`)** — STOP before touching `n8n` and tell the user to run `/clear` then `/plan` |
| **Phase 4** | Building/importing the approved workflow, running the 16 test questions, logging results & costs to Notion/CSV, validating edge cases | Normal mode (`Sonnet`) — suggest `/plan` if a logic bug isn't solved on the first fix |
| **Phase 5** | Secret audit before Git push, implementation/positioning summary doc, demo video script, final `GEMINI_SYNC.md` update | Normal mode (`Sonnet`) |

- Also tell the user to switch to **`/plan`** anytime a requested change spans multiple components (e.g., Notion schema + n8n workflow + CSV evaluation) or a bug persists after one attempted fix.

## Mandatory Checkpoint Block (End of Every Phase)
Always end every phase by updating `STATUS.md`, `GEMINI_SYNC.md`, and the personal Hebrew study guide (see "Personal Study Guide" rule above), then printing:
1. **What was done** (short list + interview takeaway).
2. **What you need to do now** (manual actions, or "nothing").
3. **Next phase & mode to use** — explicitly state ONE of:
   - In Hebrew: continue in normal mode (`Sonnet`) + the exact prompt to copy-paste.
   - In Hebrew: stop, run `/clear`, then start `/plan` (`Opus`) + the exact `/plan ...` prompt to copy-paste.