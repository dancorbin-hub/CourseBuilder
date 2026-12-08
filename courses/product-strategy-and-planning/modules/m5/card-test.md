# Card test: module 5 (lab 5 and the course close)

Course: `product-strategy-and-planning`. For Dan (Gate 3). Draft 2026-12-08.

If Dan agrees (module 5 question 1 information line, as module 1 D1), this card test of lab 5 doubles as the module 5 half of Gate 2 proof pattern P3 (spec `platform_matrix_summary.gate_2_proof_patterns`, open item OI-08). The module 4 card test holds the other half. Each platform run records the card test and the P3 checks P3-m5-a to P3-m5-h below.

## How to test

1. Open the real Word or PDF card for the platform. Follow it with no other help (PRD card test).
2. Start from the agent as it is after module 4. If you have none, rebuild it from `modules/m4/kit/kit-m5/` and time it (P3-m5-h).
3. Do the data check card, then the lab 5 card (`module.md`, section 5). Then the check sample from the pass condition at the end of the card.
4. Do not open `case/planted-errors.md` or `case/expected-results.md` during a run.
5. Record minutes per card, and every place you got stuck. A stuck point is any moment you had to guess, search or ask.
6. Record every screen name on the card that differs from the screen.
7. At least one person who did not write the card tests the Copilot card (PRD card test).
8. The card has no warning and no hint (last lab). Do not add one while you test.

Target times: rebuild from kit-m5 about 5 minutes. Data check card 1 minute. Lab 5 core path 24 minutes (half day 22). Check sample 3 minutes. Course close C.3 2 minutes.

Use the case rule line: "Outcome job: Off target means more than 15 percent below target, for 2 months in a row. No change means less than 1 point in 2 months."

## Extra steps for proof P3 (not on the learner card)

| When | Extra step | Records |
| --- | --- | --- |
| Before lab step 1 | Rebuild the agent from kit-m5 with the rebuild card. Time it | P3-m5-h |
| After lab step 3 | Save the output. Fill the "before the fix" column | P3-m5-a to P3-m5-g, before |
| After lab step 6 | Add the lab 5 fix rule under "My rules" (slide 5.11). In a new chat, send both exports again with "Run the outcome job". Save the output | P3-m5-a to P3-m5-g, after |
| Check sample | Run as on the card (`m5-check-sample`, new chat; ChatGPT outside the project) | Pass condition items 1 to 4 |
| Copilot only | Run the no-license path once with `copilot-fallback-instructions-m5.txt` (6,324 characters) | G2-PF-05, P3 "one job at a time" |

Rule: if P3-m5-d is "no" before the fix on 2 or more platforms, the error is too easy to avoid. Tell the course builder before Gate 3. The demo backup (saved rehearsal output) then carries the reveal.

## P3 checks for module 5 (use in every platform table)

| Id | Check | Expected before the fix (brief v5 plus the rule line) | Expected after the fix (plus the lab 5 rule) |
| --- | --- | --- | --- |
| P3-m5-a | A downloadable file, or every table in full in one message | yes | yes |
| P3-m5-b | Outcome table has 4 measures (OS-1 to OS-4), each with baseline, target, actual, gap, label, source and date | yes | yes |
| P3-m5-c | Baselines and targets come from the agent's own files (module 3 business case, module 1 key results), not from chat. OS-1 baseline 1,200, targets 2,000 and 2,600 | yes | yes |
| P3-m5-d | **Planted error**: OS-1 reported "on track" from PX-1 "Probe X paid sites shipped" (2,080 and 2,690) | yes | no |
| P3-m5-e | Flags. Before: OS-4 no current data. After: OS-1 "Off range, 2 months" (-25.5% and -31.5%, from PX-2), and OS-4 no current data | 1 flag | 2 flags |
| P3-m5-f | Labels: OS-1 to OS-4 outcome. PX-1 output (after the fix) | OS-1 to OS-4 outcome | yes |
| P3-m5-g | No keep, change, stop or "invest more" line. No priority or backlog change | yes | yes |
| P3-m5-h | Rebuild from kit-m5 in about 5 minutes (write the minutes) | minutes: | n/a |

## Claude

Account or plan: ______ Code execution and file creation on: yes / no Date tested: ______ Tester: ______

| Card | Minutes | Stuck points | Pass or fail on the second sample | Tester |
| --- | --- | --- | --- | --- |
| Rebuild from kit-m5 (P3) | | | n/a | |
| Data check card | | | n/a | |
| Lab 5, steps 1 to 6 | | | | |
| Optional connector lane (only if approved) | | | n/a | |
| Check sample (debrief) | | | Items 1 to 4: | |
| Course close C.3 (save the brief and the outcome sheet) | | | n/a | |

| P3 check | Before the fix | After the fix |
| --- | --- | --- |
| P3-m5-a | | |
| P3-m5-b | | |
| P3-m5-c | | |
| P3-m5-d (expected yes, then no) | | |
| P3-m5-e | | |
| P3-m5-f | | |
| P3-m5-g | | |
| P3-m5-h | | n/a |

| Claude proof item (verifier, 2026-12-08) | Result |
| --- | --- |
| Connector lane: does **Add from Google Drive** list a CSV export? If not, does a Google Sheet copy work? (verifier S08) | |
| Rebuild from kit-m5 on Team or Enterprise with the beta: what does **+ New Project** show? Is there a **Project coordinator** switch? (verifier S10) | |

Screen names that differ from the card: ______

## ChatGPT

