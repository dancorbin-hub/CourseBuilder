# kit-m3 expected: the start state module 3 assumes

Course: `product-strategy-and-planning`. Module 3 builder, 2026-12-08.

Module 2 and module 3 were built in parallel. This file states what module 3 needs at the start of lab 3. Then it compares that with what module 2 delivers in `modules/m2/kit/kit-m3/` (read 2026-12-08). Module 3 files were fixed where module 2 is the better source. Module 2 files were not edited.

## 1. Agent state at the start of module 3

The learner's agent after module 2 (or a rebuild from `kit-m3`):

| Part | Expected | Why module 3 needs it |
| --- | --- | --- |
| Instructions | Brief v3: brief v2 plus "My rules" 2 (the lab 2 matching rule) | Lab 3 step 5 adds rule 3 under "My rules". Brief v4 is brief v3 plus rule 3 |
| Brief "Core rule" | Never recommend funding, a priority, an investment change, fund, pause or stop, or a release date | The business case job stops before go, hold or stop |
| Brief "Rules the PM sets" | Every range, threshold and age limit comes from the PM | Low, Base, High and the 180-day age limit are the PM's |
| Brief "Numbers" | Use the course sheet: write inputs, read results; else show each sum in full | The business case sheet does the math |
| Brief "Order" | First expected: the sheet's swing order as a second allowed order. After reconcile: module 2's line stays, and the job card calls the swing order a sheet result the agent copies (M2) | Job 3 lists assumptions in the sheet's swing order |
| Knowledge, job cards | `job-card-portfolio-pack`, `job-card-requests` | Jobs 1 and 2 stay. Lab 3 adds job 3 |
| Knowledge, records | `strategy-okrs-kpis`, `capacity-sheet` (after the module 1 Q4 run), `problem-backlog` (case copy), `request-decision-log` (case log plus the lab 2 decided rows), `roadmap` (case copy) | Module 4 reads the log (yes on REQ-112) from `kit-m4` |
| File count | 8, counting the instructions | Lab 3 step 1 adds 3 files: 11 (spec `course_agent.growth`) |
| Copilot text sizes | Brief v3 3,305 characters or fewer (so the lab 3 no-license text stays at 8,000 or fewer). Course budget 3,500 | Lab 3 fallback: header + brief v3 + job card (1,500) + business case (2,795) |

Files module 3 adds itself (in `kit/lab-3/`): `job-card-business-case` (`.md`, `.txt`), `business-case` (`.md`, `.txt`), `business-case-sheet` (`.xlsx`, `.csv`), `copilot-fallback-instructions-m3.txt`, `lab-3-record-sheet.md`. Run files come from the case folder: `m3-source-pack.md`, `m3-tooling-quote.md`, `m3-evidence-q4.md`, `m3-check-sample.md`.

## 2. What module 2 delivers in kit-m3

| File | Characters | Matches section 1 |
| --- | --- | --- |
| `brief-v3.md` / `.txt` | 2,690 | Yes, except the "Order" line (M2) |
| `job-card-portfolio-pack.md` / `.txt` | 1,365 | Yes. Same as `kit-m4` |
| `job-card-requests.md` / `.txt` | 1,495 | Yes |
| `strategy-okrs-kpis.md` / `.txt` | 2,770 for the `.txt` | Yes. Same as `kit-m4` |
| `capacity-sheet.xlsx` / `.csv` | sheet | Yes. Same as `kit-m4` |
| `problem-backlog.xlsx` / `.csv`, `roadmap.xlsx` / `.csv` | sheets | Yes. Same as the case |
| `request-decision-log.xlsx` / `.csv` | sheet | Yes. Case log plus DL-2027-12 to DL-2027-20 (2027-11-22). REQ-112 yes is DL-2027-16 |
| `business-case.md` / `.txt`, `business-case-sheet.xlsx` / `.csv` | 2,795 for the `.txt`; sheet | Not expected (M5). Same as the case files |
| `m3-source-pack.md` | run file | Not expected (M5). Same as the case file |
| `job-card-business-case.md` | missing | README says "Added by the module 3 builder" (M1) |
| `lab-2-request-decisions.md` / `.txt` | handout | n/a |
| `copilot-fallback-instructions-m2-v3.txt` | 7,346 | n/a (reruns job 2) |

