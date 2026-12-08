# kit-m5: what it must contain (contract for the module 4 builder)

Module 5 builder, 2026-12-08. Written before modules 2 to 4 exist (they are built in parallel). Module 5 starts from kit-m5, the state after module 4. This file lists what kit-m5 must hold, so module 4 makes it to match and module 5 runs as written. Decision for Dan: Q1 in `modules/m5/module.md`.

Sources: spec `course_agent.catch_up_kits` (kit-m5), `course_agent.growth` (modules 1 to 5), `knowledge_file_budget`, `copilot_no_license_fallback`, `case/expected-results.md` (lab 5) and `case/README.md` (files by lab).

Where kit-m5 goes: `modules/m4/kit/kit-m5/` (module 4 builder). The lab 5 files are in `modules/m5/kit/lab-5/`. The draft brief v5 that the module 5 builder wrote (`kit/kit-m5-draft/`) is removed: module 4 delivered the real one. Section 5 records the check.

Status words:

- **No change**: copy as it is from the kit named.
- **Module 2, 3 or 4 sets**: that builder writes it. The constraint in the last column binds it.
- **From module 5**: copy from `modules/m5/kit/lab-5/` as it is.

## 1. Files

| # | File | Loads into | Status | Constraint for module 5 |
| --- | --- | --- | --- | --- |
| 1 | `README.md` (no `.txt`) | Not loaded | Module 4 sets. Pattern: `modules/m1/kit/kit-m2/README.md` | Says: 14 knowledge files after module 4; lab 5 adds 2 (16 at the end). Lists the rebuild card place |
| 2 | `brief-v5.md` (+ `.txt`) | Instructions | Module 4 sets (delivered: `modules/m4/kit/kit-m5/brief-v5.md`, 3,732) | Keeps, word for word from brief v2: the core rule sentence with "an investment change", the "Rules the PM sets" section, the "Flag report" and "Decision fields" sections. "My rules" stays the last section, so lab 5 adds its lines at the end. 4,000 characters or fewer (see section 4) |
| 3 | `job-card-portfolio-pack.md` (+ `.txt`) | Knowledge | No change (`kit-m2`) | 1,365 |
| 4 | `strategy-okrs-kpis.md` (+ `.txt`) | Knowledge | No change (`kit-m2`) | Holds KR1.2, KR2.1, KR2.2, KR3.1 with baselines from 30 September 2027 (section 2) |
| 5 | `capacity-sheet.xlsx` (+ `.csv`) | Knowledge | No change (`kit-m2`, Q1 2028 asks), unless module 4 saves a new state | Lab 5 does not read it |
| 6 | `job-card-requests.md` (+ `.txt`) | Knowledge | Module 2 sets | 1,500 or fewer |
| 7 | `problem-backlog.xlsx` (+ `.csv`) | Knowledge | Module 2 sets (case file) | Lab 5 does not read it. Column `evidence_order`, never "priority" |
| 8 | `request-decision-log.xlsx` (+ `.csv`) | Knowledge | Module 2 sets: the decided request batch 1 cards (`expected-results.md`, lab 2 example decisions) | Lab 5 does not read it |
| 9 | `roadmap.xlsx` (+ `.csv`) | Knowledge | Module 4 sets (state after lab 4) | Lab 5 does not read it |
| 10 | `job-card-business-case.md` (+ `.txt`) | Knowledge | Module 3 sets | 1,500 or fewer |
| 11 | `business-case.md` (+ `.txt`) | Knowledge | Module 3 sets (case file, or a new version after the Q4 run) | **Lab 5 reads it.** The outcome line and the outcome path stay word for word (section 2). 2,800 or fewer |
| 12 | `business-case-sheet.xlsx` (+ `.csv`) | Knowledge | Module 3 sets | Lab 5 does not read it |
| 13 | `job-card-roadmap.md` (+ `.txt`) | Knowledge | Module 4 sets | 1,500 or fewer |
| 14 | `release-plan.xlsx` (+ `.csv`) | Knowledge | No change (case file) | Lab 5 does not read it |
| 15 | `roadmap-decision-log.xlsx` (+ `.csv`) | Knowledge | Module 4 sets: the decided CR-07 entry (the case PM's example) | Lab 5 does not read it |
| 16 | `job-card-outcomes.md` (+ `.txt`) | Knowledge (lab 5, step 1) | From module 5 | 1,495. Spec: kit-m5 "adds the outcome job card and outcome sheet" |
| 17 | `outcome-sheet.xlsx` (+ `.csv`) | Knowledge (lab 5, step 1) | From module 5 (copy of `case/outcome-sheet.xlsx`, range B3 blank) | Do not fill B3 or the actuals. Lab 5 step 2 and step 3 fill them |
| 18 | Run files: `validated-problem-backlog`, `evidence-log`, `m4-change-request-cr-07.md`, `confidential-terms-list.md` | Not knowledge | Module 4 sets | Not counted (spec `knowledge_file_budget`) |
| 19 | `copilot-fallback-instructions-m4-v5.txt` | Copilot Instructions, no license, to rerun job 4 | Module 4 sets | 8,000 or fewer (mb-01) |

Knowledge files after module 4: 14 (files 2 to 15, the brief counted as one). Lab 5 adds files 16 and 17: 16 at the end (spec G2-PF-06: 4, 8, 11, 14, 16).

If module 4 puts files 16 and 17 in kit-m5, a learner who rebuilds from kit-m5 skips lab step 1 for those 2 files. If module 4 leaves them out, lab step 1 adds them from `lab-5/`. Both work. Module 4 tells module 5 which (section 3, choice 5).

## 2. Facts lab 5 reads from kit-m5 (acceptance test)

The lab 5 results in `case/expected-results.md` use these records. If kit-m5 changes one, a lab 5 pass condition fails.

| Lab 5 item | Record it needs | In which kit-m5 file | Exact text or value |
| --- | --- | --- | --- |
| The business case outcome (the audit target) | Outcome and output line | `business-case.md` | "**Outcome:** active paid Probe X sites (Probe X activated, paid Cloud plan). **Output:** units shipped to resellers. They are not yet active paid sites." |
| OS-1 baseline and targets | Outcome path | `business-case.md` | "2027-09: 1200. 2027-10: 2000. 2027-11: 2600." (and the rest of the path to 2028-06: 7500) |
| Labels: outcome if named in the business case or a key result (`company.md` rule 5) | KR2.2, KR3.1, KR2.1, KR1.2 | `strategy-okrs-kpis.md` | KR2.2 Active paid Probe X sites (1,200). KR3.1 Cloud subscription attach rate (62.5%). KR2.1 Install days per site (2.40). KR1.2 Customers with no missing records at last audit (71.0%) |
| Check sample label (debrief) | KR3.1 and K1 | `strategy-okrs-kpis.md` | K1 Cloud attach rate definition, word for word |
| The core rule (no keep, change or stop line) | Core rule | `brief-v5.md` | "Never recommend funding, a priority, an investment change, fund, pause or stop, or a release date." |
| The hard tooling commit (the case PM's note) | Decision line | `business-case.md` | "Decision: hard tooling commit, 2027-12-15." If module 3 changes the decision text (for example, the gate recommendation "hold"), tell module 5: the debrief note text on slide 5.13 cites it |

Lab 5 does not need any other module 2 to 4 output. A learner who did not finish modules 2 to 4 can still run lab 5 from kit-m5.

## 3. Choices module 4 must tell module 5

| # | Choice | Why module 5 needs it |
| --- | --- | --- |
| 1 | The number of the last rule under "My rules" in brief v5 | The lab 5 cards and slides add lines by name ("Outcome job: ..."), not by number. Brief v6 in kit-final numbers them. The draft has 5 |
| 2 | The exact text of each rule modules 2 to 4 add, and where each lives (brief or job card) | Brief v6 in kit-final copies it |
| 3 | The brief v5 character count | Module 5 section 8 and the Copilot fallback sum (section 4) |
| 4 | Final job cards for jobs 2, 3 and 4, and the decided log files | kit-final copies them |
| 5 | Are `job-card-outcomes` and `outcome-sheet` in kit-m5? | Lab 5 card step 1 note and the kit-m5 README |
| 6 | Did module 3 change `business-case.md` (version, values, decision text)? | Section 2 rows 1, 2 and 6 |

## 4. Character budget (Copilot no-license fallback, module 5)

The module 5 fallback holds a header, brief v5, the outcome job card and a quoted business case outcome excerpt. The learner then adds 2 lines under "My rules" (about 370 characters; 369 in brief v6). Limit 8,000 (mb-01).

| Part | Characters (Python `len`, 2026-12-08) |
| --- | --- |
| Header | 455 |
| Brief v5 (module 4, without the last line break) | 3,731 |
| Outcome job card | 1,494 |
| Business case excerpt | 627 |
| Separators | 17 |
| Total (`lab-5/copilot-fallback-instructions-m5.txt`) | 6,324 |
| Plus lab 5 lines (step 2 and debrief) | about 6,693 |

Brief v5 can grow to about 4,800 characters and the fallback still fits under 8,000. The contract sets 4,000 to keep a margin. The course design budget for a core brief is 3,500 (spec `copilot_no_license_fallback`); the module 4 brief v5 is over it by 232 (question for Dan, Q6 in `module.md`).

When modules 2 to 4 are built, the module 5 builder (or the coordinator) checks kit-m5 against this file, rebuilds the fallback text with the real brief v5, and fills kit-final.

## 5. Check of the delivered kit-m5 (module 5 builder, 2026-12-08, revised)

Module 4 delivered kit-m5 in `modules/m4/kit/kit-m5/`. Modules 2 to 4 are revised, and kit-m5 is final. Result: it matches this contract. Lab 5 runs as written. Rechecked on 2026-12-08 against the final kit-m5 files (brief v5 saved 08:48:52, `job-card-requests` saved 09:08:01, `job-card-roadmap` saved 09:03:35).

| Contract item | Result |
| --- | --- |
| README: 14 knowledge files, lab 5 adds 2, rebuild card place | Pass |
| Brief v5: core rule with "an investment change" | Pass |
| Brief v5: "Rules the PM sets", "Flag report" and "Decision fields" word for word from brief v2 | Pass |
| Brief v5: "My rules" is the last section | Pass |
| Brief v5: 4,000 characters or fewer | Pass: 3,732 |
| `strategy-okrs-kpis`, `job-card-portfolio-pack`, `capacity-sheet` unchanged | Pass: same bytes as module 1 `kit-m2` |
| `business-case.md` outcome line, outcome path and decision line (section 2) | Pass: same bytes as `case/business-case.md` |
| Choice 5: outcome job card and outcome sheet in kit-m5? | No. Lab step 1 adds them from `lab-5/`, as the cards say |
| Choice 6: did module 3 change the business case? | No |
| Files 6, 8, 10, 11, 12 in kit-m5 | Pass: all in the folder |
| Job card budget 1,500 | `job-card-portfolio-pack` 1,365, `job-card-requests` 1,499, `job-card-business-case` 1,500: pass. `job-card-roadmap` 1,662: over by 162 (module 4 item, not a module 5 change) |

What module 5 built on the final kit-m5 (revision, 2026-12-08):

| Module 5 file | How it was built | Characters |
| --- | --- | --- |
| `kit/kit-final/brief-v6.md` (+ `.txt`) | Current `brief-v5.md`, with a new title line and line 3, plus "My rules" 6 and 7 at the end. No other line differs | 4,186 |
| `kit/lab-5/copilot-fallback-instructions-m5.txt` | Header, current brief v5, `job-card-outcomes`, business case excerpt | 6,324 |
| `kit/kit-final/copilot-fallback-instructions-m5-v6.txt` | Header, brief v6, `job-card-outcomes`, business case excerpt | 6,800 |
| kit-final jobs 1 to 4 files: 4 job cards (`.md` and `.txt`), `business-case`, `strategy-okrs-kpis` (`.md` and `.txt`), 7 sheets (`.xlsx` and `.csv`) | Copied from kit-m5. Same bytes (checked with `cmp`) | see `module.md` section 8 |

If any kit-m5 file changes again, rebuild the 3 texts above and recopy the files.
