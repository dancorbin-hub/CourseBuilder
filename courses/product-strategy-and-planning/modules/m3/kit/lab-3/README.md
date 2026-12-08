# Lab 3 files: add the business case job

The files you add to the Strategy Evidence Agent in lab 3. Your agent must be in its state after module 2. If it is lost or far behind, rebuild it from `kit-m3` first (about 5 minutes).

Not loaded into the agent. This file and `lab-3-record-sheet.md` are for you.

Fictional data for training: the Larkspan files are invented. See `case/README.md`.

## Files

| File | What it is | Where it goes | Characters |
| --- | --- | --- | --- |
| `job-card-business-case.md` | Job 3: the business case job, with its quality checks and hand-off rules | Knowledge | 1,500 |
| `business-case.md` | Larkspan business case for Probe X cellular, version 3, with the assumption register (case path) | Knowledge | 2,795 for the `.txt` |
| `business-case-sheet.xlsx` | Course sheet with formulas. Assumptions in rows 4 to 11, results in rows 13 to 19. Header row 3 | Knowledge (Copilot: also in chat each run) | not counted (sheet) |
| `business-case-sheet.csv` | CSV copy with the calculated values. Use it if `.xlsx` upload fails (not for Copilot knowledge) | Knowledge (Claude, ChatGPT, Gemini only) | not counted (sheet) |
| `copilot-fallback-instructions-m3.txt` | Brief v3, business case job card and business case in one text | Copilot Instructions, no-license learners only | 7,386 |
| `lab-3-record-sheet.md` | Data check, rules you set, flag decisions, audit, your new rule, what changed, your gate recommendation | Keep on your computer | not loaded |

Each loaded `.md` file has a `.txt` copy with the same text. Use the `.txt` copies in Copilot. Use either copy on the other platforms.

Knowledge files after lab 3 step 1: 11, counting the instructions (course limit 20 on ChatGPT Plus and Copilot).

Rebuilt from `kit-m3`? The business case and the sheet are already in your agent's knowledge. At step 1, add only the job card. Do not add a second copy.

## Run files (case path, from the case folder)

| When | Files |
| --- | --- |
| Step 2 (run 1): the business case pack | `m3-source-pack.md` (market size sources, one link per number) and `m3-tooling-quote.md` (the supplier quote) |
| Step 6 (run 2): the Q4 evidence and the pack again | `m3-evidence-q4.md`, `m3-source-pack.md`, `m3-tooling-quote.md` |
| After class: the check sample | `m3-check-sample.md` |

## Plain words in the case files

- Hard tooling: the steel mold that makes a plastic part. The company pays for it once.
- Bridge tooling: a cheaper, short-life mold. It makes early units before the hard tooling is ready.
- First sample: the first parts made with the new mold. The buyer checks them before full production.
- Set: one enclosure and its seals, the parts for one probe.

## Rules you set

The job card holds the Larkspan PM's choices: evidence older than 180 days goes to the flag report, and the run date is 2027-11-02 unless the evidence file gives one. The Low, Base and High values are in the sheet. These are one PM's choices, not standards. On your own work, write yours. If your run date is today, delete the case date.

## On your own work

1. Replace `business-case.md` with your own business case or investment proposal. Keep an assumption list with evidence, date, owner and a Low, Base and High value for each.
2. Put your assumptions in rows 4 to 11 of the sheet. The formula in the sheet is for the Larkspan case: one product, one year. If your model differs, keep your own model and ask the agent to report each input and result.
3. Your business case pack: the sources for your market size numbers and any supplier or vendor quotes. Remove supplier names and prices if the tool is not approved.

## Google Sheet option

[Google Sheet link: added before the card test]. Make a copy of the business case sheet template. Work in your copy. Download it as `.xlsx` or CSV (Copilot: `.xlsx` only), then upload it in chat. A live write by the agent into your Sheet is not verified. Gemini: the sheet formulas do the math. Type the new Base values into your copy and read the results there.

## Copilot with no license or billing

Your agent cannot read knowledge files.

1. Paste all of `copilot-fallback-instructions-m3.txt` into **Instructions**. It replaces the module 2 text. Select **Update**.
2. In each run, upload `business-case-sheet.xlsx` and the run files in chat. If upload fails, paste the text. For the sheet, paste the text of `business-case-sheet.csv`.
3. At step 5, add your rule under "My rules" in **Instructions**.

The text holds brief v3 with the lab 1 and lab 2 rules from the kit. If your own rules differ, put yours under "My rules". The fallback agent does one job at a time.

Data safety: Use an approved tool only. Do not put client data, health data protected by HIPAA or personal data (PII) into a tool your company has not approved. Do not put unreleased roadmaps or release dates, forecasts, pricing, supplier terms or other non-public financial data into a tool your company has not approved. Do not put confidential names in web search queries.