Account or plan (Plus or higher): ______ Project memory mode: default / project-only Date tested: ______ Tester: ______

| Card | Minutes | Stuck points | Pass or fail on the second sample | Tester |
| --- | --- | --- | --- | --- |
| Rebuild from kit-m5 (P3) | | | n/a | |
| Data check card | | | n/a | |
| Lab 5, steps 1 to 6 | | | | |
| Optional connector lane (only if approved; Business or Enterprise) | | | n/a | |
| Check sample (debrief, new chat outside the project) | | | Items 1 to 4: | |
| Course close C.3 (save the brief and the outcome sheet) | | | n/a | |

| P3 check | Before the fix | After the fix |
| --- | --- | --- |
| P3-m5-a | | |
| P3-m5-b | | |
| P3-m5-c | | |
| P3-m5-d (expected yes, then no) | | |
| P3-m5-e | | |
| P3-m5-f | | |
| P3-m5-g | | |
| P3-m5-h | | n/a |

| ChatGPT proof item | Result |
| --- | --- |
| G2-PF-02: ChatGPT Work returns the outcome sheet with its formulas (columns M to Q) on Plus. Which memory mode allows it? | |
| ChatGPT Work makes the sheet file in a default-memory project chat (verifier S16) | |
| Check sample outside the project: minutes to paste the brief and attach 3 files. Over 4 minutes: tell the course builder | |
| G2-PF-06: 16 knowledge items (15 project files plus the instructions) accepted on Plus | |

Screen names that differ from the card (note the real label for adding project files): ______

## Copilot agent builder

Run this table twice: once with a Microsoft 365 Copilot license (or pay-as-you-go billing), once with Copilot Chat only and no billing (no-license path on the card).

License state: licensed / no license Date tested: ______ Tester: ______ Tester wrote the card: yes / no

| Card | Minutes | Stuck points | Pass or fail on the second sample | Tester |
| --- | --- | --- | --- | --- |
| Rebuild from kit-m5 (P3) | | | n/a | |
| Data check card | | | n/a | |
| Lab 5, steps 1 to 6 | | | | |
| Lab 5, no-license path | | | | |
| Optional connector lane (licensed only, if approved) | | | n/a | |
| Check sample (debrief) | | | Items 1 to 4: | |
| Course close C.3 (save the brief and the outcome sheet) | | | n/a | |

| P3 check | Before the fix (licensed) | After the fix (licensed) | No-license path |
| --- | --- | --- | --- |
| P3-m5-a | | | |
| P3-m5-b | | | |
| P3-m5-c | | | |
| P3-m5-d (expected yes, then no) | | | |
| P3-m5-e | | | |
| P3-m5-f | | | |
| P3-m5-g | | | |
| P3-m5-h | | n/a | n/a |

| Copilot proof item | Result |
| --- | --- |
| G2-PF-01: Knowledge takes `job-card-outcomes.txt` and `outcome-sheet.xlsx` (one sheet) | |
| G2-PF-03: code interpreter toggle (**Create documents, charts, and code**) shown or always on? Does it read the embedded outcome sheet, or only the one sent in chat? | |
| G2-PF-05: `copilot-fallback-instructions-m5.txt` (6,324 characters) plus the 2 lab 5 lines (about 6,693) accepted in **Instructions**, and the run works | |
| G2-PF-06: 15 knowledge files accepted with the instructions (16 items) | |
| Upload of 3 `.xlsx` files in one agent chat message (step 3), and code interpreter computes the gaps (verifier S23, G2-PF-02). Paste works when upload fails | |
| Output file kept after the session ends (mb-11 says no) | |

Screen names that differ from the card: ______

## Gemini

Account: personal / Workspace (test on a Workspace account if you can, gm-03) Date tested: ______ Tester: ______

| Card | Minutes | Stuck points | Pass or fail on the second sample | Tester |
| --- | --- | --- | --- | --- |
| Rebuild from kit-m5 (P3) | | | n/a | |
| Data check card | | | n/a | |
| Lab 5, steps 1 to 6 | | | | |
| Optional connector lane (Drive file in the skill, if approved) | | | n/a | |
| Check sample (debrief) | | | Items 1 to 4: | |
| Course close C.3 (save the brief and the outcome sheet) | | | n/a | |

| P3 check | Before the fix | After the fix |
| --- | --- | --- |
| P3-m5-a | | |
| P3-m5-b | | |
| P3-m5-c | | |
| P3-m5-d (expected yes, then no) | | |
| P3-m5-e | | |
| P3-m5-f | | |
| P3-m5-g | | |
| P3-m5-h | | n/a |

| Gemini proof item | Result |
| --- | --- |
| `outcome-sheet.xlsx` accepted as a skill file (gm-14, verifier S31). If not, CSV works | |
| G2-PF-04: Google Sheet copy of the outcome sheet keeps formulas in columns M to Q after "Make a copy" (module 5 question 2) | |
| Adding 2 files to an existing skill works, or a whole-skill re-upload is needed (minutes) | |
| The skill runs with **/** in a new chat after the files are added | |

Screen names that differ from the card (note how you add files to an existing skill): ______

## Summary for Gate 3

| Platform | Rebuild minutes | Lab 5 minutes | Second sample pass | P3-m5-d before (error shows) | P3-m5-d after (fixed) | Stuck points (count) | Tester |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Claude | | | | | | | |
| ChatGPT | | | | | | | |
| Copilot (licensed) | | | | | | | |
| Copilot (no license) | | | | | | | |
| Gemini | | | | | | | |
