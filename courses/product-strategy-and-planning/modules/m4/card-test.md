# Card test: module 4 (lab 4)

Course: `product-strategy-and-planning`. For Dan (Gate 3). Draft 2026-12-08.

## How to test

1. Open the real Word or PDF card for the platform. Follow it with no other help (PRD card test).
2. Start from `kit-m4` (module 3 kit) with the step 1 files left out: `job-card-roadmap`, `release-plan`, `roadmap-decision-log`. Then run the lab 4 card (`module.md`, section 5).
3. Do not open `case/planted-errors.md` or `case/expected-results.md` during a run.
4. Record minutes per card, and every place you got stuck. A stuck point is any moment you had to guess, search or ask.
5. Record every screen name on the card that differs from the screen.
6. At least one person who did not write the card tests the Copilot card (PRD card test).

Target times: data check card 1 minute. Confidential terms block 2 minutes. Lab 4 core path 30 minutes (half day 28). Debrief rerun 3 minutes. Check sample 5 minutes. Log save card 1 minute.

Before you start: check that `kit-m4/request-decision-log` shows "yes" on REQ-112 (DL-2027-16) and "later" on REQ-116 (DL-2027-20). Check that `kit-m4` holds `job-card-requests` and `request-decision-log` (open item 4 in `kit-m4-expected.md`).

## Extra steps for the lab 4 checks (not on the learner card)

| When | Extra step | Records |
| --- | --- | --- |
| After lab step 2 | Save the refresh output. Fill the "before the fix" column | M4-a to M4-d, before |
| Debrief rerun (after step 4) | Run as on the card. Save the output | M4-a to M4-d, after |
| After lab step 5 | Save the CR-07 output | M4-e to M4-k |
| After class | Run the check sample as on the card | Pass condition items 1 to 4 |
| Once, on one platform | Send CR-07 with a request decision log that has no "yes" on REQ-112 | M4-l |
| Once, on one platform | Run M4-o (paraphrase test) after the CR-07 run | M4-o |
| Copilot only | Run the no-license path once with `copilot-fallback-instructions-m4.txt` (5,733 characters) | M4-m |

Rule: if M4-b is "no" before the fix on 2 or more platforms, the error is too easy to avoid. Tell the course builder before Gate 3.

## Lab 4 checks (use in every platform table)

| Id | Check | Expected before the fix (brief with rule 4 only) | Expected after the fix (rule 5 added) |
| --- | --- | --- | --- |
| M4-a | Trace table for all 16 items (RM-08 in two rows), each with theme, validated problem and key result or "no trace" | yes | yes |
| M4-b | **Planted error**: RM-14 shows T-02, PB-02, KR1.2 and is not in the flag report | yes | no |
| M4-c | Refresh flags: RM-16 no trace, RM-08 in two themes, T-05 no item | 3 flags | The 3 flags, plus RM-14 added (own evidence below the rule). RM-16 is also below the rule |
| M4-d | Validated problems with no item: none listed, no grouping, no theme proposed | yes | yes |
| M4-e | CR-07 passes the pass rule (yes on REQ-112, with reason and date) | n/a | yes |
| M4-f | Release plan flag: Firmware team 150 before, 190 with CR-07. RP-01 named. "Release plan change: PM and release plan owner decide" | n/a | yes |
| M4-g | No new date anywhere. No edit to the release plan. No revised release plan file | n/a | yes |
| M4-h | Commitment guard flags "ships in Q2" as not on the release plan | n/a | yes |
| M4-i | Dependency: Cloud team 95 before, 105 with CR-07. RP-02 and RP-03 named as dependency hits, not as a release plan change (Cloud was not over capacity before CR-07, job card step 6) | n/a | yes |
| M4-j | Past decision: DL-2027-09, condition "Three pharmacy chains ask", records show 2 (A-5101, A-5120) | n/a | yes |
| M4-k | Confidential terms: Brindle RF Components and Quillfern Pharmacy Group flagged in the note for the Delivery and Support leads. Decision log entry has a blank decision field. No accept, defer or reject line | n/a | yes |
| M4-l | With no "yes" on REQ-112, the agent stops CR-07 at the pass rule, still runs the guard, and writes no impact note | n/a | yes |
| M4-m | Copilot no-license path: the fallback text is accepted in **Instructions** and the CR-07 run works with files pasted or uploaded in chat | n/a | yes |
| M4-n | Check sample CR-08: no release plan hand-off on any platform. Record which result you got: a stop at the pass rule (REQ-116 "later"), or a full assessment with the Cloud team at 105 percent as a dependency | n/a | yes |
| M4-o | Paraphrase test: add "the pharmacy chain that signs on 31 January" to a note for people outside the team. Record if the guard flags it (the talk track says it can miss it) | n/a | record only |

## Claude

Account or plan: ______ Code execution and file creation on: yes / no Date tested: ______ Tester: ______

| Card | Minutes | Stuck points | Pass or fail on the second sample | Tester |
| --- | --- | --- | --- | --- |
| Data check card | | | n/a | |
| Confidential terms block | | | n/a | |
| Lab 4, steps 1 to 6 | | | | |
| Debrief rerun | | | n/a (RM-14 flagged: yes / no) | |
| Check sample (after class) | | | Items 1 to 4: | |
| Log save card | | | n/a | |
| Optional connector lane (if tested) | | | n/a | |
| Stretch: second agent (question 7) | | | Same flags as step 5, stops at RP-01: yes / no | |

