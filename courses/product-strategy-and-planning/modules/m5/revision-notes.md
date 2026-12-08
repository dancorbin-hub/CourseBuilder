# Revision notes: module 5 (revise once)

Module builder, 2026-12-08. Inputs: `consistency-report.md` and `verifier-report.md` (both 2026-12-08). Start state: the final `modules/m4/kit/kit-m5/` (modules 2 to 4 revised).

Only files under `modules/m5/` changed. No change to `spec.yaml`, `case/`, `modules/m1/`, the ledger or the platform matrix. Those items are questions for Dan (module.md questions 12 to 14) or rows in "Changes to approved files" (rows 5 to 8).

Character counts: Python `len`, 2026-12-08. Byte copies: checked with `cmp`.

## Consistency report: must fix

| # | Finding | What I changed |
| --- | --- | --- |
| 1 | Brief v6 built on an old brief v5 ("Order" line, rule 2) | Rebuilt `kit/kit-final/brief-v6.md` and `.txt` from the final `kit-m5/brief-v5.md`. Only 2 lines differ from v5 (title, line 3), plus rules 6 and 7 at the end. New count 4,186 (the report predicted 4,187; the file is 4,186) |
| 2 | Both Copilot fallback texts carry the stale lines | Rebuilt `kit/lab-5/copilot-fallback-instructions-m5.txt` (header, final brief v5, current `job-card-outcomes`, business case excerpt): 6,324. Rebuilt `kit/kit-final/copilot-fallback-instructions-m5-v6.txt` on brief v6: 6,800. Business case excerpt checked word for word against `kit-m5/business-case.md`. Counts updated in module.md (B13, question 6, section 8 table and sum line), `kit-m5-expected.md` section 4, both READMEs and `card-test.md` (2 lines). "Plus lab 5 lines" is now about 6,693 |
| 3 | kit-final `job-card-business-case` stale | Recopied from kit-m5 byte for byte (1,500). Also recopied `job-card-requests` (1,499), `job-card-roadmap` (1,662), `job-card-portfolio-pack` (1,365), `business-case`, `strategy-okrs-kpis` (`.md` and `.txt`) and the 7 carried sheets (`.xlsx` and `.csv`). All now match kit-m5 (`cmp`) |
| 4 | False status claims; brief v5 count 3,733 | Header line 5, start state row, question 1, question 7, cross-module info line and `kit-m5-expected.md` section 5 now say what was rebuilt and when. Brief v5 is 3,732 everywhere. `kit-m5-expected.md` section 5 is rewritten to the true state, with a table of what module 5 built on the final kit-m5 |
| 5 | Audit hint in the no-hint lab (record sheet) | `kit/lab-5/lab-5-record-sheet.md` section 4: columns are now "Measure, Metric id the agent used, What I checked (file and line), What I found, Value, source and date, My finding". Removed "What the business case or key result says it is" and "What that metric's definition counts (from the export)". The intro line now repeats the card step 5 text only. B6 rewritten. Question 8 notes that step 5 is now the only pointer |

## Consistency report: consider

| # | Finding | What I changed |
| --- | --- | --- |
| 1 | Slide 5.9 minute 14 cue names both files the error needs | Cue is now "Start your audit now. Do not trust the table; check it against the files." |
| 2 | kit-final README: "paste that module's fallback text" | README now says the job 1 to 4 fallback texts are in the earlier module kits, gives the job 4 example, and says to copy the later "My rules" lines from brief v6 first |
| 3 | kit-final has no job 4 run files | README now says where they are (`kit-m5`) and that they are not knowledge files |
| 4 | Spec planted error metric name differs from the case | Not changed (spec). Row 7 in "Changes to approved files" |
| 5 | Pass condition on slide 5.8 is a pointer only | Not changed. Added an information line for Dan in module.md section 1 |

## Verifier report: must fix

| # | Finding | What I changed |
| --- | --- | --- |
| M1 | Slide 5.2 "few teams compare results ..." has no source; talk "In many companies, nobody does." | Slide line 1 is now a question: "After approval, who compares results with the business case baseline?" POINT rewritten without a frequency. Talk: the learners answer first, then "If your answer is 'nobody', that is the gap this module closes." Added "on how often this happens" to the no-study line. Summary bottleneck row reworded and flags the spec text. I did not use the "Pragmatic instructor team view" frame: nothing in the repo shows the team holds that view, so it would not be honest without Dan. It is option B in question 12. Spec change: row 6 |
| M2 | Kit does not match what the module says | Same fix as consistency must fix 1 to 4 |

