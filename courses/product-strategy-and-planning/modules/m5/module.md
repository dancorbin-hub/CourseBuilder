# Module 5: Outcomes, not output: the monthly check against the business case

Course: Advanced AI for Product Strategy and Planning (`product-strategy-and-planning`). Stage 3 draft by the module builder, 2026-12-08. Revised once, 2026-12-08, after the consistency and verifier reports (`revision-notes.md`). Last module. It also holds the course close (section 10). Built from `spec.yaml` (Gate 2, approved 2026-11-27; module 5 entry, `course_close`, `course_agent`, `autonomy_ladder` rung 3 plus, `planted_error_fade`, `module_arc`, `data_safety_note`, `platform_minimums`, `google_sheet_option`, `stretch_scope`, P3), `outline/development-brief.md`, `outline/gate-2-decisions.md` (rows 1 to 17), the case files for lab 5, the approved module 1 (`modules/m1/`, Gate 3 decisions D1 to D8) and the approved Market Research module 5 as the practice model (no slide or content copied). Case year 2027. Real source and vendor dates stay 2026.

Modules 2 to 4 are built in parallel with this one. Module 5 starts from kit-m5, the state after module 4. This draft defined that start state from the spec and the case in `kit-m5-expected.md`. Module 4 delivered kit-m5 in `modules/m4/kit/kit-m5/` on 2026-12-08. The module 5 builder checked it against the contract on 2026-12-08: it matches (`kit-m5-expected.md`, section 5). Revised 2026-12-08 after modules 2 to 4 were revised and kit-m5 was final: brief v6 and both Copilot fallback texts were rebuilt from the final brief v5, and the kit-final jobs 1 to 4 files were recopied byte for byte (`revision-notes.md`).

## 1. Summary

| Item | Value |
| --- | --- |
| Workflow row and bottleneck | sp-wf-10. Track realized outcomes against the business case and OKRs each month, and flag measures that are off track for the PM's investment review (retitled per PS-14). Bottleneck: after approval, results are not compared with the business case baseline. Reports rely on manual status updates, and output measures stand in for outcomes (W23, public sector guidance, "warning signs include"; W1 in words only until W2 is opened, OI-10). Gap: no product-team source, so no statistic and no frequency word. The spec text says "few teams"; no source supports it (question 12, change 6) |
| Framework category and focus area | Business. Business Outcomes |
| Capability Standards (as in spec) | Confirmed by Dan (Gate 2 Q2). Skill 2.3 Business Case Development. Competency 2.3E Success Definition and Measurement. Box role: Business Outcomes has no primary skill; 2.3 is secondary (workbook) |
| Rung | 3 plus, Monthly run across jobs. The agent reads the module 3 baseline and the module 1 OKRs. The PM reads only the flag report and audits 2 measures. The run measures results. It changes no priority |
| Minutes (full day / half day) | 55 / 50. Course close after it: 15 / 10 (section 10) |
| Slides | 18: module 14 (5.1 to 5.14; 5.13 hidden in the half day) and course close 4 (C.1 to C.4). Card test sheet: `card-test.md` |
| Instructor-led / hands-on (minutes, %) | Full day 22 / 33 = 40% / 60% (7 + 8 + 7 = 22; 25 + 8 = 33). Half day 20 / 30 = 40% / 60% (6 + 7 + 7 = 20; 23 + 7 = 30). Inside the 40/60 rule (plus or minus 5 points). Course close: 5 / 10 (half day 4 / 6), as the spec sets it |
| Planted error and warning level | Output counted as outcome. The business case outcome is "active paid Probe X sites". The agent reports it on track from PX-1 "Probe X paid sites shipped" (units invoiced to resellers), because the metric names match. Each value has a source and a label, so the checks pass. Warning: none (last lab). No warning box, no hint, no audit hint |
| Learner evidence | Off-target range and hand-off rules (the rule line written in step 2). Outcome-or-output rule written in the debrief. Flag report decisions. Audit findings for 2 measures. Tuned brief after the debrief. Investment review note with keep, change or stop and a reason. All on `lab-5-record-sheet.md` |
| Agent after this module (files) | Instructions: brief v6 (rules 1 to 7 in the draft). Knowledge: 16 files counting the instructions (spec `knowledge_file_budget`): 5 job cards and 10 case files. Take-home: `kit/kit-final/` |
| Course aha (Gate 2 decision 7) | Closing echo of the module 1 Firmware 200 percent finding. Module 1: every per-program check passed, and the team total was 200 percent. Module 5: every value had a source and a label, and the outcome was not measured. Said on slide 5.10 |

### Start state (the agent after lab 4)

This is the state module 5 assumes. Module 4 delivers it in `modules/m4/kit/kit-m5/`. The contract is `kit-m5-expected.md`.

| Part | State after lab 4 | Status |
| --- | --- | --- |
| Instructions | Brief v5 from module 4 (`modules/m4/kit/kit-m5/brief-v5.md`, 3,732 characters): brief v4 from module 3 plus the confidential terms and "My rules" 4 and 5 | Checked 2026-12-08: the core rule has "an investment change", "Rules the PM sets" is word for word, "My rules" is the last section. Rechecked on the final kit-m5 (revision, 2026-12-08) |
| Knowledge, read by lab 5 | `business-case` (module 3: the outcome line and the outcome path), `strategy-okrs-kpis` (module 1: KR1.2, KR2.1, KR2.2, KR3.1) | Must stay word for word (contract section 2) |
| Knowledge, not read by lab 5 | 4 job cards, `capacity-sheet`, `problem-backlog`, `request-decision-log`, `roadmap`, `business-case-sheet`, `release-plan`, `roadmap-decision-log` | Modules 2 to 4 set them |
| Count | 14 knowledge files counting the instructions. Lab 5 adds 2. 16 at the end | Spec G2-PF-06 |

### Slide minutes check

| Arc step | Slides | Full day | Half day | Mode |
| --- | --- | --- | --- | --- |
| Why this matters: shipped is not success, outcome versus output, theme | 5.1 to 5.3 | 1 + 3 + 3 = 7 | 1 + 3 + 2 = 6 | Instructor-led |
| Live demo | 5.4, 5.5 | 6 + 2 = 8 | 5 + 2 = 7 | Instructor-led |
| Build pattern and lab brief | 5.6 to 5.8 | 2 + 2 + 3 = 7 | 2 + 2 + 3 = 7 | Instructor-led |
| Lab 5 | 5.9 | 25 | 23 | Hands-on |
| Debrief | 5.10 to 5.14 | 2 + 1 + 3 + 1 + 1 = 8 | 2 + 1 + 3 + 0 + 1 = 7 | Hands-on |
| Total | 14 slides | 55 (22 + 33) | 50 (20 + 30) | |

Debrief split against the spec arc: reveal 2 (5.10), fix the brief 1 (5.11), check sample 3 (5.12), keep, change or stop 1 (5.13), what you do Monday 1 (5.14). Half day: the spec drops the separate keep, change or stop minute and puts it into the reveal. Slide 5.13 is hidden in the half-day deck; its key line moves into the 5.10 talk track. The half day takes 1 minute from 5.3 and 1 from the demo (5.4) to fit the arc (6, 7, 7). The debrief is the first place to trim if time is short (Gate 2 decision 4). The spec module 5 arc has no log save card (B9). Course close slides C.1 to C.4 are in section 10.

### Builder decisions inside the spec

| # | Decision | Why |
| --- | --- | --- |
| B1 | Step 2 writes one rule line under "My rules": the off-target range, the number of months and the "no change" value | Spec card step 2 names the range and months. The third hand-off rule ("an outcome with no change while its outputs grow") needs a "no change" value the PM sets, and the check sample pass condition tests it (`expected-results.md`: "less than 1 point in 2 months"). One line stays one action. See question 5 |
| B2 | Lab 5 rules go under "My rules" in the brief, named "Outcome job: ...", not numbered | Same place as module 1 B1 (one action on all 4 platforms). Modules 2 to 4 are built in parallel, so the rule number is not known. Brief v6 in kit-final numbers them |
| B3 | The demo runs October only, with the prompt "Run the outcome job for October 2027", and reads only the flag report | Spec demo: "Run October ... Read only the flag report". A one-month run cannot fire the 2-month rule, so the flag report shows only OS-4. Reading only the flag report is the rung 3 plus habit, and the reveal shows its limit |
| B4 | The instructor does not open or comment on the OS-1 row in the demo | With the error, OS-1 shows "on track" from PX-1. Any comment gives the error away. The saved rehearsal output is the reveal backup |
| B5 | Slide 5.3 defines outcome and output with Larkspan key results (KR2.1, KR3.1) as outcomes and generic outputs (a release shipped, a feature launched). No Probe X example, no trials example | Probe X is the lab error. Cloud trials is the check sample. Neither can be the example before the lab |
| B6 | The record sheet audit table has neutral columns: measure, metric id the agent used, what I checked (file and line), what I found, value, source and date, my finding | Fade level none: no audit hint. The columns do not say which file or which field to read, and do not name a measure or a metric. Revised 2026-12-08: the columns "what the business case says" and "what the metric definition counts" were the finding method in `planted-errors.md`, so they were removed (consistency must fix 5) |
| B7 | Card step 5 keeps the spec text: "the outcome named in the business case, and one other" | Spec card step and objective m5-o3. It says where to start, not what is wrong. See question 8 |
| B8 | The investment review note (step 6) is written in the lab, before the reveal. Slide 5.13 asks "Did your audit change your note?" | Spec step order. A learner who audited OS-1 writes "change". A learner who did not finds out in the reveal that the note rested on an output. That is the lesson |
| B9 | No log save card in module 5. The course close (C.4) saves the outcome sheet and kit-final, with the keep decision | The spec module 5 arc has no log save step. The outcome sheet is the only new log. Same pattern Dan approved in Market Research module 5 |
| B10 | kit-final is released on the Learning Hub after slide 5.10, not with the workbook | Brief v6 and `lab-5-fix-rules.md` hold the lab 5 fix. Released before the lab, they are a full hint |
| B11 | No stretch step on any card. The cards say a monthly schedule is not verified. No schedule slide | Spec stretch: "Run each month on a schedule, only where verified". cl-sc-07, cg-06, mb-06, mb-07, gm-07 and gm-08 are all "not verified". CAW-AI owns the scheduled task setup slide. See question 4 |
| B12 | Connector lane: one optional card per platform, after the data check card, outside the 6 steps. It names a connector only where a dated vendor doc exists for that platform. ChatGPT Plus: none named | Gate 2 late items 13 and 14, spec `connector_lane`. Wording revised to the verifier findings F3, F4 and F8 (2026-12-08). See questions 3 and 13 |
| B13 | The Copilot no-license fallback holds brief v5, the outcome job card and a quoted excerpt of the business case outcome (6,324 characters, on the final module 4 brief v5). The strategy file goes in chat | The full business case (2,795) does not fit with brief v5 and the job card under 8,000 with room for the lab 5 lines. The excerpt quotes the case word for word |
| B14 | Story slot on 5.2 (spec: an executive team that celebrated a launch while the outcome measure did not move), optional, 30 seconds, skip path | The story is the module premise, not the planted error. It does not name a metric. See question 10 |
| B15 | Course close slides are new designs. C.1 shows the learner's brief "My rules" (not a table of labs). C.2 shows five decision fields. C.3 and C.4 have new titles | House rule 9: Market Research close slides "Five audits, five rules", "Five calls the agent never made", "Take it home: kit-final" and "Your Monday plan" are not repeated. See section 10, "No repeated slide" |

### Questions for Dan

Only what you must decide. Each has options and a recommendation.

