# kit-m4: the start state module 4 assumes

Module 4 builder, 2026-12-08. Module 4 starts from `kit-m4`, the state after module 3. Module 3 builds it in `modules/m3/kit/kit-m4/`. This file lists what module 4 needs from it, then compares it with what module 3 delivered.

Sources: spec `course_agent.catch_up_kits` (kit-m4), `course_agent.growth`, `knowledge_file_budget`, `copilot_no_license_fallback`, `gate_2_designs.ps_10`, `case/expected-results.md` (lab 4), `modules/m4/module.md`.

Status words:

- **No change**: a copy from an earlier kit or the case, as it is.
- **Module 2 or 3 sets**: that builder writes it. The constraint in the last column binds it.
- **Module 4 adds**: module 4 owns the file. It goes into `kit-m4` so a learner who rebuilds from `kit-m4` has the step 1 files already in.

## 1. Files

| # | File | Loads into | Status | Constraint for module 4 |
| --- | --- | --- | --- | --- |
| 1 | `README.md` (no `.txt`) | Not loaded | Module 3 sets | Says 14 knowledge files after module 4 starts. Says the run files are sent in chat. Points to the rebuild card |
| 2 | `brief-v4.md` (+ `.txt`) | Instructions | Module 3 sets | "My rules" is the last section, rules 1 to 3. No "Confidential terms" section (lab 4 adds it). Core rule keeps "or a release date". 2,911 or fewer keeps brief v5 at 3,732 or fewer (module 5 contract: 4,000) |
| 3 | `job-card-portfolio-pack.md` (+ `.txt`) | Knowledge | No change (`kit-m2`) | 1,365 |
| 4 | `strategy-okrs-kpis.md` (+ `.txt`) | Knowledge | No change (`kit-m2`) | Holds KR1.2. The trace check reads the key results |
| 5 | `capacity-sheet.xlsx` (+ `.csv`) | Knowledge | No change (`kit-m2`) | Q1 2028: Firmware team 90 + 60 = 150 percent, Cloud team 55 + 25 + 15 = 95 percent. CR-07 adds 40 and 10 |
| 6 | `job-card-requests.md` (+ `.txt`) | Knowledge | Module 2 sets (copy from `kit-m3`) | 1,500 or fewer |
| 7 | `problem-backlog.xlsx` (+ `.csv`) | Knowledge | No change (case file) | Column `evidence_order` |
| 8 | `request-decision-log.xlsx` (+ `.csv`) | Knowledge | Module 2 sets (copy from `kit-m3`) | **The pass rule reads it.** REQ-112 has decision "yes" with a reason and a date (DL-2027-16, 2027-11-22). REQ-116 has "later" (DL-2027-20). Columns `decision`, `reason`, `date` |
| 9 | `roadmap.xlsx` (+ `.csv`) | Knowledge | No change (case file) | 18 data rows: 16 items, RM-08 twice, one T-05 row with no item. RM-14 links to PB-02 with own evidence REQ-079 only |
| 10 | `job-card-business-case.md` (+ `.txt`) | Knowledge | Module 3 sets | 1,500 or fewer. Module 4 does not read it |
| 11 | `business-case.md` (+ `.txt`) | Knowledge | Module 3 sets | Module 4 does not read it. Module 5 does (see `modules/m5/kit-m5-expected.md`) |
| 12 | `business-case-sheet.xlsx` (+ `.csv`) | Knowledge | Module 3 sets | Module 4 does not read it |
| 13 | `job-card-roadmap.md` (+ `.txt`) | Knowledge | Module 4 adds (`modules/m4/kit/lab-4/`) | 1,662 after the module 4 revision of 2026-12-08 (question 4 in `module.md`). Module 3 must copy the revised file again |
| 14 | `release-plan.xlsx` (+ `.csv`) | Knowledge | Module 4 adds (case copy) | RP-01 to RP-05. RP-01 on R-2028.1 (2028-02-15) uses the Firmware team |
| 15 | `roadmap-decision-log.xlsx` (+ `.csv`) | Knowledge | Module 4 adds (case copy) | RL-2027-01 to RL-2027-06. No RL-2027-07 (the learner writes the CR-07 entry in lab 4) |
| 16 | Run files: `validated-problem-backlog` (`.xlsx` + `.csv`), `evidence-log` (`.xlsx` + `.csv`), `m4-change-request-cr-07.md` | Sent in chat | No change (case copies) | Not counted |
| 17 | `confidential-terms-list.md` (+ `.txt`) | Pasted into the brief | No change (case copy) | 5 terms |
| 18 | `copilot-fallback-instructions-m3-v4.txt` | Copilot Instructions, no license, to rerun job 3 | Module 3 sets | 8,000 or fewer. Module 4 has its own fallback text in `lab-4` |

