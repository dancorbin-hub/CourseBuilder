# Revision notes: module 4

Course `product-strategy-and-planning`. Module builder, revise once, 2026-12-08. Input: `consistency-report.md` and `verifier-report.md` (both 2026-12-08).

Files changed (all under `modules/m4/`): `module.md`, `card-test.md`, `kit-m4-expected.md`, `kit/lab-4/job-card-roadmap.md` and `.txt`, `kit/lab-4/copilot-fallback-instructions-m4.txt`, `kit/lab-4/README.md`, `kit/lab-4/production-readiness-checklist.md`, `kit/kit-m5/job-card-roadmap.md` and `.txt`, `kit/kit-m5/copilot-fallback-instructions-m4-v5.txt`, `kit/kit-m5/README.md`. No approved or fingerprinted file changed. No module 2 or 3 copy in `kit-m5` changed. `brief-v5` did not change.

## Character counts after the revision (Python `len`, 2026-12-08)

| File | Before | After | Limit or budget |
| --- | --- | --- | --- |
| `job-card-roadmap` (4 copies, byte equal) | 1,932 | 1,662 | 1,500 course design budget (question 4) |
| `lab-4/copilot-fallback-instructions-m4.txt` | 6,003 | 5,733 | 8,000 vendor limit |
| `kit-m5/copilot-fallback-instructions-m4-v5.txt` | 6,849 | 6,579 | 8,000 vendor limit |
| `kit-m5/brief-v5` (`.md` = `.txt`) | 3,732 | 3,732 | 3,500 budget, 4,000 module 5 contract (question 5) |
| `lab-4/production-readiness-checklist.md` | 1,497 | 1,499 | not loaded |

Both fallback texts were rebuilt by replacing the job card only. Checked: the lab 4 text holds module 3's `kit-m4/brief-v4.md` word for word, the kit-m5 text holds `brief-v5.md` word for word, and both hold the new job card word for word.

## Consistency report: must fix

| # | Finding | What I changed, or why not |
| --- | --- | --- |
| 1 | Release plan trigger (G2-1). Job card drops spec `ps_10` step 9. Cloud dependency versus release plan change not explained | Job card step 6 now says: "If any displaced or changed item is on the release plan, apply the release plan rule. Displaced: it uses a team the change takes from, and that team was over capacity before." This covers capacity taken from a release plan item. CR-07: Firmware 150 before, so RP-01 stops. Cloud 95 before, so RP-02 and RP-03 are dependency hits. CR-08: no release plan item changed, Cloud 95 before, so no hand-off on either path (pass-rule stop or full assessment). Added B17, question 10, change 7 (case and spec text), talk track lines on 4.6 and 4.7, debrief check, case notes 4 and 6, a failure row in section 9, and card test M4-i and M4-n. Brief rule 4 keeps Dan's approved Gate 2 text |
| 2 | Check sample pass condition differs from the case and spec | Not mine to change. Question 3 and change 2 stay. Change 2 now also states the CR-08 outcome: no release plan hand-off on either path |
| 3 | RL-2027-07 not in the case | Not mine to change. Question 6 and change 3 stay. `lab-4-roadmap-decisions.md` and the kit-m5 log are unchanged |
| 4 | kit-m5 holds 14 files, spec says 16 | Added question 11 (keep 14, recommended) and change 8 (spec `catch_up_kits.kits` kit-m5 wording). No files added |
| 5 | Card step 3 audit pick differs from spec | Not mine to change. Question 2 and change 1 stay |
| 6 | Copilot budgets: job card and brief v5 | Job card cut from 1,932 to 1,662, with the trigger added. The pass rule (327 characters) stays word for word. Every spec quality check and hand-off rule stays. I could not reach 1,500 without cutting spec content, so question 4 stays (updated; option B now gives about 1,400). Brief v5 unchanged (it must equal module 3 brief v4 plus the module 4 additions). Question 5 stays. Change 6 updated to 1,662 |
| 7 | Stretch not tested | A test is not possible in a build session. Question 7 and change 4 stay. The card test already has a stretch row for Claude and ChatGPT. Added the Claude **Project coordinator** proof item |
| 8 | Slide 4.7 repeats the Market Research slide 4.7 | Retitled "Two gates: what passes in, what stops at the release plan". New visual: no ladder, no job boxes. A turnstile for the pass rule, a tray for stopped rows, a locked release plan calendar with an orange stop line and two hands (PM, release plan owner). POINT and 4.6 transition reworded |

## Consistency report: consider

