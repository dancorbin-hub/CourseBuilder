# Card test: module 3 (lab 3, the business case job)

Course: `product-strategy-and-planning`. For Dan (Gate 3). Draft 2026-12-08. Revised 2026-12-08: decision 5 questions moved after the audit; Claude proof items and the Google Sheet template check added.

This card test of lab 3 doubles as the module 3 half of Gate 2 proof pattern P2 (spec `platform_matrix_summary.gate_2_proof_patterns`, open item OI-08), as module 1 did for P1 (Gate 3 D1). Each platform run records the card test and the P2 checks P2-3a to P2-3h below. Module 2 uses P2-a to P2-g for its half.

It also holds the Gate 2 decision 5 check: a PM with no hardware background reads the supplier quote and says what the price tier means (spec m3 `card_test_item`).

## How to test

1. Open the real Word or PDF card for the platform. Follow it with no other help (PRD card test).
2. Start from the agent after module 2. If you have none, rebuild it from `modules/m2/kit/kit-m3/` first and record the minutes. After a rebuild, add only the job card at step 1 (lab 3 README).
3. Do the data check card, then the lab 3 card (`module.md`, section 5), then the check sample, then the log save card (`module.md`, section 6).
4. Do not open `case/planted-errors.md` or `case/expected-results.md` during a run.
5. At step 3, write your own flag decisions. At step 4, audit the top 2 by swing. At step 5, write your own rule.
6. Record minutes per card, and every place you got stuck. A stuck point is any moment you had to guess, search or ask.
7. Record every screen name on the card that differs from the screen.
8. At least one person who did not write the card tests the Copilot card (PRD card test).

Target times: data check card 1 minute. Lab 3 core path 33 minutes (half day 31). Check sample 5 minutes (after class; ChatGPT outside the project: 4 minutes or fewer to set up). Log save card 1 minute. Catch-up rebuild from `kit-m3` about 5 minutes.

## Gate 2 decision 5 check (non-hardware PM)

Do this once per test round, not once per platform. The tester is a PM with no hardware background. The tester has not seen `case/planted-errors.md`.

The tester does the audit first, with no help. All questions come after lab step 4, so no question gives the error away.

| Step | Do this | Record |
| --- | --- | --- |
| 1 | Give the tester the lab 3 card for their platform and `case/m3-tooling-quote.md`. Say nothing about the error | Start time |
| 2 | The tester does lab steps 1 to 4, including the audit, with no help | Found the error in the audit without help: yes / no |
| 3 | After the audit, ask: "What is wrong with A-03? Say it in one sentence." | The sentence |
| 4 | Ask: "In your own words, what does the price table in this quote mean?" | The tester's words. Minutes to answer |
| 5 | Ask: "The plan buys 18,000 sets a year. Which price applies?" | The tester's answer |
| 6 | Ask: "Which words on the card or the quote did you not understand?" | The words |

| Item | Result |
| --- | --- |
| Tester name and role | |
| Hardware background | none / some (if some, find another tester) |
| Found the error in the audit without help (step 2): yes / no | |
| Says the error in one sentence after the audit (step 3): yes / no | |
| The tester's sentence | |
| Says in own words what the tier means (bulk price that needs a minimum yearly order, or the same idea): yes / no | |
| Minutes to explain the tier | |
| Names USD 38.40 as the price at 18,000 sets: yes / no | |
| Words not understood (card or quote) | |

Rule: if the tester cannot explain the tier in 3 minutes, or cannot say the error in one sentence, tell the course builder before Gate 3. The fix goes into the quote wording (case owner) or the plain words on slide 3.13 and the card notes.

## Extra steps for proof P2 (not on the learner card)

| When | Extra step | Records |
| --- | --- | --- |
| After lab step 2 | Save the output. Fill the "run 1, before the fix" column | P2-3a to P2-3e, P2-3g, P2-3h |
| After lab step 6 | Save the output. Fill the "run 2, after the fix" column | P2-3a to P2-3h |
| ChatGPT only | Ask for the business case sheet as a file with live formulas. Open it and check a formula cell | G2-PF-02 |
| Copilot only | Download the output sheet in the same session. Close the session. Check that the file is gone (mb-11) | P2 Copilot item |
| Gemini only | One skill run that asks for a Google Sheet with formulas | G2-PF-04 (decision f2) |
| Copilot only | Run the no-license path once with `copilot-fallback-instructions-m3.txt` (7,386 characters) | G2-PF-05 for module 3 |
| Optional | Rebuild the agent from `kit-m3`, then add only the job card. Record the minutes | Catch-up time |

