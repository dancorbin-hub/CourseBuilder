# Module 3 Gate 4 decisions

Doc: https://claude.ai/artifact/P4G967aWMF6PipthxkZFc3
Dan answered in doc comments on 2026-12-11.

| # | Item | Result |
| --- | --- | --- |
| Checks | Deck PDF at Zoom size (3.10, 3.14), template copy box from the workbook .docx, LD spec lab 3 | Dan: "I checked all three of these and they're good to go" |
| G1 | Accept V4, V5, V6 (slides 3.5, 3.13, 3.14) as designer items | A: accept |
| G2 | V13 learner text in module.md section 5 intro | A: leave as is for now. Fix modules 2 and 3 in one pass later (needs Dan's yes then) |

Gate 4 approved: Dan in the thread on 2026-12-11, "Module 3 Gate 4 is approved". Card test (Gate 3) still open.

Files under review: `MR_m3_DRAFT_v1.pptx`, `MR_m3_half_DRAFT_v1.pptx`, `MR_m3_Workbook_DRAFT_v1`, `MR_m3_CatchUp_kit-m4_DRAFT_v1`, `MR_m3_LD_lab3_DRAFT_v1`. QA report: `build/MR_m3_QA_report.md` (project folder `course-builder/market-research/build/m3/`).

## G2 follow-up: learner-voice fix (2026-12-11)

Dan asked to start the fix on 2026-12-11. The fix goes in one PR for modules 2 and 3. Merging the PR is Dan's yes.

| Item | Before | After |
| --- | --- | --- |
| `module.md` section 5 intro | "Saving is in each card header, not a step. ... Learners use the files in `kit/lab-3/` ... Copilot learners use the `.txt` copies. No fast-start card in module 3 (module 1 only)." | "The "Saves" line at the top of each card tells you how your work saves. ... Use the files in `kit/lab-3/` ... On Copilot, use the `.txt` copies. Module 3 has no fast-start card." |
| Workbook | `MR_m3_Workbook_DRAFT_v1` | `MR_m3_Workbook_DRAFT_v2`. Text diff against v1: only this paragraph (workbook p2) |
| Not re-rendered | Decks, catch-up kit, LD spec lab 3 | The decks do not use this paragraph. The LD spec prints it for designers, so v1 stays |
| Fingerprint | `modules/m3/module.md` | Recomputed in `status.yaml` |

## G2 follow-up: modules 1, 4 and 5 (2026-12-14)

Dan said yes on 2026-12-14: "Yes, I want the same learner-voice fix in modules 1, 4 and 5."

| Module | Change | Render |
| --- | --- | --- |
| 1 | Same fix | Workbook v6 (see `modules/m1/gate-4-decisions.md`) |
| 4 | Same fix | No Stage 4 render yet. The fix is in the source for the first render |
| 5 | Same fix. "Card step minutes (spec): ..." becomes "Minutes for steps 1 to 6: ..." so learners can read it | No Stage 4 render yet |

Fingerprints for `modules/m1`, `m4` and `m5` `module.md` are recomputed. Check: 49 fingerprints, 0 mismatch.

## Schedule plan (2026-12-28)

Dan chose "Schedule plan on all four platforms" on 2026-12-28. Dan sees the new slide 3.9 before it replaces the old one. Merging the pull request is Dan's yes to the new slide.

| Item | Change |
| --- | --- |
| Slide 3.9 and its talk track | The three tiles now show the lab run, the schedule plan and the step after class |
| Step cards | All 4 cards carry the schedule plan. ChatGPT, Copilot and Gemini cards name the limit today |
| New renders | Deck v2 (full and half day), workbook v3, LD spec v2. The catch-up kit does not change |
