# Gate 3 decisions: module 3

Doc: https://claude.ai/artifact/Mz9U3x6Z4w5rr3ebSJbMt8
Dan answered in the project thread on 2026-12-08: "For module 3, I agree with all D1 to D14. I also agree with the seven changes to approved files. Module 3 is approved."

## Decisions

| # | Decision | Dan chose | Applied |
| --- | --- | --- | --- |
| D1 | Claude schedule stretch ships before Dan's hands-on test, marked "not yet tested" | A: keep, marked | As drafted. Spec change 4. If Dan's test fails, option B removes it from 5 places (see module.md D1) |
| D2 | Learner backlog and tag list have no P10 after lab 3; kit-m4 has it | A: keep | As drafted (kit-m4 README, 3.17 talk track). Module 5 builder checks if lab 5 needs P10 |
| D3 | Debrief rerun in a new chat with both weeks (3 minutes) | A | Spec change 2. Switch to B if the card test shows over 3 minutes on 2 or more platforms |
| D4 | Check sample on 3.15 from a tuned instructor project (kit-m4), run before class | A: accept | Spec change 1 |
| D5 | Copilot no-license: one file group per paste, under the 15,400 target | A | As drafted. Matrix row mb-ui-16. Card test decides (G2-PF-03) |
| D6 | Survey wave stretch only after step 6 | A: accept | As drafted |
| D7 | Slide 3.2 shows only the 2-source claim (W4, W5) | A: accept | As drafted |
| D8 | kit-m4 tag list v2 adds P10 | A | As drafted |
| D9 | Flags with no case PM decision (F-1124, F-1232) say "Your decision" | A: keep | As drafted |
| D10 | Tag list "What moved", learner text "what changed" | A | As drafted |
| D11 | ChatGPT card: schedule stretch "not available on this platform in this course", with the reason | A | As drafted. Spec change 5 |
| D12 | Story slot on 3.4 | Skip path (no story supplied) | As drafted. Instructor uses the skip path |
| D13 | Card and record sheet say the audit uses the week 2 run | A: keep | As drafted |
| D14 | Card pass condition says "run this after class" | A: accept | Spec change 3 |

## Changes to approved files (Dan yes 2026-12-08)

| # | File | Change |
| --- | --- | --- |
| 1 | `spec.yaml`, module 3 arc (debrief) and `check_sample` | Check sample result comes from a tuned instructor project (kit-m4), run before class |
| 2 | `spec.yaml`, module 3 arc (debrief) and `debrief_check` | Rerun weeks 1 and 2 in a new chat with the new rule |
| 3 | `spec.yaml`, `planted_error_fade.success_checks` | Modules 3 and 4: card marks the pass condition "run this after class" |
| 4 | `spec.yaml`, `stretch_scope.schedule_and_second_agent_stretch` and `platform_matrix_summary.stretch_verification.rule` | A step verified by a dated vendor doc may ship marked "not yet tested by the course team" until Dan's test. If the test fails, the card uses the standard line |
| 5 | `spec.yaml`, module 3 `stretch` item 1 | Schedule: Claude card only (cl-sc-07, Dan test pending). ChatGPT: not available (cg-06). Copilot and Gemini: standard line |
| 6 | `research/platform-matrix.yaml` | cl-sc-07: source_date 2026-11-18, screen names, 3 limits. New rows cl-ui-11 (Cowork projects) and mb-ui-16 (no published Copilot Chat limit) |
| 7 | `research/workflows.yaml`, mr-wf-03 W4, W5, W18 | checked_on 2026-11-27 |

New fingerprints for `spec.yaml`, `research/platform-matrix.yaml`, `research/workflows.yaml` and `modules/m3/module.md` are in `status.yaml`.

## Still open

- Card test on 4 platforms (`card-test.md`) is NOT done. It includes Dan's hands-on Claude schedule test (D1), the debrief rerun timing (D3) and the Copilot no-license message size (D5, G2-PF-03). Do not mark it passed until Dan reports results.
- If the card test fails on a point above, the fallback option in that decision applies, with Dan's yes.

Gate 3 outcome (2026-12-08): Dan approved module 3 content before the card test, as modules 1 and 2. Card test stays open.

## Platform recheck fixes (2026-12-28)

Dan chose "Fix modules 1 to 4" on the decision card. The Claude cards now tell learners how to create a classic project. All check dates are 2026-12-28. Evidence: `research/stretch-verification-2026-11.md` section 7.
