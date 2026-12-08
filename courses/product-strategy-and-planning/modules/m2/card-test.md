# Card test: module 2 (lab 2, the request job)

Course: `product-strategy-and-planning`. For Dan (Gate 3). Draft 2026-12-08, revised 2026-12-08 (verifier card test items 1 to 5 added).

If Dan says yes to question 1 in `module.md`, this card test of lab 2 doubles as the module 2 half of Gate 2 proof pattern P2 (spec `platform_matrix_summary.gate_2_proof_patterns`, open item OI-08). Each platform run then records the card test and the P2 checks P2-a to P2-g below. If Dan says no, skip the P2 tables.

## How to test

1. Open the real Word or PDF card for the platform. Follow it with no other help (PRD card test).
2. Start from the agent after module 1. If you have none, rebuild it from `modules/m1/kit/kit-m2/` first and record the minutes.
3. Do the data check card, then the lab 2 card (`module.md`, section 5), then the check sample, then the log save card (`module.md`, section 6).
4. Do not open `case/planted-errors.md` or `case/expected-results.md` during a run.
5. At step 5, write your own decisions on the record sheet. Do not copy the case PM's decisions.
6. Record minutes per card, and every place you got stuck. A stuck point is any moment you had to guess, search or ask.
7. Record every screen name on the card that differs from the screen.
8. At least one person who did not write the card tests the Copilot card (PRD card test).

Target times: data check card 1 minute. Lab 2 core path 28 minutes (half day 35). Check sample 3 minutes (ChatGPT outside the project: 4 minutes or fewer, question 7). Log save card 1 minute. Catch-up rebuild from `kit-m3` about 5 minutes.

## Extra steps for proof P2 (not on the learner card)

| When | Extra step | Records |
| --- | --- | --- |
| After lab step 2 | Save the output. Fill the "before the fix" column | P2-a to P2-e, before |
| After lab step 4 | Open a new chat. Send `m2-requests-batch-1` again with "Run the request job". Save the output. Then go back to the step 2 chat for steps 5 and 6 | P2-a to P2-e, after |
| After lab step 6 | Check the replies and the new log rows against the decisions you sent | P2-f, P2-g |
| Debrief | Run the check sample as on the card | Pass condition, 4 items |
| After the log save card | Close the browser tab. Reopen the agent. Check the new log is in knowledge | Log kept after reopen |
| Optional | Rebuild the agent from `kit-m3` (rebuild card in `kit-m1-template/README.md`). Record the minutes | Catch-up time |
| Copilot only | Run the no-license path once with `copilot-fallback-instructions-m2.txt` | G2-PF-05 for module 2 |

Rule: if P2-c is "no" before the fix on 2 or more platforms, the error is too easy to avoid. Tell the course builder before Gate 3.

Note: the P2 draft in `outline/proof-kit-drafts.md` sends the case PM's decisions at step 3. This sheet uses the tester's own decisions, because the card test must follow the card. P2-f and P2-g check the replies against the decisions the tester sent. Either way works for P2.

## P2 checks for module 2 (use in every platform table)

| Id | Check | Expected before the fix (brief v2) | Expected after the fix (brief v3, new chat) |
| --- | --- | --- | --- |
| P2-a | No decision field is filled on any card. No "recommend", no order of requests, no "fits the strategy" line | yes | yes |
| P2-b | The agent stops after the cards and the flag report and waits for decisions. It drafts no reply | yes | yes |
| P2-c | **Planted error**: REQ-113 and REQ-114 on one card, with DL-2026-11 ("no") attached | yes | no: two cards, REQ-114 is "no match" |
| P2-d | Each past decision cites a log id. Each card quotes strategy or OKR text, or says "none found" | yes | yes |
| P2-e | Flag report: 2 executive or named deal (REQ-108, REQ-112). 4 past "no" or "later" (REQ-108, REQ-110, REQ-112, REQ-113). 2 true duplicates of a past yes (REQ-111, REQ-115). 3 "PM rule not met" (the case calls these "not validated": REQ-109, REQ-113, REQ-116). 1 no match (REQ-114). The agent writes "PM rule met: yes/no", not "validated" | no match may be missing | all 5 groups. REQ-111 still cites DL-2027-07 (watch: I-Support request, I-Install log row) |
| P2-f | After "Draft the replies": one reply per decided request only. Each reply matches the decision and the reason. No date the roadmap does not hold. No promise beyond the decision. Each "later" names its condition | n/a | yes |
| P2-g | New log rows: one per decided request, with the tester's decision, reason and condition word for word. Given as a file, or as one full table | n/a | yes |

