# Revision notes: module 3 (revise once)

Course: `product-strategy-and-planning`. Module builder, 2026-12-08. Input: `consistency-report.md` and `verifier-report.md` (both 2026-12-08). Only files under `modules/m3/` changed. No change to `spec.yaml`, `case/`, `modules/m1/`, `modules/m2/`, the ledger or the platform matrix. Those changes are rows in `module.md` section 1, "Changes to approved files".

## Files changed

| File | Change |
| --- | --- |
| `module.md` | Talk track (3.2, 3.7, 3.12, 3.16, 3.18), card text, card headers, demo prep, section 1 questions and change rows, section 9 rows, B10 |
| `card-test.md` | Decision 5 check order, Claude proof items, Google Sheet template check, summary row |
| `kit/lab-3/README.md` | New "Plain words in the case files" section |
| `kit/kit-m4/README.md` | Business case sheet row: points to the old run 1 values |

No loaded kit file changed (no job card, brief, business case or fallback text). No `.txt` copy needed a resync. Recount (Python `len`, 2026-12-08): job card 1,500 (both kits); brief v4 2,911 (`.md` and `.txt` the same); business case `.txt` 2,795; fallback texts 7,386 and 7,640; `lab-3-case-decisions` 2,601. All unchanged. `kit-m4` copies of module 2 files (`job-card-requests`, `request-decision-log`) and of module 4 files (`job-card-roadmap`) were not touched.

## Consistency report: must fix

| # | Finding | What I did |
| --- | --- | --- |
| 1 | Spec conflict: agent writes new Base values (`agent_never`) | Not changed in the build. Needs Dan. Question 5 and change 3 stay as written |
| 2 | Spec conflict: check sample "from the demo run" | Not changed in the build. Needs Dan. Question 2 and change 1 stay as written |
| 3 | Card sentences over 20 words | Copilot step 6: "In a new chat, send the Q4 evidence, your pack and the sheet with "Run the business case job"." (19). Connector lane step 5: "In step 2 or 6, read the pack or the Q4 evidence from the connected source, not an upload." (19). "Your business case pack" line split into 3 sentences. Buy, build or partner prompt split into 3 sentences, each 20 words or fewer. Rechecked all card text by script: only data check question 2 is over 20 words; it is standard text and stays word for word (information item in section 1) |
| 4 | Slide 3.18 transition vs full-day agenda | Now "[FULL DAY: MODULE 4 STARTS AT 14:00, NO BREAK. HALF DAY: 15-MINUTE BREAK]". Checked against spec agenda: full day 12:50 + 70 = 14:00; half day day 2 has a break 10:15 to 10:30 |
| 5 | Card test question order gives the error away | All decision 5 questions now come after lab step 4. Step 2 records "found the error in the audit without help" first. I also moved the "what does the price table mean" question after the audit, because it points the tester to the quote. Item table and Gate 3 summary updated |
| 6 | `kit-m3` has no `job-card-business-case` | Not mine to change (module 2 files). Information item in section 1 stays. Owner: module 2 builder or course team |

## Consistency report: consider

| # | Finding | What I did |
| --- | --- | --- |
| 1 | 3.12 room prompt near a reveal | Now the record sheet question: "Does the source's number hold for this plan as written?" with "SAY NOTHING ABOUT PRICES OR VOLUMES" |
| 2 | Pass condition names "minimum order" during the lab | Kept (spec, module 1 D3). New information item in section 1: if the card test shows testers find A-03 from the card, I raise it with Dan |
| 3 | Spec glossary says "Module 3 error" | Change 8 (spec). Not made |
| 4 | "first sample", "hard tooling", "bridge tooling" unexplained; `expected-results.md` "hard tooling price" wording | Lab 3 README now explains hard tooling, bridge tooling, first sample and set in plain words, with no hint at the error. B10 corrected (it said "first sample" was in the talk track; it was not). Case wording: change 12 |
| 5 | `kit-m4` sheet has no old-value column | `kit-m4/README.md` sheet row now says the old run 1 values are in `lab-3-case-decisions.md` (it lists old and new for A-02, A-05, A-07). The sheet `.xlsx` and CSV did not change |
| 6 | `kit-m3` has no `m3-tooling-quote.md` | Module 2 file. New information item in section 1 |
| 7 | `planted-errors.md` fix text differs from spec | Change 5 already. No change |
| 8 | Glossary "projected share" | Change 2 already. No change |
| 9 | `kit-m4/job-card-roadmap` over 1,500 | Module 4 owns it. Not touched |
| 10 | Bank story age | Question 7 revised (see verifier D1) |

