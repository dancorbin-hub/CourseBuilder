# Module 2 Gate 4 decisions

Doc: https://claude.ai/artifact/R63M2MVZrDqmTj35ABKCz2
Dan approved in the thread on 2026-11-27: "Module 2 Gate 4 approved". He left no comments in the doc.

| # | Decision | Result |
| --- | --- | --- |
| G1 | Catch-up kit location | A, as delivered. `MR_m2_CatchUp_kit-m3_DRAFT_v2` is a separate file. The instructor shares it after the debrief |
| G2 | Same fix for module 1 (workbook v4 plus a separate catch-up file) | Dan yes (decision card, 2026-11-27). Module 1 workbook v4 and MR_m1_CatchUp_kit-m2_DRAFT_v4 rendered. Text diff: only the kit move and the reminder label |
| G3 | Slide 2.12 shows only each deck's own times | Not applied. Deck stays as approved (both times shown). Asked Dan |
| G4 | Slide 2.3: 5 sentences on 4 rule lines | Accepted, as delivered |

Approved files: `MR_m2_DRAFT_v1.pptx`, `MR_m2_half_DRAFT_v1.pptx`, `MR_m2_Workbook_DRAFT_v2`, `MR_m2_CatchUp_kit-m3_DRAFT_v2`, `MR_m2_LD_lab2_DRAFT_v2`. Open warnings and the designer list: `build/MR_m2_QA_report.md`.

## Learner-voice fix (2026-12-11, from module 3 Gate 4 G2)

Module 3 QA item V13 found that the workbook p2 intro talks about learners, not to them. Module 2 has the same paragraph. Dan chose (m3 G2 = A) to fix modules 2 and 3 in one pass. Merging the PR is Dan's yes.

| Item | Before | After |
| --- | --- | --- |
| `module.md` section 5 intro | "Saving is in each card header, not a step. Learners use the files in `kit/lab-2/` ... Copilot learners use the `.txt` copies. No fast-start card in module 2 (module 1 only)." | "The "Saves" line at the top of each card tells you how your work saves. Use the files in `kit/lab-2/` ... On Copilot, use the `.txt` copies. Module 2 has no fast-start card." |
| Workbook | `MR_m2_Workbook_DRAFT_v2` | `MR_m2_Workbook_DRAFT_v3`. Text diff against v2: 2 lines. (1) This paragraph. (2) The `copilot-fallback-instructions-m2.txt` box label now says "Copilot with no license: paste this text into the agent Instructions." This is the module 3 V14 renderer fix, which came after module 2 was approved |
| Not re-rendered | Decks, catch-up kit, LD spec lab 2 | The decks do not use this paragraph. The LD spec prints it for designers, so v2 stays |
| Fingerprint | `modules/m2/module.md` | Not fingerprinted before. Added to `status.yaml` |

## Platform recheck renders (2026-12-28)

Workbook v4 and LD specs v4 hold the Claude card fixes and new check dates. The deck and catch-up kit do not change.
