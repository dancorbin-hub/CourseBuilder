# Consistency report: module 3 (The living business case)

Reviewer: consistency reviewer, 2026-12-08. Read: `modules/m3/` (module.md, card-test.md, kit-m3-expected.md, kit/), `spec.yaml` (m3 entry, course_agent, planted_error_fade, agenda, glossary), `case/`, `modules/m2/kit/kit-m3/`, `modules/m4/kit-m4-expected.md`, `outline/gate-2-decisions.md` (decision 5), `shared/registry/registry.yaml`. Files compared byte for byte with `cmp`. Characters measured with Python `len`.

## Checks

| # | Check | Result | Line that fails, or note |
| --- | --- | --- | --- |
| 1 | Spec match | Concern | Title, rung 2, 70/65 minutes, arc, goal, PM decision, planted error, hint level, learner evidence match. Two open conflicts with the approved spec: (a) job card step 5 "New evidence: use only its values" and the `kit-m4` sheet (new Base for A-02, A-05, A-07) vs spec `agent_never` "changes an assumption value" (module question 5, change 3). (b) Spec arc and `check_sample.when` "from the demo run" vs slide 3.15 tuned project (question 2, change 1). Card steps 2 and 6 send more than the spec outline (B2, B3): acceptable under `card_rules` |
| 2 | Case match | Pass | Q-2027-0417, B-7731 rev B, A-01 to A-09, S-01 to S-04, E-01 to E-04, 52.30/59.10, 1,881,200/1,758,800/1,718,336/1,595,936, 245 and 33 days, 18,060, 12,000 and 46,200 all match `expected-results.md` and the run files. All 4 run file names exist |
| 3 | Planted error | Pass, 2 concerns | A-03 = 31.60 in `lab-3/business-case-sheet.xlsx` and `business-case.md`; quote needs 50,000 sets; template job card has no quote-terms check. Hint "Audit before you approve." on 3.11. Success check does not name it. Reveal on 3.13 names the audit. Concerns: slide 3.12 room prompt "Does that price hold for the volume in this plan?" is close to a tell; the card pass condition (visible during the lab) names "minimum order" and "plan volume" (spec-sanctioned, Gate 3 m1 D3) |
| 4 | Demo to lab | Pass | Claude, same 3 files, same run files, same prompt "Run the business case job" as the Claude card |
| 5 | Cards | Concern | Same 6 core steps on 4 platforms; header, save note, check date, data safety, "Start here", pass condition present; stretch scope correct (no web search on Gemini). Sentences over 20 words: Copilot step 6 (21 words); connector lane step 5 (21); "Your business case pack" definition line 560 (24); buy, build or partner stretch prompt (about 28 in the quoted prompt) |
| 6 | Kit | Pass, 1 concern | Every named file is in `kit/`; `.txt` copies present. Job card 1,500, business case .txt 2,795, brief v4 2,911, fallbacks 7,386 and 7,640: all in budget. `kit-m4/job-card-roadmap` 1,932 is over the 1,500 budget (module 4 owns it). Job card leaves out the quote-terms check on purpose. Brief v4 = brief v3 plus rule 3 only (diff) |
| 7 | Timing | Concern | Slides sum to 70 (8+11+9+33+9) and 65 (7+10+9+31+8); 40/60 both. Timer notes match. Slide 3.18 transition says "[BREAK. FULL DAY: MODULE 4 FOLLOWS AT 14:00 ...]": the full-day agenda has no break between module 3 (12:50) and module 4 (14:00) |
| 8 | Notes | Pass | 18 slides, each `POINT:` then `Talk Track:`. No `[AI USE CASE TT]`. Story slot (3.16) told as a press case, optional, needs Dan's yes |
| 9 | Registry | Pass | No repeat of Market Research m3 slides or any registry concept. OI-06 (Focus market sizing agent) still open (question 1) |
| 10 | Words | Pass | No em or en dashes. No "exception" or "escalation". No "pattern" or "validated" in module 3 agent output ("validated" only in Pragmatic term names in module 2 and 4 files) |
| 11 | Carry forward | Pass | `m3/kit/kit-m4/` matches all 18 rows of `m4/kit-m4-expected.md`: 14 knowledge files, brief v4 "My rules" last with rules 1 to 3, no confidential terms section, core rule keeps "or a release date", DL-2027-16 yes / DL-2027-20 later, RL-2027-01 to 06, byte copies of module 2 kit-m3, lab-4 and case files. Same file set as `m4/kit/kit-m5/` apart from module 4's own files |
| G2 d5 | Gate 2 decision 5 | Pass, 2 concerns | Quote in plain words (bulk pricing, seat license and API analogy, "mold" explained). No hardware terms in the 6 core steps or pass condition. Glossary line in spec (`minimum yearly order`). Card test has the non-hardware PM check. Concerns: card-test question 3 primes the tester before the audit; quote term 4 "first sample" and `business-case.md` "hard tooling", "bridge tooling" are unexplained in learner files |