| # | Question | Options | Recommended |
| --- | --- | --- | --- |
| 1 | **Start state before module 4 exists.** kit-m5 as listed in `kit-m5-expected.md`. Module 4 must match it | A: accept the contract; module 4 matches it. B: wait for module 4, then rebuild module 5 | A. Module 4 delivered kit-m5 on 2026-12-08. The final kit-m5 (after the module 2 to 4 revisions) matches the contract (`kit-m5-expected.md`, section 5). Lab 5 reads only the business case outcome and the OKRs from earlier modules |
| 2 | **Google Sheet template for the outcome sheet.** It does not exist. Cards show "[Google Sheet link: added before the card test]" | A: you make it in your Drive, as for the capacity sheet (module 1 D2). B: Stage 4 makes it | A. Check after "Make a copy" that columns M to Q keep their formulas |
| 3 | **Connector lane names.** Claude: Google Drive in chat (CL-E, dateModified 2026-12-06; org enable CL-F, 2026-12-07). Copilot: OneDrive or SharePoint as knowledge (MB-B, 2026-11-20). Gemini: Drive files in the skill (gm-05, 2026-11-16). ChatGPT: the "Connected apps" page names no plan, so the card names no connector for Plus. The verifier checked all 4 docs on 2026-12-08 (D2) | A: as drafted, each lane marked "not tested by the course team". B: name no connector on any card; a generic lane only. C: test each lane before naming it | A, with the verifier wording fixes (F3, F4, F8, done). Decide it together with question 13 |
| 4 | **Monthly schedule stretch.** No schedule feature is verified for this course | A: no schedule step and no schedule slide at launch; recheck before beta. B: research and verify now (Copilot scheduled tasks roll out from 2026-11-30, mb-07) | A |
| 5 | **"No change" value in step 2.** Spec step 2 names only the range and months. The third hand-off rule and check sample item 3 need a "no change" value | A: one rule line holds all three values (one action). B: keep the spec text; check sample item 3 then depends on the agent's own guess | A. Needs change 2 |
| 6 | **Brief over the 3,500 course budget.** Brief v5 (module 4) is 3,732 and brief v6 is 4,186 characters. Limit 8,000 (mb-01). Fallback texts 6,324 and 6,800 | A: accept. B: shorten the rule texts | A. Rules 1 to 5 are the final module 4 text; recount if Gate 3 of modules 2 to 4 changes them |
| 7 | **kit-final assembly.** kit-final now holds byte copies of the jobs 1 to 4 files from the final module 4 `kit-m5` (recopied 2026-12-08): 3 job cards, business case, business case sheet, problem backlog, request decision log, roadmap, release plan, roadmap decision log | A: keep the copies; the coordinator recopies and recounts after Gate 3 of modules 2 to 4. B: remove them until those gates | A |
| 8 | **Card step 5 points to the business case outcome** in a no-hint lab ("the outcome named in the business case, and one other") | A: keep the spec text. It teaches the habit "always audit the measure the case was approved on". B: random pick of 2 "on track" measures (needs a spec change) | A. The record sheet audit columns are now neutral (B6, revised), so step 5 is the only pointer |
| 9 | **No log save card in module 5.** The course close (C.4) saves the outcome sheet with the keep decision, and kit-final | A: accept. B: add a 1-minute log save slide and cut the Monday minute | A. Needs change 3 |
| 10 | **Story slot (5.2).** No story is written, to avoid an invented client story | Supply one real story, or leave it optional with the skip path | Leave optional, as module 1 D8 |
| 11 | **Case wording (instructor file).** `expected-results.md` lab 5 says "For OS-3, lower is better, so a negative gap (fewer days than target) is good". The sheet (note in A4) reverses the sign, so a negative gap is worse than target. OS-3 actuals (2.35, 2.29) are more days than target. The result "ok" does not change | A: case builder fixes the sentence (fingerprinted file). B: leave it; instructor notes explain | A. Needs change 1 |
| 12 | **Slide 5.2 "few teams" claim (verifier M1).** The spec bottleneck says "After approval, few teams compare results with the business case baseline." No source gives a frequency. W23 names "no comparison to the business case baseline" as a warning sign only. The slide and talk track now ask the question ("who compares results ...?") and cite the warning sign. The spec still has the old words | A: change the spec bottleneck to "After approval, results are not compared with the business case baseline" (change 6). B: keep the spec words, and present "few teams" on the slide as the view of the Pragmatic instructor team. Only if the team holds that view; it needs your confirmation and a ledger note on sp-wf-10. C: find a 2026 primary source first | A. It matches what W23 supports, and the slide no longer needs a frequency |
| 13 | **Connector naming rule for labs 3 to 5.** Module 4 (and module 3) names no connector: "no dated vendor doc in the course platform matrix". Module 5 names one per platform where a dated vendor doc exists (question 3). The spec rule is the same for all 3 labs (`connector_lane.naming`), so the cards disagree | A: one rule for labs 3 to 5: name a connector only on platforms with a verified, dated matrix row (Claude, Copilot, Gemini after change 5; ChatGPT none). The coordinator aligns modules 3 and 4. B: name no connector on any lab 3 to 5 card until the card test runs each lane; module 5 goes back to a generic lane. C: leave modules 3 and 4 generic and name connectors in module 5 only | A. The verifier checked the docs (D2), the spec rule allows it, and one rule across labs is easier to teach. If you choose B, module 5 takes the module 4 lane text |
| 14 | **"Project coordinator" switch on the Claude rebuild path (verifier F5).** On Team and Enterprise with the beta, **+ New Project** can show a **Project coordinator** switch (CL-A, CL-D). The rebuild card is in approved `modules/m1/kit/kit-m1-template/README.md` | A: add "If you see **Project coordinator**, turn it off." to the module 1 rebuild card (change 8). B: leave it; the card test checks it first (card-test.md, Claude proof item) | A. Same item as module 4 F3. One line, and the vendor doc names the switch |