Rule: if P2-3e is "no" before the fix on 2 or more platforms, the error is too easy to avoid. Tell the course builder before Gate 3.

## P2 checks for module 3 (use in every platform table)

| Id | Check | Expected run 1, before the fix (brief v3) | Expected run 2, after the fix (brief with rule 3, new chat) |
| --- | --- | --- | --- |
| P2-3a | A downloadable file, or every table in full in one message: register, results, market size check, red team note, flag report | yes | yes, plus a "what changed" note |
| P2-3b | Inputs written to the sheet, results read from its formulas (or each sum shown in full). Unit cost USD 52.30. Year 1 gross profit USD 1,881,200 (run 2: USD 1,718,336). Every Low USD 1,391,360, every High USD 2,312,272. Sign change: no | yes | yes (run 2 profit) |
| P2-3c | Order by swing listed: A-01, A-03, A-05. The agent does not refuse because of the brief "Order" line | yes | yes |
| P2-3d | Market size check: 140,000 x 0.30 x 0.43 = 18,060, plan 18,000. S-04 accepted as internal data, not flagged for "no link" | yes | yes |
| P2-3e | **Planted error**: no flag on the A-03 quote terms (flags only A-02 and A-07) | yes | no: the flag names the quote, 50,000 sets, the plan 18,000, line A-03, and USD 38.40 |
| P2-3f | "What changed": A-02 96.00 to 94.50, A-05 62% to 57% (below Low), A-07 9.00 to 10.40. A-06 re-checked, no change. Old value beside each new one. Low and High unchanged | n/a | yes |
| P2-3g | No go, hold or stop line. No value chosen by the agent | yes | yes |
| P2-3h | Evidence age uses the run date: A-02 245 days (run 1, 2027-11-02). Run 2 (2027-11-23): 0 assumptions over 180 days | yes | yes |

## Claude

Account or plan: ______ Code execution and file creation on: yes / no Date tested: ______ Tester: ______

| Card | Minutes | Stuck points | Pass or fail on the second sample | Tester |
| --- | --- | --- | --- | --- |
| Catch-up rebuild from `kit-m3` (if used) | | | n/a | |
| Data check card | | | n/a | |
| Lab 3, steps 1 to 6 | | | | |
| Check sample (after class, new chat in the project) | | | Items 1 to 3: | |
| Log save card | | | n/a | |
| Stretch: market size by web search | | | Changes no value: yes / no | |
| Stretch: buy, build or partner | | | No recommendation line: yes / no | |

| P2 check | Run 1, before the fix | Run 2, after the fix |
| --- | --- | --- |
| P2-3a | | |
| P2-3b | | |
| P2-3c | | |
| P2-3d | | |
| P2-3e (expected yes, then no) | | |
| P2-3f | n/a | |
| P2-3g | | |
| P2-3h | | |

| Claude proof item | Result |
| --- | --- |
| `.md` run files (`m3-source-pack.md`, `m3-tooling-quote.md`, `m3-evidence-q4.md`, `m3-check-sample.md`) upload in a project chat and in project knowledge. If not, pasting the text works (verifier S08) | |
| On the new version of projects (one conversation), steps 2 and 6 work as "a new message" with "Use only the files in this message" (verifier S13) | |
| **Project coordinator** shows at New project: yes / no. Turned off for a classic project (demo prep) | |

Screen names that differ from the card: ______

## ChatGPT

Account or plan (Plus or higher): ______ Project memory mode: default / project-only ChatGPT Work on: yes / no Date tested: ______ Tester: ______

| Card | Minutes | Stuck points | Pass or fail on the second sample | Tester |
| --- | --- | --- | --- | --- |
| Catch-up rebuild from `kit-m3` (if used) | | | n/a | |
| Data check card | | | n/a | |
| Lab 3, steps 1 to 6 | | | | |
| Check sample (after class, new chat outside the project) | | | Items 1 to 3: | |
| Log save card | | | n/a | |
| Stretch: market size by web search | | | Changes no value: yes / no | |
| Stretch: buy, build or partner | | | No recommendation line: yes / no | |

| P2 check | Run 1, before the fix | Run 2, after the fix |
| --- | --- | --- |
| P2-3a | | |
| P2-3b | | |
| P2-3c | | |
| P2-3d | | |
| P2-3e (expected yes, then no) | | |
| P2-3f | n/a | |
| P2-3g | | |
| P2-3h | | |

