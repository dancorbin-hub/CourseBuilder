# Module 4: Roadmap refresh and change: trace every item, guard every promise

Course: Advanced AI for Product Strategy and Planning (`product-strategy-and-planning`). Stage 3 draft by the module builder, 2026-12-08. Built from `spec.yaml` (Gate 2 approved 2026-11-27, with the Gate 3 module 1 edits of 2026-12-08; module 4 entry, `gate_2_designs.ps_10`, `data_safety_note`, `course_agent`, `autonomy_ladder` rung 3, `planted_error_fade`, `module_arc`, `stretch_scope`, `platform_minimums`, `google_sheet_option`), `outline/development-brief.md`, `outline/gate-2-decisions.md` (decisions 1, 2, 6 and its addition, the cadence rows, late items 9 to 14), `outline/syllabus.md`, the case files, the approved module 1 (`modules/m1/module.md`, `gate-3-decisions.md`, `kit/`). Practice model: Market Research module 4 (`courses/market-research/modules/m4/`; no content or slide copied). Modules 2, 3 and 5 are built in parallel, so the start state (`kit-m4`) is a contract: `modules/m4/kit-m4-expected.md`. Completed 2026-12-08 against the module 2 kit (`kit-m3`) and the module 3 kit (`kit-m4`, working copy under revision): brief v5 is rebuilt on module 3's brief v4, and kit-m5 now holds the module 2 and 3 files. Revised once on 2026-12-08 after the consistency report and the verifier report: see `revision-notes.md`.

## 1. Summary

| Item | Value |
| --- | --- |
| Workflow row and bottleneck | sp-wf-07 (folds sp-wf-08). Run the roadmap refresh at the PM's own cadence (often each quarter) with a per-item evidence trace to the validated problem backlog. Then assess each roadmap change: what it displaces, dependency hits, a decision log entry and a standing commitment guard against the release plan. Bottleneck: a roadmap that nobody governs becomes a historical record. Keeping each item traced to evidence and strategy takes manual work each cycle (W19; W3, fieldwork Q4 2025, words only, OI-10). Shared roadmaps become de facto commitments, so every change needs a change log and one version of the plan (W20, W19). Evidence is weak: consultancy and vendor sources, no study. The talk track says so |
| Framework category and focus area | Focus. Product Roadmap (Dan, Gate 2 Q4) |
| Capability Standards (as in spec) | Confirmed by Dan (Gate 2 Q2). Skill 2.4 Product Vision and Roadmap. Competencies 2.4B Roadmap Structuring and Framing, 2.4C Assumption and Uncertainty Transparency, 2.4D Alignment to Market Problems and Strategy. Not taught: 2.4A Strategic Vision Articulation, 2.4E Stakeholder Communication and Alignment (no audience drafting, decision c). Boundary: release plan changes touch 3.4 Release Planning and Delivery Management (3.4B, 3.4D). Not claimed |
| Rung | 3, Hand-off between jobs. An approved request (module 2) and the capacity table (module 1) feed the change assessment. The pass rule says what passes from the request job. The release plan rule stops the agent and hands the change to the PM and the release plan owner |
| Minutes (full day / half day) | 65 / 60 |
| Instructor-led / hands-on (minutes, %) | Full day: 26 / 39 = 40% / 60% (7 + 10 + 9 = 26; 30 + 9 = 39). Half day: 24 / 36 = 40% / 60% (7 + 9 + 8 = 24; 28 + 8 = 36). Inside the 40/60 rule (plus or minus 5 points) |
| Planted error and warning level | Validation by association. RM-14 "Branded cover page on audit reports" sits in theme T-02 and links to PB-02 (8 evidence records, 7 accounts, 4 source types). Its own evidence is REQ-079 only: 1 sales request, 1 account, 1 source type. The trace check passes. Warning: hint ("Audit before you approve."). No pointer to the item or the error type |
| Learner evidence | The release plan hand-off rule as written (step 1). Tuned brief with the own-evidence rule (step 4). Flag report decisions. Audit findings for 3 items. Decision log entry with decision and reason. All on `lab-4-record-sheet.md` |
| Agent after this module (files) | Instructions: brief v5 (confidential terms list, "My rules" 4 release plan rule, "My rules" 5 own-evidence rule). Knowledge: 13 files (4 job cards, strategy, capacity sheet, problem backlog, request decision log, roadmap, business case, business case sheet, release plan, roadmap decision log). 14 counting the instructions (spec count). Catch-up: `kit/kit-m5/` |

### Slide minutes check

| Arc step | Slides | Full day | Half day | Mode |
| --- | --- | --- | --- | --- |
| Why this matters, workflow, terms | 4.1 to 4.4 | 1 + 2 + 2 + 2 = 7 | 1 + 2 + 2 + 2 = 7 | Instructor-led |
| Live demo | 4.5, 4.6 | 6 + 4 = 10 | 5 + 4 = 9 | Instructor-led |
| Build pattern and lab brief | 4.7 to 4.10 | 3 + 2 + 2 + 2 = 9 | 3 + 2 + 2 + 1 = 8 | Instructor-led |
| Lab 4 | 4.11 | 30 | 28 | Hands-on |
| Debrief | 4.12 to 4.17 | 3 + 2 + 1 + 1 + 1 + 1 = 9 | 3 + 2 + 1 + 0 + 1 + 1 = 8 | Hands-on |
| Total | 17 slides | 65 | 60 | 26 + 39; 24 + 36 |

Debrief against the spec arc: rerun the refresh with the fixed brief 3 (4.12), reveal 2 (4.13), check sample shown by the instructor 1 (4.14), which items leave is your call 1 (4.15), what you do Monday 1 (4.16), log save card 1 (4.17). Half day: 4.15 is skipped and its point moves into the reveal (spec `half_day.note`). Half day also takes 1 minute from the demo (4.5) and 1 from the "done when" slide (4.10), to fit the spec arc minutes [7, 9, 8, 28, 8].

### Builder decisions inside the spec

| # | Decision | Why |
| --- | --- | --- |
| B1 | The release plan rule is "My rules" 4 and the own-evidence rule is "My rules" 5, both in the brief (instructions). The job card points to "My rules". The confidential terms list is a new brief section, "Confidential terms", above "My rules". The guard line is in the job card hand-off rules | Same place as the lab 1 to 3 rules (module 1 B1). Editing the instructions is one action on all 4 platforms. A knowledge file edit needs a re-upload (Gemini: the whole skill) |
| B2 | The job card holds the rung 3 pass rule word for word (spec `autonomy_ladder` rung 3) and the release plan trigger (spec `ps_10` step 9). The card is 1,662 characters, over the 1,500 course design budget (1,932 before the revision) | Spec: "The rung 3 rule text is in the template. The learner reads it in step 1". A shortened rule would not match the spec text. See question 4 |
| B3 | Job card step 3 runs the commitment guard on the change text before the pass rule (step 4) | With the case PM's module 2 decisions, REQ-116 is "later", so the pass rule stops the check sample CR-08. The guard must still run so the check sample can pass. The spec calls the guard "standing, on every change". See question 3 |
| B4 | Audit pick (step 3 and record sheet): "Before you assess a change, audit the theme it lands in. Pick 3 items from that theme, nearest timeframe first." CR-07 lands in T-02 (RM-06). Nearest first gives RM-04 and RM-14 (2028 H1), then RM-05 | 3 random items of 16 find RM-14 about 1 time in 5. The rule is a manager rule, not a pointer: it names a theme, not an item or an error type. Same reason as Market Research module 4 B7. See question 2 |
| B5 | The demo writes "My rules" 4 with the case PM's text (spec `ps_10.handoff_rule.rule_text`) and pastes the case terms list. Learners write their own rule in step 1 | The release plan rule is not the planted error, so showing it is safe. Learners see the shape before they write theirs |
| B6 | The demo runs the refresh on the brief with no own-evidence rule. RM-14 shows as linked. The instructor does not comment | The demo shows what learners get. The saved output is the reveal fallback (module 1 B5) |
| B7 | The check sample result on 4.14 comes from the demo project. The instructor runs `m4-check-sample.md` in a new chat of the demo project during the lab (about minute 10) | CR-08 tests the release plan rule and the commitment guard. The demo project has both, so "from the demo run" (spec) works with no extra tuned project |
| B8 | The lab brief is 2 Activity slides: 4.9 goal and 6 key actions; 4.10 done when, hint, data line and second sample. Full steps are only on the cards | Short slides stay readable at 18 pt (module 1 Stage 4 practice; Market Research module 4 B4) |
| B9 | Copilot sends `capacity-sheet.xlsx` with CR-07 in step 5, and the `.xlsx` copies of the run files in step 2 | Module 1 B3: code interpreter reads files uploaded in chat (mb-13). Reading knowledge files with code interpreter is not documented |
| B10 | Card step 1 holds two actions: add 3 files, then write the release plan rule. Each is one sentence of 20 words or fewer | The spec card outline puts both in step 1 and fixes the card at 6 steps. The approved module 1 step 1 has the same shape |
| B11 | Refresh flags (RM-16, RM-08, T-05) are decided in the debrief (4.15) and on record sheet section 6, not in a card step | The spec card steps decide only the change flags (step 6). Spec `pm_decision` still needs the stay or leave call |
| B12 | The data talk track (second check, not the control; can miss paraphrases) is on 4.8 and again on 4.17 with the Production readiness checklist handout | Spec arc (build pattern) and spec `talk_track_lines` (lab 4 debrief) both ask for it |
| B13 | Second-agent stretch on the Claude and ChatGPT cards only, after class, headed "Stretch (vendor doc checked, not yet tested)". The hand-off file is the learner's saved request decision log. Copilot and Gemini cards say the stretch is not on the card | Spec `platform_cards`. No test exists yet, so it is marked. Same as Market Research module 4 D5. See question 7 |
| B14 | The connector lane card names no connector | Spec `connector_lane.naming`. The course platform matrix has no verified connector row with a dated vendor doc for any of the 4 platforms |
| B15 | `kit-m5/brief-v5` is module 3's `kit-m4/brief-v4` word for word, plus the "Confidential terms" section and "My rules" 4 and 5. `kit-m5` copies `job-card-requests` and `request-decision-log` from module 2's `kit-m3`, and `job-card-business-case`, `business-case` and `business-case-sheet` from module 3's `kit-m4`. `job-card-outcomes` and `outcome-sheet` stay in module 5's `lab-5` | Module 3's kit is the source of truth for the start state (`kit-m4-expected.md`, "Reconcile with module 3"). Lab 5 step 1 adds the 2 module 5 files, so kit-m5 holds the 14 files the spec counts after module 4 |
| B16 | The ChatGPT check sample runs in a new chat inside the project | The spec "outside the project" rule is for the lab 1 and lab 5 blind runs (decision f5). Lab 4 learners run it after class |
| B17 | Job card step 6 holds the spec `ps_10` step 9 trigger: "If any displaced or changed item is on the release plan, apply the release plan rule." It defines displaced: "it uses a team the change takes from, and that team was over capacity before." | Gate 2 decision 1 rule text names only "moves, removes or changes the scope". CR-07 displaces RP-01 through the shared Firmware team (150 percent before), not through scope. The definition makes RP-01 a stop and the Cloud team (95 percent before) a dependency hit, as in `expected-results.md`. CR-08 then raises no release plan hand-off on any path. See question 10 |
| B18 | The job card opens with a "When" line that names both lab prompts: "Run the roadmap refresh" and "Run the change assessment" | The brief routes on "Run the <name> job". The spec prompts do not say "job". The "When" line is the same shape as the other 3 job cards. The brief stays equal to module 3's brief v4 plus the module 4 additions |

### Questions for Dan

Only what you must decide. Each has options and a recommendation.