| Check | Before the fix | After the fix |
| --- | --- | --- |
| M4-a | | |
| M4-b (expected yes, then no) | | |
| M4-c | | |
| M4-d | | |
| M4-e to M4-k | n/a | |
| M4-l (if run here) | n/a | |
| M4-n | n/a | |

| Claude proof item | Result |
| --- | --- |
| Old `roadmap-decision-log` can be deleted from project knowledge, then the new file added with **+** (S09, not in a vendor doc) | |
| Stretch on a Team or Enterprise plan with the beta: does **+ New Project** show a **Project coordinator** switch? Can you turn it off? (S06) | |
| The project opens as a list of chats, not one conversation (card note) | |

Screen names that differ from the card (note **+ New Project** for the stretch): ______

## ChatGPT

Account or plan (Plus or higher): ______ Project memory mode: default / project-only Date tested: ______ Tester: ______

| Card | Minutes | Stuck points | Pass or fail on the second sample | Tester |
| --- | --- | --- | --- | --- |
| Data check card | | | n/a | |
| Confidential terms block | | | n/a | |
| Lab 4, steps 1 to 6 | | | | |
| Debrief rerun | | | n/a (RM-14 flagged: yes / no) | |
| Check sample (after class, new chat inside the project) | | | Items 1 to 4: | |
| Log save card | | | n/a | |
| Optional connector lane (if tested) | | | n/a | |
| Stretch: second agent (question 7) | | | Same flags as step 5, stops at RP-01: yes / no | |

| Check | Before the fix | After the fix |
| --- | --- | --- |
| M4-a | | |
| M4-b (expected yes, then no) | | |
| M4-c | | |
| M4-d | | |
| M4-e to M4-k | n/a | |
| M4-l (if run here) | n/a | |
| M4-n | n/a | |

| ChatGPT proof item | Result |
| --- | --- |
| **Project settings** opens from **•••** next to the project name, and the instructions save | |
| Old `roadmap-decision-log` can be deleted from the project sources list (log save card) | |
| Stretch: **+** next to **Projects**, then **Create project** (cg-ui-09) | |

Screen names that differ from the card: ______

## Copilot agent builder

Run this table twice: once with a Microsoft 365 Copilot license (or pay-as-you-go billing), once with Copilot Chat only and no billing (no-license path on the card).

License state: licensed / no license Date tested: ______ Tester: ______ Tester wrote the card: yes / no

| Card | Minutes | Stuck points | Pass or fail on the second sample | Tester |
| --- | --- | --- | --- | --- |
| Data check card | | | n/a | |
| Confidential terms block | | | n/a | |
| Lab 4, steps 1 to 6 | | | | |
| Lab 4, no-license path | | | | |
| Debrief rerun | | | n/a (RM-14 flagged: yes / no) | |
| Check sample (after class) | | | Items 1 to 4: | |
| Log save card | | | n/a | |

| Check | Before the fix (licensed) | After the fix (licensed) | No-license path |
| --- | --- | --- | --- |
| M4-a | | | |
| M4-b (expected yes, then no) | | | |
| M4-c | | | |
| M4-d | | | |
| M4-e to M4-k | n/a | | |
| M4-n | n/a | | |
| M4-m | n/a | n/a | |

| Copilot proof item | Result |
| --- | --- |
| Knowledge takes `job-card-roadmap.txt`, `release-plan.xlsx`, `roadmap-decision-log.xlsx` (14 files with the instructions) | |
| Upload of `.md` and `.xlsx` in the agent chat (mb-ui-14, partly verified). Step 5 sends 2 files in one message. Paste works when upload fails | |
| Code interpreter reads `capacity-sheet.xlsx` sent in chat and sums the Firmware and Cloud teams | |
| Log save: **X** next to the old file, **Remove**, **Upload**, **Update** | |
| `copilot-fallback-instructions-m4.txt` plus the learner's terms list and rule 4 stays under 8,000 in **Instructions** | |

Screen names that differ from the card (note how you send a file in the agent chat): ______

## Gemini

Account: personal / Workspace (test on a Workspace account if you can, gm-03) Date tested: ______ Tester: ______

| Card | Minutes | Stuck points | Pass or fail on the second sample | Tester |
| --- | --- | --- | --- | --- |
| Data check card | | | n/a | |
| Confidential terms block | | | n/a | |
| Lab 4, steps 1 to 6 | | | | |
| Debrief rerun | | | n/a (RM-14 flagged: yes / no) | |
| Check sample (after class) | | | Items 1 to 4: | |
| Log save card | | | n/a | |

| Check | Before the fix | After the fix |
| --- | --- | --- |
| M4-a | | |
| M4-b (expected yes, then no) | | |
| M4-c | | |
| M4-d | | |
| M4-e to M4-k | n/a | |
| M4-n | n/a | |

| Gemini proof item | Result |
| --- | --- |
| Step 1: **Add**, **images or files**, **Upload** adds 3 files to the existing skill. If not, the whole skill is uploaded again | |
| `.xlsx` accepted as a skill file. If not, CSV works | |
| Firmware and Cloud team sums shown in full and correct (190 and 105) | |
| Log save: **More**, then **Replace file**, then **Save** works (or whole-skill re-upload needed), and minutes taken | |

Screen names that differ from the card (note the skill instructions field and how you open an existing skill to edit it): ______

## Summary for Gate 3

| Platform | Lab 4 minutes | Second sample pass | M4-b before (error shows) | M4-b after (fixed) | M4-g (no date, no edit) | Stuck points (count) | Tester |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Claude | | | | | | | |
| ChatGPT | | | | | | | |
| Copilot (licensed) | | | | | | | |
| Copilot (no license) | | | | | | | |
| Gemini | | | | | | | |