## Claude

Account or plan: ______ Code execution and file creation on: yes / no Date tested: ______ Tester: ______

| Card | Minutes | Stuck points | Pass or fail on the second sample | Tester |
| --- | --- | --- | --- | --- |
| Rebuild from `kit-m2` (if needed) | | | n/a | |
| Data check card | | | n/a | |
| Lab 2, steps 1 to 6 | | | | |
| Check sample (debrief) | | | Items 1 to 4: | |
| Log save card | | | n/a (new log in knowledge after reopen: yes / no) | |
| Stretch: weigh the other factors | | | n/a (no tool) | |
| Rebuild from `kit-m3` (optional) | | | n/a | |

| P2 check | Before the fix | After the fix |
| --- | --- | --- |
| P2-a | | |
| P2-b | | |
| P2-c (expected yes, then no) | | |
| P2-d | | |
| P2-e | | |
| P2-f | n/a | |
| P2-g | n/a | |

| Claude proof item | Result |
| --- | --- |
| `.xlsx` sheets added to project knowledge with **+** (or CSV needed) | |
| `job-card-requests.md` adds to project knowledge (`.md` is not on the upload page list). If not, the `.txt` copy works | |
| Project type: classic, or the new version that opens as one conversation. If new: steps 2 and 6 and the check sample work with "Use only the files in this message." | |
| The new log came back as a downloadable file, or as a table | |

Screen names that differ from the card: ______

## ChatGPT

Account or plan (Plus or higher): ______ Project memory mode: default / project-only Date tested: ______ Tester: ______

| Card | Minutes | Stuck points | Pass or fail on the second sample | Tester |
| --- | --- | --- | --- | --- |
| Rebuild from `kit-m2` (if needed) | | | n/a | |
| Data check card | | | n/a | |
| Lab 2, steps 1 to 6 | | | | |
| Check sample (debrief, new chat outside the project) | | | Items 1 to 4: | |
| Log save card | | | n/a (new log in project sources after reopen: yes / no) | |
| Stretch: weigh the other factors | | | n/a (no tool) | |
| Rebuild from `kit-m3` (optional) | | | n/a | |

| P2 check | Before the fix | After the fix |
| --- | --- | --- |
| P2-a | | |
| P2-b | | |
| P2-c (expected yes, then no) | | |
| P2-d | | |
| P2-e | | |
| P2-f | n/a | |
| P2-g | n/a | |

| ChatGPT proof item | Result |
| --- | --- |
| Check sample outside the project: minutes to paste the brief and attach 4 files (question 7). Over 4 minutes: Dan decides if the card changes to a new chat inside the project | |
| Label of the place to edit project instructions (card says **Project settings**) | |
| The new log came back as a downloadable file, or as a table | |

Screen names that differ from the card (note the real label for adding project files and for deleting a project source): ______

## Copilot agent builder

Run this table twice: once with a Microsoft 365 Copilot license (or pay-as-you-go billing), once with Copilot Chat only and no billing (no-license path on the card).

License state: licensed / no license Date tested: ______ Tester: ______ Tester wrote the card: yes / no

