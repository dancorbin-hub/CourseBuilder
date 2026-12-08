# Lab 4 kit: add the roadmap job

The files you add to your agent in lab 4. Your agent from module 3 already holds the roadmap (module 2), the capacity sheet (module 1) and the request decision log (module 2). Lost or behind? Rebuild from `kit-m4` first. If you rebuilt from `kit-m4`, the job card, release plan and decision log are already in. Write your rule only.

Not loaded into the agent: this file, `lab-4-record-sheet.md` and `production-readiness-checklist.md`. They are for you.

Fictional data for training: the Larkspan files are invented. See `case/README.md`.

## Files

| File | What it is | Where it goes | Characters |
| --- | --- | --- | --- |
| `job-card-roadmap.md` | Job 4: the roadmap job (refresh and change), its quality checks and hand-off rules. Holds the pass rule from the request job | Knowledge | 1,932 |
| `release-plan.xlsx` (+ `.csv`) | Larkspan release plan: dated commitments for R-2028.1 and R-2028.2. The Delivery lead owns it | Knowledge | not counted (sheet) |
| `roadmap-decision-log.xlsx` (+ `.csv`) | Past roadmap changes with date, decider and reason | Knowledge | not counted (sheet) |
| `confidential-terms-list.md` | The Larkspan PM's confidential terms (case path) | Paste the terms into your brief under "Confidential terms" | 748 for the `.txt` |
| `copilot-fallback-instructions-m4.txt` | Your brief, the roadmap job card and the release plan in one text | Copilot Instructions, no-license learners only | 5,864 |
| `lab-4-record-sheet.md` | Data check, terms list, your release plan rule, audit, new rule, flag decisions, decision log entry | Keep on your computer | not loaded |
| `production-readiness-checklist.md` | Take-home: test the agent with data science, privacy and compliance before production use | Keep on your computer | not loaded |

Run files come from the case folder: `validated-problem-backlog.csv` and `evidence-log.csv` (step 2; Copilot: the `.xlsx` copies), `m4-change-request-cr-07.md` (step 5), `m4-check-sample.md` (after class).

Each `.md` file you load has a `.txt` copy. Use the `.txt` copies in Copilot. Copilot uses the `.xlsx` copies only (CSV is not allowed as Copilot knowledge).

Knowledge files after lab 4: 14, counting the instructions. Course limit: 20 on ChatGPT Plus and Copilot.

Google Sheet option: your roadmap or release plan lives in Google Sheets? Download it as `.xlsx` or CSV (Copilot: `.xlsx` only). Upload it. A live read or write by the agent is not verified.

Rebuild card: see `kit-m1-template/README.md` (same places, same save steps).

Copilot with no license or billing: paste `copilot-fallback-instructions-m4.txt` into **Instructions**. Add no knowledge files. Upload or paste the roadmap, capacity sheet, request decision log, roadmap decision log and the run files in chat each run. The fallback agent runs one job at a time. The hand-off between jobs happens through the files you paste.

Build note (instructor, remove before release): the brief inside `copilot-fallback-instructions-m4.txt` is provisional. "My rules" 2 and 3 copy the module 2 and 3 fix text from the spec. Replace it with `kit-m4/brief-v4` when modules 2 and 3 are final, then recount (`modules/m4/kit-m4-expected.md`).

Data safety: Use an approved tool only. Do not put client data, health data protected by HIPAA or personal data (PII) into a tool your company has not approved. Do not put unreleased roadmaps or release dates, forecasts, pricing, supplier terms or other non-public financial data into a tool your company has not approved. Do not put confidential names in web search queries.