## Verifier report: should fix

| # | Finding | What I changed |
| --- | --- | --- |
| F1 | Card header doc dates moved | All 4 card headers now say "(verifier, 2026-12-08)". Claude projects 2026-12-07, files 2026-12-01, Google Workspace connectors 2026-12-06, plus the connectors page (CL-F, 2026-12-07). ChatGPT projects approx 2026-12-01, connected apps approx 2026-12-07. Copilot "Add knowledge sources" 2026-11-20. Screen names table heading updated |
| F2 | "Portfolio software vendors ... surveys" | Now "A portfolio software vendor describes the same pattern in its own survey ... its figure on a slide". Slide 5.2 sources line says one vendor study |
| F3 | Claude lane: "Pick your two exports from an approved Drive folder" | Now "Search for each export by name, or paste its Drive link." "an Owner" is now "an Owner or Primary Owner". CSV check added to `card-test.md` (Claude proof item) |
| F4 | Gemini lane: "next month's run reads the new export" | Now "Drive files update live. Put next month's numbers in the same Drive file, and the skill reads them. If you share the skill, share the Drive files too." |
| F5 | Claude rebuild path: Project coordinator switch | Not changed (the rebuild card is in approved `modules/m1/`). Question 14, change row 8. Card test item added |
| F6 | Brief v5 3,733 vs 3,732 | 3,732 everywhere |
| F7 | "Claude **Save instructions** field" in the close LD spec | Now "Claude project instructions". Slide 5.11 and the card header use **Save instructions** as a button ("Select", "saves"), so they stay. C.3 talk does not name the field |
| F8 | Copilot lane: license wording, no control name | Now: enter the folder link, or select **Attach cloud files**. "SharePoint needs a Copilot license or billing. For OneDrive, check with IT." Added "New files can take several minutes to show." **Attach cloud files** added to the screen names table |

## Verifier: Dan decides, card test items

| # | Item | What I did |
| --- | --- | --- |
| D1 | Gemini labels from an undated page | Information line in section 1. Kept under module 1 D7 |
| D2 | Connector lanes named per platform | Question 3 updated with the verifier result. New question 13 (one naming rule for labs 3 to 5) |
| Section 7 | 5 card test items | Added to `card-test.md`: Claude CSV in Drive and Project coordinator (new Claude proof table), ChatGPT Work in a default-memory project chat, Copilot code interpreter gaps (in the existing upload row), Gemini `outcome-sheet.xlsx` as a skill file |
| Section 8 | Proposed matrix rows | Change row 5 now lists the verifier rows (cl-cn-12, cl-cn-13, cg-cn-16, mb-10 update, gm-05 update) |

## Coordinator items in the task

| Item | Result |
| --- | --- |
| Claude card: no "Library" label | Checked. No "Library" label is in module 5 (module.md, cards, kits, card test). No change |
| Connector naming rule for labs 3 to 5 | Question 13, recommendation A |
| Slide 5.1 transition "why this check gets skipped" | Changed to "what happens when no one runs this check", to match the softer 5.2 |

## Final counts (2026-12-08)

| File | Characters |
| --- | --- |
| `m4/kit/kit-m5/brief-v5.md` | 3,732 |
| `kit/kit-final/brief-v6.md` (+ `.txt`) | 4,186 |
| `kit/lab-5/copilot-fallback-instructions-m5.txt` | 6,324 (455 + 3,731 + 1,494 + 627 + 17) |
| `kit/kit-final/copilot-fallback-instructions-m5-v6.txt` | 6,800 (477 + 4,185 + 1,494 + 627 + 17) |
| `job-card-outcomes` | 1,495 |
| `job-card-portfolio-pack` / `job-card-requests` / `job-card-business-case` / `job-card-roadmap` | 1,365 / 1,499 / 1,500 / 1,662 |
| `business-case.txt` / `strategy-okrs-kpis.txt` | 2,795 / 2,770 |

Not changed: the 40/60 split (full day 22 / 33, half day 20 / 30), slide minutes and card steps. No edit changed a minute or a step.