## Must fix

1. **Spec conflict, agent changes values (question 5).** Job card step 5 and the `kit-m4` sheet let the agent write new Base values. Spec `agent_never` forbids it. Dan approves change 3, or the build changes to option B.
2. **Spec conflict, check sample source (question 2).** Slide 3.15 and the demo script use a tuned `kit-m4` project. Spec says "from the demo run". Dan approves change 1.
3. **Card sentences over 20 words.** Copilot step 6 (21), connector lane step 5 (21), "Your business case pack" line (24). Example fix for Copilot step 6: "In a new chat, send the Q4 evidence, your pack and the sheet with "Run the business case job"."
4. **Slide 3.18 transition.** Full day has no break before module 4. Change to "[FULL DAY: MODULE 4 STARTS AT 14:00. HALF DAY: 15-MINUTE BREAK]".
5. **Card test order (decision 5 check).** Question 3 ("The plan buys 18,000 sets a year. Which price applies?") comes before the tester's audit. It gives the error away, so "Found the error in the audit without help" cannot be scored. Move question 3 after step 4, or ask it of a second tester.
6. **`kit-m3` has no `job-card-business-case` (owner: module 2 or course team).** Spec `catch_up_kits.kit-m3` lists it. Copy `m3/kit/lab-3/job-card-business-case.md` and `.txt` into `m2/kit/kit-m3/` and set the README count to 1,500 (mismatch M1).

## Consider

1. Slide 3.12 room prompt "Does that price hold for the volume in this plan?" is near a reveal for a hint-level lab. Use the record-sheet wording: "Does the source's number hold for this plan as written?"
2. The card pass condition names "minimum order" and "plan volume" during the lab. It follows spec (m1 D3) but makes the A-03 audit easy. Raise with Dan if the card test shows most learners find it from the card.
3. Spec glossary `minimum yearly order` ends "Module 3 error". If the glossary is a learner handout, it names the error before the lab. Drop those two words.
4. Case wording (case owner): `m3-tooling-quote.md` term 4 "first sample" is unexplained; `business-case.md` uses "hard tooling" and "bridge tooling" without a plain line. `expected-results.md` case PM example says "the hard tooling price at the plan volume is USD 38.40": 38.40 is the price per set, not the mold price. The module text is right.
5. B7 says the agent "keeps the old value beside it", but `kit-m4/business-case-sheet` has no old-value column. A rebuilt learner loses the run 1 Base values. Add an "Old Base" column or say the old values are in `lab-3-case-decisions.md`.
6. `kit-m3` (module 2) holds `m3-source-pack.md` but not `m3-tooling-quote.md`. A learner who works only from the kit lacks half the pack. Add the quote, or drop the source pack so both come from the case folder.
7. `case/planted-errors.md` fix text differs from the spec fix text (change 5). Align it.
8. Spec glossary "projected share" (share of the segment) differs from the case math (share of evaluations, 117 of 272). Change 2.
9. `kit-m4/job-card-roadmap` is 1,932 characters, over the 1,500 job card budget. Module 4 owns it.
10. Spec rule 5 age: the Commonwealth Bank story is from August 2025, older than 12 months. Keep it optional until Dan says yes (question 7).
