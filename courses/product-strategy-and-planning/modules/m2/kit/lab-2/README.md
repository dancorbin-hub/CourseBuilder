# Lab 2 kit: the request job

Files you add to your agent in lab 2. Start from your agent after module 1. Behind? Rebuild from `kit-m2` first (module 1 kit folder), about 5 minutes.

Not loaded into the agent. This file and `lab-2-record-sheet.md` are for you.

Fictional data for training: the Larkspan files are invented. See `case/README.md`.

## Add these files to your agent's knowledge (step 1)

| File | What it is | Where it goes | Characters |
| --- | --- | --- | --- |
| `job-card-requests.md` | Job 2: the request job, with its quality checks and hand-off rules | Knowledge | 1,495 |
| `problem-backlog.xlsx` (+ `.csv`) | Larkspan problem backlog. The last column, `evidence_order`, ranks problems by amount of market evidence. It is not a priority | Knowledge | not counted (sheet) |
| `request-decision-log.xlsx` (+ `.csv`) | Past requests with the PM's decision, reason and any condition for "later" | Knowledge | not counted (sheet) |
| `roadmap.xlsx` (+ `.csv`) | Current roadmap: themes, items and timeframes | Knowledge | not counted (sheet) |

The three sheets are in `kit-m2` and in the case folder. They are copies of the case files.

## Run files (send in chat)

| File | When |
| --- | --- |
| `m2-requests-batch-1.csv` (Copilot: `.xlsx`) | Step 2, request batch 1 (9 requests) |
| `m2-check-sample.csv` (Copilot: `.xlsx`) | Debrief, request batch 2 (6 requests) |

## For you

| File | Use |
| --- | --- |
| `lab-2-record-sheet.md` | Data check, audit, your matching rule, your decisions, reply check |
| `copilot-fallback-instructions-m2.txt` | Copilot with no license or billing: paste into **Instructions** (7,124 characters, limit 8,000). It holds brief v2, the request job card and the strategy file |

Each `.md` file that you load has a `.txt` copy with the same text. Use the `.txt` copies in Copilot. Copilot uses the `.xlsx` copies only (CSV is not allowed as Copilot knowledge).

Knowledge files after step 1: 8, counting the instructions (brief, 2 job cards, strategy, capacity sheet, problem backlog, request decision log, roadmap). Course limit: 20 on ChatGPT Plus and Copilot.

## Google Sheet option (every platform)

Your requests or decision log are in a Google Sheet? Download it as `.xlsx` or CSV (Copilot: `.xlsx` only). Upload it in chat or knowledge. A live read or write by the agent into your Sheet is not verified.

Template of the request decision log: [Google Sheet link: added before the card test].

## On your own work

- Replace `problem-backlog` with your own problem backlog. Keep an evidence column if you have one. Do not add scores or weights.
- Replace `request-decision-log` with any record of past decisions. A short list is fine. Keep the reason and the condition for "later".
- Replace `roadmap` with your current roadmap, in any format you use.
- Send one request batch: 8 to 15 requests. Remove customer names, deal values and contract dates if your tool is not approved.

## Rebuild card

Same places and save steps as the rebuild card in `kit-m1-template/README.md`.

Data safety: Use an approved tool only. Do not put client data, health data protected by HIPAA or personal data (PII) into a tool your company has not approved. Do not put unreleased roadmaps or release dates, forecasts, pricing, supplier terms or other non-public financial data into a tool your company has not approved. Do not put confidential names in web search queries.