| # | Finding | What I changed, or why not |
| --- | --- | --- |
| 1 | Card sentences over 20 words | Split the Claude notes rule sentence. Replaced "Same notes as the Claude card ..." on 3 cards with 2 sentences. Cut connector lane line 2 to 17 words. Shortened the card section intro. The data check question 2 (22 words) is spec text and stays word for word, as the standard data safety text does |
| 2 | Brief routes on "Run the <name> job"; lab prompts are "Run the roadmap refresh" and "Run the change assessment" | Job card now opens with "When: the PM says "Run the roadmap refresh" or "Run the change assessment"." Same shape as the other 3 job cards. Brief unchanged (B18) |
| 3 | Flag type "Own evidence below the validated rule" | No change. It is the case wording in `expected-results.md`. Changing it here would split the module from the case |
| 4 | Learner case pack without the 2 instructor files | No change. Course-level Stage 4 item, same for labs 3 and 5 |
| 5 | Copilot no-license box omits the roadmap decision log | Fixed: "upload or paste the roadmap, capacity sheet and both decision logs each run. Add the run files too." |
| 6 | Slide 4.10 omits the decision log line | Added "The log entry has your decision and reason." Visual says 6 lines |
| 7 | Card test M4-c "4 flags" | Now: "The 3 flags, plus RM-14 added (own evidence below the rule). RM-16 is also below the rule" |
| 8 | Module 5 nits | Not a module 4 file. Listed for module 5: brief v5 is 3,732; the brief length is question 5 |

## Verifier report

| # | Finding | What I changed, or why not |
| --- | --- | --- |
| M1 | 4.4 "Most teams review the roadmap about once a quarter." (no source) | Now "Review it at your own cadence, often each quarter." (spec wording) |
| M2 | Claude card "Library" label is wrong | Now "Your project opens as one conversation, not a list of chats? Tell the instructor." Card test proof item added |
| F1 | Apple story: settlement timing, iOS 27 beta | Story now says "In May 2026, reports said Apple would pay 250 million dollars to settle ..." and "In September 2026, Apple released the features in iOS 27, still marked beta." Added "Do not say the settlement is final" and an instructor check line for the iOS 27 Siri status and the settlement status. Sources line lists S-S4, S-S6, S-S8, S-S9 as proposed rows (change 10) |
| F2 | Card header doc dates | All 4 headers: check date 2026-12-08 (module 4 verifier). Claude 2026-12-07, 2026-12-01, 2026-11-30. ChatGPT approx 2026-12-01. Copilot Add knowledge 2026-11-20. Gemini: notes the Workspace Updates post was checked 2026-11-27, and the Gems page says "Starting in November 2026". "Module 4 verifier rechecks" removed. Stretch check dates 2026-12-08 |
| F3 | Claude **Project coordinator** | Added to the Claude stretch: "Team or Enterprise plan: you see **Project coordinator** at **+ New Project**? Turn it off." Screen names table row added. The rebuild card is in module 1 (approved): change 9 |
| F4 | Copilot chat upload row date | Now "2026-11-18 (ms.date), checked 2026-11-27" |
| F5 | "misses paraphrases" is absolute | "can miss paraphrases" on 4.8 (slide, POINT, talk track), B12, the debrief data point and the Production readiness checklist |
| F6 | Age flag for the 2025 delay source | In question 8 and the 4.2 Sources line (21 months, backup only) |
| F7 | 4.4 Sources line lacks the N21 status | Added "N21 49.2% and 47.5% verified, primary PDF p. 35. Fieldwork Q4 2025, Dan decides (change 5)" |
| F8 | Module 1 Copilot "Skip to configure" label | Not a module 4 file. In change 9 for the coordinator |
| D1 | Gemini undated labels | No change. Module 1 D7 applies. Check date now 2026-12-08 |
| D2 | Connector lane naming | No change (option A, recommended by the verifier). B14 stays. The lane line "No dated vendor doc for a connector is in the course platform matrix yet" is still true of the matrix |
| D3 | Story source age | In question 8: cite only the 2026 sources |
| Card test items 1 to 5 | Copilot `.xlsx` in chat, Claude delete, **+ New Project**, Gemini **Replace file**, paraphrase | Items 1 and 4 were already in `card-test.md`. Added the Claude proof table (delete, **Project coordinator**, list of chats) and M4-o (paraphrase test, record only) |

## Other changes

- Job card step numbers moved: guard and restate are step 3, the pass rule is step 4, displacement step 6. Updated 4.5 talk track ("Step 4 is the pass rule"), the Claude card note ("step 4 of the card"), B3 and case note 6.
- `kit-m4-expected.md`: row 13 now 1,662, new mismatch row 9. Module 3's `kit-m4/job-card-roadmap.md` and `.txt` are now the old text. Module 3 must copy the revised files again. I did not edit module 3 files.
- Module 5 must copy the revised `kit-m5/job-card-roadmap.md` and `.txt`, `copilot-fallback-instructions-m4-v5.txt` and `README.md` (noted in `module.md` section 8).
- 40/60 split, slide minutes and the arc are unchanged: full day 26 + 39 = 65 (40/60), half day 24 + 36 = 60 (40/60).