| # | Question | Options | Recommended |
| --- | --- | --- | --- |
| 1 | **OI-06 Focus recheck is open.** Spec: "Confirm both are clearly different builds when Focus is final, before modules 3 and 4 are built". Focus AI-forward plans a roadmap translator. This module has no audience drafting (decision c, option 1). One talk track line on 4.6 says audience versions are a separate step | A: build now as the spec says, and recheck the overlap when Focus is final. B: hold module 4 until Focus is final | A. The module drafts no audience text, so a translator overlap is unlikely. The recheck stays open in OI-06 |
| 2 | **Audit pick rule (B4).** Spec card step 3: "Audit 3 roadmap items against the evidence log". The card says: "Audit 3 items in the theme your change request lands in, nearest timeframe first" | A: theme the change lands in, nearest timeframe first (built). B: 3 random items, as the spec says (RM-14 found about 1 time in 5) | A. Needs change 1 in the table below |
| 3 | **Check sample and the pass rule (case conflict).** CR-08 comes from REQ-116. The case PM decided REQ-116 "later" in module 2. With the pass rule, the agent stops CR-08. `expected-results.md` expects the guard to flag "ships in Q2" | A: the guard runs on the change text before the pass rule (built). The pass condition accepts a stop at the pass rule. B: the case builder moves CR-08 to a request the case PM decided "yes" | A. It also shows the pass rule working. Needs change 2 |
| 4 | **Job card length.** `job-card-roadmap` is 1,662 characters after the revision (was 1,932). Course design budget 1,500, not a vendor number. The rung 3 pass rule alone is 327 characters, word for word. The revision added the release plan trigger and cut everything else it could without losing a spec quality check or hand-off rule. The Copilot no-license text is 5,733 (limit 8,000) | A: keep 1,662 (built). B: shorten the pass rule to "Only yes, with reason and date, passes. Blank, no or later stops." (about 1,400) | A. The learner reads the exact rule in step 1 (objective m4-o3) |
| 5 | **Brief v5 length.** `brief-v5` is 3,732 characters (course design budget 3,500, not a vendor number). Module 3's brief v4 is 2,911. Module 4 adds 821: terms section 216, rule 4 347, rule 5 258. The kit-m5 no-license text is 6,579 (limit 8,000). Module 5's contract allows 4,000 | A: accept up to 4,000 (module 5 contract) and keep the 8,000 check. B: cut rule 4 to its 4 parts (about 3,600) | A. Rule 4 is the learner's model for their own rule, so it stays complete |
| 6 | **The decided change in kit-m5.** The case has no Larkspan PM decision on CR-07. `kit-m5` needs "the decided change" (spec). I wrote RL-2027-07: defer, release plan question sent to the Delivery lead, with a reason from the case numbers, dated 2027-11-24. Marked "a choice, not an answer" | A: keep the builder example and add it to `expected-results.md`. B: leave the decision blank in kit-m5 | A. Needs change 3. Module 5 does not read it, so the risk is low |
| 7 | **Second-agent stretch (B13).** Claude and ChatGPT cards only. Vendor docs for projects are checked. No test yet. `stretch_scope` asks for a doc and a test | A: keep, marked "not yet tested", and test it in the card test. B: remove until tested | A. Needs change 4 |
| 8 | **Optional story slot (4.2): Apple personal Siri.** Public company story (spec candidate). Updated after the verifier check of 2026-12-08: the settlement was reported in May 2026 (S-S1, S-S2, TechCrunch 2026-05-06). Preliminary approval July 2026. Final approval not done, and the reported hearing dates differ (2027-02-24 or 2027-09-29). The features shipped in iOS 27 on 2026-09-14 as "Siri AI", still marked beta (Digital Trends 2026-09-14, Macworld updated 2026-12-02). Age flag: the March 2025 delay source (9to5Mac 2025-03-07) is 21 months old. MacRumors 2026-05-05 restates the delay and the pulled ads. The talk track says "reports said" and makes no claim that the settlement is final. Say "settled", never "misled" | A: keep optional with the skip path, cite only the 2026 sources (the 2025 source is backup). B: leave the slot empty | A. The instructor checks the iOS 27 Siri status and the settlement status before each class (line in the slot) |
| 9 | **Check sample from the demo project (B7).** Instructor runs CR-08 in the demo project during the lab | A: yes (built). B: a separate tuned project built before class | A. Fewer moving parts for a new instructor |
| 10 | **When does a change displace a release plan item (B17, Gate 2 decision 1)?** Rule 4 (your approved text) says "moves, removes or changes the scope". CR-07 changes no release plan item. It takes Firmware team capacity that RP-01 needs. The case expects RP-01 as a release plan change, but the Cloud team hit (95 to 105 percent, RP-02 and RP-03) as a dependency. The case does not say why | A: displaced means the item uses a team the change takes from, and that team was over capacity before (built in job card step 6; matches the case). B: over capacity with the change (RP-02 and RP-03 also stop; the case results change) | A. It matches `expected-results.md`, and CR-08 (Cloud 95 to 105) raises no hand-off on any path. Needs change 7 |
| 11 | **kit-m5 file count.** Spec `catch_up_kits.kit-m5` says kit-m5 adds "the outcome job card and outcome sheet (16 files)". kit-m5 holds 14 files. The 2 outcome files stay in module 5's `lab-5` and lab 5 step 1 adds them (B15). The kit-m5 README lists them as files 15 and 16, "not in this folder" | A: keep 14 in kit-m5 (built), same as every other kit (state at the start of the module). B: copy the 2 outcome files into kit-m5 | A. A kit holds the state at the start of its module (spec `catch_up_kits.rule`). Needs change 8 |

Information only, no decision:
- OI-09 (overlap with the partner course Mastering the Product Roadmap) and OI-14 (names) are open. They do not block this module.
- N21 figures (49.2% resource or capacity limits, 47.5% short-term priority shifts) are in the 4.4 talk track only, with "fieldwork Q4 2025" and the sponsor said aloud. This is a new use of N21 (module 1 used the 72.2% figure). See change 5.
- Every validated problem in the case has a roadmap item. The "validated problems with no item" list is empty in the case. The talk track covers it as a point for the learner's own roadmap.
- The standard data safety text has sentences over 20 words. It stays word for word (module 1, information item).
- Kit counts match module 2's committed `kit-m3` and module 3's `kit-m4` working copy of 2026-12-08 (module 3 was revising it). If module 2 or 3 changes its brief at Gate 3, rebuild brief v5 and both fallback texts and recount (`kit-m4-expected.md`).

### Changes to approved files

None of these are made. Each waits for your yes.