Knowledge files after module 4 starts: 14, counting the instructions (rows 2 to 15). Spec G2-PF-06 counts 4, 8, 11, 14, 16.

## 2. Facts lab 4 reads from kit-m4 (acceptance test)

| Lab 4 item | Record | File | Exact value |
| --- | --- | --- | --- |
| CR-07 passes the pass rule | DL-2027-16 | `request-decision-log` | REQ-112, decision "yes", reason starts "Problem PB-02 is validated.", date 2027-11-22 |
| CR-08 may stop at the pass rule | DL-2027-20 | `request-decision-log` | REQ-116, decision "later", condition "PB-06 meets the validated rule" |
| Past decision flag | DL-2027-09 | `request-decision-log` | "later", condition "Three pharmacy chains ask" |
| Planted error | DL-2027-08 | `request-decision-log` | REQ-079, "yes", "Low effort. Sales needs it for one chain." |
| Release plan flag | Firmware team, Q1 2028 | `capacity-sheet` | 150 percent before CR-07 |
| Dependency flag | Cloud team, Q1 2028 | `capacity-sheet` | 95 percent before CR-07 |
| Rule 4 lands in the right place | "My rules" | `brief-v4` | Last section, rules 1 to 3 |

## 3. Reconcile with module 3

Compared with `modules/m3/kit/kit-m4/` on 2026-12-08. Module 4 did not edit module 3 files.

| # | Mismatch | Better source | Action |
| --- | --- | --- | --- |
| 1 | Brief v4 is 2,911 characters. The earlier module 4 draft used a provisional brief v4 of 2,772 and a target of 2,679 | Module 3 | Done in module 4. Brief v5 rebuilt on module 3's brief v4 (3,732). Both fallback texts rebuilt (6,003 and 6,849; 5,733 and 6,579 after the job card revision). Counts updated in `module.md` and the READMEs |
| 2 | Brief v4 rule 2 ends "(the Larkspan PM's choice; on your own work, write yours)." Rule 3 ends "Name the quote, the minimum order, the plan volume and the cost line it affects." The earlier brief v5 had neither ending | Module 3 | Done in module 4. Brief v5 keeps module 3's rules 1 to 3 word for word |
| 3 | Module 3 committed a brief v4 with two orders in "Order" (order by swing), then reverted to one order in its working copy on 2026-12-08 | Module 3 (working copy) | Done in module 4. Brief v5 follows the working copy (one order). If module 3 commits the two-order text, rebuild brief v5 and both fallback texts |
| 4 | `job-card-requests`, `request-decision-log` and `job-card-roadmap` were not in module 3's committed `kit-m4` | Module 2 (`kit-m3`) and module 4 (`lab-4`) | Module 3's working copy now has all 3 (byte copies of module 2's files and of `lab-4/job-card-roadmap.md`). Not yet committed at this check. Module 4 cards need `kit-m4/request-decision-log` for the pass rule recovery |
| 5 | Module 3 changed `job-card-business-case` (1,499 to 1,500) in its working copy | Module 3 | Done in module 4. `kit-m5` holds the new copy |
| 6 | `kit-m4` README gives 2,794 for `business-case.txt`. Measured: `.md` 2,799, `.txt` 2,795 (bold marker only) | Measured | Information for module 3. Module 4 uses 2,795 in `kit-m5/README.md` |
| 7 | `kit-m4` README says the capacity sheet is "after the module 1 Q4 run". Module 4's kit-m5 README says "Q1 2028 asks (no change since `kit-m2`)". The files are the same | Either | No action. Same file, two descriptions |
| 8 | `kit-m4` README calls `job-card-roadmap` "Copy of the module 4 draft" | Module 4 | Information. If Dan changes the job card at Gate 3 (question 4), module 3 copies it again |
| 9 | Module 4 revised `job-card-roadmap` on 2026-12-08 (release plan trigger from spec `ps_10` step 9, "When" line, shorter text: 1,932 to 1,662). Module 3's `kit-m4/job-card-roadmap.md` and `.txt` are now the old text | Module 4 (`lab-4`) | Module 3 copies `lab-4/job-card-roadmap.md` and `.txt` again and recounts its README. Module 4 did not edit module 3 files |

Everything else matches: file names, the 14-file count, the run files, the confidential terms list, the release plan and roadmap decision log (byte copies of the case files), the capacity sheet, the problem backlog, the roadmap and the strategy file.