## 3. Reconcile with module 2

| # | Mismatch | Module 3 expected | Module 2 delivers | Better source | Action |
| --- | --- | --- | --- | --- | --- |
| M1 | Job card for job 3 missing from `kit-m3` | A learner who rebuilds from `kit-m3` gets the job 3 card at lab 3 step 1 from `kit/lab-3/` | No `job-card-business-case` in `kit-m3`. README row says "Added by the module 3 builder" | Same pattern as module 1 to module 2 (kit-m2 had no request job card) | Not fixed here: module 3 cannot edit module 2 files. Module 2 builder or the course team copies `m3/kit/lab-3/job-card-business-case.md` and `.txt` (1,500) into `kit-m3`, and changes the README cell to "1,500". Until then, lab 3 step 1 gives it to every learner |
| M2 | Brief "Order" line | Contract draft: "You may write only two orders. The evidence order of the problem backlog ... The business case sheet's order by swing comes from the sheet. Neither is a priority." | Unchanged from brief v2: "The only order you may write is the evidence order of the problem backlog. It shows the amount of market evidence. It is not a priority." | Module 2. Module 4's brief v5 also keeps the module 2 line. One change in 3 modules costs more than one job card line | Fixed in module 3. Brief v4 = module 2's brief v3 plus rule 3. The job card now says "Copy the sheet's swing order. It is not a priority." The card test checks it (P2-3c). Module 3 question 4 and B8 updated |
| M3 | "My rules" 2 wording | Contract draft ended at "... to the flag report." | Ends "... to the flag report (the Larkspan PM's choice; on your own work, write yours)." | Module 2 (same form as rule 1) | Fixed: brief v4 and the lab 3 fallback text now use module 2's wording |
| M4 | Brief v3 length | 2,691 (contract draft) | 2,690 | Module 2 (measured) | Fixed: counts in `module.md` section 8 and both fallback texts recounted. Lab 3 fallback 7,386, kit-m4 fallback 7,640 |
| M5 | Module 3 files preloaded in `kit-m3` | `kit-m3` holds the module 1 and 2 state only. Lab 3 step 1 adds the business case and the sheet | `kit-m3` holds `business-case`, `business-case-sheet` and `m3-source-pack.md`. Its README counts 11 files "after module 3 starts" | Module 2. It is the course pattern: `kit-m2` preloads the module 2 sheets, and `kit-m4` preloads the module 4 files | Fixed in module 3: lab 3 README and section 5 now say "Rebuilt from `kit-m3`? Add only the job card at step 1." The demo script tells the instructor to leave the 2 files out before class. The source pack copy is byte for byte the case file, so either copy works |
| M6 | Business case `.txt` count | 2,794 | 2,795 | Module 2 (measured; same as the case file) | Fixed in `module.md` section 8 and the READMEs |
| M7 | Module 3 fallback content | Brief v3, job card 3 and the business case text | README: "Module 3 adds its own Copilot fallback text (brief v3 and the business case job card)" | Module 3 (the no-license agent has no knowledge files, so it needs the business case text) | Not fixed here (module 2 file). Module 2 README line can add "and the business case". Low risk: learners read the lab 3 README |
| M8 | Brief v4 length for module 4 | n/a | n/a | n/a | Information for module 4: brief v4 is 2,911. Module 4 question 5 hoped for 2,679 or fewer. That is not possible: brief v3 alone is 2,690 |

No mismatch: the request decision log (DL-2027-16 yes on REQ-112), the capacity sheet, the problem backlog, the roadmap, the strategy file and job card 1 are the same in `kit-m3` and `kit-m4`. Module 2's file count after module 2 (8, counting the instructions) matches module 3.
