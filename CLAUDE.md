# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Mission

React app + Express proxy that turns a **Jira issue ID** (or pasted **requirement text**) into a formal **22-section QA Test Plan**, rendered on screen and downloadable as Markdown. GROQ (`openai/gpt-oss-120b`, free) produces the plan *content* as JSON; Markdown rendering and file I/O are deterministic code.

## Commands

```bash
npm install                  # one-time
npm run dev                  # Vite (5173) + Express proxy (8787) together, hot reload → open http://localhost:5173
npm run server               # Express proxy only (8787)
npm run client               # Vite only (5173)
npm run handshake            # verify live Jira + GROQ creds reach the APIs (defaults to TICKET-ID-101)
npm run handshake ABC-123    # handshake against a specific issue
npm run build                # emit dist/
npm start                    # production: serve dist/ from Express on 8787
```

There is **no test framework**. `npm run handshake` (`tools/handshake.js`) is the verification path — it does a real Jira fetch + a tiny GROQ JSON round-trip and exits non-zero if either fails. Self-anneal protocol: on a tool failure, read the error, patch the `tools/` file, re-run `handshake`, then record the learning in the matching `architecture/*.md`.

## Architecture (A.N.T. 3-layer)

```
React UI (src/) ──/api──► request handler ──► tools/ engines ──► response
                          (TWO handlers,        (shared by both handlers)
                           same logic)
```

- **Layer 1 — `architecture/`**: Markdown SOPs (jira-fetch, groq-generate, test-plan-template). Documentation, not executed.
- **Layer 2 — request routing**: `server.js` (local Express). On Vercel this is replaced by serverless functions in `api/` (`config.js`, `generate.js`, `save.js`). **Both wrap the same `tools/` modules** — `server.js` and `api/generate.js` contain near-identical `mergeConfig` + Jira/context/GROQ logic.
- **Layer 3 — `tools/`**: atomic engines, the only place real logic lives:
  - `jiraClient.js` — `fetchIssue` (Basic auth `base64(email:token)`) + `normalizeIssue` (recursively flattens Atlassian Document Format → plain text).
  - `contextSource.js` — `issueFromContext`, builds the same normalized-issue shape from pasted requirement text (no Jira creds needed).
  - `groqClient.js` — `groqChat`, OpenAI-compatible call with `response_format: json_object`.
  - `testPlan.js` — the core: `buildMessages` (prompt) → `generateTestPlan` (GROQ → defensive normalization + standard-QA defaults) → `renderMarkdown` (deterministic 22-section Markdown).

### Critical invariants when editing

- **Mirror the two request handlers.** Any change to request handling, config merging, or the source-selection logic must be applied to **both** `server.js` and `api/generate.js` or local and Vercel behavior will diverge.
- **Two generation sources** (selected in the handler): if `context` is present → `issueFromContext` (GROQ-only); else if `jiraId` → `fetchIssue` (full Jira creds); else 400. Downstream (`generateTestPlan` → `renderMarkdown`) is identical for both because both produce the normalized-issue shape.
- **Deterministic boundary.** GROQ only emits the plan JSON. The 22-section schema, the `*-section* / TBD` fallbacks, and all governance defaults (severity/priority scale, defect lifecycle, metrics, suspension/resumption, pass/fail thresholds, roles, resources, approvals) live as constants in `tools/testPlan.js`. The renderer never invents project facts — gaps render as `TBD`. To change plan structure, edit `SCHEMA_HINT`, `generateTestPlan` normalization, and `renderMarkdown` **in lockstep** (and keep `src/components/TestPlanView.jsx` at full parity).
- **Env token key:** code reads `JIRA_API_TOKEN` first, then falls back to `JIRA_TOKEN`. Prefer `JIRA_API_TOKEN` (matches `.env.sample` / README).
- **UI config overrides `.env`:** non-empty Settings values win; blanks fall back to env. Credentials are stored in browser `localStorage` (`blast.jira.config`) and posted per-request; the proxy keeps tokens server-side and CORS-free.
- **Express is pinned to v4.** The production catch-all uses regex `app.get(/^(?!\/api).*/, ...)` because Express 5 breaks `app.get('*')`.
- **`api/save.js` is intentionally a 501 stub** — the serverless filesystem is read-only. "Save to server" (`output/test-plan-<id>.md`) only works under local `server.js`; on Vercel use client-side Download.

## Config / .env

`.env` keys (copy `.env.sample`): `GROQ_KEY`, `JIRA_EMAIL`, `JIRA_API_TOKEN`, `JIRA_URL`. Same four values can be entered at runtime in the app's **Settings** tab.

## Behavioral rules

- Tone: formal, professional QA.
- Native template only — test-plan sections come from built-in QA knowledge in `tools/testPlan.js`; do not depend on any external skill.
- Do not fabricate: where the ticket is silent on project specifics, emit `TBD`; never invent Jira data.
- Secrets live in `.env` / Settings only — never logged, never committed.
- `.tmp/` for intermediates; `output/` for deliverable plans.

## Reference docs

`RICE_POT_CREATE_TESTPLAN_PROMPT.md` defines the 22-section model. `B.L.A.S.T.md`, `task_plan.md`, `findings.md`, `progress.md`, `Objective.md` are build-history / planning memory. The full data schema (config, normalized issue, test-plan payload) is in `architecture/test-plan-template.md` and section §3 of this repo's planning notes.