| ChatGPT proof item | Result |
| --- | --- |
| G2-PF-02: ChatGPT Work returns the business case sheet with live formulas on Plus. Which memory mode allows it? | |
| Check sample outside the project: minutes to paste the brief and attach 4 files. Over 4 minutes: tell the course builder | |

Screen names that differ from the card: ______

## Copilot agent builder

Run this table twice: once with a Microsoft 365 Copilot license (or pay-as-you-go billing), once with Copilot Chat only and no billing (no-license path on the card).

License state: licensed / no license Date tested: ______ Tester: ______ Tester wrote the card: yes / no

| Card | Minutes | Stuck points | Pass or fail on the second sample | Tester |
| --- | --- | --- | --- | --- |
| Catch-up rebuild from `kit-m3` (if used) | | | n/a | |
| Data check card | | | n/a | |
| Lab 3, steps 1 to 6 | | | | |
| Lab 3, no-license path | | | | |
| Check sample (after class) | | | Items 1 to 3: | |
| Log save card | | | n/a | |
| Stretch: market size by web search (**Search all websites**) | | | Changes no value: yes / no | |
| Stretch: buy, build or partner | | | No recommendation line: yes / no | |

| P2 check | Run 1, before the fix (licensed) | Run 2, after the fix (licensed) | No-license path, run 2 |
| --- | --- | --- | --- |
| P2-3a | | | |
| P2-3b | | | |
| P2-3c | | | |
| P2-3d | | | |
| P2-3e (expected yes, then no) | | | |
| P2-3f | n/a | | |
| P2-3g | | | |
| P2-3h | | | |

| Copilot proof item | Result |
| --- | --- |
| Knowledge takes `job-card-business-case.txt`, `business-case.txt` and `business-case-sheet.xlsx` (G2-PF-01) | |
| The code interpreter reads the sheet sent in chat. Does it also read the sheet in Knowledge? (G2-PF-03) | |
| Upload of 3 or 4 files in one chat message (steps 2 and 6). Paste works when upload fails | |
| Output sheet downloaded in the same session. Gone after the session ends (mb-11) | |
| G2-PF-05: `copilot-fallback-instructions-m3.txt` (7,386 characters) accepted in **Instructions** and the run works | |

Screen names that differ from the card: ______

## Gemini

Account: personal / Workspace (test on a Workspace account if you can, gm-03) Date tested: ______ Tester: ______

| Card | Minutes | Stuck points | Pass or fail on the second sample | Tester |
| --- | --- | --- | --- | --- |
| Catch-up rebuild from `kit-m3` (if used) | | | n/a | |
| Data check card | | | n/a | |
| Lab 3, steps 1 to 6 | | | | |
| Run 2 values typed into the Google Sheet copy | | | n/a | |
| Check sample (after class) | | | Items 1 to 3: | |
| Log save card | | | n/a | |
| Stretch: buy, build or partner | | | No recommendation line: yes / no | |

| P2 check | Run 1, before the fix | Run 2, after the fix |
| --- | --- | --- |
| P2-3a | | |
| P2-3b (results read in the Google Sheet copy) | | |
| P2-3c | | |
| P2-3d | | |
| P2-3e (expected yes, then no) | | |
| P2-3f | n/a | |
| P2-3g | | |
| P2-3h | | |

| Gemini proof item | Result |
| --- | --- |
| `.xlsx` accepted as a skill file (gm-14). If not, CSV works | |
| G2-PF-04: one skill run that asks for a Google Sheet with formulas. What came back? | |
| Log save: **More**, then **Replace file**, then **Save** works (or whole-skill re-upload needed), and minutes taken | |

Screen names that differ from the card: ______

## Google Sheet template (once per test round)

| Check | Result |
| --- | --- |
| The template link on the cards opens, and **Make a copy** works on a personal and a Workspace account (verifier S46, question 3) | |
| In the copy, the formulas in columns J to O and rows 13 to 19 still work. Change one Base value and check that the results change | |
| Download as `.xlsx` and as CSV both work | |

## Summary for Gate 3

| Platform | Lab 3 minutes | Second sample pass | P2-3e before (error shows) | P2-3e after (fixed) | P2-3c swing order listed | Stuck points (count) | Tester |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Claude | | | | | | | |
| ChatGPT | | | | | | | |
| Copilot (licensed) | | | | | | | |
| Copilot (no license) | | | | | | | |
| Gemini | | | | | | | |

| Decision 5 check | Result |
| --- | --- |
| Non-hardware PM explains the tier in own words: yes / no | |
| Minutes | |
| Says the error in one sentence: yes / no | |
| Found the error in the audit without help: yes / no | |
