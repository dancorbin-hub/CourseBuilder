# Consistency report: module 2

Course `product-strategy-and-planning`. Reviewer: consistency reviewer, 2026-12-08. Read: `module.md`, `card-test.md`, `kit/`, `spec.yaml` (m2, `course_agent`, `planted_error_fade`, `agenda`, `voice`), `case/` (lab 2 files), `shared/registry/registry.yaml`, `m1/kit/kit-m2/`, `m3/kit-m3-expected.md`, `m3/kit/`.

| # | Check | Result | Line that fails |
| --- | --- | --- | --- |
| 1 | Spec match | Concern | Job card hand-off rules has 6 rules. Spec m2 `handoff_rules` has 4 (module Q3 is still open). Stretch (Q6) and `check_sample.when` (Q7) also differ from the spec until Dan decides. Title, objectives, rung, minutes, arc, goal, PM decision, card steps, error, hint, evidence and kit match |
| 2 | Case match | Pass | All ids, quotes, dates and counts searched in `case/`. All match `expected-results.md` and `planted-errors.md` (REQ-108 to REQ-122, PB-01 to PB-14, DL-2026-06 to DL-2027-11, RM-09/12/13, 14 problems, 10 validated, counts 2/3/1/4/2/3) |
| 3 | Planted error | Pass, 1 note | The error is in `m2-requests-batch-1.csv`. Hint on 2.10. The success check does not name it. 2.12 reveals it and names the audit. Note: job card step 4 ("Put batch requests that ask for the same thing on one card") causes the merge, so the error does not come only from the data (B3, Q9) |
| 4 | Demo to lab | Concern (minor) | Same platform, job card, files and prompts. Demo decision line (2.6, demo step 7) uses a different format than the cards' decisions table (`Condition:` prefix, longer reason) |
| 5 | Cards | Pass, 1 note | 6 identical core steps on 4 cards. Header, save note, check date, data safety, sample data, pass condition, no-tool stretch are all there. Gemini notes: "Paste the new rows into your Google Sheet copy of the log, or keep the table for the log save card." is 21 words |
| 6 | Kit | Concern | `kit-m3/README.md` lists `job-card-business-case.md` as "Added by the module 3 builder". The file is not in `kit-m3/`. Budgets are OK: job card 1,495, brief v3 2,690, strategy `.txt` 2,770, fallbacks 7,124 and 7,346. `.txt` copies are present. The job card leaves out the matching rule, as it should |
| 7 | Timing | Pass | 60 = 7 + 9 + 8 + 28 + 8. 75 = 8 + 11 + 11 + 35 + 10. Split is 40/60. Lab 28/35 and check sample 3 match the notes, the time guide, the LD spec and the agenda (10:50 for 60 minutes, 11:00 for 75 minutes) |
| 8 | Notes | Pass | 16 slides, each with `POINT:` then `Talk Track:`. No `[AI USE CASE TT]`. Activity notes start "The goal of this activity is". The story slot on 2.8 is optional and is not told as the instructor's own |
| 9 | Registry | Pass | E1 is used only in module 2 (m1 and m5 leave it out). No overlap with PDW-AI, PRW-AI or CAW-AI slides |
| 10 | Words | Concern | No em or en dashes. "escalations" appears only in the quoted N21 survey wording, which is allowed. The agent writes "validated" in expected output: job card step 3 "(id, evidence order, validated)", hand-off rule "The linked problem is not validated", the 2.6 card mock and demo step 5 "PB-01, evidence order 2, validated", and the flag column in `kit-m3/lab-2-request-decisions.md` |
| 11 | Carry forward | Concern | Start state: `m1/kit/kit-m2/` has no `job-card-requests` (its README says "Added by the module 2 builder"). End state: `kit-m3` has no `job-card-business-case`, so it holds 10 files, not the 11 that spec `catch_up_kits.kit-m3` requires. Everything else matches `m3/kit-m3-expected.md`: brief v3 = v2 + rule 2, log = case + DL-2027-12 to 20, and DL-2027-16 is yes on REQ-112. kit-m3 files are byte-identical to kit-m4 |

## Must fix

1. Copy `m3/kit/lab-3/job-card-business-case.md` and `.txt` (1,500) into `m2/kit/kit-m3/`. In the `kit-m3` README and in `module.md` section 8, change "Added by the module 3 builder" to "1,500". This is m3 reconcile item M1 and spec `kit-m3` (11 files).
2. Add `job-card-requests.md` and `.txt` to `m1/kit/kit-m2/` and update that README cell to "1,495". This is module "Changes to approved files" row 1. It needs Dan's yes because module 1 is approved.
3. Make the hand-off rules agree. Either the spec m2 `handoff_rules` gets "not validated" and "repeats ... a past decision" (Q3 A), or the job card goes back to the 4 spec rules.
4. Agent output uses "validated" in 4 places (check 10). Have the agent report the PM's own column instead, for example "PM rule met: no". Then update the 2.6 mock, demo step 5, the job card (`.md`, `.txt`, both fallback texts) and the handout. Note: `expected-results.md` (locked) names the flag "problem not validated". Dan decides whether that instructor label stays.

## Consider

- Job card step 1 ("One card per request") conflicts with step 4 (merge on one card). Make the wording agree when Dan answers Q9.
- `kit-m3/README.md`: "Module 3 adds its own Copilot fallback text (brief v3 and the business case job card)". Add "and the business case" (m3 item M7).
- `lab-2-request-decisions.md` says the log rows "hold the same words", but the reasons for DL-2027-12 and DL-2027-16 differ from the handout table. Align them.
- REQ-111 is from I-Support, but DL-2027-07 is from I-Install. The matching rule ("match on ... the user") can split this "true duplicate". Then P2-e after the fix fails, and the 2.12 line "same problem, same user" no longer holds. Watch for it in the card test.
- Use the cards' decisions table format for the demo decision line.
- In the ChatGPT check sample, the learner attaches 4 files: no strategy file and no roadmap. Cards will say "none found" for strategy. This is not part of the pass condition, but a learner may read it as a failure. Add a note on the card.
- Split the 21-word Gemini note sentence.
- The record sheet audit columns (user, segment, problem) point near the error at hint level (B7). Dan should confirm this is acceptable.
