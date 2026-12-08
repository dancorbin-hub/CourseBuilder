# Consistency report: module 5 (and course close)

Reviewer: consistency reviewer, 2026-12-08. Scope: `modules/m5/` (module.md incl. section 10, card-test.md, kit-m5-expected.md, kit/), start state `modules/m4/kit/kit-m5/`, `spec.yaml` m5 entry, `course_close`, `planted_error_fade`, `case/`, Gate 2 decision 7.

## Checks

| # | Check | Result | Line that fails or note |
| --- | --- | --- | --- |
| 1 | Spec match | Pass | Title, objectives m5-o1 to o4, rung 3 plus, 55/50 minutes, arc, goal, PM decision, 6 card steps, warning none, learner evidence match. Spec planted error names the metric "Probe X units shipped to resellers"; the approved case calls it PX-1 "Probe X paid sites shipped". Module follows the case (Consider 4) |
| 2 | Case match | Pass | PX-1 2,080/2,690, PX-2 1,490/1,780, gaps -25.5/-31.5 and +4.0/+3.5, 590/910, OS-2 to OS-4, CL-1 61.8/62.0, CT-1 410/640 (+56.1%), case PM note: all match `m5-metrics-*.csv`, `m5-check-sample.csv`, `outcome-sheet.csv`, `expected-results.md`, `planted-errors.md`. Q11 (OS-3 gap sign sentence in `expected-results.md`) is correct: sheet note A4 contradicts it |
| 3 | Planted error | Concern | Error is in the run data (PX-1). No warning box, no "Audit before you approve", success check is general, debrief reveals it and names the audit. But `kit/lab-5/lab-5-record-sheet.md` line 40, column "What that metric's definition counts (from the export)", plus line 38 "First, the outcome named in the business case", spell out the exact finding method in `planted-errors.md` ("Reading the metric definition against the business case outcome text"). That is an audit hint in the no-hint lab. B6 says "neutral"; it is not neutral |
| 4 | Demo to lab | Pass | Claude only. Same job card, sheet, rule line. Demo prompt "Run the outcome job for October 2027" (October only, spec arc) vs card "Run the outcome job" (B3) |
| 5 | Cards | Pass | Same 6 steps on 4 platforms, 1 action each, 20 words or fewer. Opening line, save note, check date, data safety, "Start here with sample data", pass condition with `m5-check-sample` on all 4. Stretch: none, schedules not verified |
| 6 | Kit | Concern | `.txt` copies present. Job card 1,495, business case 2,795, fallbacks 6,325 and 6,801 (under 8,000). Brief over 3,500 (Q6, disclosed). But brief v6 and both fallback texts are not built on the current brief v5, and kit-final `job-card-business-case` is stale (Must fix 1 to 3) |
| 7 | Timing | Pass | 7+8+7=22, 25+8=33 (40/60). Half day 6,7,7,23,7. Card step minutes 3,2,4,4,6,5 + 1 = 25 (half 23) match slide 5.9 time guide. 5.12 = 3. Agenda 15:20 55 min, close 16:15 15 min. Close 5/10 (half 4/6) matches `course_close` |
| 8 | Notes | Pass | Every slide (5.1 to 5.14, C.1 to C.4) has `POINT:` then `Talk Track:`. No `[AI USE CASE TT]`. Story slot 5.2 optional, told as heard from others, skip path |
| 9 | Registry | Pass | No registry entry for outcome vs output or course close. Close slides differ from Market Research close (section 10 table) |
| 10 | Words | Pass | No em or en dashes. No "exception" or "escalation". "Pattern" only in talk track (5.2, 5.7) and builder notes, not agent output. "Validated" in kit-final only in module 4 copies (rule 5, roadmap and request job cards), not lab 5 output |
| 11 | Carry forward | Concern | No next module. kit-final must equal kit-m5 + lab 5 files + brief v6 (= v5 + rules 6, 7). Fails on brief v6, fallback texts, `job-card-business-case`. Jobs 2 to 4 sheets, logs, other job cards: same bytes as kit-m5. Outcome sheet and job card: same as case / lab-5. Course close C.1 to C.4 match `course_close` segments |
| Extra | Gate 2 decision 7 | Pass | Echo on slide 5.10 on-slide text and talk track (Firmware 200 percent vs metric name), summary row, C.1 |

## Must fix

1. **Brief v6 is built on an old brief v5.** `m4/kit/kit-m5/brief-v5.md` changed at 08:48:52, after brief v6 (08:48:36). Diff, besides the intended header and rules 6 and 7:
   - Line 49 "Order": v6 has the old two-orders text ("You may write only two orders ... order by swing ..."). Current v5 (and m3 brief v4, m3 B8) has "The only order you may write is the evidence order of the problem backlog. It shows the amount of market evidence. It is not a priority."
   - Line 64 rule 2: v6 lacks "(the Larkspan PM's choice; on your own work, write yours)" that v5 now has.
   Rebuild `kit-final/brief-v6.md` and `.txt` from current v5 plus rules 6 and 7. Recount (now 4,187).
2. **Both Copilot fallback texts carry the same two stale lines.** `kit/lab-5/copilot-fallback-instructions-m5.txt` (labelled "brief v5", lines 51 and 66) and `kit-final/copilot-fallback-instructions-m5-v6.txt`. Rebuild both and recount 6,325 / 6,801 in module.md section 8, kit-m5-expected section 4, lab-5 README, kit-final README, card-test.md.
3. **kit-final `job-card-business-case.md` and `.txt` are stale.** They differ from kit-m5 on lines 5, 21 and 25 (old "Use the sheet order by swing" vs current "Copy the sheet's swing order. It is not a priority."). Recopy from kit-m5; count becomes 1,500 (update module.md section 8 and kit-final README "1,499").
4. **False status claims.** module.md line 5, kit-m5-expected section 5 last line, and B13 say brief v6 and both fallbacks "now use the module 4 brief v5 text". They do not. Correct them after fixes 1 to 3. Also brief v5 count: module.md lines 29, 665, Q6 and kit-m5-expected row 2 / section 5 say 3,733; the file is 3,732.
5. **Audit hint in the no-hint lab.** `lab-5-record-sheet.md` section 4: the column "What that metric's definition counts (from the export)" and the line "First, the outcome named in the business case" give the exact audit method. Make the columns neutral (for example "What I checked", "What I found"), or add it to question 8 so Dan decides it with card step 5. Fix B6 wording either way.

## Consider

1. Slide 5.9 cue at minute 14 "Open the exports and the business case. Do not trust the table" points to both files the error needs. "Do not trust the table" is the cross-lab habit (lab 3 record sheet uses it); "Open the exports and the business case" could be cut.
2. kit-final README says "For another job, paste that module's fallback text instead". Those texts are not in kit-final and use older briefs without later rules. Say where they are, or that they lack rules added later.
3. kit-final has no run files for job 4 (validated problem backlog, evidence log, CR-07, confidential terms list). Fine for own work; say so in the README if a learner wants to rerun the case.
4. Spec m5 `planted_error.error` names "Probe X units shipped to resellers"; the case metric is "Probe X paid sites shipped" (definition: units invoiced to resellers). Align the spec wording at the next spec change (needs Dan's yes).
5. Spec `planted_error_fade.rule` puts the pass condition on the lab brief slide; slide 5.8 gives a pointer only. Same practice as module 4 slide; fine if Dan accepts the pointer.