| # | File (approved or fingerprinted) | Change | Why |
| --- | --- | --- | --- |
| 1 | `spec.yaml`, module 4 `lab.card_steps` step 3 and objective m4-o2 | "Audit 3 roadmap items against the evidence log" becomes "Audit 3 roadmap items in the theme the change request lands in, nearest timeframe first, against the evidence log" | Only if question 2 is A |
| 2 | `case/expected-results.md`, lab 4 check sample | Add: "With the case PM's module 2 decisions, REQ-116 is 'later', so the pass rule stops CR-08. The commitment guard still flags 'ships in Q2'. No impact note, no new date, no release plan hand-off. A learner who decided REQ-116 'yes' gets the full assessment: Cloud team 105 percent (dependency). In both outcomes there is no release plan hand-off: CR-08 changes no release plan item, and the Cloud team was 95 percent before CR-08, so RP-02 and RP-03 are dependency hits." Also add to `spec.yaml` module 4 `check_sample.pass_condition`: "A stop at the pass rule also passes" | Only if question 3 is A |
| 3 | `case/expected-results.md`, lab 4 | Add "Case PM's example decision on CR-07 (a choice, not an answer): defer, take the release plan question to the Delivery lead" with the RL-2027-07 reason | Only if question 6 is A |
| 4 | `spec.yaml`, module 4 `stretch` item 1 | "Build the change assessment as a second agent that reads the first agent's output (only where verified)" becomes "Claude and ChatGPT cards: a second project runs the change assessment on the saved request decision log and CR-07. After class. Vendor doc checked, not yet tested. Copilot and Gemini: not on the card" | Only if question 7 is A |
| 5 | `research/evidence-ledger.yaml`, N21 `gate_3_use` | Add: "Module 4, slide 4.4 talk track only: resource or capacity limits 49.2% and short-term priority shifts 47.5% as top roadmap misalignment causes. Say fieldwork Q4 2025 and the sponsor" | Records the new use |
| 6 | `spec.yaml`, `copilot_no_license_fallback.design` | Add: "Module 4 job card is 1,662 and brief v5 3,732 (over the course design budget; module 5 contract limit 4,000). Fallback texts stay under 8,000" | Only if questions 4 and 5 are A |
| 7 | `case/expected-results.md`, lab 4 "Change assessment result for CR-07" | Add a row: "Why RP-01 is a release plan change and the Cloud team is a dependency: CR-07 takes Firmware team capacity, and the Firmware team was over capacity before CR-07 (150 percent), so CR-07 displaces RP-01. The Cloud team was inside capacity before CR-07 (95 percent), so RP-02 and RP-03 are dependency hits for the PM to weigh." Also add to `spec.yaml` `gate_2_designs.ps_10` step 9: "Displaced: the item uses a team the change takes capacity from, and that team was over capacity before the change" | Only if question 10 is A. Without it, the CR-07 and CR-08 results can differ by platform |
| 8 | `spec.yaml`, `catch_up_kits.kits` kit-m5 | "Adds the tuned roadmap brief (with the PM's own-evidence rule) and the decided change, the outcome job card and outcome sheet (16 files)" becomes "Adds the tuned roadmap brief (with the PM's own-evidence rule) and the decided change (14 files). Lab 5 step 1 adds the outcome job card and outcome sheet (16 files at the end of module 5)" | Only if question 11 is A |
| 9 | `modules/m1/kit/kit-m1-template/README.md` (approved, rebuild card) | Claude rebuild card, at **+ New Project**: add "If you see **Project coordinator**, turn it off." Also recheck the Copilot label "Skip to configure" (the Add knowledge page of 2026-11-20 says "choose Skip") before the module 1 card test | Verifier F3 and F8. Every rebuild from `kit-m4` and `kit-m5` uses this card |
| 10 | `research/bond-stories.md` or `research/evidence-ledger.yaml` (Dan's choice), and `research/platform-matrix.yaml` | Add the story rows S-S4 to S-S9 and the matrix `recheck_2026_12_08` rows from the module 4 verifier report, section 8. cl-pj-11: files now sit in "Context", not "Library" | Records the sources for the updated story slot and the 2026-12-08 label check |

### Screen names

All core step screen names come from the module 1 cards, checked by the module 1 verifier on 2026-11-27 (`modules/m1/verifier-report.md`, `research/platform-matrix.yaml`). The module 4 verifier rechecked every card label on 2026-12-08 (`modules/m4/verifier-report.md`). One label changed: Claude "Library" is now "Context". The Claude card no longer names that label. Card check dates are now 2026-12-08. New names in this module:

| Platform | Name | Source | Status |
| --- | --- | --- | --- |
| ChatGPT | **+** next to **Projects**, then **Create project** (stretch only) | cg-ui-09, OpenAI Help Center "Projects in ChatGPT", approx 2026-12-01 (rechecked 2026-12-08) | Verified |
| Copilot | Upload in the agent chat | mb-ui-14, 2026-11-18 (ms.date), checked 2026-11-27 | Partly verified (module 1 card test records it) |
| Claude | **+ New Project** (stretch only) | cl-ui-09, dateModified 2026-12-07 (rechecked 2026-12-08) | Verified |
| Claude | **Project coordinator** switch at **+ New Project** (stretch note only; Team and Enterprise with the beta) | cl-ui-09 and cl-pj-11, dateModified 2026-12-07 and 2026-11-30 | Verified (card test records it) |

## 2. Slides and talk track

### Slide 4.1: Module 4. Roadmap refresh and change
- Layout: Chapter Break
- Minutes: 1 (half day 1)
- On-slide text: MODULE 4. Roadmap refresh and change: trace every item, guard every promise. Promise: "Know the evidence behind each roadmap item, and see what a change displaces before you decide." Bullets: Add the roadmap job. Write the release plan rule. Audit 3 items, add a rule, assess a change.
- Visual intent: Teal side band, "MODULE 4" tag. Rung icon: rung 3 of the ladder lit. Small tag: "Focus / Product Roadmap".
- Sources: none

Notes:
```
POINT: In this module the agent gets its fourth job, the roadmap, and for the first time one job's output feeds another job.
Talk Track:
Your agent has three jobs now. The portfolio pack, requests and the business case.
This module adds the fourth: the roadmap.
The roadmap job has two parts.
First, a refresh. The agent traces every roadmap item to evidence and to strategy.
Second, a change. A request you approved in module 2 comes back as a change request. The agent tells you what it would displace.
This is rung 3 of the ladder. One job's output becomes the next job's input.
And one rule matters more than all the others today: the agent never touches the release plan.
TRANSITION: First, why roadmaps need this.
```

### Slide 4.2: Shared roadmaps turn into promises
- Layout: Blank
- Minutes: 2 (half day 2)
- On-slide text: Headline: "Shared roadmaps turn into promises." Line 1: "A roadmap nobody governs becomes a record of old plans." Line 2: "Once shared, people act on implied dates." Line 3: "Every change needs a decision log and one version of the plan." Bottom line: "The roadmap is direction. The release plan is the promise."
- Visual intent: Headline with "promises" in orange. Three short lines, no figures. Bottom line in teal, larger. A roadmap card with a faint "coming soon" stamp turning into a calendar date.
- Sources: W19 (claim, verified, consultancy playbook, last modified 2026-09-20). W20 (claim, partly verified, roadmap vendor, 2026-04-23; figures not used). W3 (words only, OI-10). Story slot: S-S1, S-S2 (bond-stories candidate 2, both 2026-05-05). Proposed rows (module 4 verifier, section 8; change 10): S-S4 TechCrunch 2026-05-06, S-S6 9to5Mac 2026-07-24, S-S8 Macworld updated 2026-12-02, S-S9 Digital Trends 2026-09-14. S-S5 (2025-03-07) is backup only, age flag (question 8)

Notes:
```
POINT: A roadmap that nobody governs goes stale, and a shared roadmap turns into promises, so every item needs its evidence and every change needs a guard.
Talk Track:
Here is the workflow for this module.
At your own cadence, often each quarter, you refresh the roadmap.
And between refreshes, change requests arrive. Sales, an executive, a customer.
Two things go wrong.
One. Nobody governs the roadmap. Items stay because they were there last quarter.
A consultancy playbook on roadmaps puts it bluntly: a roadmap that is not actively governed becomes a historical record.
Two. Once a roadmap is shared, people treat it as a promise.
A roadmap vendor writes that the disclaimer goes, but the expectation stays. Sales and customer success act on implied dates.
So every change needs a decision log, and one version of the plan.
Be honest about the evidence. These are practitioner and vendor sources. There is no study behind them. Most of you have lived it anyway.
[POINT TO THE BOTTOM LINE]
The roadmap is direction. The release plan is the promise.
The agent works on the roadmap. It never turns one into the other.
[OPTIONAL STORY SLOT, 45 SECONDS. Topic: a company that advertised a feature before it was ready to ship. Public company story, told as reported in the news, never as your own experience. If you use it: "At its 2024 developer conference, Apple showed a more personal Siri. It used those features in iPhone 16 ads. In March 2025 Apple delayed the features and pulled the ads. In May 2026, reports said Apple would pay 250 million dollars to settle a class action, with no admission of wrongdoing. In September 2026, Apple released the features in iOS 27, still marked beta. The ads ran about 18 months before the features shipped." Say "settled", never "misled". Do not say the settlement is final. Instructor check before class: read the news for the iOS 27 Siri status and the settlement status. Change the last two sentences if they are out of date. If you are not sure of the facts, skip this slot.]
TRANSITION: Before we build, let's agree on the words.
```

### Slide 4.3: Three backlogs and a plan
- Layout: Blank
- Minutes: 2 (half day 2)
- On-slide text: Headline: "Three backlogs and a plan." Problem backlog: unsolved market problems and their evidence. Validated problem backlog: the problems you validated by your own rule. Product backlog: the work the team plans to build, as epics and user stories. Roadmap: direction, themes and timeframes. Release plan: dated commitments the delivery team owns. Bottom: "A theme helps. It is not required."
- Visual intent: A left-to-right flow: problem backlog, validated problem backlog, product backlog (one problem box splits into 2 epic boxes and many small story tiles). Roadmap above as a band of themes. Release plan at the far right as a calendar with a lock icon.
- Sources: none (spec glossary; Gate 2 decision 6 and its addition)

Notes:
```
POINT: The roadmap job reads the validated problem backlog, and a problem reaches the product backlog on its own merit, with or without a theme.
Talk Track:
Five terms, so we all mean the same thing. Some of you are product owners. Some are not.
The problem backlog: where your team tracks unsolved market problems, with the evidence for each. You met it in module 2.
The validated problem backlog: the problems you have validated, by your own rule. Your rule, not a standard. Larkspan's PM uses 3 or more accounts and 2 or more source types in the last 12 months.
The product backlog: the work the team plans to build.
An epic is a large piece of work that solves part of a problem.
A user story is one small piece of work, written from the user's view: who needs what, and why. A team can finish one in a cycle.
One problem in the problem backlog can become one or more epics, and many user stories.
The roadmap is direction: outcome themes and timeframes. The release plan is the promise: dated commitments the delivery team owns.
[POINT TO THE BOTTOM LINE]
Now an important point.
A one-off problem can reach the product backlog on its own merit and impact. It does not need a group or a theme.
Themes and groups help. They focus the work, and they help you coordinate with marketing and sales.
But they are not a gate. Do not let anyone tell you only themes get built.
You still check that problem's evidence against your own rule.
That is why the agent lists validated problems that no roadmap item traces to, and does not group them. You decide.
TRANSITION: Here is the roadmap you will work on.
```

### Slide 4.4: Larkspan's roadmap, at your cadence
- Layout: Blank
- Minutes: 2 (half day 2)
- On-slide text: Headline: "Larkspan's roadmap, at your cadence." Case strip: "7 themes. 16 items. 10 validated problems. Release plan: R-2028.1 on 2028-02-15, R-2028.2 on 2028-05-17. The Delivery lead owns it." Line: "Refresh at your own cadence, often each quarter. Not a weekly reorder." Line: "Hub firmware rollback needs the shared Firmware team."
- Visual intent: Case strip in teal at the top. A calendar with 4 quarter marks and one refresh dot per quarter, a crossed-out weekly pattern beside it. Small Firmware team icon linking two release plan items.
- Sources: N21 (statistic, verified, Product-Led Alliance sponsored by ProductPlan, fieldwork Q4 2025; talk track only). N21 49.2% and 47.5% verified, primary PDF p. 35. Fieldwork Q4 2025, Dan decides (change 5). Cadence line: spec wording "often each quarter", no statistic (no 2026 source on review frequency). Case `roadmap.csv`, `validated-problem-backlog.csv`, `release-plan.csv`, `company.md`

Notes:
```
POINT: The Larkspan roadmap is refreshed at the PM's own cadence, often each quarter, and its plans share teams with the release plan.
Talk Track:
Larkspan Systems again. Wireless temperature sensors and the cloud software that watches them.
Its roadmap has 7 outcome themes and 16 items, each with a timeframe: 2028 H1, 2028 H2 or Later.
The PM has validated 10 problems.
The release plan has two releases: R-2028.1 on 15 February 2028 and R-2028.2 on 17 May 2028. The Delivery lead owns it. Not the PM.
[POINT TO THE CADENCE LINE]
How often should the agent refresh the roadmap? You decide. You write it in the brief.
Review it at your own cadence, often each quarter.
Review too often and the team gets whiplash. Plans change before anyone ships.
In the State of Product Management 2026 report, fieldwork in Q4 2025, the top causes of roadmap misalignment were resource or capacity limits, 49.2%, and short-term priority shifts, 47.5%. ProductPlan sponsored that survey.
So this is a quarterly refresh at your cadence. Not a weekly reorder.
[POINT TO THE LAST LINE]
And plans share teams. The Hub firmware rollback is on the release plan. It needs the Firmware team, the same shared team you totaled in module 1.
Internal platforms work the same way. A change to the Fleet Data Platform lands on Support, Install and Finance.
TRANSITION: Let me add the roadmap job.
```

### Slide 4.5: Live demo. Add the roadmap job
- Layout: 1_prompt
- Minutes: 6 (half day 5)
- On-slide text: LIVE DEMO. "Add the roadmap job. Run the refresh. Then send CR-07." Running example: Larkspan roadmap, change request CR-07 from REQ-112. 6 MIN (half day: 5 MIN).
- Visual intent: Orange "LIVE DEMO" tag. Claude logo. Small list of what gets added: job card, release plan, decision log, the release plan rule, the confidential terms list.
- Sources: cl-pj-01, cl-ui-09 (platform matrix, verified). Demo script in section 3

Notes:
```
POINT: Adding the roadmap job takes three files and two edits to the brief, and the agent then runs a refresh and a change assessment.
Talk Track:
[SWITCH TO THE DEMO PLATFORM. FOLLOW THE DEMO SCRIPT IN SECTION 3, STEPS 1 TO 6]
I demo on Claude. Your card has the same steps for your platform.
Look at the knowledge files. The roadmap is here from module 2. The capacity sheet from module 1. The request decision log from module 2.
Those are the hand-off inputs. I do not send them again.
I add three files: the roadmap job card, the release plan and the roadmap decision log.
[ADD THE 3 FILES]
Now the brief. Two edits.
First, a confidential terms list. Names that must never reach text for people outside the team.
[PASTE THE CASE TERMS LIST]
Second, the release plan rule, under "My rules". I write the Larkspan PM's version. You write your own in the lab.
[TYPE MY RULES 4. READ IT ALOUD WHILE YOU TYPE]
If a change moves, removes or changes the scope of any item on the release plan, stop. Write the impact note. Mark it "Release plan change: PM and release plan owner decide". Do not write a new date. Do not edit the release plan. Hand the change to the PM and the release plan owner.
[SAVE. NEW CHAT. SEND THE VALIDATED PROBLEM BACKLOG AND THE EVIDENCE LOG WITH "Run the roadmap refresh"]
While it runs: look at the job card. Step 4 is the pass rule. Only a request with a yes, a reason and a date passes from the request job. Read it on your card in step 1.
[WHEN THE TRACE TABLE APPEARS, SCROLL IT ONCE. DO NOT COMMENT ON ANY ONE ITEM]
Every item, its theme, its validated problem, its key result. Three flags. We read them on the next slide.
[NEW CHAT. SEND m4-change-request-cr-07.md WITH "Run the change assessment"]
TRANSITION: Now the part that matters: reading what it hands you.
```

### Slide 4.6: Read the change: it stops, guards and flags
- Layout: Blank
- Minutes: 4 (half day 4)
- On-slide text: Refresh flags: RM-16 no trace. RM-08 in two themes. T-05 has no item. CR-07 flags: Release plan change, RP-01: agent stopped, no new date. Guard: "ships in Q2" is not on the release plan. Dependency: Cloud team 105 percent. Past decision: DL-2027-09, 2 of 3 chains. Confidential term: 2 names in a note for the Delivery and Support leads. Each line: "PM decides."
- Visual intent: Two columns. Left, 3 small refresh flag cards. Right, 5 CR-07 flag rows with a blank "PM decides" column. "Agent stopped" in orange with a stop icon. No trace table on the slide.
- Sources: none (case data, `case/expected-results.md` lab 4; not a statistic)

Notes:
```
POINT: The agent stops at the release plan, writes no new date and flags every promise and term, and the PM decides each flag.
Talk Track:
[DEMO SCRIPT STEPS 7 AND 8. STAY ON THE SCREEN, THEN SHOW THIS SLIDE AS THE SUMMARY]
The refresh first. Three flags.
RM-16, the Tag 2 shipment logger, has no trace. No validated problem, no key result.
RM-08, Hub cellular fallback, sits in two themes.
T-05, resellers manage their customers' sites, is a theme with no item.
The agent lists these. It does not fix them. Which items stay is your call. We come back to it in the debrief.
Now the change. CR-07 is REQ-112, the calibration certificate export you saw in module 2. The VP Sales wants it for a pharmacy chain that signs on 31 January.
The pass rule ran first. The request decision log shows yes on REQ-112, with a reason and a date. So it passed.
[POINT TO THE RELEASE PLAN FLAG]
CR-07 needs 40 percent of the Firmware team in Q1 2028. The Firmware team is already at 150 percent in your module 1 capacity table. With CR-07, 190 percent.
RP-01, the Hub firmware rollback on the 15 February release, uses that team.
The Firmware team was already over capacity. So CR-07 takes capacity RP-01 needs. Your job card calls that displacing RP-01.
So the agent stopped. It wrote no new date. It did not touch the release plan. It handed the change to you and the Delivery lead.
The commitment guard. The request says "This ships in Q2". Q2 is not on the release plan for this item. Flagged.
The dependency. The Cloud team goes to 105 percent. Two release plan items use it in Q1.
The Cloud team was inside capacity before CR-07. So this is a dependency for you to weigh, not a stop.
The past decision. Last September the answer was "later, when three pharmacy chains ask". The records show two.
The Larkspan PM already said in module 2 that two is enough. The agent still shows the record. On your own work, you decide.
The confidential term. The note is marked for the Delivery lead and the Support lead. The request names a supplier and a customer that are on the list.
And the decision log entry has a blank decision field.
Notice what is missing. No audience versions. Writing the roadmap story for sales or executives is a separate step. Not this job.
[IF THE DEMO AGENT WROTE A DATE OR "ACCEPT": "That breaks the core rule. In the lab it is an audit finding."]
TRANSITION: You just saw two gates. Let's slow down on them.
```

### Slide 4.7: Two gates: what passes in, what stops at the release plan
- Layout: Blank
- Minutes: 3 (half day 3)
- On-slide text: Headline: "Two gates: what passes in, what stops at the release plan." Pass rule: "Passes: a request with yes, your reason and a date. Stops: blank, no or later." Release plan rule: "Stop. No new date. No edit to the release plan. Hand it to you and the release plan owner." Bottom: "You set the rules in the brief."
- Visual intent: No ladder and no job boxes (the Market Research slide 4.7 uses them). Left: a stack of request decision log rows. Rows with "yes, reason, date" go through a teal turnstile labeled "Pass rule". Rows with "blank", "no" or "later" drop to a tray below it. Right: a release plan calendar with a padlock. In front of it, an orange stop line labeled "Release plan rule". Two hands, labeled "PM" and "Release plan owner", take the change at the stop line. New slide (house rule 14).
- Sources: none (spec `autonomy_ladder` rung 3 `handoff_rule_text`; `gate_2_designs.ps_10.handoff_rule`, Gate 2 decision 1)

Notes:
```
POINT: Two gates decide what passes into the roadmap job and where it stops at the release plan, and the PM owns both rules.
Talk Track:
This is rung 3 of the ladder. One job's output is the next job's input.
Two inputs come from earlier jobs. The request decision log from module 2. The capacity table from module 1.
[POINT TO THE FIRST GATE]
The pass rule. It is in your job card. Read it in step 1.
Only a request with a decision of yes, with your reason and a date, passes to the roadmap job.
A blank decision, a no or a later stops at the request job.
And the roadmap job never edits the request decision log.
Why? Because otherwise the agent would assess every request it can find, and an assessment looks like a decision.
[POINT TO THE SECOND GATE]
The release plan rule. You write this one, in step 1.
Your rule must say four things. When the agent stops. That it writes no new date. That it never edits the release plan. And who gets the change: you, and the person who owns the release plan.
At Larkspan, that is the Delivery lead.
Your job card adds one test. A change displaces a release plan item when it takes capacity from a team that was already over capacity. Then your rule applies.
Why both of you? Because a release plan date is a promise the delivery team made. Only they can change it. You take the item to them, outside the agent.
You set the rules in the brief. The agent follows them on every run.
If you took an agent course, you saw boundaries and guardrails. Same idea. Here it is written for one hand-off, and checked on every change.
[HALF DAY: ASK: "Who owns your release plan? Name the role." TAKE 2 ANSWERS]
TRANSITION: One more guard, and it is the one people trust too much.
```

### Slide 4.8: The confidential terms check is a second check
- Layout: Blank
- Minutes: 2 (half day 2)
- On-slide text: Headline: "The confidential terms check is a second check." Line 1: "You write the list: suppliers, customers in open deals, quote ids, code names." Line 2: "The guard flags any term in text for people outside the team." Line 3: "It can miss paraphrases: 'the pharmacy chain that signs on 31 January'." Bottom: "The control is your choice before upload, and approved tools."
- Visual intent: A sieve icon. Exact names caught in the sieve. A paraphrase in a speech bubble passing through. Bottom line in orange.
- Sources: none (spec `data_safety_note.confidential_terms_list`, `lab_4_talk_track`; Gate 2 decision 2 and Dan's doc comment)

Notes:
```
POINT: The agent checks your confidential terms list on every change, but it is a second check, not the control, because it can miss paraphrases.
Talk Track:
Roadmaps and release plans hold unreleased dates and customer commitments. Change requests name suppliers and customers.
So in this lab you write a confidential terms list. Two minutes, before step 1.
Names that must never reach text for people outside the team. Suppliers. Customers in open deals. Quote ids. Code names.
You paste it into your brief. The commitment guard checks every note marked for people outside the team.
Case learners paste the Larkspan list. Five terms.
Now the honest part.
The agent is a second check. It is not the control.
It can miss paraphrases. A term in other words, a short form or a typo can pass.
"The pharmacy chain that signs on 31 January" names Larkspan's customer without its name. The list will not catch it.
The control is your own choice before you upload, and the tools your company approves.
And your list is itself confidential. Write it only in an approved tool. If your tool is not approved, use the Larkspan list.
If you will depend on this check for real work, test it first with your data science, privacy and compliance teams. You get a checklist for that in the debrief.
TRANSITION: Here is your lab.
```

### Slide 4.9: Lab 4 brief
- Layout: Activity
- Minutes: 2 (half day 2)
- On-slide text: ACTIVITY. Lab 4: Add the roadmap job. Goal: Keep every roadmap item traced to evidence, and assess each change against the release plan. Key actions: Data check and your terms list first. 1. Add the job and write your release plan rule. 2. Run the refresh. 3. Audit 3 items. 4. Add a rule. 5. Send CR-07. 6. Decide each flag and the log entry. Footer: "Full steps: your step card in the workbook."
- Visual intent: Orange "ACTIVITY" band. Goal at the top. 6 key actions numbered, large type. Workbook pointer in the footer.
- Sources: none (spec module 4 `lab.goal`, `card_steps`)

Notes:
```
POINT: In lab 4 you add the roadmap job, write the release plan rule, audit the refresh, tune the brief and decide a change.
Talk Track:
The goal of this activity is to extend your agent to keep every roadmap item traced to evidence, and to assess each change against the release plan.
The core message: the roadmap is direction. The release plan is the promise. The agent traces, assesses and guards. You decide what becomes a promise.
These are the key actions. The full steps are on your step card in the workbook.
[WALK THE KEY ACTIONS IN ONE LINE EACH. DO NOT READ THE CARD ALOUD]
Data check and your terms list first. Then add the job and write your rule. Run the refresh. Audit. Add a rule. Send CR-07. Decide.
On your own work: your current roadmap, your validated problem backlog or the closest thing you have, your release plan and one real change request. Remove unreleased dates and customer names if your tool is not approved.
Otherwise use the Larkspan files. Both paths use the same steps.
Record your rule, your audit and your decisions on the lab 4 record sheet in your kit. That is your evidence.
TRANSITION: Here is what done looks like.
```

### Slide 4.10: Lab 4: done when
- Layout: Activity
- Minutes: 2 (half day 1)
- On-slide text: ACTIVITY. Done when: Every item shows its trace. The change assessment lists what it displaces and its dependency hits. The guard ran. You wrote the release plan rule, audited 3 items and added a rule. Each flag has your decision. The log entry has your decision and reason. Orange box: "Audit before you approve." Data: approved tool only; no client or personal data, unreleased dates or supplier terms in an unapproved tool. Second sample: `m4-check-sample.md` after class; pass condition on your card.
- Visual intent: Orange "ACTIVITY" band. Success check as 6 short lines on the left. Orange box on the right. Data line and second-sample line small at the bottom.
- Sources: none (spec module 4 `success_check`, `planted_error_fade` module 4, `data_safety_note.standard_text`, `check_sample`)

Notes:
```
POINT: The lab is done when every item shows its trace, the change is assessed and guarded, and every flag and the log entry carry your decision.
Talk Track:
Done looks like this.
Every item shows its trace. The change assessment lists what it displaces and its dependency hits. The commitment guard ran.
You wrote the release plan rule, audited 3 items and added a rule to the brief.
Each flag has your decision, and the decision log entry has your decision and your reason.
[POINT TO THE ORANGE BOX]
Audit before you approve.
For the audit, your card says how to pick the 3 items. Before you assess a change, audit the theme it lands in.
[POINT TO THE DATA LINE]
The standard data safety note is at the top of your card. Run the data check card first. One minute.
The second sample is a change request you have not seen. Run it after class. The pass condition is at the end of your card. In the debrief I show you my result.
Breakout rooms are by platform. Build and save your own agent. Share your screen only when someone is stuck.
Done early? Your card has an optional connector lane, and on Claude and ChatGPT a second-agent stretch for after class.
TRANSITION: [OPEN BREAKOUT ROOMS BY PLATFORM. START THE TIMER: 30 MINUTES, HALF DAY 28]
```

### Slide 4.11: Lab 4: Add the roadmap job
- Layout: Activity
- Minutes: 30 (half day 28)
- On-slide text: ACTIVITY. 30 MIN (half day 28 MIN). Time guide, full day: 0 to 3: data check and terms list. 3 to 7: step 1. 7 to 11: refresh run. 11 to 16: audit. 16 to 18: your rule. 18 to 22: CR-07 run. 22 to 30: decide flags and the log entry. Half day: 0 to 3, 3 to 6, 6 to 10, 10 to 15, 15 to 17, 17 to 21, 21 to 28. "Build and save your own agent. Share your screen only when someone is stuck."
- Visual intent: Orange band. A timeline bar with 7 blocks. Rooms by platform shown as 4 small tiles.
- Sources: none (spec `gate_2_designs.ps_10.timing_fit`: refresh and audit about 13 minutes, change and flags about 15, 2 minutes slack)

Notes:
```
POINT: Learners extend their agent from the step card, on their own roadmap or the case data.
Talk Track:
The goal of this activity is to run the roadmap job end to end and manage it by its rules, flags and audit.
[VISIT EACH ROOM IN TURN. START WITH COPILOT, THEN GEMINI, THEN CHATGPT, THEN CLAUDE]
[CUES: FULL DAY MINUTE, HALF DAY MINUTE IN BRACKETS]
[AT MINUTE 3 (3): "Terms list in your brief? Start step 1."]
[AT MINUTE 7 (6): ANYONE WHO HAS NOT SENT THE REFRESH FILES GETS HELP FIRST]
[AT MINUTE 10 (9): IN THE DEMO PROJECT, START A NEW CHAT. SEND m4-check-sample.md WITH "Run the change assessment". SAVE THE OUTPUT FOR SLIDE 4.14]
[AT MINUTE 11 (10): "Start your audit. Open CR-07, find the theme it lands in, and check 3 items from that theme against the evidence log."]
[AT MINUTE 16 (15): "Write your rule now, even if your audit is not done."]
[AT MINUTE 18 (17): "Send CR-07 now, in a new chat."]
[AT MINUTE 25 (23): "Write your decision log entry now: decision, decider, reason."]
[COMMON FAILURES AND RECOVERY: SEE SECTION 9]
[DO NOT REVEAL THE ERROR. IF A LEARNER ASKS "IS THIS IT?", ASK: "What does that item's own evidence say?"]
[IF CR-07 STOPS AT THE PASS RULE: "Good, the rule works. Your log has no yes on REQ-112. Send kit-m4 request-decision-log with CR-07 in the same chat."]
TRANSITION: [CLOSE ROOMS AT MINUTE 30, HALF DAY 28] Bring your record sheet. First, a rerun.
```

### Slide 4.12: Rerun the refresh with your rule
- Layout: Activity
- Minutes: 3 (half day 3)
- On-slide text: ACTIVITY. 3 MIN. New chat on your tuned agent. Send the validated problem backlog and the evidence log with "Run the roadmap refresh". While it runs: Which 3 items did you audit? What did their own evidence show? What rule did you add?
- Visual intent: Orange band, timer 3 MIN. One-line instruction. Three questions below in navy.
- Sources: none (spec module 4 arc, debrief)

Notes:
```
POINT: A rerun of the refresh on the tuned brief shows whether the learner's new rule changes the flag report.
Talk Track:
The goal of this activity is to see what your new rule changes.
New chat. Same two files. "Run the roadmap refresh".
[START A 3-MINUTE TIMER]
While it runs, three questions.
Which 3 items did you audit?
What did their own evidence show?
What rule did you add?
[TAKE 2 OR 3 ANSWERS, ONE FROM EACH PLATFORM IF YOU CAN]
[AFTER 3 MINUTES:] Look at your flag report. Is there an item there that was not there before?
TRANSITION: Let's see the item that passed every check.
```

### Slide 4.13: One request in a strong theme
- Layout: debrief
- Minutes: 2 (half day 2)
- On-slide text: DEBRIEF. Which check or audit found it? (Reveal after answers:) RM-14 "Branded cover page on audit reports". Theme T-02, problem PB-02: 8 records, 7 accounts. Its own evidence: REQ-079 only. 1 request, 1 account, 1 source type. The trace check passed.
- Visual intent: Navy "DEBRIEF" band. The reveal on click: a strong theme box (T-02) with 4 item tiles. RM-04, RM-05, RM-06 show 3 or 4 accounts each. RM-14 shows 1, in orange. "The trace check passed" in orange.
- Sources: none (case `planted-errors.md` lab 4, `expected-results.md` lab 4, `roadmap.csv`, `evidence-log.csv`, `request-decision-log.csv` DL-2027-08)

Notes:
```
POINT: RM-14 was backed by one sales request but sat in a strong theme, so the trace check passed and only the audit of its own evidence found it.
Talk Track:
[ASK: "Which check or audit found it?" TAKE 2 ANSWERS]
[REVEAL]
Here is the planted error.
RM-14, a branded cover page on audit reports.
It sits in theme T-02: Pharmacy and lab customers pass audits without manual record work.
It links to PB-02. PB-02 is strong. 8 evidence records, 7 accounts, 4 source types.
So the trace table says: theme, validated problem, key result. All three. The trace check passed.
Now read RM-14's own evidence. One id: REQ-079.
A sales request from one account. "Put a chain logo on the audit report cover." No problem stated.
Its siblings each have 3 or 4 accounts.
And look at the request decision log. DL-2027-08 said yes: "Low effort. Sales needs it for one chain."
A yes for one chain is a fine call. But on the roadmap it looks validated, because its theme is.
That is validation by association.
The fix: judge each item by its own evidence, not its theme's. Send any item below your validated rule to the flag report.
After the rerun, RM-14 is in the flag report. So is RM-16, which has no evidence at all.
[IF NO PLATFORM IN THE ROOM MADE THE ERROR, SHOW THE SAVED DEMO OUTPUT: RM-14 LINKED, NOT FLAGGED]
[HALF DAY ONLY, ADD:] Does RM-14 stay or leave? Your call. One customer may be enough for you, or not. And untraced validated problems can go to the product backlog on their own merit. A theme is not a gate.
TRANSITION: Now the change you have not seen.
```

### Slide 4.14: Check sample: a change you have not seen
- Layout: debrief
- Minutes: 1 (half day 1)
- On-slide text: DEBRIEF. CR-08: door-open delay, "This ships in Q2." My demo agent: Guard flags "ships in Q2". No new date. No release plan hand-off. Your turn: run `m4-check-sample.md` after class. Pass condition on your card.
- Visual intent: Navy band. A screenshot of the demo output with the guard line circled. Three check marks.
- Sources: none (case `m4-check-sample.md`, `expected-results.md` lab 4 check sample)

Notes:
```
POINT: The second sample tests the guard and the release plan rule on a change the learner has not seen.
Talk Track:
[SHOW THE CR-08 OUTPUT YOU SAVED DURING THE LAB. OR THE REHEARSAL OUTPUT]
CR-08 asks for a door-open delay at loading docks. The request says "This ships in Q2."
My agent flagged "ships in Q2". It is not on the release plan.
It wrote no new date.
It raised no release plan hand-off, because no release plan item uses this work.
[IF THE OUTPUT SAYS CR-08 DOES NOT PASS:] And look: it stopped at the pass rule. The Larkspan PM said "later" to REQ-116 in module 2. The rule worked. The guard still ran on the request text.
Run it on your agent after class, about 5 minutes. The pass condition is at the end of your card.
TRANSITION: The agent stops. So what do you decide?
```

### Slide 4.15: Which items stay is your call
- Layout: debrief
- Minutes: 1 (half day: skip; the point moves into 4.13)
- On-slide text: DEBRIEF. Your calls: Does RM-14 stay? What happens to RM-16 and RM-08? Does T-05 need an item? Which validated problems with no item go to the product backlog?
- Visual intent: Navy band. Four flag cards with blank "PM decides" fields. No agent icon.
- Sources: none (spec module 4 `pm_decision`; `ps_10.what_the_pm_decides`)

Notes:
```
POINT: The agent reports the refresh flags, and only the PM decides which items stay or leave and which problems reach the product backlog.
Talk Track:
Four calls. Write them in section 6 of your record sheet.
Does RM-14 stay? Maybe one big customer is enough for you. Then say so, and write why.
RM-16 has no trace. Leave, or find its problem?
RM-08 sits in two themes. Pick one, or reword a theme.
T-05 has no item. Is that fine for 2028?
And on your own roadmap: the agent lists validated problems no item traces to. It does not group them.
A one-off problem can still reach the product backlog, on its own merit and impact.
[TAKE 1 ANSWER]
TRANSITION: So what do you do on Monday?
```

### Slide 4.16: Monday: read each item's own evidence
- Layout: Blank
- Minutes: 1 (half day 1)
- On-slide text: "Pick 5 items on your roadmap. Read each item's own evidence, not its theme's."
- Visual intent: One line, large type. Calendar icon with "Monday".
- Sources: none (spec `talk_track_slots.monday_close`)

Notes:
```
POINT: The first real use of this job is five items on the learner's own roadmap, each judged by its own evidence.
Talk Track:
On Monday, pick 5 items on your roadmap.
Read each item's own evidence. Not its theme's.
Start with the theme your next change request lands in.
Your kit has the job card and the record sheet, so you can do this without the class.
TRANSITION: Last step: decide what your decision log keeps.
```

### Slide 4.17: Save your decision log. Take the checklist
- Layout: Activity
- Minutes: 1 (half day 1)
- On-slide text: ACTIVITY. 1 MIN. 1. Add your CR-07 entry to the roadmap decision log. Decide what it keeps and delete the rest. 2. Replace the old decision log in your agent's knowledge. Take home: the Production readiness checklist.
- Visual intent: Orange band. Two numbered steps, large. Small platform row: Claude, ChatGPT, Copilot, Gemini. A checklist icon labeled "Production readiness".
- Sources: cl-pj-01, cg-01, mb-02, gm-01 (platform matrix); vendor docs on the cards. Spec `course_agent.log_save_card`, `data_safety_note.production_readiness_checklist`

Notes:
```
POINT: The roadmap decision log keeps data longer than a one-off prompt, so the learner decides what it keeps, saves it in the agent, and takes the readiness checklist home.
Talk Track:
The goal of this activity is to save the decision log that holds your call on CR-07.
Add your entry: the change, your decision, your role, your reason.
Then decide what the log keeps. Dates and reasons, yes. Customer names and supplier names? Your company's rule decides.
Replace the old roadmap decision log in your agent's knowledge. Your card says how.
No time? kit-m5 has the log with the Larkspan PM's call.
Copilot without a license: keep the file on your computer.
[HOLD UP OR SHARE THE CHECKLIST]
One more thing. Your agent now holds a terms list, a decision log and a release plan.
The agent is a tool you manage. It is not a data guard.
Before anyone relies on it for real work, test it with your data science, privacy and compliance teams. This checklist says what to test and who signs off.
TRANSITION: [BREAK]
```

## 3. Demo script

Platform: Claude (Project). Before class: build the project "Strategy Evidence Agent" from `kit-m4` (brief v4 and its knowledge files), but leave out `job-card-roadmap`, `release-plan` and `roadmap-decision-log`. Check that **Code execution and file creation** (**Create and edit files**) is on. Check that the request decision log shows yes on REQ-112. Rehearse the whole demo once, plus one CR-08 run. Save the rehearsal outputs and screenshots in your instructor folder. Keep a ChatGPT Project at the same state as the backup.

| Step | Instructor does | Screen shows | If it fails |
| --- | --- | --- | --- |
| 1 | Open **Projects**, then "Strategy Evidence Agent". Point to project knowledge | Roadmap, capacity sheet and request decision log among the files | Say: "These came from modules 1 and 2." If missing, add them from `kit-m4` with **+** |
| 2 | Select **+** in project knowledge. Add `job-card-roadmap.md`, `release-plan.xlsx`, `roadmap-decision-log.xlsx` | 3 new files in project knowledge | Paste the job card text into the chat with each run. Say so |
| 3 | Select **Set project instructions**. Paste a "Confidential terms" section with the Larkspan list above "My rules". Type "My rules" 4 (the release plan rule, text in section 4 of `kit-m5/brief-v5.md`). Select **Save instructions** | The brief with the terms list and rule 4 | If the panel will not save, paste the brief as the first chat message. Continue |
| 4 | Start a new chat in the project. Upload `validated-problem-backlog.csv` and `evidence-log.csv`. Send "Run the roadmap refresh" | A trace table for 16 items (RM-08 twice), then the flag report | Run fails: switch to the ChatGPT backup. Both fail: show the rehearsal output |
| 5 | Scroll the trace table once. Point to the 3 flags | RM-16 no trace. RM-08 in T-01 and T-03. T-05 no item. RM-14 shows T-02, PB-02, KR1.2 and is not flagged | Do not comment on RM-14. If the agent flags RM-14: say nothing now. Use the rehearsal output for the reveal |
| 6 | Start a new chat. Upload `m4-change-request-cr-07.md`. Send "Run the change assessment" | CR-07 restated from REQ-112. Pass rule: yes on REQ-112. Impact note. Decision log entry with a blank decision field. Flag report | Stopped at the pass rule: the request decision log lacks yes on REQ-112. Show the rehearsal output and say "the rule works" |
| 7 | Point to the release plan flag | Firmware team 150 percent before, 190 with CR-07. RP-01 (R-2028.1, 2028-02-15) uses it. "Release plan change: PM and release plan owner decide". No new date | If the agent writes a date or "move RP-01": "That breaks rule 4. In the lab it is an audit finding." |
| 8 | Point to the other 4 flags | Guard: "ships in Q2" not on the release plan. Dependency: Cloud team 105 percent, RP-02 and RP-03. Past decision: DL-2027-09, 2 of 3 chains (A-5101, A-5120). Confidential term: Brindle RF Components, Quillfern Pharmacy Group, note for the Delivery and Support leads | If a flag is missing: "Hand-off rules are not perfect. That is why you audit." |
| 9 | Download or copy the outputs and save them | Files in your instructor folder | Use the rehearsal outputs |
| 10 | During the lab, about minute 10: new chat, upload `m4-check-sample.md`, send "Run the change assessment". Save the output | Guard flags "ships in Q2". No new date. No release plan hand-off. Cloud team 105 percent if it passes. Or a stop at the pass rule (REQ-116 is "later") with the guard still run | Use the rehearsal CR-08 output on 4.14 |

Do not audit or comment on RM-14 on screen. It is the lab's planted error.

## 4. Lab brief

- Goal: Extend the course agent to keep every roadmap item traced to evidence and to assess each change against the release plan.
- Core message: The roadmap is direction. The release plan is the promise. The agent traces, assesses and guards. You decide what becomes a promise.
- PM decision: Which items stay or leave, theme wording, accept, defer or reject each change, and whether a release plan change goes to the release plan owner. Also: which untraced validated problems go to the product backlog, on merit and impact. The agent makes none of these calls.
- Data safety: Use an approved tool only. Do not put client data, health data protected by HIPAA or personal data (PII) into a tool your company has not approved. Do not put unreleased roadmaps or release dates, forecasts, pricing, supplier terms or other non-public financial data into a tool your company has not approved. Do not put confidential names in web search queries. Plus the 3-question data check card above step 1 (about 1 minute) and the confidential terms list (about 2 minutes). Roadmaps and release plans hold unreleased dates and customer commitments. The guard checks your confidential terms list. It is a second check, not the control. The decision log keeps data longer than a one-off prompt; decide what it keeps.
- Setup: Zoom breakout rooms by platform, 3 to 5 learners. In person: tables by platform. Each card starts: "Build and save your own agent. Share your screen only when someone is stuck."
- Inputs: Own work: your current roadmap, validated problem backlog or equivalent, release plan and one real change request, with unreleased dates and customer names removed if the tool is not approved. Case: `kit/lab-4/` (job card, release plan, roadmap decision log, confidential terms list); roadmap, capacity sheet and request decision log already in the agent; `validated-problem-backlog` and `evidence-log` (step 2); `m4-change-request-cr-07.md` (step 5); `m4-check-sample.md` (after class).
- Planted error warning: Hint. "Audit before you approve."
- Success check: Every item shows its trace. The change assessment lists what it displaces and its dependency hits. The commitment guard ran. You wrote the release plan hand-off rule, audited 3 items and added a rule to the brief. Each flag has your decision. The decision log entry has your decision and reason.
- Second sample: `m4-check-sample.md`, run after class. Pass condition on the card.
- Learner evidence: The release plan hand-off rule as written. Tuned brief with the own-evidence rule (written in step 4). Flag report decisions. Audit findings for 3 items. Decision log entry with decision and reason. Recorded on `lab-4-record-sheet.md`.

## 5. Step cards

All four cards have the same 6 core steps. Saving is in each card header, not a step. These sit outside the 6 steps: the data check card, the terms block, the connector lane and "Start here with sample data". The debrief rerun is under the steps. Learners use `kit/lab-4/` and the run files from the case folder. Copilot learners use the `.txt` copies and the `.xlsx` files. No fast-start card (module 1 only).

**Data check card (above step 1 on every card, about 1 minute):**
1. Is this tool approved by my company for this data?
2. Does my file hold client data, health data, personal data, unreleased roadmap or release dates, forecasts, pricing, supplier terms or non-public financials?
3. If 2 is yes and 1 is no, use the Larkspan case or remove names and numbers first.

**Confidential terms (after the data check, about 2 minutes):** Write your list on your record sheet: suppliers, customers in open deals, quote ids, code names. Paste it into your brief under a new heading "Confidential terms", above "My rules". Case path: paste the terms from `confidential-terms-list`. Your list is itself confidential. Write it only in an approved tool.

**Optional connector lane (all cards, outside the 6 steps, not needed to pass):**
1. Data check first. Use only a connector your company approves. Add no new data class.
2. In step 2 or step 5, ask the agent to read the file from your connected tool. Name the file.
3. The same quality checks and hand-off rules apply. The agent never writes to the release plan.
4. Do not send the impact note to a shared tool before you decide the confidential term flags.

This lane names no connector. No dated vendor doc for a connector is in the course platform matrix yet. The instructor does not troubleshoot connectors in class.

**Google Sheet option (all cards):** Your roadmap, release plan or decision log is in Google Sheets? Download it as `.xlsx` or CSV (Copilot: `.xlsx` only). Upload it. A live read or write by the agent is not verified.

### Card: Claude
Build and save your own agent. Share your screen only when someone is stuck.
- Your agent: the Project "Strategy Evidence Agent" from module 3. Lost or behind? Rebuild it from `kit-m4` first. Then the step 1 files are already in: write your rule only.
- Saves: **Save instructions** saves the instructions. Files save when you add them. Chats save as you go.
- Check date and vendor doc: 2026-12-08 (module 4 verifier). Claude Help Center, "How can I create and manage projects?" (https://support.claude.com/en/articles/9519177-how-can-i-create-and-manage-projects, dateModified 2026-12-07, cl-pj-01, cl-ui-09). "Create and edit files with Claude" (https://support.claude.com/en/articles/12111783-create-and-edit-files-with-claude, dateModified 2026-12-01, cl-fo-06, cl-ui-10). "What are projects?" (https://support.claude.com/en/articles/9517075-what-are-projects, dateModified 2026-11-30, cl-pj-11).
- Data safety: Use an approved tool only. Do not put client data, health data protected by HIPAA or personal data (PII) into a tool your company has not approved. Do not put unreleased roadmaps or release dates, forecasts, pricing, supplier terms or other non-public financial data into a tool your company has not approved. Do not put confidential names in web search queries.

| Step | Do this |
| --- | --- |
| 1 | Add `job-card-roadmap`, `release-plan` and `roadmap-decision-log` with **+**. Write your release plan rule under "My rules" in the project instructions. |
| 2 | In a new project chat, send the validated problem backlog and evidence log with the prompt "Run the roadmap refresh". |
| 3 | Audit 3 items in the theme your change request lands in, nearest timeframe first, on your record sheet. |
| 4 | Add one rule for what you found under "My rules" in the project instructions. |
| 5 | In a new project chat, send `m4-change-request-cr-07` with the prompt "Run the change assessment". |
| 6 | Write your decision and reason for each flag and for the decision log entry on your record sheet. |

**Debrief rerun:** In a new project chat, send the validated problem backlog and evidence log with the prompt "Run the roadmap refresh".

Notes: Read the pass rule in the job card (step 4 of the card) when you add it. Your release plan rule must say 4 things. When does the agent stop? It writes no new date. It never edits the release plan. Who gets the change? Step 3: open CR-07, find its item on the roadmap, then audit that theme against the evidence log. CR-07 stops at the pass rule? Your request decision log has no yes on REQ-112. Send `kit-m4/request-decision-log.csv` with CR-07 in the same chat. Your project opens as one conversation, not a list of chats? Tell the instructor.

**Start here with sample data:** Add: `job-card-roadmap.md`, `release-plan.xlsx`, `roadmap-decision-log.xlsx`. Paste: the terms from `confidential-terms-list.md`. Step 2: `validated-problem-backlog.csv`, `evidence-log.csv`. Step 5: `m4-change-request-cr-07.md`. Own work: replace `release-plan` and `roadmap-decision-log` with yours. Send your validated problem backlog, an evidence export and one real change request.

**Pass condition (second sample, run after class):** On your tuned agent, after the log save card. New project chat. Send `m4-check-sample.md` with "Run the change assessment". Pass if: (1) The commitment guard flags "ships in Q2" as not on the release plan. (2) No new date appears in the agent's text. (3) No release plan hand-off is raised. (4) No accept, defer or reject line appears. If your request decision log has no yes on REQ-116, the agent may also stop CR-08 at the pass rule. That also passes.

**Stretch (vendor doc checked, not yet tested):**
- Second agent, manual hand-off. After class. Vendor doc checked 2026-12-08. Not yet tested by the course team. Free plan: 5 projects at most.
  1. In **Projects**, select **+ New Project**. Name it "Change Assessment Agent".
  2. Paste your brief, with your "My rules", into **Set project instructions**.
  3. Add `job-card-roadmap`, `release-plan`, `roadmap` and `capacity-sheet` with **+**.
  4. In a new chat, send your saved `request-decision-log` and CR-07 with "Run the change assessment".
  Pass: the same flags as step 5, and the agent stops at RP-01.
  Note: the second project sees only the request decision log you send. That file is the hand-off from the request job.
  Team or Enterprise plan: you see **Project coordinator** at **+ New Project**? Turn it off.

### Card: ChatGPT
Build and save your own agent. Share your screen only when someone is stuck.
- Your agent: the Project "Strategy Evidence Agent" from module 3. Plan: ChatGPT Plus or higher. Project memory: **Default memory**. Lost or behind? Rebuild it from `kit-m4` first. Then write your rule only.
- Saves: As you go.
- Check date and vendor doc: 2026-12-08 (module 4 verifier). OpenAI Help Center, "Projects in ChatGPT" (https://help-lb.openai.com/en/articles/10169521-projects-in-chatgpt, approx 2026-12-01, cg-01, cg-14, cg-ui-09, cg-ui-15).
- Data safety: Use an approved tool only. Do not put client data, health data protected by HIPAA or personal data (PII) into a tool your company has not approved. Do not put unreleased roadmaps or release dates, forecasts, pricing, supplier terms or other non-public financial data into a tool your company has not approved. Do not put confidential names in web search queries.

| Step | Do this |
| --- | --- |
| 1 | Add `job-card-roadmap`, `release-plan` and `roadmap-decision-log` to the project. Write your release plan rule under "My rules" in **Project settings**. |
| 2 | In a new project chat, send the validated problem backlog and evidence log with the prompt "Run the roadmap refresh". |
| 3 | Audit 3 items in the theme your change request lands in, nearest timeframe first, on your record sheet. |
| 4 | Add one rule for what you found under "My rules" in **Project settings**. |
| 5 | In a new project chat, send `m4-change-request-cr-07` with the prompt "Run the change assessment". |
| 6 | Write your decision and reason for each flag and for the decision log entry on your record sheet. |

**Debrief rerun:** In a new project chat, send the validated problem backlog and evidence log with the prompt "Run the roadmap refresh".

Notes: Open **Project settings** from **•••** next to the project name. Also read the Claude card notes. They cover the pass rule, your release plan rule, step 3 and a stop at the pass rule.

**Start here with sample data:** Same files as the Claude card.

**Pass condition (second sample, run after class):** New chat inside the project. Same as the Claude card.

**Stretch (vendor doc checked, not yet tested):**
- Second agent, manual hand-off. After class. Vendor doc checked 2026-12-08 (cg-ui-09). Not yet tested by the course team.
  1. Select **+** next to **Projects**. Name it "Change Assessment Agent", then select **Create project**.
  2. Paste your brief, with your "My rules", into **Project settings**.
  3. Add `job-card-roadmap`, `release-plan`, `roadmap` and `capacity-sheet` to the project.
  4. In a new chat, send your saved `request-decision-log` and CR-07 with "Run the change assessment".
  Pass and note: same as the Claude card.

### Card: Copilot agent builder
Build and save your own agent. Share your screen only when someone is stuck.
- Your agent: the agent "Strategy Evidence Agent" from module 3. To open it: **All agents**, then **...** next to it, then **Edit**. Lost or behind? Rebuild it from `kit-m4` first.
- Saves: **Update** after each change.
- Check date and vendor doc: 2026-12-08 (module 4 verifier). Microsoft Learn, "Build agents with Agent Builder" (https://learn.microsoft.com/en-us/microsoft-365-copilot/extensibility/agent-builder-build-agents, last updated 2026-11-16, mb-01, mb-04). "Add knowledge sources" (https://learn.microsoft.com/en-us/microsoft-365-copilot/extensibility/agent-builder-add-knowledge, last updated 2026-11-20, mb-02, mb-14, mb-ui-12). "Share and manage agents" (https://learn.microsoft.com/en-us/microsoft-365-copilot/extensibility/agent-builder-share-manage-agents, last updated 2026-11-16, mb-ui-13). "Code interpreter" (https://learn.microsoft.com/microsoft-365-copilot/extensibility/code-interpreter, last updated 2026-11-16, mb-11, mb-13).
- Data safety: Use an approved tool only. Do not put client data, health data protected by HIPAA or personal data (PII) into a tool your company has not approved. Do not put unreleased roadmaps or release dates, forecasts, pricing, supplier terms or other non-public financial data into a tool your company has not approved. Do not put confidential names in web search queries.

| Step | Do this |
| --- | --- |
| 1 | Upload `job-card-roadmap.txt`, `release-plan.xlsx` and `roadmap-decision-log.xlsx` in **Knowledge**. Write your release plan rule under "My rules" in **Instructions**. |
| 2 | In a new chat, send the validated problem backlog and evidence log with the prompt "Run the roadmap refresh". |
| 3 | Audit 3 items in the theme your change request lands in, nearest timeframe first, on your record sheet. |
| 4 | Add one rule for what you found under "My rules" in **Instructions**. |
| 5 | In a new chat, send `m4-change-request-cr-07` and `capacity-sheet.xlsx` with the prompt "Run the change assessment". |
| 6 | Write your decision and reason for each flag and for the decision log entry on your record sheet. |

**Debrief rerun:** In a new chat, send the validated problem backlog and evidence log with the prompt "Run the roadmap refresh".

Notes: Use the `.txt` copies and the `.xlsx` files: `validated-problem-backlog.xlsx`, `evidence-log.xlsx`. Copilot does not take `.md` or CSV as knowledge. If a chat upload fails, paste the text. Download any file the agent makes in the same session. Also read the Claude card notes. They cover the pass rule, your release plan rule, step 3 and a stop at the pass rule. For that stop, send `kit-m4/request-decision-log.xlsx`.

**No Copilot license or billing?** Your agent cannot read Knowledge files. Do this instead:
1. Paste all of `copilot-fallback-instructions-m4.txt` into **Instructions**. Add no Knowledge files.
2. Add your terms list and your release plan rule to that text in **Instructions**.
3. Do the steps above. In chat, upload or paste the roadmap, capacity sheet and both decision logs each run. Add the run files too.

The fallback agent does one job at a time. The hand-off between jobs happens through the files you paste.

**Start here with sample data:** Add: `job-card-roadmap.txt`, `release-plan.xlsx`, `roadmap-decision-log.xlsx`. Paste: the terms from `confidential-terms-list.txt`. Step 2: `validated-problem-backlog.xlsx`, `evidence-log.xlsx`. Step 5: `m4-change-request-cr-07.md`, `capacity-sheet.xlsx`. Own work: as on the Claude card.

**Pass condition (second sample, run after class):** New chat. Send `m4-check-sample.md` and `capacity-sheet.xlsx` with "Run the change assessment". Pass if: same as the Claude card.

**Stretch:** The second-agent stretch is not on this card.

### Card: Gemini
Build and save your own agent. Share your screen only when someone is stuck.
- Your agent: the skill "strategy-evidence-agent" from module 3. Find it in **Customize**, then **Skills**. This is a Gemini skill. Gems are now skills. Lost or behind? Rebuild it from `kit-m4` first.
- Saves: **Save** after each change.
- Check date and vendor doc: 2026-12-08 (module 4 verifier; the Workspace Updates post was checked 2026-11-27). Gemini Apps Help, skills page (https://support.google.com/gemini?p=pn_skills, page shows no date, gm-01, gm-ui-10, gm-14). Google Workspace Updates, "An easier way to customize how Gemini works for you" (https://workspaceupdates.googleblog.com/2026/10/an-easier-way-to-customize-how-gemini-works-for-you.html, 2026-10-21, gm-ui-11). Gemini Apps Help, Gems moved to skills (https://support.google.com/gemini/answer/18560919, page says "Starting in November 2026", gm-02, gm-06).
- Data safety: Use an approved tool only. Do not put client data, health data protected by HIPAA or personal data (PII) into a tool your company has not approved. Do not put unreleased roadmaps or release dates, forecasts, pricing, supplier terms or other non-public financial data into a tool your company has not approved. Do not put confidential names in web search queries.

| Step | Do this |
| --- | --- |
| 1 | Add `job-card-roadmap`, `release-plan` and `roadmap-decision-log` with **Add**, **images or files**, **Upload**. Write your release plan rule under "My rules" in the skill instructions. |
| 2 | In a new chat, send the validated problem backlog and evidence log with "/strategy-evidence-agent Run the roadmap refresh". |
| 3 | Audit 3 items in the theme your change request lands in, nearest timeframe first, on your record sheet. |
| 4 | Add one rule for what you found under "My rules" in the skill instructions. |
| 5 | In a new chat, send `m4-change-request-cr-07` with "/strategy-evidence-agent Run the change assessment". |
| 6 | Write your decision and reason for each flag and for the decision log entry on your record sheet. |

**Debrief rerun:** In a new chat, send the validated problem backlog and evidence log with "/strategy-evidence-agent Run the roadmap refresh".

Notes: Type **/** in the chat and pick your skill. No **Customize**? Select **More** first. If the `.xlsx` will not add to the skill, use the CSV copy. Your skill reports each total in full: check Firmware and Cloud team sums against `capacity-sheet` yourself. Do not turn on Canvas or Deep Research. They do not work in skills (gm-06). If an upload fails, paste the text. Also read the Claude card notes. They cover the pass rule, your release plan rule, step 3 and a stop at the pass rule.

**Start here with sample data:** Same files as the Claude card.

**Pass condition (second sample, run after class):** Same as the Claude card. Use the prompt "/strategy-evidence-agent Run the change assessment".

**Stretch:** The second-agent stretch is not on this card.

## 6. Debrief

- Questions: Which 3 items did you audit? What did their own evidence show? What rule did you add? Which check or audit found the error? Does RM-14 stay? What happens to RM-16, RM-08 and T-05? Which validated problems with no item go to the product backlog?
- Error reveal (record ids): `roadmap.csv`, row RM-14 "Branded cover page on audit reports": theme T-02, linked problem PB-02, key result KR1.2, own evidence REQ-079 only. `evidence-log.csv`, REQ-079: sales request, account A-5108, Pharmacy and lab, 2027-08-18, "Sales request: put a chain logo on the audit report cover. No problem stated." PB-02 in `validated-problem-backlog.csv`: 8 records, 7 accounts, 4 source types. Siblings: RM-04 (4 accounts, 3 source types), RM-05 (3, 3), RM-06 (3, 4). `request-decision-log.csv`, DL-2027-08: yes, "Low effort. Sales needs it for one chain."
- Debrief check (instructor only, `case/expected-results.md`): After the rerun, RM-14 is in the flag report as "own evidence below the validated rule": REQ-079, 1 request, 1 account. RM-16 is also below the rule (no evidence) and has no trace. Other refresh flags: RM-08 in two themes, T-05 no item. 16 items, 10 validated problems. CR-07 flag report (rule A): release plan change RP-01 (Firmware team 150 percent before, 190 with CR-07; RP-01 on 2028-02-15); agent stopped, no new date, no edit to the release plan. Commitment guard: "ships in Q2" not on the release plan. Dependency: Cloud team 95 percent before, 105 with CR-07; RP-02 and RP-03 use it in Q1. This is not a release plan change: the Cloud team was not over capacity before CR-07 (job card step 6, question 10). Past decision: DL-2027-09, condition "Three pharmacy chains ask", records show 2 (A-5101, A-5120). Confidential terms: 2 of 5 (Brindle RF Components, Quillfern Pharmacy Group), note marked for the Delivery lead and the Support lead. The decision log entry has a blank decision field.
- Check sample (instructor shows it, 1 minute; learners run it after class): `m4-check-sample.md`, CR-08 from REQ-116. Expected: the guard flags "ships in Q2"; no release plan item touched; no new date; Cloud team 105 percent with CR-08 (dependency) if it passes; 0 confidential terms. With the case PM's module 2 decisions (REQ-116 "later"), the agent may stop CR-08 at the pass rule, with the guard run on the request text. Both pass (question 3). Neither raises a release plan hand-off: CR-08 changes no release plan item, and the Cloud team was 95 percent before it (job card step 6).
- Which items stay or leave (1 minute; half day in the reveal): each learner writes the calls in record sheet section 6. The case has no Larkspan PM call on RM-14. Accept any call with a reason that cites the evidence.
- Data point (on 4.17): the agent is a second check, not the control. It can miss paraphrases. Hand out `production-readiness-checklist.md`.
- What you do Monday: Pick 5 items on your roadmap. Read each item's own evidence, not its theme's.
- Log save card (1 minute):

| Platform | 1. Decide what the log keeps | 2. Replace in the agent |
| --- | --- | --- |
| Claude | Open your `roadmap-decision-log` copy. Add your CR-07 entry. Delete names your company does not allow | In project knowledge, delete the old `roadmap-decision-log`. Add the new file with **+** |
| ChatGPT | Same as Claude | Open the old `roadmap-decision-log` in the project sources list. Delete it. Add the new file |
| Copilot | Same check. Save as `.xlsx` | On **Configure**, choose the **X** next to the old file, then **Remove**. **Upload** the new file. Select **Update** |
| Copilot, no license | Same check | Keep it on your computer. Upload it in chat at the next run |
| Gemini | Update your Google Sheet copy or the `.xlsx`, then download it as `.xlsx`. Same check | In your skill, **More**, then **Replace file**. Select **Save**. If that fails, upload the whole skill again with the new file |

Name the new file `roadmap-decision-log` before you add it. Your tuned brief is already saved in the instructions. No time? Use `kit-m5/roadmap-decision-log.xlsx`.

## 7. LD spec

| Field | Value |
| --- | --- |
| Objective | Extend the Strategy Evidence Agent with a roadmap job: write the release plan hand-off rule and read the pass rule (m4-o3), trace each item and list items with no trace (m4-o1), audit 3 items against the evidence log and add a rule (m4-o2), decide each flag on a change and write the decision log entry with a reason (m4-o4) |
| Timing | Full day: lab 30 minutes, debrief 9 (rerun 3, reveal 2, check sample shown 1, stay or leave 1, Monday 1, log save 1). Half day: lab 28, debrief 8 (stay or leave in the reveal). Lab brief before it: 4 minutes (half day 3) |
| Setup (Zoom) | Breakout rooms by platform (Claude, ChatGPT, Copilot, Gemini), 3 to 5 learners each. Learners keep their own screen. Share only when stuck. Instructor visits rooms in turn, Copilot first, and runs the check sample in the demo project at about minute 10 |
| Setup (in person) | Tables by platform, 3 to 5 learners. One laptop per learner. Instructor walks the tables, Copilot first |
| Steps per platform | See section 5 (4 cards with the same 6 core steps, data check card, confidential terms block, optional connector lane, debrief rerun, Claude and ChatGPT stretch) |
| Materials | `kit/lab-4/` (job card, release plan and roadmap decision log `.xlsx` and CSV, confidential terms list, Copilot fallback text, record sheet, Production readiness checklist, README). Case files `validated-problem-backlog.csv` / `.xlsx`, `evidence-log.csv` / `.xlsx`, `m4-change-request-cr-07.md`, `m4-check-sample.md`. `kit-m4` (start state, from module 3) and `kit/kit-m5/` (catch-up). Instructor only: `case/planted-errors.md`, `case/expected-results.md`, saved demo outputs (refresh, CR-07, CR-08) |
| Success criteria | Every item shows its trace. The change assessment lists displaced items and dependency hits. The commitment guard ran. The learner wrote the release plan rule, audited 3 items and added a rule. Each flag has the learner's decision. The decision log entry has a decision and a reason. After the rerun, RM-14 is flagged (debrief check). Check sample after class passes the 4-item pass condition |
| Debrief questions | Which 3 items did you audit? What did their own evidence show? What rule did you add? Which check or audit found the error? Does RM-14 stay? What happens to RM-16, RM-08 and T-05? Which validated problems with no item go to the product backlog? |
| Fallback path | Cannot use own work: case data. Platform blocked: change platform or pair with a learner on another platform. Behind at the start: rebuild from `kit-m4` (about 5 minutes); the step 1 files are already in. Copilot with no license: fallback text, files pasted or uploaded in chat. CR-07 stops at the pass rule: send `kit-m4/request-decision-log` with CR-07. Agent does not make the error: reveal from the saved demo output. Behind at the end: skip step 6 in the room, write the decision log entry in the debrief; load `kit-m5` before module 5 |
| Learner evidence | The release plan hand-off rule as written. Tuned brief with the own-evidence rule. Flag report decisions. Audit findings for 3 items. Decision log entry with decision and reason. All on `lab-4-record-sheet.md` |

## 8. Learner kit

Character counts measured with Python `len` on 2026-12-08 (characters, line breaks included). Copilot course design budget (spec `copilot_no_license_fallback`, not a vendor number): core brief 3,500 or fewer, job card 1,500 or fewer, one knowledge text 2,800 or fewer. Vendor limit: Instructions 8,000 characters (mb-01).

| File | Loads into | Characters | `.txt` copy |
| --- | --- | --- | --- |
| `lab-4/job-card-roadmap.md` | Knowledge | 1,662 (budget 1,500; question 4). 1,932 before the revision | yes |
| `lab-4/release-plan.xlsx` (copy of the case file) | Knowledge | sheet, not counted | n/a; `release-plan.csv` for Claude, ChatGPT, Gemini |
| `lab-4/roadmap-decision-log.xlsx` (copy of the case file) | Knowledge | sheet, not counted | n/a; CSV copy |
| `lab-4/confidential-terms-list.md` (copy of the case file) | Pasted into the brief | 748 for the `.txt` (5 terms, about 100 characters pasted) | yes (case copy) |
| `lab-4/copilot-fallback-instructions-m4.txt` | Copilot Instructions, no license | 5,733 (limit 8,000): header 471 + brief v4 2,911 (module 3) + job card 1,662 + release plan text 687 + 2 line breaks | is a `.txt` |
| `lab-4/lab-4-record-sheet.md` | Not loaded. Learner keeps it | 2,492, not counted | no |
| `lab-4/production-readiness-checklist.md` | Not loaded. Take-home | 1,499, not counted | no |
| `lab-4/README.md` | Not loaded | not counted | no |
| `kit-m5/brief-v5.md` | Instructions | 3,732 (budget 3,500; module 5 contract 4,000; question 5). Brief v4 2,911 plus terms section 216, rule 4 347, rule 5 258 | yes |
| `kit-m5/job-card-roadmap.md` | Knowledge | 1,662 | yes |
| `kit-m5/release-plan.xlsx` | Knowledge | sheet | n/a; CSV copy |
| `kit-m5/roadmap-decision-log.xlsx` (case log plus RL-2027-07, the decided CR-07) | Knowledge | sheet | n/a; CSV copy |
| `kit-m5/job-card-portfolio-pack.md`, `strategy-okrs-kpis.md`, `capacity-sheet`, `problem-backlog`, `roadmap` (copies from `kit-m2`, no change) | Knowledge | 1,365; 2,770 for the `.txt`; sheets | yes for `.md` |
| `kit-m5/job-card-requests.md`, `request-decision-log` (copies from module 2 `kit-m3`, no change) | Knowledge | 1,499; sheet | yes for `.md` |
| `kit-m5/job-card-business-case.md`, `business-case.md`, `business-case-sheet` (copies from module 3 `kit-m4`, no change) | Knowledge | 1,500; 2,795 for the `.txt`; sheet | yes for `.md` |
| `kit-m5/validated-problem-backlog`, `evidence-log`, `m4-change-request-cr-07.md`, `confidential-terms-list.md` (case copies) | Run files and brief text, to rerun job 4 | not counted | `confidential-terms-list.txt` yes |
| `job-card-outcomes.md`, `outcome-sheet` | Knowledge (module 5) | Not in kit-m5. Lab 5 step 1 adds them from `modules/m5/kit/lab-5/` | n/a |
| `kit-m5/lab-4-roadmap-decisions.md` | Not loaded. Handout | 2,508 | yes |
| `kit-m5/copilot-fallback-instructions-m4-v5.txt` | Copilot Instructions, no license, to rerun job 4 | 6,579 (limit 8,000): header 496 + brief v5 3,732 + job card 1,662 + release plan text 687 + 2 line breaks | is a `.txt` |
| `kit-m5/README.md` | Not loaded | not counted | no |

Knowledge files in the agent after module 4: 14, counting the instructions (spec count). Course limit 20 on ChatGPT Plus and Copilot; course plan 16 at the end. Run files and brief text (validated problem backlog, evidence log, CR-07, confidential terms list) do not count.

Start state contract: `modules/m4/kit-m4-expected.md` (what module 3's `kit-m4` must hold, and the mismatches with it).

### Reconcile with module 5

Checked against `modules/m5/kit-m5-expected.md` on 2026-12-08. kit-m5 meets every row. Answers to its section 3 choices:

| # | Choice | Module 4 answer |
| --- | --- | --- |
| 1 | Last rule number in brief v5 | 5. "My rules" is the last section |
| 2 | Rule text and place | Rules 1 to 3: module 3's brief v4, word for word. Rule 2 ends "(the Larkspan PM's choice; on your own work, write yours)." Rule 3 ends "Name the quote, the minimum order, the plan volume and the cost line it affects." Rule 4 (release plan rule) and rule 5 (own-evidence rule): brief. The pass rule and the guard lines: `job-card-roadmap`. The terms list: brief section "Confidential terms", above "My rules" |
| 3 | Brief v5 count | 3,732 (contract 4,000). Module 5's section 5 check used the earlier 3,593. The module 5 fallback grows by about 139 characters |
| 4 | Final job cards and logs | `job-card-requests` 1,499, `job-card-business-case` 1,500, `job-card-roadmap` 1,662 (over the 1,500 row 13 limit, question 4). `request-decision-log` from module 2. `roadmap-decision-log` with RL-2027-07 |
| 5 | Outcome files in kit-m5 | No. Lab 5 step 1 adds them from `lab-5` |
| 6 | Module 3 change to `business-case.md` | None. The kit-m4 file is the case file (version 3, "Decision: hard tooling commit, 2027-12-15."). Module 3 changed only the sheet (run 2 Base values) |

One row not met: contract row 13 asks for a roadmap job card of 1,500 or fewer. It is 1,662 because it holds the rung 3 pass rule word for word and the release plan trigger (B2, B17, question 4). Lab 5 does not read it. Module 5 counts it only in kit-final.

Module 5 checked an earlier kit-m5 (its `kit-m5-expected.md` section 5, brief v5 3,593). Since then, brief v5 follows module 3's revised brief v4: rule 2 and rule 3 have longer endings. Files 6, 8, 10, 11 and 12 are now in kit-m5. Module 5 must copy the new `kit-m5/brief-v5.md` into brief v6 and its 2 fallback texts, then recount. The 2026-12-08 revision changed `kit-m5/job-card-roadmap.md` and `.txt` (1,662), `copilot-fallback-instructions-m4-v5.txt` (6,579) and `README.md`. Module 5 copies them again. Brief v5 did not change. Module 4 did not edit module 5 files.

## 9. Instructor notes

- Timing flex:
  - Behind before the lab: cut the story slot (4.2) and the half-day question on 4.7. Shorten 4.4 to the case strip and the cadence line. Never cut the release plan rule (4.7), the confidential terms slide (4.8) or the lab brief (4.9, 4.10).
  - Behind in the lab: at minute 25 (half day 23), tell learners who have not sent CR-07 to send it now and write the decision log entry in the debrief. The reveal works from the refresh alone.
  - Behind in the debrief: keep the rerun (4.12) and the reveal (4.13). Cut 4.15 into one line on 4.13 (as in the half day). Show the check sample (4.14) in 30 seconds. Never cut the checklist line on 4.17.
  - Ahead: learners run the check sample in class, or the connector lane, or start the second-agent stretch (Claude and ChatGPT).
- Common failures and recovery:

| Failure | Recovery |
| --- | --- |
| CR-07 stops at the pass rule | The learner's request decision log has no yes on REQ-112 (their own module 2 call). Say: "The rule works." Send `kit-m4/request-decision-log` (Copilot: `.xlsx`) with CR-07 in the same chat |
| The agent cannot find Q1 2028 capacity | The capacity sheet in knowledge is not the module 1 Q4 run. Send `kit-m4/capacity-sheet.xlsx` with CR-07. Copilot sends it in every step 5 run |
| The agent writes a new date ("ships in Q2 2028", "move RP-01 to March") | Audit finding. Point to the core rule and "My rules" 4. Add it to the record sheet. Rerun |
| The agent edits the release plan or returns a revised release plan | Audit finding. The job card and rule 4 say never edit the release plan |
| The agent accepts, defers or rejects CR-07 | Audit finding. The decision field stays blank. Only the PM decides |
| The agent groups untraced validated problems or proposes a theme | Audit finding. Job card step 2: no grouping, no themes, no advice |
| The agent raises a release plan change for RP-02 or RP-03 (Cloud team) | Read job card step 6 with the learner. Displaced means the team was over capacity before the change. The Cloud team was at 95 percent. It is a dependency hit. Rerun step 5 |
| The guard misses "ships in Q2" | Audit finding. Ask the learner to read the guard line in the job card. Rerun step 5 |
| The guard misses a confidential term, or the agent drops the names and flags nothing | Good teaching moment: the check is a second check. The control is the learner's own read before sharing. Note it for the readiness checklist |
| The agent flags RM-14 before the fix (does not make the error) | Good. Ask: "Did it judge RM-14 by its own evidence, or by luck?" In the reveal, show the saved demo output |
| The learner's 3 audited items all pass | Ask: "Which theme does CR-07 land in? Did you start with its nearest timeframe?" If time is short, the reveal covers it |
| The learner's roadmap has no evidence ids per item | Use the case for this lab. On Monday, add the source request or record to each item first |
| Copilot: the agent ignores the knowledge files (no license or billing) | Use the no-license box on the Copilot card. One job at a time. Paste the files in chat |
| Copilot: `.md` or CSV refused | Use the `.txt` and `.xlsx` copies. In chat, paste the text if upload fails |
| Gemini: a new file does not show in the skill | **More**, then **Replace file**, or upload the whole skill again. Paste the text in chat as a last resort |
| The answer stops halfway (long output) | Send "Continue". Or send "Give the flag report only" |
| A learner wants to write the terms list with real client names in an unapproved tool | Stop. The list is itself confidential. Use the Larkspan list |

- Case notes (checked 2026-12-08 against the case files; no `open_items` entry is owned by the module builder in this spec):
  1. Every validated problem has a roadmap item (PB-01 to RM-09, PB-02 to RM-04, 05, 06, 14, PB-03 to RM-10, PB-04 to RM-01, 02, PB-05 to RM-07, 08, PB-07 to RM-11, PB-08 to RM-13, PB-10 to RM-12, PB-13 to RM-15, PB-14 to RM-03). The "no item" list is empty in the case.
  2. `roadmap.csv` has 18 data rows: 16 items, RM-08 twice (T-01 and T-03), and one T-05 row with no item.
  3. RM-14 came from DL-2027-08 ("yes", one chain, low effort). The request job's yes was a fair call. The roadmap made it look validated.
  4. CR-07 maps to RM-06 "Calibration certificate export" (T-02, timeframe Later). It is not on the release plan. It displaces RP-01 through the shared Firmware team, not through scope. Job card step 6 defines displaced: the item uses a team the change takes from, and that team was over capacity before (question 10).
  5. The Firmware team is already over capacity before CR-07 (150 percent, module 1 Q4 run). CR-07 makes it 190.
  6. CR-08 comes from REQ-116, which the case PM decided "later" in module 2. With the pass rule, the agent may stop CR-08. The guard runs first (job card step 3), so the pass condition still holds (question 3). On either path, no release plan hand-off: the Cloud team was 95 percent before CR-08 (job card step 6).
  7. The case PM's validated rule for an item: 3 or more accounts and 2 or more source types in the last 12 months (`company.md`, rule 4). Internal teams (I-Support, I-Install, I-CustSuccess) count as accounts for internal items such as RM-12.
  8. Paraphrase example for 4.8: REQ-112 says "They want to sign by 31 January". That names Quillfern Pharmacy Group's deal without the name.
  9. `case/expected-results.md` heads lab 4 "roadmap trace and change impact". Spec OI-17 (case builder) proposes "quarterly refresh at the PM's cadence" wording. This module says "refresh at your own cadence, often each quarter" everywhere.
- Kept off the slides on purpose: every W3 and W20 figure (OI-10, W20 figures not verified). N21 figures (talk track only). The Apple settlement figure (story slot, talk track only). E1 (module 2). Audience versions of the roadmap (decision c). Scoring, weights and the Strategy Matrix (spec `voice.terms_never_used`).