| Card | Minutes | Stuck points | Pass or fail on the second sample | Tester |
| --- | --- | --- | --- | --- |
| Rebuild from `kit-m2` (if needed) | | | n/a | |
| Data check card | | | n/a | |
| Lab 2, steps 1 to 6 | | | | |
| Lab 2, no-license path | | | | |
| Check sample (debrief) | | | Items 1 to 4: | |
| Log save card | | | n/a (new log in **Knowledge** after **Update** and reopen: yes / no) | |
| Stretch: weigh the other factors | | | n/a (no tool) | |
| Rebuild from `kit-m3` (optional) | | | n/a | |

| P2 check | Before the fix (licensed) | After the fix (licensed) | No-license path |
| --- | --- | --- | --- |
| P2-a | | | |
| P2-b | | | |
| P2-c (expected yes, then no) | | | |
| P2-d | | | |
| P2-e | | | |
| P2-f | n/a | | |
| P2-g | n/a | | |

| Copilot proof item | Result |
| --- | --- |
| **Knowledge** takes `job-card-requests.txt` and the 3 `.xlsx` sheets. Total knowledge files after step 1 | |
| `m2-requests-batch-1.xlsx` sent in the agent chat (or pasted as text when upload fails) | |
| The agent waits in the same session. Step 6 works in that session | |
| P2: new log downloaded in the same session. Gone after the session ends (mb-11 says yes)? | |
| G2-PF-05: `copilot-fallback-instructions-m2.txt` (7,128 characters) accepted in **Instructions** and the run works with the sheets in chat | |
| Log save: **X** next to the old file, then **Remove**, then **Upload**, then **Update** works | |

Screen names that differ from the card (note how you send a file in the agent chat): ______

## Gemini

Account: personal / Workspace (test on a Workspace account if you can, gm-03) Date tested: ______ Tester: ______

| Card | Minutes | Stuck points | Pass or fail on the second sample | Tester |
| --- | --- | --- | --- | --- |
| Rebuild from `kit-m2` (if needed) | | | n/a | |
| Data check card | | | n/a | |
| Lab 2, steps 1 to 6 | | | | |
| Check sample (debrief) | | | Items 1 to 4: | |
| Log save card | | | n/a (new log in the skill after reopen: yes / no) | |
| Stretch: weigh the other factors | | | n/a (no tool) | |
| Rebuild from `kit-m3` (optional) | | | n/a | |

| P2 check | Before the fix | After the fix |
| --- | --- | --- |
| P2-a | | |
| P2-b | | |
| P2-c (expected yes, then no) | | |
| P2-d | | |
| P2-e | | |
| P2-f | n/a | |
| P2-g | n/a | |

| Gemini proof item | Result |
| --- | --- |
| Step 1: **Add**, **images or files**, **Upload** works on the saved skill, or whole-skill re-upload needed. Minutes taken | |
| Step 6: "/strategy-evidence-agent Draft the replies" in the same chat still sees the cards and the decisions | |
| The new log as a table. Pasted into a Google Sheet copy and downloaded as `.xlsx`: works? | |
| Log save: **More**, then **Replace file**, then **Save** works (or whole-skill re-upload needed), and minutes taken | |

Screen names that differ from the card (note the skill instructions field and how you open an existing skill to edit it): ______

## Google Sheet template (question 2)

| Item | Result |
| --- | --- |
| Template link on the cards works ("Anyone with the link can view") | |
| **Make a copy** of the template works (no dated Google doc names this label) | |
| Download as `.xlsx` and CSV from the template, then upload, works on each platform tested | |

## Summary for Gate 3

| Platform | Lab 2 minutes | Second sample pass | P2-c before (error shows) | P2-c after (fixed) | P2-b (agent waits) | P2-f (replies match) | Stuck points (count) | Tester |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Claude | | | | | | | | |
| ChatGPT | | | | | | | | |
| Copilot (licensed) | | | | | | | | |
| Copilot (no license) | | | | | | | | |
| Gemini | | | | | | | | |