## Verifier report: must fix

| # | Finding | What I did |
| --- | --- | --- |
| M1 | Claude "Library" label is gone (vendor page says "Context") | Module 3 now uses no label: "one conversation (the new version of projects)" in the Claude card notes and the section 9 row. Module 1 has the same text in 2 places: change 7 and question 10 (needs Dan's yes) |
| M2 | Bank story: unsourced sentence and a quote that does not match | Deleted "The headline assumption was wrong, and nobody checked it against the operating data first." The bank's words now follow Information Age: "It said its initial assessment was an error." Told as "reported in the press". Added the sourced "cut 45 customer service roles" and "AI voice bot". Lesson is a separate line: "check the headline assumption against the operating data before you act." Still optional, still needs Dan's yes. Slide 3.16 sources now name the 2 press sources |

## Verifier report: should fix

| # | Finding | What I did |
| --- | --- | --- |
| F1 | 3.2 "say the same thing" | Now: "Two 2026 practitioner articles, in Mind the Product and Bits and Chips, say a late hardware change is costly. One lists the stages: ..." |
| F2 | 3.2 "a design change means a new mold" | Now: "a design change can mean a costly rework or a new mold" |
| F3 | 3.7 "credit analysts" | Now: "one on corporate credit ratings". Ledger note: change 9 |
| F4 | Section 9 Gemini row | Now: "It is not documented that a skill runs code for math (gm-11)." |
| F5 | `.md` run files not on the Claude upload list | Claude card notes: "If a `.md` file will not upload, paste its text." Card test: Claude proof item for `.md` uploads |
| F6 | E16, E17 not in the ledger | Change 4 stays. Change 9 adds the E17 wording note |
| F7 | Demo prep: Project coordinator | Demo prep steps 1 and 3: "If you see **Project coordinator**, turn it off. You need a classic project." Card test: Claude proof item |
| F8 | Card header doc dates | All 4 headers: check date 2026-12-08 (module 3 verifier). Claude: CL-A 2026-12-07, CL-D 2026-11-30 (added, for the new-version note), CL-B 2026-12-01, CL-C 2026-12-04, CL-E 2026-12-04 (verified for this use). ChatGPT: CG-A approx 2026-12-01; cg-10, cg-11, cg-13 from stored copies, recheck before 2026-12-22. Copilot: MB-A 2026-11-20; "Prerequisites" (mb-03) added. Gemini: undated pages checked 2026-12-08; gm-03 recheck before 2026-12-20; Google Docs download page added. Card test: Google Sheet template check (make a copy, formulas, download) |

## Verifier report: Dan decides

| # | Item | What I did |
| --- | --- | --- |
| D1 | Bank story | Question 7 rewritten: age, press source (house rule 17), job cuts. Recommendation now B (skip), or C if Dan has a client story |
| D2 to D4 | Undated Gemini labels; Claude delete step with no doc; Google Sheet make a copy | New question 9. Recommendation A: accept with the 2026-12-08 check date; the card test confirms |

## Not changed, and why

- Spec conflicts (consistency must fix 1 and 2): the build follows the recommended options. Only Dan can change `spec.yaml`.
- Platform matrix and bond story rows (verifier section 8): research files. Changes 10 and 11.
- `kit-m3` (module 2) gaps: module 2 files. Information items in section 1.
