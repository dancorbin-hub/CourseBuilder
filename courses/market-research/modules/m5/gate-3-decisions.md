# Gate 3 decisions: module 5

Doc: https://claude.ai/artifact/LKqJwuQUHuEy9yp2YDrd7W
Dan answered in the project thread on 2026-12-08: "For module 5, I agree with all your decision recommendations and the seven changes to approved files. Module 5 is approved."

## Start state check (2026-12-08)

Module 4 is drafted (Gate 3 in review). Its `modules/m4/kit/kit-m5/` meets `kit/kit-m5-expected.md`:

| Check | Result |
| --- | --- |
| Files 1 to 14 present, each `.md` equal to its `.txt` | Yes |
| Files 3, 4, 5, 6, 7, 9, 10 equal to `kit-m4` (no change) | Yes |
| brief v5 3,491 characters (budget 3,500) | Yes |
| driver log: Q2 rows plus the 10 Q3 rows, D-3102 and D-3108 alternatives from the interviews | Yes (7,616) |
| D-3108 quote word for word from WL-3108 (`case/m4-evidence-pack.md`) | Yes |
| job-card-alternatives-map 1,497 (budget 1,500), same file in kit-final | Yes |
| driver code book has no "controller alarms" row, same file in kit-final | Yes |
| Copilot fallback text 5,388 (limit 8,000) | Yes |

If Dan changes module 4 at its Gate 3, check kit-m5 again against this list.

## Decisions

| # | Decision | Dan chose | Applied |
| --- | --- | --- | --- |
| D1 | Start module 5 from kit-m5 as listed in `kit/kit-m5-expected.md`. Module 4 must match | A | Met by module 4 (check above) |
| D2 | Module 4 log save card also saves the driver log with the Q3 deals (lab 5 Q1 and Q4) | A | Change 1 |
| D3 | Copilot no-license: past reports in chat, not in Instructions | A | Change 2 |
| D4 | Step 3 prompt "for Q1, Q2 and Q5"; check uses "for Q4" | A | Change 3. Cards already use these prompts |
| D5 | Share stretch steps on Claude (Team, Enterprise) and ChatGPT only. Copilot and Gemini: plan only | A | Change 4. Matrix rows in change 6 |
| D6 | Release kit-final on the Learning Hub only after slide 5.13 | A | As drafted. Stage 4 LD spec and workbook must keep kit-final out of the workbook |
| D7 | D-3108 quote word for word from WL-3108 | A | Change 1. kit-m5 matches |
| D8 | Placeholder alternatives map job card in kit-final | Closed before the gate: module 4 delivered the real job card | No action |
| D9 | No log save card in module 5. The course close saves the brief, logs and kit-final | A | Change 5 |
| D10 | Spec order: decide send, change or hold (step 4), then audit (step 5) | A | As drafted |
| D11 | Demo uses Q3, which also shows the "sources disagree" flag | A | As drafted |
| D12 | Card pass condition stays general. Record ids only on the debrief slide | A | As drafted |
| D13 | Course close stays in module 5 (section 10). Stage 4 can split it out | A | As drafted |
| D14 | Example "what the agent may say" rules on the record sheet | A | As drafted |
| D15 | Story slot on 5.4 | Skip path (no story supplied) | As drafted. Instructor uses the skip path |
| D16 | Brief v6 is 4,008 characters, over the 3,500 course budget, under 8,000 | Accept | As drafted |
| D17 | Lab 5 does not need P10 in the learner's own backlog | Keep module 3 D2 option A | As drafted |

## Changes to approved files (Dan yes 2026-12-08)

| # | File | Change |
| --- | --- | --- |
| 1 | `case/expected-results.md`, kit-m5 row | Adds the Q3 driver log rows and the WL-3108 quote |
| 2 | `spec.yaml`, `copilot_no_license_fallback.per_module` module 5 | Instructions: core brief and stakeholder answer job card. Chat: backlog alone; then driver log, map and past reports; then the questions |
| 3 | `spec.yaml`, module 5 `card_steps` step 3 and `check_sample` | Prompts "...for Q1, Q2 and Q5" and "...for Q4" |
| 4 | `spec.yaml`, module 5 `stretch` | Share plan on all 4 cards. Share steps on Claude and ChatGPT, after class, not yet tested. Copilot and Gemini: plan only |
| 5 | `spec.yaml`, `module_arc` debrief step | Module 5 has no log save card. The course close saves the brief, the logs and kit-final |
| 6 | `research/platform-matrix.yaml` | cl-pj-02, cg-02, mb-05: verified (doc) for share steps. gm-04: partly verified. gm-ui-10: checked again. All checked_on 2026-11-27, with screen names and limits |
| 7 | `research/workflows.yaml`, W13 and W20 | checked_on 2026-11-27. W20 note: the source says product managers do not remember study names |

One extra fix in change 5: the `module_arc` debrief step was not quoted, so YAML split it at the commas. The step text is now quoted. The words are the same, plus change 5.

New fingerprints for `spec.yaml`, `research/platform-matrix.yaml`, `research/workflows.yaml`, `case/expected-results.md` and `modules/m5/module.md` are in `status.yaml`.

## Still open

- Card test on 4 platforms (`card-test.md`) is NOT done. It needs the agent after module 4, so run it after the module 4 card test. Do not mark it passed until Dan reports results.
- Card test rows to answer: Claude project memory for Can view members (verifier F2), ChatGPT "Only those invited" label, Copilot stop-sharing labels, Copilot no-license paste sizes (G2-PF-03).
- Module 4 Gate 3 is still in review. If Dan changes kit-m5 there, module 5 and kit-final must follow (Dan yes).

Gate 3 outcome (2026-12-08): Dan approved module 5 content before the card test, as modules 1 to 3. Card test stays open.
