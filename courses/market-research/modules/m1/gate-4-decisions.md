# Gate 4 decisions: module 1

| # | Decision | Dan's answer | Date |
| --- | --- | --- | --- |
| G4-1 | Slide 1.10 (Lab 1 brief) is too dense at the 36 pt floor | Option C: accept as is. The full instructions are in the workbook and on the learning hub, which learners have open on their laptops. Instructional designers format the slide | 2026-11-26 |

## QA waivers

The QA check reads this list and reports these items as WAIVED, not FAIL.

qa_waivers:
- D3 text fits: 1.10

## Learner-voice fix (2026-12-14, from module 3 Gate 4 G2)

Dan said yes on 2026-12-14 to the same fix in modules 1, 4 and 5.

| Item | Before | After |
| --- | --- | --- |
| `module.md` section 5 intro | "Saving is in each card header, not a step. Learners use the kit in `kit/kit-m1-template/` ... Copilot learners use the `.txt` copies." | "The "Saves" line at the top of each card tells you how your work saves. Use the kit in `kit/kit-m1-template/` ... On Copilot, use the `.txt` copies." |
| Workbook | `MR_m1_Workbook_DRAFT_v5` | `MR_m1_Workbook_DRAFT_v6`. Text diff against v5: only this paragraph |
| Not re-rendered | Deck, catch-up kit (v5), LD specs | The deck does not use this paragraph. The catch-up kit text is the same. The LD spec prints it for designers |
| Fingerprint | `modules/m1/module.md` | Recomputed in `status.yaml` |

## Platform recheck renders (2026-12-28)

Workbook v7 and LD specs v4 hold the Claude card fixes and new check dates. The deck and catch-up kit do not change.