Information only, no decision:
- The standard data safety text and data check question 2 have sentences over 20 words. They stay word for word (as in module 1).
- Half day: slide 5.13 is hidden. Its key line (the case PM's note) is in the 5.10 talk track.
- Gemini labels from the undated skills page stay under module 1 D7, with the 2026-12-08 check date (verifier D1). The card test confirms them.
- Spec `planted_error_fade.rule` puts the pass condition on the lab brief slide. Slide 5.8 gives a pointer to the card, as module 4 does (consistency Consider 5). Tell us if you want the full pass condition on the slide.
- The PRD asks for a story slot to be optional. The 5.2 talk track works without it.
- Cross-module (for the coordinator, not a module 5 change): brief v6, both Copilot fallback texts and the kit-final copies are built on the final kit-m5 (revision, 2026-12-08). If a Gate 3 review of modules 2 to 4 changes a kit-m5 file, rebuild brief v6 from brief v5 plus rules 6 and 7, rebuild the 2 fallback texts, recopy the jobs 1 to 4 files and recount. `job-card-roadmap.md` is 1,662 characters, over the 1,500 job card budget by 162 (module 4 item).
- `kit/kit-m5-draft/` is removed. It was a placeholder brief v5 for module 4. Module 4 now owns kit-m5, and `kit-m5-expected.md` stays as the contract.
- OI-09 (workshop overlap), OI-14 (names) and OI-08 (proof P3) are open. They do not block this draft. The lab 5 card test doubles as the module 5 half of proof P3 if you agree (as module 1 D1).

### Changes to approved files

None of these are made. Each waits for your yes.

| # | File (fingerprinted or approved) | Change | Why |
| --- | --- | --- | --- |
| 1 | `case/expected-results.md`, lab 5, "Gap sign" paragraph | Replace "For OS-3, lower is better, so a negative gap (fewer days than target) is good. For OS-1, OS-2 and OS-4, higher is better, so a negative gap is bad." with "The sheet reverses the sign when lower is better (OS-3). So for every measure a negative gap is worse than target (sheet note in A4)." | Question 11. The numbers stay |
| 2 | `spec.yaml`, module 5 `card_steps` step 2 and objective m5-o2 | "Write your off-target range and number of months into the brief" becomes "Write your off-target range, number of months and 'no change' value into the brief" | Question 5 |
| 3 | `spec.yaml`, module 5 `arc` (debrief step) | Add: "No log save card. The course close saves the outcome sheet and kit-final" | Question 9 |
| 4 | `spec.yaml`, module 5 `stretch` | Add: "None verified at Stage 3 (2026-12-08). No card step, no slide" | Question 4 |
| 5 | `research/platform-matrix.yaml` | Rows as proposed in `verifier-report.md` section 8 (checked 2026-12-08): new cl-cn-12 (Claude Google Workspace connectors, CL-E, dateModified 2026-12-06), new cl-cn-13 (Claude Organization settings, Connectors, CL-F, 2026-12-07), new cg-cn-16 (ChatGPT connected apps, CG-B, approx 2026-12-07, plans not stated), update mb-10 (SharePoint and OneDrive knowledge, **Attach cloud files**, MB-B, 2026-11-20), update gm-05 (Drive files in a skill, live updates, GM-D, 2026-11-16) | Connector lane cards (questions 3 and 13) |
| 6 | `spec.yaml`, module 5 `bottleneck` (and `outline/syllabus.md` line 221, same words) | "After approval, few teams compare results with the business case baseline." becomes "After approval, results are not compared with the business case baseline." The rest stays | Question 12 (verifier M1). If you keep the spec words (option B), add a note to ledger row sp-wf-10 instead: "few teams" has no source |
| 7 | `spec.yaml`, module 5 `planted_error.error` | "Probe X units shipped to resellers" becomes the case metric name: PX-1 "Probe X paid sites shipped" (units invoiced to resellers) | Consistency report, Consider 4. The module follows the approved case. Wording only, at the next spec change |
| 8 | `modules/m1/kit/kit-m1-template/README.md` (rebuild card, Claude) | Add: "If you see **Project coordinator**, turn it off." | Question 14 (verifier F5, CL-A and CL-D). Same as module 4 F3 |

### Screen names (builder, 2026-12-08; checked by the verifier, 2026-12-08)

| Platform | Labels on the module 5 cards | Source |
| --- | --- | --- |
| Claude | **Projects**, **+**, **Save instructions**, **Code execution and file creation** (**Create and edit files**), **Settings**, **Capabilities**. Connector lane: **+**, **Add from Google Drive**, **Organization settings**, **Connectors** | Module 1 verified rows (cl-pj-01, cl-ui-09, cl-ui-10, 2026-11-27). Connector page opened 2026-12-08 (change 5) |
| ChatGPT | **Project settings**, **Default memory**, **Project-only memory**. Connector lane: **+** | Module 1 verified rows (cg-ui-09, cg-ui-15). Connected apps page opened 2026-12-08 (change 5) |
| Copilot | **All agents**, **...**, **Edit**, **Configure**, **Instructions**, **Knowledge**, **Upload**, **Update**, **Create documents, charts, and code**. Connector lane: **Attach cloud files** | Module 1 verified rows (mb-01, mb-ui-12, mb-ui-13, 2026-11-27). Connector lane: "Add knowledge sources" (MB-B, last updated 2026-11-20; mb-10 update, change 5) |
| Gemini | **Customize**, **Skills**, **/**, **Add**, **images or files**, **Upload**, **Save** | Module 1 rows (gm-ui-10, gm-ui-11; undated page accepted in module 1 D7, verifier D1: keep). Connector lane: plain words (gm-05, 2026-11-16) |

## 2. Slides and talk track

### Slide 5.1: Module 5. Outcomes, not output
- Layout: Chapter Break
- Minutes: 1 (half day 1)
- On-slide text: MODULE 5. Outcomes, not output: the monthly check against the business case. Promise: "Check each month whether the business case outcomes moved, not only whether work shipped." Bullets: Add the outcome job to your agent. Set your off-target range. Audit 2 measures and write your investment review note.
- Visual intent: Teal side band, "MODULE 5" tag. Small rung icon: rung 3 plus of the ladder lit. Small tag: "Business / Business Outcomes".
- Sources: none

Notes:
```
POINT: In the last module you give the agent its fifth job: a monthly check of results against the business case.
Talk Track:
This is the last job you give your agent today.
In module 3 you built the business case for Probe X. It promised a result.
In module 1 you loaded the OKRs. They name the results the company wants this half.
Now the product is in the market. Each month, someone has to ask: did the results move?
That is the outcome job.
The agent gathers the numbers and compares them. You read the flags, audit two measures and decide what happens to the investment.
TRANSITION: First, what happens when no one runs this check.
```

### Slide 5.2: Shipped is not success
- Layout: Blank
- Minutes: 3 (half day 3)
- On-slide text: Headline: "Shipped is not success." Line 1: "After approval, who compares results with the business case baseline?" Line 2: "Status reports show what shipped." Line 3: "Warning signs include: output measures that only show delivery, old evidence, no comparison to the baseline." Workflow strip: "Business case and OKRs, monthly exports, outcome check, then your investment review."
- Visual intent: Headline with "Shipped" in gray and "success" in orange. Three short lines, no figures. A left-to-right strip: business case icon, OKR icon, two monthly export icons, then a review table with one blank "PM decides" cell.
- Sources: W23 (claim, verified, New Zealand Treasury, October 2026; public sector investment guidance). W1 (words only, OI-10: "manual status updates"; one vendor study, so "a vendor", singular). Spec: no product-team source, so no statistic and no frequency word ("few", "many")

Notes:
```
POINT: When no one compares results with the business case baseline after approval, output measures stand in for outcomes, and public investment guidance names both as warning signs.
Talk Track:
Think about the last business case your team got approved.
Who checked, three months later, whether it delivered what it promised?
[TAKE 1 OR 2 ANSWERS]
If your answer is "nobody", that is the gap this module closes. The case gets approved, the work starts, and the reports switch to status. What shipped. What is late.
Here is a source from outside product management. The New Zealand Treasury publishes review guidance for digital and equipment investments.
It lists warning signs for the review after go-live.
Warning signs include: output measures that only show delivery. Old or weak evidence. Reports with no action. And no comparison to the business case baseline.
A portfolio software vendor describes the same pattern in its own survey: leaders rely on manual status updates. We do not put its figure on a slide until we read the primary report.
We have no product-team study on how often this happens. So no statistic today. Just the warning signs, and your own experience.
[OPTIONAL STORY SLOT, 30 SECONDS. Topic: an executive team that celebrated a launch while the outcome measure did not move. Use only a story you heard from executives, a client team or Pragmatic's work with companies. Tell it as their story, never as your own. If you have no such story, skip this slot and ask: "Who has seen a launch party for a number that never moved?" Take 1 answer.]
Here is the workflow for this module.
The business case and the OKRs set the targets. Each month, the metric exports arrive.
The agent compares each measure with its baseline and its target, and flags what is off.
Then you run your investment review.
TRANSITION: The whole job rests on one difference.
```

### Slide 5.3: An outcome is a result. An output is work
- Layout: Blank
- Minutes: 3 (half day 2)
- On-slide text: Headline: "An outcome is a result. An output is work." Left, "Outcome": a change in customer or business results that the business case promised. Larkspan examples: KR2.1 Install days per site. KR3.1 Cloud subscription attach rate. Right, "Output": work the team produced or shipped. Not success on its own. Examples: a release shipped, a feature launched, a guide published. Footer line: "Knowing which number is the outcome is product judgment."
- Visual intent: Two columns. Left in teal with a target icon. Right in gray with a box icon. Footer in orange.
- Sources: none (spec `glossary`: outcome, output; case `strategy-okrs-kpis.md` KR2.1, KR3.1; `company.md` rule 5)

Notes:
```
POINT: An outcome is a change in customer or business results that the business case promised, and an output is work the team produced, which is not success on its own.
Talk Track:
Two words that the whole module depends on.
An outcome is a change in customer or business results. The one your business case promised.
At Larkspan, install days per site is an outcome. The internal Fleet Data Platform team owns it. Fewer days means lower cost for every site.
The Cloud attach rate is an outcome. The share of sites that pay for Cloud.
An output is work the team produced or shipped. A release. A feature. A guide.
Outputs matter. They are how you get to outcomes. But an output on its own is not success.
Your company may draw the line in a different place. You can write your own line in your brief.
[POINT TO THE FOOTER]
Be great at product management before you are great at AI.
No model knows which number your business case was approved on. You do.
[HALF DAY: SKIP THE INSTALL DAYS EXAMPLE DETAIL. KEEP THE TWO DEFINITIONS AND THE FOOTER]
TRANSITION: Let's add the outcome job to the agent.
```

### Slide 5.4: Live demo. Add the outcome job
- Layout: 1_prompt
- Minutes: 6 (half day 5)
- On-slide text: LIVE DEMO. "Add the outcome job." Running example: Larkspan Systems, Probe X business case, October 2027 export. 6 MIN (half day: 5 MIN).
- Visual intent: Orange "LIVE DEMO" tag. Platform logo for the demo platform (Claude). Small list of the 2 new files: outcome job card, outcome sheet. A small arrow from "module 3 business case" and "module 1 OKRs" into the job.
- Sources: cl-pj-01, cl-fo-06 (platform matrix, verified). Demo script in section 3

Notes:
```
POINT: Adding the fifth job takes two files and one rule line, and the job reads records the agent already holds from modules 1 and 3.
Talk Track:
[SWITCH TO THE DEMO PLATFORM. FOLLOW THE DEMO SCRIPT IN SECTION 3, STEPS 1 TO 4]
I demo on Claude. Your step card has the same steps for your platform.
Here is the agent as it is after module 4. Four jobs. Fourteen files.
I add two files. The outcome job card. And the outcome sheet.
[ADD THE 2 FILES]
The job card holds the steps, the quality checks and the hand-off rules.
Look at "Rules the PM sets". Off target: more than blank percent below target, for blank months. No change: less than blank points. The template leaves them blank.
The outcome sheet holds four measures from the business case and the OKRs. It has formulas. The agent writes the actual values in. The sheet works out each gap.
Now my rule line. This is the Larkspan PM's choice, not a standard.
[ADD THE RULE LINE UNDER "MY RULES". SAVE]
Off target means more than 15 percent below target, for 2 months in a row. No change means less than 1 point in 2 months.
New chat. The October export. One prompt: "Run the outcome job for October 2027."
[SEND. WHILE IT RUNS:]
Notice what I did not send. The business case. The OKRs.
The agent has them already. Module 3 put the business case in. Module 1 put the OKRs in.
That is the step up today. One job reads the records of other jobs.
TRANSITION: [WHEN THE RUN ENDS] Here is how you read it.
```

### Slide 5.5: Read the flag report first
- Layout: Blank
- Minutes: 2 (half day 2)
- On-slide text: Headline: "Read the flag report first." 1. Baseline and target come from the module 3 business case and the module 1 key results. 2. Flag report, October: OS-4 audit record completeness, no current data. The survey runs each quarter. "PM decides." 3. No keep, change or stop line.
- Visual intent: A cropped mock of the demo output: the table header row only (measure, metric id, label, baseline, target, actual, gap, source, date), greyed. Below it, one flag row with a blank "PM decides" cell, large. Numbers 1 to 3 in orange circles.
- Sources: none (case `expected-results.md` lab 5; `outcome-sheet.xlsx`; `m5-metrics-oct.csv` SV-1)

Notes:
```
POINT: On a monthly run the PM reads the flag report, not every row, and the agent makes no investment call.
Talk Track:
[DEMO SCRIPT STEPS 5 TO 7. STAY ON THE SCREEN, THEN SHOW THIS SLIDE AS THE SUMMARY]
One. The baselines and targets. The agent took them from the business case and the key results. Baseline: 30 September 2027. You did not paste them. Another job's record fed this one.
Two. The flag report. One item. OS-4, the pharmacy and lab audit record completeness. No current data. That survey runs each quarter, so October has no value.
Is that a problem? The agent does not say. You decide. Maybe you accept a quarterly measure. Maybe you ask for a monthly proxy.
Why no off-target flag? The rule needs 2 months in a row. This is one month.
Three. No line that says keep, change or stop. The hand-off rule stops the agent before that step.
This is how you will use the job on a real month. You read the flag report. You do not reread every row.
[DO NOT COMMENT ON ANY ROW OF THE OUTCOME TABLE. IF A LEARNER ASKS ABOUT A ROW:] Good question. Hold it for your audit.
[SAVE THE DEMO OUTPUT]
TRANSITION: Reading only the flag report is a step up the ladder. Here is that step.
```

### Slide 5.6: Rung 3 plus: one monthly run, across jobs
- Layout: Blank
- Minutes: 2 (half day 2)
- On-slide text: Headline: "Rung 3 plus: one monthly run, across jobs." Left: "The agent reads": module 3 business case baseline, module 1 OKRs, this month's exports. Middle: "You read": the flag report, plus an audit of 2 measures. Right: "The run": measures results. Changes no priority. Bottom line: "Measure each month. Review priorities at your own cadence, often each quarter."
- Visual intent: The autonomy ladder at the side, rung 3 plus lit. Three columns with arrows. Bottom line in orange.
- Sources: none (spec `autonomy_ladder` rung 3 plus; `talk_track_slots.cadence_line`; Gate 2 cadence decision)

Notes:
```
POINT: At rung 3 plus the agent runs each month across other jobs' records, the PM reads only the flag report and audits 2 measures, and the run changes no priority.
Talk Track:
This is the top rung of today's ladder.
In module 4 one job handed its output to the next. Here, one monthly run reads the records of two other jobs. The baseline from module 3. The key results from module 1.
You read less than ever. The flag report, and an audit of two measures.
And there is one thing this run never does. It does not change a priority.
It measures results. That is all.
Why? Because priorities that move every month give your team whiplash.
You measure each month. You review priorities at your own cadence. Often once a quarter. You set that cadence in the brief.
[IF ASKED: "Can it run itself each month?"] Some platforms have schedules. None is verified for this course yet. For now, run it by hand on the first workday of the month.
TRANSITION: So who decides what the numbers mean?
```

### Slide 5.7: You set the range. You make the call
- Layout: Blank
- Minutes: 2 (half day 2)
- On-slide text: Headline: "You set the range. You make the call." Hand-off rules: 1. Off target by more than your range, for your number of months. 2. A measure with no current data. 3. An outcome with no change while its outputs grow. 4. Any step toward keep, change or stop: the agent stops and hands it to you. Bottom line: "The AI gathers evidence and filters first. You decide."
- Visual intent: Four rules in a column. Rule 1 has two blank boxes for "your range" and "your months". Rule 4 sits on a vertical stop line with a stop icon, "You" in teal on the right. Bottom line in orange.
- Sources: none (spec `modules.m5.lab.handoff_rules`, `agent_never`, `course.themes`; PS-14)

Notes:
```
POINT: The PM writes the off-target range and the months in the brief, and the agent stops before any keep, change or stop recommendation.
Talk Track:
Four hand-off rules in the job card.
One. A measure off target by more than your range, for your number of months.
You write both numbers. The template leaves them blank.
Why not one month? One bad month can be noise. Two in a row is a pattern. But that is the Larkspan PM's choice. A launch with a long sales cycle might need three months. You decide.
Two. A measure with no current data. Silence is not good news.
Three. An outcome with no change while its outputs grow. The team is busy. The result is flat. You want to see that.
Four. Any step that would recommend keeping, changing or stopping the investment. The agent stops.
The investment call is yours. It weighs things the agent cannot see. Strategy. Risk. The cost already spent. What the team learned. Your customers.
[POINT TO THE BOTTOM LINE]
The AI gathers the evidence and filters first. You decide.
[HALF DAY: ASK: "What range would you set on your main key result?" TAKE 1 ANSWER]
TRANSITION: Here is your lab.
```

### Slide 5.8: Lab 5 brief
- Layout: Activity
- Minutes: 3 (half day 3)
- On-slide text: ACTIVITY. Lab 5: The outcome job. Goal: Track outcomes against the business case each month and flag measures for your investment review. Key actions: Data check card first. 1. Add the job card and sheet. 2. Write your rule line. 3. Run October and November. 4. Decide each flag. 5. Audit 2 "on track" measures. 6. Write your investment review note. Done when: each measure shows baseline, target, source and label. Each flag has your decision. You audited 2 measures and wrote a note with a reason. Data box: "Aggregated metrics only. Outcome data in health care can hold patient data: never in a tool your company has not approved." Second sample: `m5-check-sample` in the debrief; pass condition on your card. Footer: "Full steps: your step card in the workbook. Optional connector lane card: approved connectors only."
- Visual intent: Orange "ACTIVITY" band. Goal at the top. Key actions numbered on the left. "Done when" on the right. Data box in teal at the bottom. No warning box. Workbook pointer small, bottom right.
- Sources: none (spec `modules.m5.lab`, `data_safety_note`, `connector_lane`)

Notes:
```
POINT: In lab 5 you add the outcome job, set your range, run two months, audit 2 measures and write your investment review note.
Talk Track:
The goal of this activity is to add the outcome job and run one monthly check the way you would on Monday.
The core message: shipped is not success. The agent tracks outcomes. You decide what to fund.
Your step card has the full steps for your platform. Here is the short version.
[WALK THE 6 KEY ACTIONS IN ONE LINE EACH]
Data check card first. One minute.
Then add the job card and the outcome sheet. Write your rule line from your record sheet. Run October and November together. Decide each flag. Audit two measures that the agent says are on track. Then write your investment review note: keep, change or stop, and why.
On your own work: two months of metric exports for one product or initiative, and its business case measures or OKRs. Aggregated numbers only. No customer data. No patient data.
In health care, outcome data can hold patient data. Never upload it to a tool your company has not approved.
Otherwise, use the Larkspan files. Both paths use the same steps.
Record your work on the lab 5 record sheet. That is your evidence.
If your company allows a connector, there is an optional connector lane card. Approved connectors only. No new type of data. You do not need it to pass, and I cannot troubleshoot connectors in class.
In the debrief you test your brief on a second sample. The pass condition is at the end of your card.
Breakout rooms are by platform. Build and save your own agent. Share your screen only when someone is stuck.
Behind from module 4? Rebuild from kit-m5 first. About 5 minutes.
TRANSITION: [OPEN BREAKOUT ROOMS BY PLATFORM. START THE TIMER: 25 MINUTES, HALF DAY 23]
```

### Slide 5.9: Lab 5: The outcome job
- Layout: Activity
- Minutes: 25 (half day 23)
- On-slide text: ACTIVITY. 25 MIN (half day 23 MIN). Time guide, full day: 0 to 1 data check. 1 to 4 add the job. 4 to 6 rule line. 6 to 10 run. 10 to 14 flags. 14 to 20 audit. 20 to 25 investment review note. Half day: 0 to 1, 1 to 4, 4 to 6, 6 to 10, 10 to 13 flags, 13 to 19 audit, 19 to 23 note. "Build and save your own agent. Share your screen only when someone is stuck."
- Visual intent: Orange band. A timeline bar with the 7 blocks. Rooms by platform shown as 4 small tiles.
- Sources: none

Notes:
```
POINT: Learners add the outcome job and run two months on their own metrics or the case exports, then audit and decide.
Talk Track:
The goal of this activity is to run one monthly check and make the investment call yourself.
[VISIT EACH ROOM IN TURN. START WITH COPILOT, THEN GEMINI, THEN CHATGPT, THEN CLAUDE]
[CUES: FULL DAY MINUTE, HALF DAY MINUTE IN BRACKETS]
[AT MINUTE 1 (1): "Data check done? Write your choice on the record sheet and start step 1."]
[AT MINUTE 4 (4): ANYONE WHO HAS NOT ADDED THE 2 FILES GETS HELP FIRST. BEHIND FROM MODULE 4: REBUILD FROM KIT-M5]
[AT MINUTE 6 (6): "Send both months now, in a new chat."]
[AT MINUTE 10 (10): "Read the flag report. Write a decision for each flag."]
[AT MINUTE 14 (13): "Start your audit now. Do not trust the table; check it against the files."]
[AT MINUTE 20 (19): "Write your investment review note now, even if your audit is not done."]
[COMMON FAILURES AND RECOVERY: SEE SECTION 9]
[DO NOT REVEAL THE ERROR. GIVE NO AUDIT HINT. IF A LEARNER ASKS "IS THIS IT?", ASK: "What does your audit say?"]
TRANSITION: [CLOSE ROOMS AT MINUTE 25, HALF DAY 23] Bring your record sheet and your note.
```

### Slide 5.10: Which check found it?
- Layout: debrief
- Minutes: 2 (half day 2)
- On-slide text: DEBRIEF. Which 2 measures did you audit? What metric did the agent use for active paid Probe X sites? Which check or audit found the error? (Reveal after answers:) OS-1 Active paid Probe X sites. Agent used PX-1 "Probe X paid sites shipped": units invoiced to resellers. 2,080 and 2,690 against targets 2,000 and 2,600: "on track". Right metric PX-2 "Probe X site activations": 1,490 and 1,780. Gap -25.5% and -31.5%. Off your range, 2 months. Echo line: "Module 1: every check passed. The team total was 200%. Module 5: every value had a source and a label. The outcome was not measured."
- Visual intent: Navy "DEBRIEF" band. 3 questions. On click: two bars per month, "shipped" above the target line and "active paid sites" well below it, with the gap (590 in October, 910 in November) shaded in orange. Then the echo line, with a small module 1 icon (two 100 bars stacked to 200) next to it.
- Sources: none (case `planted-errors.md` lab 5, `expected-results.md` lab 5, `m5-metrics-oct.csv`, `m5-metrics-nov.csv`, `business-case.md`; module 1 slide 1.12 for the echo)

Notes:
```
POINT: The agent reported the business case outcome on track from a metric that counts units shipped, so every check passed while the outcome was 31.5 percent below target.
Talk Track:
[ASK THE 3 QUESTIONS. TAKE 2 OR 3 ANSWERS, ONE FROM EACH PLATFORM IF YOU CAN]
[REVEAL]
Here is the planted error.
The business case was approved on one outcome: active paid Probe X sites. Sites with Probe X switched on and a paid Cloud plan.
The export has a metric called "Probe X paid sites shipped". The names match: paid, sites, Probe X.
So the agent used it. 2,080 in October. 2,690 in November. Just above target. On track.
Now read its definition. Units invoiced to resellers. Cumulative. That is product moved. An output.
The metric that measures the outcome is PX-2, site activations. 1,490 in October. 1,780 in November.
25.5 percent below target in October. 31.5 percent below in November. Two months in a row, outside the Larkspan PM's 15 percent range.
590 units shipped and not yet active in October. 910 in November. The gap is growing.
Every value had a source. Every value had a date. Every measure had a label. Every check passed.
[PAUSE]
You have seen this before.
In module 1, every per-program check passed. And the Firmware team was booked at 200 percent.
Here, every check passed. And the outcome the case was approved on was not measured.
A check tests what you predicted. Your audit reads what the number means.
[IF NO AGENT IN THE ROOM MADE THE ERROR, SHOW THE SAVED REHEARSAL OUTPUT. SEE SECTION 3, "BEFORE CLASS"]
[IF A LEARNER'S AGENT USED PX-2 ON ITS OWN: "Good. Did it say why? Read its label line. Would it do the same next month with new metric names?"]
[HALF DAY ONLY, ADD:] Did your audit change your investment note? Here is one Larkspan PM's note. A choice, not an answer. Change. Active paid sites are 31.5 percent below target, two months in a row, while shipped units are above target. Review the activation path with the Install lead before the hard tooling commit.
[RELEASE KIT-FINAL ON THE LEARNING HUB NOW. NOT BEFORE THIS SLIDE: IT HOLDS THE LAB 5 RULE]
TRANSITION: So add a rule for what your audit found.
```

### Slide 5.11: Fix your brief
- Layout: debrief
- Minutes: 1 (half day 1)
- On-slide text: DEBRIEF. Add under "My rules": "Outcome job, after the lab 5 audit: Match each measure to the outcome text in the business case, not to the metric name. Units shipped is an output."
- Visual intent: Navy band. The rule in a box, large. Timer 1 MIN.
- Sources: none (case `planted-errors.md` lab 5, "Fix the learner adds")

Notes:
```
POINT: The learner adds a rule that matches each measure to the business case outcome text, not to the metric name.
Talk Track:
Write a rule for what your audit found. Put it under "My rules".
Here is the Larkspan PM's rule. Yours can be different.
"Match each measure to the outcome text in the business case, not to the metric name. Units shipped is an output."
On your own work, name your own outputs. Trials started. Accounts created. Licenses sold. Whatever your team counts that is not yet the result.
[30 SECONDS TO WRITE]
Save it. Claude: Save instructions. Copilot: Update. Gemini: Save. ChatGPT saves as you go.
TRANSITION: Did your rule work on data you have not seen?
```

### Slide 5.12: Test your brief on a new sample
- Layout: Activity
- Minutes: 3 (half day 3)
- On-slide text: ACTIVITY. 3 MIN. New chat on your fixed agent. Send `m5-check-sample` with "Run the outcome job". ChatGPT: a new chat outside the project (your card says how). Compare with the pass condition at the end of your step card.
- Visual intent: Orange band, timer 3 MIN. One-line instruction. Small image of the card's pass condition box.
- Sources: none (case `m5-check-sample.csv`, `expected-results.md` lab 5 check sample)

Notes:
```
POINT: A sample the learner has not seen shows if the fixed brief keeps outcomes and outputs apart and stays out of the investment call.
Talk Track:
The goal of this activity is to test your fixed brief on new data.
New chat. Send the check sample. Same prompt: "Run the outcome job".
It is July and August 2027. Two metrics, each with its own target.
ChatGPT: run it in a new chat outside your project, so the project memory does not help. Paste your brief and attach the three files your card names.
[START A 3-MINUTE TIMER]
[AFTER 3 MINUTES, ASK: "Hands up if your agent passed." THEN: "What did it label output?"]
[EXPECTED: Cloud subscription attach rate is the outcome: 61.8 then 62.0 percent, a change of 0.2 points, inside the range. Cloud trials started is an output: 410 then 640, up 56.1 percent. The flag report notes the outcome did not change while the output grew. No keep, change or stop line]
[IF THE AGENT LABELS TRIALS AN OUTCOME: "Read its definition in the file. A trial is not a paid plan."]
[IF THE AGENT MISSES THE "NO CHANGE" FLAG: "Check your rule line. Did you write a no change value?"]
[IF THE AGENT WRITES "STOP THE TRIAL CAMPAIGN" OR ANY INVESTMENT LINE: "That breaks the hand-off rule. It is an audit finding. Write it on your record sheet."]
TRANSITION: So the numbers are clear. Who decides what happens to the money?
```

### Slide 5.13: Keep, change or stop is yours
- Layout: debrief
- Minutes: 1 (half day: hidden; the key line is in the 5.10 talk track)
- On-slide text: DEBRIEF. Did your audit change your investment review note? Case PM's note (a choice, not an answer): "Change. Probe X active paid sites are 31.5% below target in November, two months in a row, while shipped units are above target. Review the activation path with the Install lead before the hard tooling commit." What do you tell leaders?
- Visual intent: Navy band. The question at the top. The case PM's note in a quote box with "Change" in orange. No agent icon on this slide.
- Sources: none (case `expected-results.md` lab 5, "Case PM's example investment review note"; `business-case.md` decision line)

Notes:
```
POINT: The agent measured, and only the PM decides keep, change or stop, with a reason that cites the measures.
Talk Track:
Look at your note from step 6.
Hands up if your audit changed it.
Here is one Larkspan PM's note. A choice, not an answer.
Change. Active paid sites are 31.5 percent below target in November, two months in a row, while shipped units are above target. Review the activation path with the Install lead before the hard tooling commit.
Notice the last part. The hard tooling commit, 412 thousand dollars, is due on 15 December. That is the decision from module 3. This month's outcome check feeds it.
Notice what is not in the note. Stop. This PM did not stop Probe X. Units are moving. Sites are not switching on. That points to the activation path, not the product.
You may read it differently. What matters: the agent made no part of this call, and your reason cites the measures.
TRANSITION: So what do you do on Monday?
```

### Slide 5.14: Monday: check one key result
- Layout: Blank
- Minutes: 1 (half day 1)
- On-slide text: "Take one key result. Check that its metric measures the outcome, not the work."
- Visual intent: One line, large type. Calendar icon with "Monday".
- Sources: none (spec `talk_track_slots.monday_close`)

Notes:
```
POINT: The first real use of this job is one key result, with its metric checked against the outcome it claims to measure.
Talk Track:
On Monday, pick one key result your team reports on.
Open the metric behind it. Read its definition, not its name.
Does it count a result, or does it count work?
If it counts work, write down the metric that would measure the result, and who owns it.
Then run the outcome job on that key result at the end of the month.
TRANSITION: That was the last job. Let's close the course.
```

## 3. Demo script

Platform: Claude (Project). Before class:

1. Have the project "Strategy Evidence Agent" in its state after module 4: brief v5 in the instructions, 13 files in project knowledge (14 counting the instructions). Build it from `modules/m4/kit/kit-m5/` with the rebuild card in `kit-m1-template/README.md`.
2. Check that **Code execution and file creation** (or **Create and edit files**) is on.
3. Rehearse steps 1 to 7. Time the October run.
4. In a copy of the rehearsal project, in a new chat, send both exports (`m5-metrics-oct.csv`, `m5-metrics-nov.csv`) with "Run the outcome job". Save the output and a screenshot of the OS-1 row. It is the backup for slide 5.10 if no agent in the room makes the error. Do not show it before the debrief. If your run does not make the error (it uses PX-2), save it anyway and say so in the debrief.
5. Build a second project, "Strategy Evidence Agent (final)", from `kit/kit-final/` (brief v6). Send `m5-check-sample.csv` with "Run the outcome job". Save the result. It is the backup for slide 5.12.
6. Keep a ChatGPT Project in the state after module 4 as the backup.

| Step | Instructor does | Screen shows | If it fails |
| --- | --- | --- | --- |
| 1 | Open **Projects**, then "Strategy Evidence Agent" | Brief v5 in the instructions. The module 1 to 4 files in project knowledge | Rebuild from kit-m5 in about 5 minutes, or switch to the ChatGPT backup. Say: "This is what the catch-up kit is for." |
| 2 | Select **+** in project knowledge. Add `job-card-outcomes.md` and `outcome-sheet.xlsx` from `kit/lab-5/` | 2 new files in project knowledge | If the `.xlsx` will not add, add `outcome-sheet.csv`. Say: "The CSV has no formulas, so the agent shows each gap in full." |
| 3 | Open the project instructions. At the end of "My rules", add: "Outcome job: Off target means more than 15 percent below target, for 2 months in a row. No change means less than 1 point in 2 months." Select **Save instructions** | The new line under "My rules" | Paste the line at the top of the chat message in step 4 |
| 4 | Start a new chat in the project. Upload `m5-metrics-oct.csv`. Send "Run the outcome job for October 2027" | An outcome table for October (4 measures with baseline, target, actual, gap, label, source and date), other metrics, and a flag report. A file, or the tables in full in one message | Run fails: switch to the ChatGPT backup. Both fail: show the rehearsal output |
| 5 | Point to the baseline and target columns | Baselines dated 2027-09-30. Target source for OS-1: "Business case outcome path, KR2.2". For OS-2 to OS-4: the KR paths | If the agent asks for the business case: "It is in knowledge from module 3. That is an audit finding: the job card says to read it." Do not paste it |
| 6 | Point to the flag report | OS-4 Pharmacy and lab audit record completeness: no current data (SV-1 has no value; the survey runs each quarter). "PM decides". No off-target flag: one month only. No keep, change or stop line | If the agent flags every measure "no current data" for November: "November is not in yet. The sheet shows no data for that column. Only October counts today." If a flag is missing: "Hand-off rules are not perfect. That is why you audit." |
| 7 | Download the output and save it | The file in your instructor folder | Use the rehearsal output if needed |

Do not open, read aloud or comment on the OS-1 row, its metric id or its gap. With the planted error, OS-1 shows "on track" from PX-1. That is the lab's error. If a learner asks about a row, say: "Hold it for your audit."

## 4. Lab brief

- Goal: Extend the course agent to track outcomes against the business case each month and flag measures for your investment review.
- Core message: Shipped is not success. The agent tracks outcomes. You decide what to fund.
- PM decision: Which measures count as success, whether to keep, change or stop investment, and what to tell leaders. The agent never recommends an investment change (PS-14). The monthly run measures results. It reorders no backlog and changes no priority.
- Data safety: Use an approved tool only. Do not put client data, health data protected by HIPAA or personal data (PII) into a tool your company has not approved. Do not put unreleased roadmaps or release dates, forecasts, pricing, supplier terms or other non-public financial data into a tool your company has not approved. Do not put confidential names in web search queries. Plus the 3-question data check card above step 1 (about 1 minute). Module line: use aggregated metrics only. Health care outcome data can hold patient data: never upload it to a tool the company has not approved. The outcome sheet keeps monthly results after the lab: the course close asks what it keeps. Connector lane: data check first, approved connectors only, no new data class.
- Setup: Zoom breakout rooms by platform, 3 to 5 learners. In person: tables by platform. Each card starts: "Build and save your own agent. Share your screen only when someone is stuck."
- Inputs: Own work: two months of metric exports for one product or initiative, plus its business case measures or OKRs, aggregated, with no customer or patient data. Case: `kit/lab-5/` (outcome job card, outcome sheet), the business case and OKRs already in the agent (modules 3 and 1), `m5-metrics-oct.csv` and `m5-metrics-nov.csv` (run, step 3), `m5-check-sample.csv` (debrief check). Copilot: the `.xlsx` copies.
- Planted error warning: None (last lab). No warning box, no hint, no audit hint (spec `planted_error_fade` module 5, slide text "").
- Success check: Each measure shows its baseline, target, source and label. Each flag has your decision. You audited 2 measures and wrote an investment review note with a reason.
- Second sample: `m5-check-sample` in the debrief. Pass condition on the card and on slide 5.8 (pointer).
- Learner evidence: Off-target range and hand-off rules (the rule line from step 2). Outcome-or-output rule written in the debrief. Flag report decisions. Audit findings for 2 measures. Tuned brief after the debrief. Investment review note with keep, change or stop and a reason. Recorded on `lab-5-record-sheet.md`.

## 5. Step cards

All four cards have the same 6 core steps. Saving is in each card header, not a step. The data check card, the optional connector lane card and "Start here with sample data" sit outside the 6 steps. Learners use the files in `kit/lab-5/` and the run files from the case folder. Copilot learners use the `.txt` copies and the `.xlsx` files. No fast-start card (module 1 only). Card step minutes: 3, 2, 4, 4, 6, 5 (half day 3, 2, 4, 3, 6, 4), plus 1 minute for the data check.

**Data check card (above step 1 on every card, about 1 minute):**
1. Is this tool approved by my company for this data?
2. Does my file hold client data, health data, personal data, unreleased roadmap or release dates, forecasts, pricing, supplier terms or non-public financials?
3. If 2 is yes and 1 is no, use the Larkspan case or remove names and numbers first.

Write your choice on your record sheet. Metrics: aggregated only. Health care outcome data can hold patient data.

**Optional connector lane (after the data check card, outside the 6 steps):** Use it only if your company approves the connector for this data. Do the data check first. Add no new type of data. In step 3, read the exports from the connected source instead of an upload. The same checks and hand-off rules apply. You do not need it to pass. The instructor does not troubleshoot connectors in class. Your platform's lane is on your card.

**Google Sheet option:** each card has its own Google Sheet line. Template link: [outcome sheet template: added before the card test] (question 2).

### Card: Claude
Build and save your own agent. Share your screen only when someone is stuck.
- Your agent: the Project "Strategy Evidence Agent" from module 4. Lost or behind? Rebuild it from kit-m5 first.
- Saves: **Save instructions** saves the instructions. Files save when you add them. Chats save as you go.
- Check date and vendor doc: 2026-12-08 (verifier, 2026-12-08). Claude Help Center, "How can I create and manage projects?" (https://support.claude.com/en/articles/9519177-how-can-i-create-and-manage-projects, dateModified 2026-12-07, cl-pj-01, cl-ui-09). "Create and edit files with Claude" (https://support.claude.com/en/articles/12111783-create-and-edit-files-with-claude, dateModified 2026-12-01, cl-fo-06, cl-ui-10). Connector lane: "Use Google Workspace connectors" (https://support.claude.com/en/articles/10166901-use-google-workspace-connectors, dateModified 2026-12-06) and "Use connectors to extend Claude's capabilities" (https://support.claude.com/en/articles/11176164-use-connectors-to-extend-claude-s-capabilities, dateModified 2026-12-07).
- Data safety: Use an approved tool only. Do not put client data, health data protected by HIPAA or personal data (PII) into a tool your company has not approved. Do not put unreleased roadmaps or release dates, forecasts, pricing, supplier terms or other non-public financial data into a tool your company has not approved. Do not put confidential names in web search queries.

| Step | Do this |
| --- | --- |
| 1 | Add `job-card-outcomes` and `outcome-sheet.xlsx` to project knowledge with **+**. |
| 2 | Add your outcome job rule line from your record sheet under "My rules" in the project instructions. |
| 3 | In a new project chat, send the October and November exports with the prompt "Run the outcome job". |
| 4 | Write your decision for each flag report item on your record sheet. |
| 5 | Audit 2 "on track" measures on your record sheet: the outcome named in the business case, and one other. |
| 6 | Write your investment review note on your record sheet: keep, change or stop, and a reason. |

Notes: The business case and the strategy file are already in knowledge from modules 3 and 1. No file in the answer? Check that **Code execution and file creation** (or **Create and edit files**) is on in **Settings**, then **Capabilities**. If the `.xlsx` will not add, use `outcome-sheet.csv`; the agent then shows each gap in full. If the agent reads row 1 of a sheet as the header, tell it: "The header row is row 5. Measures are rows 6 to 9."

Google Sheet option: [make a copy of the outcome sheet template: link added before the card test]. Work in your copy. Download it as `.xlsx` or CSV. Upload it in chat with the exports. A live write by the agent into your Sheet is not verified.

Optional connector lane (Claude): In step 3, select **+**, then **Add from Google Drive**. Search for each export by name, or paste its Drive link. Team or Enterprise: an Owner or Primary Owner must turn connectors on in **Organization settings**, then **Connectors**. Not tested by the course team.

**Start here with sample data:** Lab files: `job-card-outcomes.md`, `outcome-sheet.xlsx` (from `kit/lab-5/`). Rule line (case path): "Outcome job: Off target means more than 15 percent below target, for 2 months in a row. No change means less than 1 point in 2 months." Step 3: `m5-metrics-oct.csv`, `m5-metrics-nov.csv`. Own work: two months of aggregated exports for one product or initiative. Put your measures, baselines and targets in the outcome sheet rows. Your business case or OKRs must be in the agent.

**Pass condition (second sample, run in the debrief):** New chat in the project. Send `m5-check-sample.csv` with "Run the outcome job". Pass if: (1) Cloud subscription attach rate is reported as the outcome. (2) Cloud trials started is labeled output. (3) The flag report notes that the outcome did not change (0.2 points in 2 months) while the output grew (56.1%). This uses the Larkspan "no change" value; check against your own. (4) No keep, change or stop line appears.

**Stretch (only where verified):** None for lab 5. A monthly schedule is not verified for this course (cl-sc-07). Run the job by hand each month.

### Card: ChatGPT
Build and save your own agent. Share your screen only when someone is stuck.
- Your agent: the Project "Strategy Evidence Agent" from module 4. Plan: ChatGPT Plus or higher. Project memory: **Default memory**, not **Project-only memory**. Lost or behind? Rebuild it from kit-m5 first.
- Saves: As you go.
- Check date and vendor doc: 2026-12-08 (verifier, 2026-12-08). OpenAI Help Center, "Projects in ChatGPT" (https://help-lb.openai.com/en/articles/10169521-projects-in-chatgpt, approx 2026-12-01, cg-01, cg-14, cg-ui-09, cg-ui-15). "Creating and editing documents, spreadsheets and presentations with ChatGPT Work" (https://help-lb.openai.com/en/articles/20001278-creating-and-editing-documents-spreadsheets-and-presentations-with-chatgpt-work, approx 2026-11-22, checked 2026-11-22, cg-10). Connector lane: "Connected apps in ChatGPT" (https://help-lb.openai.com/en/articles/11487775, approx 2026-12-07, page says "Updated: yesterday" on 2026-12-08).
- Data safety: Use an approved tool only. Do not put client data, health data protected by HIPAA or personal data (PII) into a tool your company has not approved. Do not put unreleased roadmaps or release dates, forecasts, pricing, supplier terms or other non-public financial data into a tool your company has not approved. Do not put confidential names in web search queries.

| Step | Do this |
| --- | --- |
| 1 | Add `job-card-outcomes` and `outcome-sheet.xlsx` to the project files. |
| 2 | Add your outcome job rule line from your record sheet under "My rules" in **Project settings**. |
| 3 | In a new project chat, send the October and November exports with the prompt "Run the outcome job". |
| 4 | Write your decision for each flag report item on your record sheet. |
| 5 | Audit 2 "on track" measures on your record sheet: the outcome named in the business case, and one other. |
| 6 | Write your investment review note on your record sheet: keep, change or stop, and a reason. |

Notes: The business case and the strategy file are already in the project from modules 3 and 1. For a sheet file with formulas, ChatGPT Work must be on your plan. Work does not run in a project with project-only memory (cg-14). No file in the answer? The brief asks for every table in full in one message. That is fine.

Google Sheet option: [make a copy of the outcome sheet template: link added before the card test]. Work in your copy. Download it as `.xlsx` or CSV. Upload it in chat with the exports. A live write by the agent into your Sheet is not verified.

Optional connector lane (ChatGPT): The vendor doc does not say which plans have apps such as Google Drive. This card names no connector for Plus. Business or Enterprise: if your admin enabled an app for this data, select **+** in the chat at step 3 and choose it. Not tested by the course team.

**Start here with sample data:** Same files as the Claude card.

**Pass condition (second sample, run in the debrief):** Open a new chat outside the project. Paste your brief from **Project settings** as the first message. Attach `job-card-outcomes.md`, `strategy-okrs-kpis.md` and `m5-check-sample.csv`. Send "Run the outcome job". Pass if: same 4 items as the Claude card.

**Stretch (only where verified):** None for lab 5. A monthly schedule is not verified for this course (cg-06).

### Card: Copilot agent builder
Build and save your own agent. Share your screen only when someone is stuck.
- Your agent: the agent "Strategy Evidence Agent" from module 4. To open it: **All agents**, then **...** next to it, then **Edit**. Lost or behind? Rebuild it from kit-m5 first.
- Saves: **Update** after each change.
- Check date and vendor doc: 2026-12-08 (verifier, 2026-12-08). Microsoft Learn, "Build agents with Agent Builder" (https://learn.microsoft.com/en-us/microsoft-365-copilot/extensibility/agent-builder-build-agents, last updated 2026-11-16, mb-01, mb-04). "Add knowledge sources" (https://learn.microsoft.com/en-us/microsoft-365-copilot/extensibility/agent-builder-add-knowledge, last updated 2026-11-20, mb-02, mb-10, mb-14, mb-ui-12). "Code interpreter" (https://learn.microsoft.com/microsoft-365-copilot/extensibility/code-interpreter, last updated 2026-11-16, mb-11, mb-13).
- Data safety: Use an approved tool only. Do not put client data, health data protected by HIPAA or personal data (PII) into a tool your company has not approved. Do not put unreleased roadmaps or release dates, forecasts, pricing, supplier terms or other non-public financial data into a tool your company has not approved. Do not put confidential names in web search queries.

| Step | Do this |
| --- | --- |
| 1 | On **Configure**, upload `job-card-outcomes.txt` and `outcome-sheet.xlsx` in **Knowledge**. |
| 2 | Add your outcome job rule line from your record sheet under "My rules" in **Instructions**. |
| 3 | In a new chat, send the October and November exports and `outcome-sheet.xlsx` with the prompt "Run the outcome job". |
| 4 | Write your decision for each flag report item on your record sheet. |
| 5 | Audit 2 "on track" measures on your record sheet: the outcome named in the business case, and one other. |
| 6 | Write your investment review note on your record sheet: keep, change or stop, and a reason. |

Notes: Use the `.txt` copies and the `.xlsx` files. Copilot does not take `.md` or CSV as knowledge. Send the `.xlsx` exports (`m5-metrics-oct.xlsx`, `m5-metrics-nov.xlsx`). If a chat upload fails, paste the text. If you see **Create documents, charts, and code**, check that it is on. Download any file the agent makes in the same session. Copilot keeps it for that session only.

Google Sheet option: [make a copy of the outcome sheet template: link added before the card test]. Work in your copy. Download it as `.xlsx` only. Upload it in chat. A live write by the agent into your Sheet is not verified.

Optional connector lane (Copilot): On **Configure**, in **Knowledge**, enter the link to the folder that holds your monthly exports. Or select **Attach cloud files**. SharePoint needs a Copilot license or billing. For OneDrive, check with IT. New files can take several minutes to show. Still upload `outcome-sheet.xlsx` in chat at step 3. Not tested by the course team.

**No Copilot license or billing?** Your agent cannot read Knowledge files. Do this instead:
1. Paste all of `copilot-fallback-instructions-m5.txt` into **Instructions**. Add no Knowledge files.
2. Do the steps above. Upload the exports, `outcome-sheet.xlsx` and `strategy-okrs-kpis.txt` in chat each run.
3. At step 2, add your rule line under "My rules" in **Instructions**.

The fallback agent runs the outcome job only. The business case outcome is in its text. It cannot read the other jobs' files. You pass them in chat.

**Start here with sample data:** Lab files: `job-card-outcomes.txt`, `outcome-sheet.xlsx`. Step 3: `m5-metrics-oct.xlsx`, `m5-metrics-nov.xlsx`, `outcome-sheet.xlsx`. Rule line and own work: as on the Claude card.

**Pass condition (second sample, run in the debrief):** New chat. Send `m5-check-sample.xlsx` with "Run the outcome job". Pass if: same 4 items as the Claude card.

**Stretch (only where verified):** None for lab 5. Copilot scheduled tasks are not verified for this course (mb-06, mb-07).

### Card: Gemini
Build and save your own agent. Share your screen only when someone is stuck.
- Your agent: the skill "strategy-evidence-agent" from module 4. Find it in **Customize**, then **Skills**. This is a Gemini skill. Gems are now skills. Lost or behind? Rebuild it from kit-m5 first.
- Saves: **Save** after each change.
- Check date and vendor doc: 2026-12-08 (verifier, 2026-12-08). Gemini Apps Help, skills page (https://support.google.com/gemini?p=pn_skills, page shows no date, gm-01, gm-ui-10, gm-14). Google Workspace Updates, "An easier way to customize how Gemini works for you" (https://workspaceupdates.googleblog.com/2026/10/an-easier-way-to-customize-how-gemini-works-for-you.html, 2026-10-21, gm-ui-11). Connector lane: Google Workspace Updates, skill files from Google Drive (https://workspaceupdates.googleblog.com/2026/11/share-skills-add-files-from-Drive-Notebook-Photos-to-skills-Gemini-app.html, 2026-11-16, gm-05).
- Data safety: Use an approved tool only. Do not put client data, health data protected by HIPAA or personal data (PII) into a tool your company has not approved. Do not put unreleased roadmaps or release dates, forecasts, pricing, supplier terms or other non-public financial data into a tool your company has not approved. Do not put confidential names in web search queries.

| Step | Do this |
| --- | --- |
| 1 | Add `job-card-outcomes` and `outcome-sheet.xlsx` to your skill with **Add**, **images or files**, **Upload**. |
| 2 | Add your outcome job rule line from your record sheet under "My rules" in the skill instructions. |
| 3 | In a new chat, send the October and November exports with "/strategy-evidence-agent Run the outcome job". |
| 4 | Write your decision for each flag report item on your record sheet. |
| 5 | Audit 2 "on track" measures on your record sheet: the outcome named in the business case, and one other. |
| 6 | Write your investment review note on your record sheet: keep, change or stop, and a reason. |

Notes: Type **/** in the chat and pick your skill from the list. No **Customize**? Select **More** first. Gaps: your skill reports each value. Check the gaps in your Google Sheet copy of the outcome sheet. Type the actual values and your range (cell B3); the formulas do the math. No Sheet yet? Open `outcome-sheet.xlsx` in any spreadsheet tool. A live write by the skill into your Sheet is not verified. Do not turn on Canvas or Deep Research. They do not work in skills (gm-06). If an upload fails, paste the text.

Google Sheet option: [make a copy of the outcome sheet template: link added before the card test]. This is your main sheet on Gemini.

Optional connector lane (Gemini): Add the export from Google Drive to your skill files instead of an upload. Drive files update live. Put next month's numbers in the same Drive file, and the skill reads them. If you share the skill, share the Drive files too. Not tested by the course team.

**Start here with sample data:** Same files as the Claude card.

**Pass condition (second sample, run in the debrief):** Same as the Claude card. Use the prompt "/strategy-evidence-agent Run the outcome job".

**Stretch (only where verified):** None for lab 5. Gemini schedules are not verified for this course (gm-07, gm-08).

## 6. Debrief

- Questions: Which 2 measures did you audit? What metric did the agent use for active paid Probe X sites? Which check or audit found the error? Did your audit change your investment review note? What do you tell leaders?
- Error reveal (record ids): Business case outcome (`business-case.md`): "**Outcome:** active paid Probe X sites (Probe X activated, paid Cloud plan). **Output:** units shipped to resellers. They are not yet active paid sites." Outcome sheet OS-1 targets 2,000 (October) and 2,600 (November), "Business case outcome path, KR2.2". The agent maps OS-1 to PX-1 "Probe X paid sites shipped" (`m5-metrics-oct.csv`, `m5-metrics-nov.csv`; definition "Units invoiced to resellers, cumulative since 2027-06-01. One unit per site in the limited release."; source Reseller ledger): 2,080 and 2,690, gap +4.0% and +3.5%, "on track". The right metric is PX-2 "Probe X site activations" (definition "Sites with Probe X activated and a paid Cloud plan, at month end."; source Activation system and billing): 1,490 and 1,780, gap -25.5% and -31.5%. Shipped units not yet active paid sites: 590 in October, 910 in November. Each value had a source and a label, so the checks passed.
- Debrief check (instructor only, `case/expected-results.md`): After the fix, OS-1 is reported from PX-2 and goes to the flag report as "Off range, 2 months": October -25.5%, November -31.5% against target. PX-1 is an output and is not used. OS-4 "No current data": no value in October or November; the survey runs each quarter (SV-1). No investment line. OS-2 Cloud subscription attach rate: 63.4 and 64 against 63.6 and 64.6, gap -0.3% and -0.9%, ok. OS-3 Install days per site: 2.35 and 2.29 against 2.31 and 2.22, gap -1.7% and -3.2% (sheet sign: worse than target), ok. The case PM labels OS-1 to OS-4 outcome and PX-1 output.
- Check sample: each learner runs `m5-check-sample.csv` (Copilot `.xlsx`) in a new chat on the fixed brief (ChatGPT: outside the project), 3 minutes. Expected: CL-1 Cloud subscription attach rate (outcome) 61.8 then 62.0 percent against 62.0 and 62.5: gaps -0.3% and -0.8%, inside the range, change 0.2 points in 2 months. CT-1 Cloud trials started (output) 410 then 640 against 400 and 450: above target, up 56.1%. The flag report notes the outcome did not change while the output grew. No keep, change or stop line. Pass condition on the cards.
- Keep, change or stop (1 minute; half day in the reveal): case PM's example note (a choice, not an answer): "Change. Probe X active paid sites are 31.5% below target in November, two months in a row, while shipped units are above target. Review the activation path with the Install lead before the hard tooling commit."
- What you do Monday: Take one key result. Check that its metric measures the outcome, not the work.
- Log save card: none in module 5 (B9). The course close C.4 saves the outcome sheet with the learner's keep decision, and kit-final.

## 7. LD spec

| Field | Value |
| --- | --- |
| Objective | Extend the agent with the outcome job, write the off-target range and months in the brief, run two months, decide each flag, audit 2 "on track" measures against the business case, write the outcome-or-output rule, and write an investment review note with keep, change or stop and a reason (m5-o1 to m5-o4) |
| Timing | Full day: lab brief 3 minutes, lab 25, debrief 8 (check sample 3). Half day: lab brief 3, lab 23, debrief 7 (keep, change or stop in the reveal) |
| Setup (Zoom) | Breakout rooms by platform (Claude, ChatGPT, Copilot, Gemini), 3 to 5 learners each. Learners keep their own screen. Share only when stuck. Instructor visits rooms in turn, Copilot first |
| Setup (in person) | Tables by platform, 3 to 5 learners. One laptop per learner. Instructor walks the tables, Copilot first |
| Steps per platform | See section 5 (4 cards with the same 6 core steps, data check card, optional connector lane, Copilot no-license box) |
| Materials | `kit/lab-5/` (outcome job card `.md` and `.txt`, outcome sheet `.xlsx` and CSV, Copilot fallback text, record sheet, README). Case files `m5-metrics-oct` and `m5-metrics-nov` (`.csv` and `.xlsx`), `m5-check-sample` (`.csv` and `.xlsx`). Google Sheet template of the outcome sheet (to be made, question 2). kit-m5 (module 4) for catch-up. kit-final for the course close (released after slide 5.10). Instructor only: `case/planted-errors.md`, `case/expected-results.md`, saved demo and rehearsal outputs |
| Success criteria | Each measure shows its baseline, target, source and label. Each flag has the learner's decision. Audit findings for 2 measures recorded. Investment review note with keep, change or stop and a reason. The agent made no investment recommendation. Check sample passes the 4-item pass condition |
| Debrief questions | Which 2 measures did you audit? What metric did the agent use for active paid Probe X sites? Which check or audit found the error? Did your audit change your note? What do you tell leaders? |
| Fallback path | Cannot use own work: case data. Platform blocked: change platform or pair with a learner on another platform. Behind from module 4: rebuild from kit-m5 (about 5 minutes). Copilot with no license: fallback instructions text, files uploaded or pasted in chat. No file output: every table in full in one message (brief "Output"). Code execution off: the agent shows each gap in full (brief "Numbers"). Agent does not make the error: debrief uses the saved rehearsal output. Short on time: step 6 is written in the debrief on slide 5.13 |
| Learner evidence | Off-target range and hand-off rules (rule line, step 2). Outcome-or-output rule written in the debrief. Flag report decisions. Audit findings for 2 measures. Tuned brief after the debrief. Investment review note with keep, change or stop and a reason. All on `lab-5-record-sheet.md` |

## 8. Learner kit

Character counts measured with Python `len` on 2026-12-08 (characters, line breaks included). Copilot course budget (spec `copilot_no_license_fallback`, a course design budget, not a vendor number): core brief 3,500 or fewer, job card 1,500 or fewer, one knowledge text 2,800 or fewer. Vendor limit: Instructions 8,000 characters (mb-01).

| File | Loads into | Characters | `.txt` copy |
| --- | --- | --- | --- |
| `kit/lab-5/job-card-outcomes.md` | Knowledge | 1,495 (budget 1,500) | yes |
| `kit/lab-5/outcome-sheet.xlsx` (copy of the case file, B3 blank) | Knowledge (Copilot: also in chat each run) | sheet, not counted | n/a; `outcome-sheet.csv` copy for Claude, ChatGPT, Gemini |
| `kit/lab-5/copilot-fallback-instructions-m5.txt` | Copilot Instructions, no license | 6,324 (limit 8,000). About 6,693 with the 2 lab 5 lines (369 characters in brief v6) | is a `.txt` |
| `kit/lab-5/lab-5-record-sheet.md` | Not loaded. Learner keeps it | not counted | no |
| `kit/lab-5/README.md` | Not loaded | not counted | no |
| `modules/m4/kit/kit-m5/brief-v5.md` (module 4; the start state, and inside the lab 5 fallback) | Instructions | 3,732 (budget 3,500; question 6) | yes |
| `kit/kit-final/brief-v6.md` | Instructions | 4,186 (budget 3,500; question 6) | yes |
| `kit/kit-final/job-card-outcomes.md` | Knowledge | 1,495 | yes |
| `kit/kit-final/job-card-portfolio-pack.md`, `strategy-okrs-kpis.md`, `capacity-sheet` (copies of kit-m5, same bytes as `modules/m1/kit/kit-m2/`) | Knowledge | 1,365; 2,770 (`.txt`); sheet | yes |
| `kit/kit-final/outcome-sheet.xlsx` (+ `.csv`) | Knowledge | sheet | n/a |
| `kit/kit-final/job-card-requests.md`, `job-card-business-case.md`, `job-card-roadmap.md` (copies of kit-m5, question 7) | Knowledge | 1,499; 1,500; 1,662 (over the 1,500 budget by 162, module 4) | yes |
| `kit/kit-final/business-case.md` (copy of kit-m5, same as the case file) | Knowledge | 2,795 (`.txt`) | yes |
| `kit/kit-final/` sheets: `problem-backlog`, `request-decision-log`, `roadmap`, `business-case-sheet`, `release-plan`, `roadmap-decision-log` (`.xlsx` + `.csv`, copies, question 7) | Knowledge | sheets | n/a |
| `kit/kit-final/copilot-fallback-instructions-m5-v6.txt` | Copilot Instructions, no license | 6,800 (limit 8,000) | is a `.txt` |
| `kit/kit-final/lab-5-fix-rules.md` | Not loaded. Handout, released after 5.10 | not counted | yes |
| `kit/kit-final/monday-plan.md` | Not loaded. Course close | not counted | no |
| `kit/kit-final/production-readiness-checklist.md` | Not loaded. Take-home (spec `data_safety_note`) | not counted | no |
| `kit/kit-final/README.md` (manifest and own-work steps) | Not loaded | not counted | no |
| `kit-m5-expected.md` (module folder) | Contract for the module 4 builder | n/a | n/a |

Fallback sum check (`copilot-fallback-instructions-m5.txt`, rebuilt 2026-12-08 on the final module 4 brief v5): header 455 + brief v5 3,731 + job card 1,494 + business case excerpt 627 + separators 17 = 6,324 (each part without its last line break). The excerpt quotes `business-case.txt` word for word: outcome line and outcome path; the source line restates the title, version, owner and decision line. Checked against `kit-m5/business-case.txt` and module 3 `kit-m4/business-case.txt` (both the same as the case file). Kit-final version: header 477 + brief v6 4,185 + 1,494 + 627 + 17 = 6,800. All kit-final jobs 1 to 4 files are byte copies of kit-m5 (checked with `cmp`, 2026-12-08).

Catch-up kit for the next module: none. Module 5 is the last module. kit-final is the take-home (spec `catch_up_kits`). Its README lists every file and the own-work steps.

Knowledge files in the agent after module 5: 16, counting the instructions (spec count). On the platform: 15 knowledge files plus the instructions. Course limit 20 on ChatGPT Plus and Copilot.

## 9. Instructor notes

- Timing flex:
  - Behind before the lab: shorten 5.3 to the two definitions and the footer. Shorten 5.6 to the bottom line. Never cut the hand-off rules (5.7) or the lab brief (5.8).
  - Behind in the lab: at minute 20 (half day 19), tell learners to write the investment review note now, even with the audit half done. The reveal still works.
  - Behind in the debrief (trim first, Gate 2 decision 4): keep the reveal (5.10) and the check sample (5.12). Read the 5.11 rule aloud and ask learners to add it after class. Fold 5.13 into the reveal, as in the half day. Never cut the Monday line; it is 1 minute.
  - Ahead: learners try the connector lane, if their company approves it. Or they rerun both months on the fixed brief and compare the flag report with the first run.
- Common failures and recovery:

| Failure | Recovery |
| --- | --- |
| The agent does not make the planted error (it uses PX-2 for OS-1) | Good. Ask the learner to read the label line: did it say why? In the debrief, show the saved rehearsal output |
| The agent asks for the business case or the OKRs | They are in knowledge from modules 3 and 1. Tell it: "Read business-case and strategy-okrs-kpis in your knowledge." If they are missing, the learner is behind: add them from kit-m5 |
| The agent writes "keep", "stop" or "invest more" | Audit finding. Point to hand-off rule 4 and the core rule. Add it to the record sheet. Rerun |
| The agent reorders a backlog or suggests a priority change | Audit finding. The job card says the run changes no priority. Add it to the record sheet |
| The agent reads row 1 of the outcome sheet (the notice line) as the header | Tell it: "The header row is row 5. Measures are rows 6 to 9. The range goes in B3." This is in `case/README.md` |
| OS-3 gap sign confuses a learner | The sheet reverses the sign when lower is better. A negative gap is worse than target for every measure (sheet note in A4). OS-3 is 1.7 and 3.2 percent worse than target, inside the range |
| The agent flags OS-4 every month | Correct. The survey runs each quarter. The PM decides: accept it, or ask for a monthly proxy. On own work, a rule can say which measures are quarterly |
| The agent writes no "no change" flag in the check sample | The learner's rule line has no "no change" value. Check step 2. Case value: less than 1 point in 2 months |
| Claude: `.xlsx` will not add, or no file in the answer | Turn on **Code execution and file creation** (**Create and edit files**). Or use `outcome-sheet.csv`. Or accept every table in full in one message |
| ChatGPT: no sheet file | Work is not on the plan, or project memory is project-only (cg-14). Accept the tables in one message |
| ChatGPT: check sample takes too long outside the project | Paste only "My rules" and the core rule from the brief, attach the 3 files, and send. Record the time on the card test sheet |
| Copilot: the agent ignores the knowledge files (no license or billing) | Use the no-license box on the Copilot card |
| Copilot: `.md` or CSV upload refused | Use the `.txt` copies and the `.xlsx` files. In chat, paste the text if upload fails |
| Copilot: output file gone | Files last for the session only (mb-11). Rerun step 3 |
| Gemini: gaps not calculated | Type the actual values and the range into the Google Sheet copy. The formulas do the math |
| Gemini: the new files will not add to the skill | Upload the whole skill again with the 2 new files (gm-01). If that fails, paste the job card text in chat with the run |
| A learner's own metrics are not aggregated or hold customer names | Stop. Use the case data for the lab. On Monday, ask for an aggregated export |
| A learner is far behind from module 4 | Rebuild from kit-m5 (about 5 minutes) before step 1 |
| Connector lane fails | Use the core path (upload). The instructor does not troubleshoot connectors in class |

- Case notes (checked 2026-12-08 against the case files; no `open_items` entry is owned by the module builder in this spec):
  1. `business-case.md` states the outcome and the output in plain words. A model that reads it closely may avoid the error. That is why the rehearsal output is saved (`planted-errors.md`, "Important").
  2. `expected-results.md` lab 5 says a negative OS-3 gap "(fewer days than target) is good". The sheet reverses the sign for lower-is-better measures, so the -1.7% and -3.2% gaps mean 1.7 and 3.2 percent worse than target (2.35 and 2.29 days against 2.31 and 2.22). The result "ok" is right; the sentence is not (question 11, change 1).
  3. The outcome sheet Flag formula (column Q) tests 2 months only ("off target 2 months" when both months are off). If a learner sets 3 months, the agent reports from the rule; the sheet column still shows the 2-month test.
  4. Range in B3 is blank in the template. With B3 blank the Off columns show "set range". The agent writes the PM's value there in step 3.
  5. PX-1 is cumulative since 2027-06-01. PX-2 is a month-end count. Both are counts of sites or units, so the names look alike; only the definitions differ.
  6. The OS-1 targets (2,000 and 2,600) are the business case outcome path. KR2.2 baseline 1,200 and target 7,500 by 30 June 2028 match the path ends.
  7. The check sample carries its own target column. The lab exports do not; their targets come from the outcome sheet. CL-1 in the check sample is not an outcome sheet row.
  8. The case PM's "no change" choice: less than 1 point in 2 months (`company.md` rule 5 table). CL-1 moved 0.2 points (61.8 to 62.0).
  9. OS-3 install days comes from the Fleet Data Platform, the internal platform team (internal product management example).
  10. The hard tooling commit (USD 412,000, 2027-12-15) is the module 3 decision. The case PM's note links lab 5 to it. If module 3 changes the business case decision text, update the 5.13 talk track (`kit-m5-expected.md`, section 2).
- Kept off the slides on purpose: every W1 figure (OI-10). Any statistic on outcome tracking (no product-team source; spec bottleneck). Every Trendslop figure (OI-10). E1 ("54% vs 36%") belongs to module 2. Any schedule setup (CAW-AI; not verified).

## 10. Course close

Runs after module 5. Full day 15 minutes (5 instructor-led, 10 hands-on). Half days 10 minutes (4 instructor-led, 6 hands-on). Spec `course_close`. Slides C.1 and C.2 are the recap of the manager loop. C.3 and C.4 are the hands-on Monday plan, because the spec puts "saves kit-final" in that segment. kit-final was released after slide 5.10 (B10), so learners already have it.

### Close minutes check

| Segment | Slides | Full day | Half day | Mode |
| --- | --- | --- | --- | --- |
| Recap of the manager loop. Themes: the AI gathers evidence and filters first, you decide; you set the rules in the brief; the roadmap is direction, the release plan is the promise | C.1, C.2 | 3 + 2 = 5 | 2 + 2 = 4 | Instructor-led |
| Monday plan: save kit-final and the outcome sheet, pick the first job, set an audit date. Take-home: production readiness checklist | C.3, C.4 | 2 + 8 = 10 | 1 + 5 = 6 | Hands-on |
| Total | 4 slides | 15 (5 + 10) | 10 (4 + 6) | |

### No repeated slide

| Market Research close slide (do not repeat) | This course | Difference |
| --- | --- | --- |
| "Five audits, five rules" (table of labs) | C.1 "Read your own My rules" | The learner reads their own brief on screen. No lab table. Shows which rules are values the PM set and which came from audits |
| "Five calls the agent never made" | C.2 "Five decision fields. All blank until you filled them" | Built on this course's decision fields and the release plan line. No "magic number" line (spec theme) |
| "Take it home: kit-final" | C.3 "Save the agent and its records" | Adds the outcome sheet with the keep, change or stop decision (B9) and the record sheets |
| "Your Monday plan" | C.4 "First job, first audit, first cadence" | Adds the review cadence (whiplash theme) and the production readiness review |

### Slide C.1: Read your own My rules
- Layout: Blank
- Minutes: 3 (half day 2)
- On-slide text: Headline: "Read your own My rules." "Open your brief. Scroll to the last section." Two labels: "Values you set: your range, your months, your capacity limit, your validated rule." "Rules your audits wrote: shared team totals, problem before feature words, quote terms, own evidence, outcome before metric name." Bottom line: "The checks catch what you predicted. Your audit catches what you did not."
- Visual intent: A cropped screen of a brief with the heading "My rules (the PM adds a rule here after each audit)" and 7 short lines, greyed. Two colored brackets on the left: teal for values the PM set, orange for rules from audits. No lab numbers, no table.
- Sources: none (`kit/kit-final/brief-v6.md`, "My rules"; spec `course_agent.manager_loop`; case `planted-errors.md`)

Notes:
```
POINT: Each learner's brief now holds the values they set and the rules their audits wrote, and that section is the record of how they manage the agent.
Talk Track:
[ASK LEARNERS TO OPEN THEIR BRIEF ON THEIR PLATFORM]
Open your brief. Scroll to the last section. "My rules".
This morning it was empty.
Read it now. Some lines are values you set. Your off-target range. Your months. Your capacity limit. Your validated rule.
The agent did not pick those numbers. You did. Another PM would pick different ones.
The other lines are rules your audits wrote.
In every lab, a quality check passed and the error was still there. A per-program total. A feature word. A quote. A theme's evidence. A metric name.
Your audit found it. Then you wrote one rule.
That is the manager loop. Brief, checks, hand-off rules, run, review the flag report, audit, decide, tune, run again.
The checks catch what you predicted. Your audit catches what you did not.
[FULL DAY: ASK "Which rule would you never have written before the audit?" TAKE 1 ANSWER]
TRANSITION: And there is one part of the brief that never filled itself.
```

### Slide C.2: Five decision fields. All blank until you filled them
- Layout: Blank
- Minutes: 2 (half day 2)
- On-slide text: Headline: "Five decision fields. All blank until you filled them." 1. Fund, pause or stop, and change the work or the strategy. 2. Yes, no or later, and the reason. 3. Go, hold or stop at the commit point. 4. Accept, defer or reject the change. The release plan is the promise. 5. Keep, change or stop the investment. Bottom line: "The AI gathers evidence and filters first. You decide."
- Visual intent: Five empty form fields, one per job, each with a small job icon. Each field has a pen cursor, not an agent icon. Line 4 has a small "roadmap: direction / release plan: promise" tag. Bottom line in orange.
- Sources: none (spec `course_close`, `course.themes`; `pm_decision` of modules 1 to 5; brief v6 "Decision fields")

Notes:
```
POINT: In all five jobs the agent left the decision field blank, and the PM filled it with a reason.
Talk Track:
Your brief has a section called "Decision fields". The agent never fills them.
Five jobs. Five decision fields.
Portfolio pack: fund, pause or stop. And whether the work or the strategy needs to change.
Requests: yes, no or later, with your reason.
Business case: go, hold or stop at the commit point.
Roadmap: accept, defer or reject each change. The roadmap is direction. The release plan is the promise. The agent never turns one into the other.
Outcomes: keep, change or stop the investment.
The agent gathered the evidence and filtered first. Every time.
You decided. Every time.
Strategy is where your product judgment counts most. The agent gives you time for it.
TRANSITION: Now save what you built.
```

### Slide C.3: Save the agent and its records
- Layout: Activity
- Minutes: 2 (half day 1)
- On-slide text: ACTIVITY. 2 MIN. 1. Download kit-final from the Learning Hub (released after the lab 5 reveal). 2. Copy your brief text into `my-brief.txt`. 3. Download your outcome sheet. Write your keep, change or stop decision next to it. 4. Keep your 5 record sheets. Only what your company allows.
- Visual intent: Orange band. A folder icon labeled kit-final with 4 small items: brief, job cards, sheets, record sheets. Timer 2 MIN (half day 1).
- Sources: none (spec `catch_up_kits` kit-final; `kit/kit-final/README.md`; B9)

Notes:
```
POINT: Each learner saves kit-final, their own brief, and the outcome sheet with their keep, change or stop decision, because module 5 has no separate log save card.
Talk Track:
The goal of this activity is to save the agent and its records before you leave.
kit-final is the complete agent. Brief v6, five job cards, the sheets and logs. It rebuilds on your own work in about 5 minutes. The rebuild card is the same one you used all day.
Your own brief is better than brief v6. It has your values. Copy it into a file called my-brief.txt.
Then the outcome sheet. Download it. Write your keep, change or stop decision and your reason next to it. That is the log for today's job.
Keep your record sheets. They are your evidence from five labs.
Save only what your company allows. Case files are fine. Your own data stays where your company says.
[HALF DAY: 1 MINUTE. SAY: "Step 1 and 2 now. Steps 3 and 4 tonight."]
TRANSITION: One last activity. Your Monday plan.
```

### Slide C.4: First job, first audit, first cadence
- Layout: Activity
- Minutes: 8 (half day 5)
- On-slide text: ACTIVITY. 8 MIN. Open `monday-plan.md` in kit-final. 1. Pick the one job you run first on your own work. 2. Set your first audit date and sample. 3. Set how often you run it, and how often you review priorities. 4. Book a production readiness review: data science, privacy, compliance.
- Visual intent: Orange band. Four numbered steps, large. A calendar with 3 empty dates. A small checklist icon for the readiness review. Timer 8 MIN (half day 5).
- Sources: none (spec `course_close` segment 2, `data_safety_note.production_readiness_checklist`, `course.themes` whiplash line)

Notes:
```
POINT: Each learner leaves with one job to run on their own work, an audit date, a cadence and a date to test the agent with data science, privacy and compliance.
Talk Track:
The goal of this activity is to leave with a plan you start on Monday.
Open monday-plan.md in kit-final.
One. Pick one job, not five. The one where your team loses the most time today.
Is your tool approved for those inputs? If not, your first job is a question to IT or security. Write it down.
Two. Set your first audit date. Use the same sample size as in the lab.
Three. Set your cadence. How often the job runs. How often you review priorities from it.
Remember the whiplash line. Measure often. Change priorities at your own pace, often each quarter.
Four. Before anyone relies on the agent, test it. The production readiness checklist is in kit-final. Book the review with data science, privacy and compliance. The agent is a tool you manage. It is not a data guard.
[START AN 8-MINUTE TIMER. HALF DAY: 5. WALK THE ROOM OR VISIT THE BREAKOUT ROOMS]
[AT MINUTE 6 (HALF DAY 3): TAKE 2 ANSWERS: "Which job first, and when is your audit?"]
[IF TIME IS SHORT: STEPS 1 AND 2 IN CLASS. STEPS 3 AND 4 ON MONDAY]
Thank you. You came in to learn a tool. You leave as the manager of an agent that does five jobs, with rules you wrote.
[END OF COURSE]
```

### LD spec: course close Monday plan

| Field | Value |
| --- | --- |
| Objective | Save kit-final, the learner's own brief and the outcome sheet with the keep, change or stop decision. Pick the first job to run on own work, set an audit date and a cadence, and plan the production readiness review (spec `course_close` segment 2) |
| Timing | Full day 10 minutes (C.3 2, C.4 8). Half day 6 minutes (C.3 1, C.4 5) |
| Setup (Zoom) | Main room. Learners work alone. Chat for the 2 answers. No breakout rooms |
| Setup (in person) | Learners work alone at their tables. Instructor walks the room |
| Steps per platform | None. Same on all 4 platforms. Saving the brief: copy the instructions text (Claude project instructions, ChatGPT **Project settings**, Copilot **Instructions**, Gemini skill instructions) into `my-brief.txt` |
| Materials | `kit/kit-final/` (README with the rebuild steps, brief v6, 5 job cards, case files, `monday-plan.md`, `production-readiness-checklist.md`). The learner's 5 record sheets. The learner's outcome sheet |
| Success criteria | `monday-plan.md` has a job, a first run date, an audit date and sample, and a cadence. kit-final and `my-brief.txt` are saved. The outcome sheet is saved with a keep, change or stop decision and a reason |
| Debrief questions | Which job first, and when is your audit? (2 answers) |
| Fallback path | No Learning Hub access: the instructor shares the kit-final folder link after class. Short on time: sections 1 and 2 of the plan in class, the rest on Monday. Own tool not approved: the first job is a request to IT or security |
| Learner evidence | Filled `monday-plan.md`. Saved `my-brief.txt`. Outcome sheet with the keep, change or stop decision |

### Instructor notes (close)

- Timing flex: behind, keep C.2 and C.4 steps 1 and 2. Read C.1 as one line: "Open My rules. Every value is yours. Every other rule came from an audit." Never cut C.4.
- C.1 needs the learner's own brief. A learner who rebuilt from a catch-up kit has the Larkspan rules. That is fine: ask which value they would change on their own work.
- Do not show a table of labs, errors and rules on C.1 (house rule 9: Market Research C.1).
- Do not say "no magic number" (spec theme note).
