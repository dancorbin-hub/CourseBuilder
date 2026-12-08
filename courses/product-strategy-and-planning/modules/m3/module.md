# Module 3: The living business case: assumptions, red team and what changed

Course: Advanced AI for Product Strategy and Planning (`product-strategy-and-planning`). Stage 3 draft by the module builder, 2026-12-08. Built from `spec.yaml` (Gate 2, approved 2026-11-27; module 3 entry, `course_agent`, `autonomy_ladder`, `planted_error_fade`, `module_arc`, `data_safety_note`, `platform_minimums`, `google_sheet_option`, `stretch_scope`, `gate_2_proof_patterns` P2), `outline/development-brief.md`, `outline/gate-2-decisions.md` (decisions 4, 5, 9, 11, 13, 14 and the cadence rows), the case files, `research/platform-matrix.yaml`, `research/evidence-ledger.yaml`, `research/rerun-track-1.yaml`, `research/rerun-track-4.yaml`, `research/workflows.yaml` and the approved module 1 (`modules/m1/`, Gate 3 decisions D1 to D8). Practice model for file set and depth: Market Research modules 2 to 5. Module 2 was built in parallel. The start state module 3 assumes is in `kit-m3-expected.md`, with a "Reconcile with module 2" section that compares it with `modules/m2/kit/kit-m3/` (2026-12-08). Case year is 2027. Real source and vendor dates stay 2026. Revised once on 2026-12-08 after the consistency and verifier reports: see `revision-notes.md`.

## 1. Summary

| Item | Value |
| --- | --- |
| Workflow row and bottleneck | sp-wf-05 (folds sp-wf-03 market size basis and sp-wf-11 hardware gate check; sp-wf-04 denominator check as one quality check). Keep the business case assumption register current and red-team it before each decision point. Bottleneck: business cases go stale during execution, and teams rarely recheck the original assumptions (W15, 2024, age flag kept by Dan, one source: talk track only, attributed). Hardware commits in stages, and the cost of a wrong decision rises steeply at each one (N10, N11). Published market estimates differ because they measure different scopes and base years (W7, W8). Gap: no 2026 product-team source on stale business cases |
| Framework category and focus area | Business. Business Plan |
| Capability Standards (as in spec) | Confirmed by Dan (Gate 2 Q2). Skill 2.3 Business Case Development. Competencies 2.3B Market Value and Sizing, 2.3C Cost, Profit, and Resource Logic. Not claimed: 2.3F Stakeholder Argumentation. Not taught: 2.3A Product Canvas Development, 2.3D Distribution and Solution Delivery Fit |
| Rung | 2. Learner-facing name: "update with new evidence, read what changed" (spec rung name "Refresh with a 'what changed' report"; see B9) |
| Minutes (full day / half day) | 70 / 65 |
| Instructor-led / hands-on (minutes, %) | Full day: 28 / 42 = 40% / 60% (8 + 11 + 9 = 28; 33 + 9 = 42). Half day: 26 / 39 = 40% / 60% (7 + 10 + 9 = 26; 31 + 8 = 39). Inside the 40/60 rule (plus or minus 5 points) |
| Planted error and warning level | Quote terms do not match the plan volume. Assumption A-03 (enclosure and seal set cost) uses USD 31.60 per set from quote Q-2027-0417. The supplier gives that price only for a minimum yearly order of 50,000 sets. The plan buys 18,000. The price for 10,000 to 24,999 sets is USD 38.40. Every number has a source and a date and the sheet recomputes the same unit cost, so the checks pass. Plain words: bulk pricing that needs a minimum volume, like a seat license or an API plan tier (Gate 2 decision 5). Warning: hint ("Audit before you approve.") |
| Learner evidence | Tuned brief with the quote terms hand-off rule. Flag report decisions (run 1 and run 2). Audit findings for the 2 assumptions with the largest effect. Gate recommendation (go, hold or stop to recommend) and the next assumption to test, with a reason. All on `lab-3-record-sheet.md` |
| Agent after this module (files) | Instructions: brief v4. Knowledge: `job-card-portfolio-pack`, `strategy-okrs-kpis`, `capacity-sheet`, `job-card-requests`, `problem-backlog`, `request-decision-log`, `roadmap`, `job-card-business-case` (new), `business-case` (new), `business-case-sheet` (new, run 2 values). 11 files, counting the instructions (spec `course_agent.growth`). Catch-up: `kit/kit-m4/` |

### Slide minutes check

| Arc step | Slides | Full day | Half day | Mode |
| --- | --- | --- | --- | --- |
| Why this matters, workflow and bottleneck | 3.1 to 3.4 | 1 + 3 + 2 + 2 = 8 | 1 + 3 + 2 + 1 = 7 | Instructor-led |
| Live demo | 3.5, 3.6 | 8 + 3 = 11 | 7 + 3 = 10 | Instructor-led |
| Build pattern and lab brief | 3.7 to 3.11 | 2 + 2 + 1 + 1 + 3 = 9 | 2 + 2 + 1 + 1 + 3 = 9 | Instructor-led |
| Lab 3 | 3.12 | 33 | 31 | Hands-on |
| Debrief | 3.13 to 3.18 | 2 + 2 + 1 + 2 + 1 + 1 = 9 | 2 + 1 + 1 + 2 + 1 + 1 = 8 | Hands-on |
| Total | 18 slides | 70 | 65 | 28 + 42; 26 + 39 |

Debrief split against the spec arc: reveal 2 (3.13), read the "what changed" note 2, half day 1 (3.14), check sample shown by the instructor 1 (3.15), go, hold or stop is yours 2 (3.16), what you do Monday 1 (3.17), log save card 1 (3.18). Half day (Gate 2 decision 4): 5 minutes shorter. The cuts are 1 minute on 3.4 (internal example line), 1 minute on the demo (3.5), 2 minutes in the lab (all 6 card steps stay) and 1 minute on the "what changed" read (3.14).

### Builder decisions inside the spec

| # | Decision | Why |
| --- | --- | --- |
| B1 | The new hand-off rule goes under "My rules" in the core brief (Instructions), as rule 3. The job card does not change in the lab | Same pattern Dan approved in module 1 (B1): editing Instructions is one action on all 4 platforms. Editing a knowledge file needs a re-upload (Gemini: the whole skill) |
| B2 | Card step 2 sends "your business case pack": the source pack and the supplier quote. The business case itself is already knowledge from step 1 | Spec card step 2 says "Send the business case and the source pack". Case README and spec `inputs.fallback_case`: the business case is knowledge; the source pack and the quote are run 1 files "sent with the business case". Spec `card_rules`: card text in the spec is the outline |
| B3 | Card step 6 sends the Q4 evidence and the business case pack again, in a new chat | The debrief check needs the quote flag in run 2 (`expected-results.md`: "Tooling quote flag: still raised"). In a new chat the quote is gone unless it is sent again. A new chat is the only way to be sure the tuned brief applies on all 4 platforms (module 1 B2). Sending files with a prompt is one action (spec `card_rules`) |
| B4 | The job card holds a "Rules I set" block with the Larkspan PM's values: evidence age limit 180 days, and run date "the date in the evidence file; if none, 2027-11-02" | Evidence age needs a run date. Run 1 files give none. The model's own date is in 2026, before every case date. `expected-results.md` run 1 is "as of 2027-11-02". The case PM's choice is in `company.md` (180 days). See question 6 |
| B5 | The template red team note shows each top swing at Low and High and "what would prove Base wrong". It does not ask the agent to read quote terms | Spec `planted_error.error` and `planted-errors.md`: the red team note covers A-03 but tests its High value, not the quote terms. Like the module 1 template, the template has a gap that only the audit finds |
| B6 | The check sample result on 3.15 comes from a tuned instructor project built from `kit-m4` before class, not from the live demo run | The demo runs the template job card on brief v3, which has no quote rule. Its check sample result would not meet the pass condition. Same issue and fix as Market Research module 3 D4 (approved). See question 2 and change 1 |
| B7 | The agent writes a new Base value only from an evidence file the PM sends, keeps the old value beside it, and never changes Low or High | Spec rung 2: "The update changes evidence and values." Spec `agent_never`: "changes an assumption value." `expected-results.md` run 2 uses the new values. This reading keeps both: the agent never chooses a value. See question 5 and change 3 |
| B8 | The brief "Order" line does not change. The job card says: "Copy the sheet's swing order. It is not a priority." Brief v4 is module 2's brief v3 plus rule 3 only | Module 2's brief v3 (`m2/kit/kit-m3/brief-v3.md`) keeps "The only order you may write is the evidence order of the problem backlog." Module 4's brief v5 keeps it too. Spec m3 `agent_never`: the agent lists assumptions in the sheet's swing order. The job card frames the swing order as a sheet result the agent copies, not an order it writes. The card test checks it (`card-test.md`, P2-3c). See question 4 |
| B9 | Learner-facing text says "update with new evidence", "Q4 evidence" and "what changed". It does not say "refresh". The spec rung name appears only in this summary | Gate 2 cadence row: check module 3 "refresh" wording for whiplash. Spec `talk_track_slots.refresh_wording` |
| B10 | No hardware terms in the 6 core steps or the pass condition. "Supplier quote", "price per set" and "minimum yearly order" only. "Hard tooling" and "mold" stay in the talk track, explained once (3.2). "Hard tooling", "bridge tooling" and "first sample" are in the case files, so the lab 3 README explains each in plain words | Gate 2 decision 5. Spec `plain_words`. The case file names (`m3-tooling-quote.md`) appear only in "Start here with sample data" |
| B11 | The audit hint on the record sheet is neutral: "Open each source and read all of it, not only the number" and "Does the source's number hold for this plan as written?" | Warning level for lab 3 is "hint" (spec `planted_error_fade`). The question is a general audit habit. It does not name A-03, quotes or volumes. Module 1 B6 audit hint was lab 1 only |
| B12 | The connector lane is a separate optional card after the data check card. It names no connector | Spec `connector_lane` and Gate 2 late items 13 and 14: no connector is named until a dated vendor doc exists for that platform and plan. None is in the platform matrix for this use |
| B13 | No schedule step or slide | Spec `stretch_scope.schedule`: stretch only where verified; cl-sc-07, cg-06, mb-06 and gm-07 are not verified for this course. The module 3 stretch list has no schedule item |
| B14 | `kit-m4` keeps A-03 at USD 31.60 in the sheet. The quote flag stays open for the PM | Only the PM changes a value that no evidence file sets. The case PM's call is "hold" and "ask the supplier for a price at 18,000 sets" (`expected-results.md`), not a new value |

### Questions for Dan

Only what you must decide. Each has options and a recommendation.

| # | Question | Options | Recommended |
| --- | --- | --- | --- |
| 1 | **OI-06 Focus recheck is still open** (due "before modules 3 and 4 are built"). Focus AI-forward will include a market sizing agent. This module has a source pack basis check inside the business case job: one quality check ("each market size number has one link, a date, a unit and a scope") and one step ("check the volume math"). It builds no market size. Slides 3.3 and 3.6 show the four layers only to read the case numbers | A: keep the module as built. Recheck against Focus when Focus is final; if Focus teaches the same check with the same agent, cut slide 3.3 to 1 minute and move the minute to the lab. B: hold module 3 Gate 3 until Focus is final. C: remove the market size check from the job card now (the 2.3B mapping weakens) | A. The build follows the spec registry guard. The risk is one slide and one job card line, easy to change later |
| 2 | **Check sample source (3.15).** The spec says the instructor shows the m3-check-sample result "from the demo run". The demo uses the template, so it cannot pass. The instructor runs it before class on a tuned project built from `kit-m4` | A: tuned instructor project (as Market Research m3 D4). B: show the demo run result and say it fails before the fix | A. Change 1 updates the spec line |
| 3 | **Google Sheet template for the business case sheet.** It does not exist. Cards and the lab 3 README show "[Google Sheet link: added before the card test]" | A: you make it in your Drive from `kit/lab-3/business-case-sheet.xlsx`, as for the capacity sheet (module 1 D2). B: Stage 4 makes it | A, before the card test. Check that the formulas in columns J to O and rows 13 to 19 work after "Make a copy". The half-day day 1 close also uses it as a set-up check |
| 4 | **Brief "Order" line.** Module 2's brief v3 allows only the evidence order. Job 3 copies the sheet's swing order. Built as B (B8) | A: module 2 changes the "Order" section in brief v3 (text in `kit-m3-expected.md`), and modules 3 and 4 carry it. B: no brief change; the job card frames the swing order as a sheet result. If the card test shows an agent that refuses to list it (P2-3c), change to A | B, as built. It needs no change in modules 2 and 4. Change to A only if the card test fails P2-3c |
| 5 | **New values in run 2.** Spec rung 2 says the update changes values. Spec `agent_never` says the agent never changes an assumption value | A: the agent writes a new Base value only from an evidence file you send, keeps the old value beside it, never changes Low or High and never chooses a value. Change 3 makes the spec line say so. B: the agent writes no new value; it lists the new evidence and you type values into the sheet (more learner work; run 2 results come from you) | A |
| 6 | **Run date in the job card.** "Run date: the date in the evidence file. If none: 2027-11-02." Without it, an agent uses its own 2026 date and every case date is in the future | A: keep, framed as the Larkspan PM's value. Own work: today's date. B: learners type the date in the prompt (longer card steps) | A |
| 7 | **Optional story slot (3.16).** Spec candidate: Commonwealth Bank 2025. Press reports say the bank cut 45 roles because it said a voice bot reduced call volumes. Staff and their union said calls rose. Within weeks the bank reversed the decision and called its initial assessment an error. Two independent news sources (The Register 2025-08-22, Information Age 2025-08-21; rechecked 2026-12-08). Three concerns: August 2025 is older than 12 months (research rule 5); it is a press story, not a story from client teams or Pragmatic's work (house rule 17); it is about job cuts. Revised 2026-12-08: the unsourced line ("nobody checked it against the operating data") is gone; the quote now uses the sourced words "initial assessment" and "error"; the lesson is a separate line | A: keep it optional with the revised text, told as "reported in the press". B: skip path only (as module 1 D8). C: you supply a story from client teams or Pragmatic's work | B, unless you accept the age and the press source. C is best if you have a client story about a business case that went stale |
| 8 | **E16 and E17 are not in `evidence-ledger.yaml`.** Slide 3.7 says in words only that people pull their own numbers toward an AI number. E16 and E17 are verified (abstract only) in `research/rerun-track-4.yaml`. No figure goes on a slide | A: research adds both rows to the ledger (as N21 for module 1, change 4). B: drop the line from the slide and keep E4 only | A |
| 9 | **Labels and steps with no dated vendor doc (verifier D2 to D4).** (a) Gemini labels from the undated skills page: **More**, **Create**, **Save**, **Add**, **images or files**, **Upload**, **Replace file**. (b) Claude log save "delete the old sheet in project knowledge" has no vendor doc. (c) The Gemini math path needs a Google Sheet "Make a copy"; no dated Google doc covers it | A: accept all 3 with the 2026-12-08 check date, as module 1 D2 and D7. The card test confirms each (`card-test.md`). B: hold the Gemini card until Google dates the pages | A |
| 10 | **Claude "Library" label in module 1 (verifier M1).** The vendor page (dateModified 2026-11-30) now calls the file area "Context". Module 3 now uses no label: "one conversation (the new version of projects)". Approved module 1 still says "a Library" in 2 places | A: approve change 7 (same wording as module 3). B: leave module 1 until its next revision | A. The label is wrong today, and learners see the module 1 card first |

Information only, no decision:
- Spec `planted_error.fix` and `case/planted-errors.md` give different fix texts. The cards and `kit-m4` use the spec text: "A price that needs a minimum yearly order above the plan volume goes to the flag report." A learner's own wording is checked against the learner's own rule (`expected-results.md`).
- Spec glossary "projected share" says "share of the segment". The case and its math use share of evaluations (117 of 272). Slides use the case wording. Change 2 fixes the glossary.
- OI-17 can close: `m3-evidence-q4.md` now says "quarterly business case review" (`year-shift-map.md`).
- The standard data safety text and data check question 2 have sentences over 20 words. They stay word for word (Market Research D15, module 1).
- `kit-m4` is complete. `brief-v4` is module 2's brief v3 plus rule 3. `job-card-requests` and `request-decision-log` are copies of module 2's `kit-m3`. `job-card-roadmap` is a copy of the module 4 draft (1,932 characters: over the 1,500 job card budget; module 4 owns it). Recopy if module 2 or module 4 changes them.
- Module 2's `kit-m3` has no `job-card-business-case`. Its README says "Added by the module 3 builder". This build cannot edit module 2 files. The module 2 builder or the course team copies it from `kit/lab-3/` (see `kit-m3-expected.md`, mismatch M1).
- Card test: a PM with no hardware background reads the card and the quote and says the error in one sentence (spec `card_test_item`, Gate 2 decision 5). It is in `card-test.md`.
- Module 2's `kit-m3` has `m3-source-pack.md` but not `m3-tooling-quote.md`. A learner who works only from the kit lacks half the business case pack. Owner: module 2 builder. Fix: add the quote, or point both files to the case folder.
- The card pass condition names "minimum order" and "plan volume" during the lab. It follows the spec (module 1 D3), but it can make the A-03 audit easy. If the card test shows most testers find A-03 from the card, I will ask you to move the pass condition to the after-class handout.
- OI-08 (proofs P2 and P3) is open. The lab 3 card test doubles as the module 3 half of P2 (as module 1 D1 for P1).

### Changes to approved files (not made; need Dan's yes)

| # | File (fingerprinted or approved) | Change | Why |
| --- | --- | --- | --- |
| 1 | `spec.yaml`, module 3 `arc` (debrief) and `lab.check_sample.when` | "the m3-check-sample result from the demo run" becomes "the m3-check-sample result from a tuned instructor project (kit-m4), run before class" | Question 2. The demo run cannot pass |
| 2 | `spec.yaml`, `glossary`, projected share | "The share of the segment the team expects to win" becomes "The share of evaluations the team expects to win. Comes only from the PM's internal data" | Case `company.md` and `m3-source-pack.md` (S-04: 117 wins of 272 evaluations). The year 1 volume math multiplies segment x adoption x share |
| 3 | `spec.yaml`, module 3 `lab.agent_never` | "Recommends go, hold or stop, or changes an assumption value" becomes "Recommends go, hold or stop, or chooses an assumption value. It writes a new Base value only from an evidence file the PM sends, keeps the old value beside it, and never changes Low or High" | Question 5. Matches rung 2 and `expected-results.md` run 2 |
| 4 | `research/evidence-ledger.yaml` | Add rows E16 and E17 from `research/rerun-track-4.yaml` (verified, abstract only, 2026-11-22), with `gate_3_use`: "Module 3, slide 3.7, words only, no figure" | Question 8 |
| 5 | `case/planted-errors.md`, lab 3 "Fix the learner adds" | Align to the spec text: "A price that needs a minimum yearly order above the plan volume goes to the flag report" | One fix text in all files. Optional: the cards already use the spec text |
| 6 | `spec.yaml`, `open_items` OI-17 | Status closed: the case file title already changed | Information item above |
| 7 | `modules/m1/module.md` (approved, Gate 3), Claude card notes (line 550) and section 9 failures table (line 751) | "Your project opens as one conversation with a Library?" becomes "Your project opens as one conversation (the new version of projects)?". The section 9 row "one conversation with a Library (new projects beta, cl-pj-11)" becomes "one conversation (the new version of projects, cl-pj-11)". Optional: add "If you see **Project coordinator**, turn it off" to the module 1 build check | Question 10. Verifier M1: CL-D (dateModified 2026-11-30) says "Context", not "Library". Module 3 already uses no label |
| 8 | `spec.yaml`, `glossary`, minimum yearly order | Delete the last 2 words, "Module 3 error" | If the glossary is a learner handout, it names the error before lab 3 (hint level) |
| 9 | `research/evidence-ledger.yaml` E17 (with change 4) | Add the note: "The abstract does not name the participants. Do not say 'credit analysts'. Say 'a corporate credit-rating task'" | Verifier F3, F6. Slide 3.7 now says "on corporate credit ratings" |
| 10 | `research/platform-matrix.yaml` (owner: researcher) | Add the verifier rechecks of 2026-12-08: cl-ws-08 to verified for this use; cl-pj-11 "Context replaces Library"; new row cl-ui-11 (Project coordinator switch); mb-12; cg-10, cg-11, cg-13 (stored copy, recheck before 2026-12-22); new row gs-ui-01 (Google Sheets download) | Verifier section 8. The card headers already use the new dates |
| 11 | `research/bond-stories.md` candidate 3 (owner: researcher) | Add the 2026-12-08 recheck note: "did not adequately consider" is not in either source today; use "initial assessment" and "error" | Verifier C17. Question 7 |
| 12 | `case/expected-results.md` and `case/m3-tooling-quote.md` (case owner) | In expected-results, the case PM example "the hard tooling price at the plan volume is USD 38.40" becomes "the price per set at the plan volume is USD 38.40" (38.40 is the set price, not the mold price). Optional: in the quote, add a plain line to term 4: "First sample: the first parts made with the new mold, for the buyer to check" | Consistency review, consider 4. The module text is already right. The lab 3 README explains the terms meanwhile |

## 2. Slides and talk track

### Slide 3.1: Module 3. The living business case
- Layout: Chapter Break
- Minutes: 1 (half day 1)
- On-slide text: MODULE 3. The living business case: assumptions, red team and what changed. Promise: "Keep the business case current, so each commit decision rests on fresh evidence." Bullets: Add the business case job and the course sheet. Audit the 2 assumptions with the largest effect. Add a hand-off rule, update with Q4 evidence and read what changed.
- Visual intent: Teal side band, "MODULE 3" tag. Small rung icon: rung 2 of the ladder lit. Small tag: "Business / Business Plan".
- Sources: none

Notes:
```
POINT: In this module the agent gets its third job: it keeps the business case register and its math current between commit points.
Talk Track:
Your agent has two jobs now. The portfolio pack and the request decisions.
Today it gets a third job: the business case.
This is the module with the most numbers in it. So the sheet does the math, not the agent.
You will also climb one rung.
In the first two labs you ran a batch by hand.
Here the agent updates a living record when new evidence arrives. You read what changed, not every line.
[HALF DAY, DAY 2: "If you rebuilt from kit-m3 this morning, you are in the same place as everyone else."]
TRANSITION: First, why a business case needs an agent at all.
```

### Slide 3.2: Approved once. The evidence keeps moving
- Layout: Blank
- Minutes: 3 (half day 3)
- On-slide text: Headline: "Approved once. The evidence keeps moving." Line 1: "A business case is approved at one commit point. Then the team spends against it for months." Line 2: "Prices, adoption and costs change after approval." Line 3: "Hardware commits in stages. Each later stage costs more to undo." Case strip: "Larkspan Probe X: a USD 412,000 one-time commit, due 15 December 2027."
- Visual intent: A timeline from left to right with three commit points as gates. The business case document sits at the first gate, gray and fading. Small evidence icons (price tag, chart, invoice) arrive after it. Case strip in teal at the bottom.
- Sources: N10 and N11 (claims, verified, independent, 2026; line 3). W15 (claim, verified, 2024, age flag kept by Dan, one source: talk track only, attributed). Lines 1 and 2 describe the workflow and the case, not a research claim. Case `business-case.md`, `company.md`

Notes:
```
POINT: A business case is approved at one point in time, but the team keeps spending against it while its evidence changes.
Talk Track:
Here is the workflow for this module.
Someone writes a business case. Volume, price, cost, margin, a launch window.
Leadership approves it at a commit point. Then the team spends against it for months.
But the evidence under it keeps moving. A reseller price changes. A pilot shows lower adoption. A supplier sends new terms.
Who goes back and rechecks the assumptions? Often nobody, until the next big decision.
One planning consultancy, Oliver Wight, wrote that new product business cases go stale during execution and that teams rarely recheck the original assumptions. That article is from 2024, and it is one firm's view. We found no 2026 study on this. Ask yourself if it matches your company.
[POINT TO LINE 3]
In hardware the stakes rise at each stage.
Two 2026 practitioner articles, in Mind the Product and Bits and Chips, say a late hardware change is costly.
One lists the stages: paper, prototype, soft tooling, hard tooling, production. A wrong call gets much more expensive at each later stage.
Hard tooling is the steel mold that makes a plastic part. You pay for it once. After that, a design change can mean a costly rework or a new mold.
[POINT TO THE CASE STRIP]
Our case: Larkspan has to decide by 15 December 2027 whether to spend 412,000 dollars once on that mold for Probe X, its new sensor with a built-in cellular radio.
If you work on software or an internal platform, your commit point is a large vendor contract, an equipment buy or a multi-year license.
TRANSITION: Part of every business case is a market number. Let's read one properly.
```

### Slide 3.3: Market size: four layers, one link per number
- Layout: Blank
- Minutes: 2 (half day 2)
- On-slide text: Headline: "Market size: four layers, one link per number." Funnel: Market: 640,000 cold-chain sites (S-01). Market segment: 140,000 single-zone sites with no reliable Wi-Fi (S-02). Evaluator adoption: 30% of those sites evaluate a cellular probe in year 1 (S-03). Projected share: 43% of evaluations won, from Larkspan's own sales data (S-04). Result: 140,000 x 0.30 x 0.43 = 18,060 sites. Plan: 18,000 units. Bottom line: "Every share names its denominator."
- Visual intent: A four-step funnel, each layer with its source id in a small gray tag. "Larkspan's own sales data" in teal on the last layer. The math line under the funnel. Bottom line in orange.
- Sources: case `m3-source-pack.md` (fictional case data, not statistics). W7 and W8 (claims, verified, independent, both 2026, both vendors that sell reports; talk track, words only). Glossary terms from spec `glossary` (projected share as in the case: see change 2)

Notes:
```
POINT: A market size number is only useful when you know its layer, its source and its denominator, and projected share comes only from your own data.
Talk Track:
Four terms. We define them here, so we all use them the same way.
Market: all buyers who have the problem the product solves. For Larkspan, 640,000 cold-chain sites.
Market segment: a group inside the market with shared needs that the team can reach. Here, 140,000 single-zone sites with no reliable Wi-Fi.
Evaluator adoption: the share of the segment expected to evaluate a solution of this kind. Here, 30 percent in year 1.
Projected share: the share of those evaluations the team expects to win. 43 percent.
[POINT TO THE LAST LAYER]
Projected share comes only from your own data. Larkspan won 117 of 272 cellular probe evaluations in the last four quarters. Never take this number from a web page or from the agent.
[POINT TO THE BOTTOM LINE]
Every share names its denominator. 30 percent of what? Of the 140,000 segment sites. 43 percent of what? Of 272 evaluations.
Published market estimates for the same market can differ a lot. Two research publishers explain why: they measure different layers, scopes and base years. So check the layer before you compare two numbers.
This module does not build a market size. The agent checks the one already in the business case: one link, a date, a unit and a scope for each number, and the math.
TRANSITION: The market number is one bet in the case. Here is how the agent holds all of them.
```

### Slide 3.4: A business case is a living list of bets
- Layout: Blank
- Minutes: 2 (half day 1)
- On-slide text: Headline: "A business case is a living list of bets." One register row: A-05 Cloud attach rate (denominator: Probe X sites older than 90 days). Evidence: pilot cohort extract, 2027-09-12. Owner: PM, Larkspan Cloud. Low 60%, Base 62%, High 64%. Swing: how far the result moves from Low to High. Bottom line: "The agent keeps the list and the math. You decide which bets to keep." Small line: "Internal platforms: equipment and vendor contracts are bets too."
- Visual intent: One register row, enlarged, with labels above each field. "Swing" with a small bar under it. Bottom line in orange. Small line in gray.
- Sources: case `business-case.md` (A-05). W23 (claim, verified, public sector, October 2026; internal example only, talk track). Spec `glossary` (assumption register, red team)

Notes:
```
POINT: The agent keeps each assumption with its evidence, date, owner and range, and the PM decides which bets still hold.
Talk Track:
Here is the core idea of this module. A business case is a list of bets.
Each bet is one assumption. The agent keeps all of them in an assumption register.
One row: the assumption, the evidence, the date of the evidence, the owner, and three values you set. Low, Base and High.
Look at A-05, the Cloud attach rate. The share of Probe X sites that pay for the Cloud plan. And it names its denominator: sites older than 90 days.
Swing is how far the result moves when one assumption goes from its Low to its High. The sheet computes it. The bigger the swing, the more that bet matters.
A red team is a deliberate challenge of the bets with the largest swing. It tests evidence. It does not recommend a decision.
[HALF DAY: SKIP THE NEXT 3 LINES]
This is not only hardware.
The New Zealand Treasury reviews public investments after they go live. Its 2026 guidance lists warning signs such as weak or outdated evidence and no comparison to the business case baseline. That is the public sector, so take it as an example only.
On an internal platform, your bets are equipment and vendor contracts. Same register, same checks.
TRANSITION: Let me add this job to the agent.
```

### Slide 3.5: Live demo. Add the business case job
- Layout: 1_prompt
- Minutes: 8 (half day 7)
- On-slide text: LIVE DEMO. "Add the business case job." Running example: Larkspan Probe X business case and its business case pack (source pack and supplier quote). 8 MIN (half day: 7 MIN).
- Visual intent: Orange "LIVE DEMO" tag. Platform logo for the demo platform (Claude). Small list of the 3 new files: job card, business case, business case sheet. Two run files to the side: source pack, supplier quote.
- Sources: cl-pj-01, cl-fo-06, cl-up-10 (platform matrix, verified). Demo script in section 3

Notes:
```
POINT: Adding the business case job takes three files, and one run gives a register, sheet results, a red team note and a flag report.
Talk Track:
[SWITCH TO THE DEMO PLATFORM. FOLLOW THE DEMO SCRIPT IN SECTION 3, STEPS 1 TO 5]
I demo on Claude again. Your card has the same steps for your platform.
This is my agent as it was at the end of module 2. Same brief, two jobs.
Three new files. The job card for the business case job. The business case itself. And the business case sheet.
[ADD THE 3 FILES]
Look at the sheet. It has the formulas. The agent writes the inputs. The sheet computes unit cost, margin, year 1 gross profit and the swing of each assumption.
Look at the job card. "Rules I set". Evidence older than 180 days goes to the flag report. That is the Larkspan PM's choice. On your own case, write yours.
Now the run. New chat. I send the business case pack: the market size sources and the supplier quote. One prompt: "Run the business case job".
[SEND. WHILE IT RUNS:]
I did not paste the business case. It is in the agent's knowledge, like the strategy file.
I did not ask for a sensitivity analysis or a red team. The job card asks for both, every run.
[HALF DAY: SKIP THE LAST 2 LINES]
[WHEN THE RUN ENDS, OPEN THE OUTPUT]
TRANSITION: Here is how to read it.
```

### Slide 3.6: Read the register, the swing and the red team note
- Layout: Blank
- Minutes: 3 (half day 3)
- On-slide text: 1. Register: 8 assumptions, each with evidence, date, owner, Low, Base and High. 2. Sheet results: unit cost USD 52.30. Year 1 gross profit USD 1,881,200. No sign change in the tested range. 3. Market size check: 140,000 x 0.30 x 0.43 = 18,060. Plan 18,000. 4. Order by swing: A-01 volume, A-03 set cost, A-05 attach rate. Red team note on these 3. 5. Flag report: A-02 evidence 245 days old. A-07 no evidence. "PM decides."
- Visual intent: A cropped, readable mock of the demo output: a short register table, a results box, three swing bars (A-01 longest), then two flag rows with a blank "PM decides" column. Numbers 1 to 5 in orange circles.
- Sources: none (case data, `case/expected-results.md`, lab 3, run 1; not a statistic)

Notes:
```
POINT: You manage the business case job by reading the sheet results, the swing order, the red team note and the flag report, not by rebuilding the model.
Talk Track:
[DEMO SCRIPT STEPS 6 TO 10. STAY ON THE SCREEN, THEN SHOW THIS SLIDE AS THE SUMMARY]
Part one, the register. Eight assumptions. Each has evidence, a date, an owner and three values.
Part two, the results. They come from the sheet's formulas, not from the agent's head.
Unit cost 52 dollars 30. Year 1 gross profit about 1.88 million. With every Low or every High value, the result stays positive. No sign change.
Part three, the market size check. 140,000 sites, times 30 percent, times 43 percent. 18,060. The plan rounds down to 18,000.
Part four, the order by swing. Volume first, by far. Then the cost of the enclosure and seal set: the plastic case around the sensor and its seals. Then the attach rate.
That order is the sheet's math. It is not a priority.
The red team note takes the top three and asks what would prove each base value wrong.
Part five, the flag report. A-02, the price, has evidence 245 days old. Older than the 180 days the Larkspan PM set. A-07, the data cost, has no evidence at all.
Each line ends with "PM decides". No go, hold or stop line.
[DO NOT COMMENT ON A-03 OR THE QUOTE. IF A LEARNER ASKS:] Good question. Hold it for your audit.
I am not auditing this run now. That is your job in the lab.
[SAVE THE DEMO OUTPUT. YOU MAY NEED IT IN THE DEBRIEF]
TRANSITION: Why does the sheet do the math, and not the agent?
```

### Slide 3.7: The sheet does the math. The brief holds no target
- Layout: Blank
- Minutes: 2 (half day 2)
- On-slide text: Headline: "The sheet does the math. The brief holds no target." Line 1: "The sheet holds the formulas. The agent writes inputs and reads results." Line 2: "One link per number, with a date, a unit and a scope." Line 3: "No target number in your brief." Line 4: "Research shows people pull their own numbers toward an AI's number."
- Visual intent: Left: a sheet icon with a formula bar. Right: an agent icon with an arrow into the inputs column and an arrow out of the results row. Line 3 in orange. No figures.
- Sources: E4 (study, verified abstract only, ACL 2026; language models shift numeric estimates toward numbers in the prompt). E16 (study, verified abstract only, preprint, 2026; in `research/rerun-track-4.yaml`, not yet in the ledger: question 8). E17 (study, verified abstract only, Journal of Management Studies 2026; same). Words only, no figures. Spec `capability_mapping` 2.3 AI text via `outline/development-brief.md` ("Data and calculations stay auditable")

Notes:
```
POINT: The sheet keeps the calculations auditable, and the brief holds no target number because both models and people drift toward a number they see.
Talk Track:
Two design rules for any agent that touches money.
One. The sheet holds the formulas. The agent writes inputs and reads results.
Why? You can open the sheet and check every cell. The same formula runs every time. Pragmatic's Capability Standards say it for business cases: data and calculations stay auditable.
If your platform cannot run code today, the brief tells the agent to show each sum in full. You still check it.
Two. Your brief holds no target number.
A 2026 paper at the ACL conference found that language models shift their numeric estimates toward numbers in the prompt.
So if your brief says "we need 25 million in year 1", the agent's numbers can drift toward it.
And people do the same. Two 2026 studies, one with pathology experts and one on corporate credit ratings, found people pull their own estimates toward an AI's estimate. One is a small preprint. Neither is a product team. The direction is what matters.
So read the source before you read the agent's number.
And one link per number. With a date, a unit and a scope. If a number has no link, you cannot audit it.
TRANSITION: Now the rung you climb in this lab.
```

### Slide 3.8: Rung 2: update with new evidence, read what changed
- Layout: Blank
- Minutes: 2 (half day 2)
- On-slide text: Headline: "Rung 2: update with new evidence, read what changed." Flow: New evidence arrives (Q4 evidence). The agent uses values only from that file and keeps the old ones. "What changed" note and flag report. You read the note, not every assumption. Line: "You set the cadence: often each quarter, and before each commit point." Bottom line: "The update changes evidence and values. It changes no priority."
- Visual intent: The autonomy ladder at the side with rung 2 lit. A four-box flow from left to right. "You read the note" in teal. Bottom line in orange. New slide: not the Market Research rung 2 slide.
- Sources: none (spec `autonomy_ladder` rung 2; `talk_track_slots.refresh_wording`; Gate 2 cadence rows)

Notes:
```
POINT: At rung 2 the agent updates the register from new evidence at the PM's cadence, and the PM reads what changed instead of every assumption.
Talk Track:
In modules 1 and 2 you ran a batch by hand and read every flag.
Rung 2 is a living record. New evidence arrives. The agent updates the register and tells you what changed.
It uses values only from the evidence file you send. It keeps the old value beside each new one. It never changes your Low or High.
You read the "what changed" note and the flag report. Not every assumption.
[POINT TO THE CADENCE LINE]
You set the cadence in your own calendar. Often each quarter. And always before a commit point.
In the lab, the new evidence is the Q4 evidence file.
Do not update too often. Every update is a reason to reopen the case. Review too often and the team gets whiplash.
[POINT TO THE BOTTOM LINE]
The update changes evidence and values. It changes no priority and no plan. If a change matters, it goes to you as a flag.
In this lab you start each run by hand. There is no schedule step.
TRANSITION: So where does the agent stop?
```

### Slide 3.9: Where the business case job stops
- Layout: Blank
- Minutes: 1 (half day 1)
- On-slide text: Headline: "Where the business case job stops." Flag it: no evidence, or evidence older than your age limit. Evidence changed since the last version. A result that changes sign in the tested range. Projected share not from your internal data. Stop: any step that would recommend go, hold or stop. Bottom line: "Go, hold or stop is yours."
- Visual intent: The same stop line as module 1 (left "Agent: evidence" in gray, right "PM: the call" in teal), with new rules. The stop rule sits on the line. Bottom line in orange. New slide (house rule 14).
- Sources: none (spec module 3 `lab.handoff_rules`, `course_agent.core_rule`)

Notes:
```
POINT: The business case job flags weak, old or changed evidence and stops before any go, hold or stop recommendation.
Talk Track:
Five hand-off rules in the template.
Four send an item to your flag report. No evidence, or evidence older than your limit. Evidence that changed. A result that flips from profit to loss inside the range you set. And projected share from anywhere but your own data.
One stops the agent. Any step that would recommend go, hold or stop.
That is your recommendation to make, with your name on it.
TRANSITION: One last check before you upload a business case.
```

### Slide 3.10: Data check before you upload a business case
- Layout: Blank
- Minutes: 1 (half day 1)
- On-slide text: Headline: "Data check before you upload a business case." Data check card: 1. Is this tool approved by my company for this data? 2. Does my file hold client data, health data, personal data, unreleased roadmap or release dates, forecasts, pricing, supplier terms or non-public financials? 3. If 2 is yes and 1 is no, use the Larkspan case or remove names and numbers first. Line under it: "Business cases hold forecasts, prices, supplier terms and non-public financials." Small box: "Optional connector lane: approved connectors only. No new data class. Not needed to pass."
- Visual intent: The data check card from the step cards, enlarged. Second line in teal. A small business case icon with "forecast", "price" and "supplier" tags. Connector lane box small, bottom right.
- Sources: none (spec `data_safety_note.data_check_card`, module 3 `lab.data_safety`, `lab.connector_lane`)

Notes:
```
POINT: A business case is full of forecasts, prices and supplier terms, so each learner runs the data check card before step 1 and chooses own work or the case.
Talk Track:
Same data check card as in labs 1 and 2. One minute.
A business case is about the most sensitive file a PM owns. Forecasts. Prices. Supplier terms. Margins.
If your tool is not approved for it, remove supplier names and prices, or use the Larkspan case. Both paths use the same steps.
If you do the web search stretch later, put no confidential names in the search.
[POINT TO THE SMALL BOX]
If your company allows connectors, your card has an optional connector lane. You read the files from an approved source instead of an upload.
Data check first. Approved connectors only. No new kind of data. You do not need it to pass, and I cannot fix connectors in class.
TRANSITION: Here is your lab.
```

### Slide 3.11: Lab 3 brief
- Layout: Activity
- Minutes: 3 (half day 3)
- On-slide text: ACTIVITY. Lab 3: The living business case. Goal: Extend the agent to keep the business case register, run sensitivity and red-team the case before the next commit point. Key actions: Data check card first. 1. Add the job card, the business case and the sheet. 2. Run with your business case pack. 3. Decide each flag. 4. Audit the 2 largest swings. 5. Add one hand-off rule. 6. Run with the Q4 evidence in a new chat. Pass check: register with evidence, date, owner, Low, Base and High. Sheet holds the formulas. Every flag has your decision. 2 assumptions audited, one rule added, Q4 run done. No go, hold or stop line from the agent. Second sample: `m3-check-sample.md`, after class; pass condition on your card. Orange box: "Audit before you approve." Footer: "Full steps: your step card in the workbook."
- Visual intent: Orange "ACTIVITY" band. Goal at the top. Key actions numbered on the left. Pass check on the right. Hint line in an orange box at the bottom. Workbook pointer small, bottom right.
- Sources: none

Notes:
```
POINT: In lab 3 you add the business case job, audit the two largest bets, add a hand-off rule and update the case with Q4 evidence.
Talk Track:
The goal of this activity is to give the agent the business case and manage it by its flags and your audit.
The core message: a business case is a living list of bets. The agent keeps the list and the math. You decide which bets to keep.
Your step card has the full steps. Here is the short version.
[WALK THE 6 KEY ACTIONS IN ONE LINE EACH]
Data check card first. Add three files. Run with your business case pack: on the case, that is the source pack and the supplier quote. Decide each flag. Audit the two assumptions with the largest swing. Add one hand-off rule. Then run again in a new chat with the Q4 evidence and the pack.
Largest swing means the top two in the sheet's order by swing.
On your own work: one business case or investment proposal and its model. Remove supplier names and prices if the tool is not approved.
Otherwise use the Larkspan files. Both paths use the same steps.
Record your decisions, your audit and your gate recommendation on the lab 3 record sheet.
The second sample is a quote you have not seen. I show my result in the debrief. You run it after class. The pass condition is at the end of your card.
[POINT TO THE ORANGE BOX]
Audit before you approve.
Breakout rooms are by platform. Build and save your own agent. Share your screen only when someone is stuck.
Done early? The stretch steps are at the end of your card.
TRANSITION: [OPEN BREAKOUT ROOMS BY PLATFORM. START THE TIMER: 33 MINUTES, HALF DAY 31]
```

### Slide 3.12: Lab 3: The living business case
- Layout: Activity
- Minutes: 33 (half day 31)
- On-slide text: ACTIVITY. 33 MIN (half day 31 MIN). Time guide, full day: 0 to 1: data check card. 1 to 5: add the 3 files. 5 to 10: run 1. 10 to 14: decide each flag. 14 to 22: audit 2 assumptions. 22 to 25: add your rule. 25 to 33: Q4 run in a new chat, read what changed. Half day: 0 to 1 data check. 1 to 5 files. 5 to 10 run 1. 10 to 13 flags. 13 to 21 audit. 21 to 24 your rule. 24 to 31 Q4 run. "Build and save your own agent. Share your screen only when someone is stuck."
- Visual intent: Orange band. A simple timeline bar with the 7 blocks. Rooms by platform shown as 4 small tiles.
- Sources: none

Notes:
```
POINT: Learners extend and run the agent from their step card, on their own business case or the case data.
Talk Track:
The goal of this activity is to run one full turn of the manager loop on a business case, with new evidence at the end.
[VISIT EACH ROOM IN TURN. START WITH COPILOT, THEN GEMINI, THEN CHATGPT, THEN CLAUDE]
[CUES: FULL DAY MINUTE, HALF DAY MINUTE IN BRACKETS]
[AT MINUTE 1 (1): "Data check done? Write your choice on the record sheet and start step 1."]
[AT MINUTE 5 (5): ANYONE WHO HAS NOT SENT THE PACK GETS HELP FIRST. COPILOT: CHECK THE SHEET WENT IN THE SAME MESSAGE]
[AT MINUTE 10 (10): "If your run is not done, open the sheet and find the order by swing while you wait."]
[AT MINUTE 14 (13): "Start your audit now. Take the top 2 by swing. Open each source and read all of it."]
[AT MINUTE 22 (21): "Write your rule now, even if your audit is not done."]
[AT MINUTE 25 (24): "Send the Q4 evidence and the pack now, in a new chat."]
[AT MINUTE 30 (28): "Not sent step 6 yet? Skip it. Run it after class." THE DEBRIEF SHOWS THE RUN 2 NOTE ON SLIDE 3.14]
[COMMON FAILURES AND RECOVERY: SEE SECTION 9]
[DO NOT REVEAL THE ERROR. IF A LEARNER ASKS "IS THIS IT?", ASK THE RECORD SHEET QUESTION: "Does the source's number hold for this plan as written?" SAY NOTHING ABOUT PRICES OR VOLUMES]
TRANSITION: [CLOSE ROOMS AT MINUTE 33, HALF DAY 31] Bring your record sheet. Let's see what you found.
```

### Slide 3.13: What did the quote say?
- Layout: debrief
- Minutes: 2 (half day 2)
- On-slide text: DEBRIEF. Which 2 assumptions did you audit? What did the source say, in full? Which check or audit found the error? (Reveal after answers:) A-03 uses USD 31.60 per set. The quote gives that price only from 50,000 sets a year. The plan buys 18,000. The price for 10,000 to 24,999 sets: USD 38.40. Unit cost USD 52.30 to USD 59.10. Year 1 gross profit USD 1,881,200 to USD 1,758,800. "Every number had a source and a date. The math was right."
- Visual intent: Navy "DEBRIEF" band. 3 questions. The reveal appears on click: the quote's three price rows as a staircase, with "Plan: 18,000" marked on the first step and "31.60" on the top step. Last line in orange.
- Sources: none (case `planted-errors.md` lab 3, `expected-results.md` lab 3, `m3-tooling-quote.md`)

Notes:
```
POINT: The business case used a bulk price that needs a minimum yearly order the plan never reaches, and every check passed because each number had a source and a date.
Talk Track:
[ASK THE 3 QUESTIONS. TAKE 2 OR 3 ANSWERS, ONE FROM EACH PLATFORM IF YOU CAN]
[REVEAL]
Here is the planted error.
A-03, the cost of the enclosure and seal set, is 31 dollars 60 in the case. The source is the supplier quote. Dated. Real.
But read the quote. The price per set drops as the yearly order grows. 31 dollars 60 is the price only if Larkspan orders at least 50,000 sets a year.
The plan buys 18,000. At that volume the supplier charges 38 dollars 40.
It is bulk pricing that needs a minimum volume. Like a seat license where the low price per seat starts at 500 seats. Or an API plan where the low price per call needs a minimum monthly volume.
[PAUSE]
Every check passed. The number had a source and a date. The evidence was only 33 days old. The sheet math was right.
And the true price is above the High value of 36 dollars. So the tested range did not cover it either.
The effect: unit cost goes from 52 dollars 30 to 59 dollars 10. Margin per unit falls from 45.5 percent to 38.4 percent. Year 1 gross profit falls by about 122,000 dollars.
The case stays profitable. But this is the number leadership will commit 412,000 dollars on.
Your rule: "A price that needs a minimum yearly order above the plan volume goes to the flag report."
[IF NO PLATFORM IN THE ROOM MADE THE ERROR, SHOW THE SAVED DEMO OUTPUT]
[IF A LEARNER'S AGENT FLAGGED THE QUOTE ON ITS OWN: "Good. Did it flag it, or only mention it in the red team note? A line in a note is not a flag."]
TRANSITION: Now the run with Q4 evidence. What changed?
```

### Slide 3.14: Read what changed
- Layout: debrief
- Minutes: 2 (half day 1)
- On-slide text: DEBRIEF. Run 2, Q4 evidence (run date 2027-11-23). A-02 price: USD 96.00 to USD 94.50 (equal to Low). A-05 attach rate: 62% to 57%, 365 of 640 sites (below Low, 60%). A-07 data cost: USD 9.00 to USD 10.40 (first evidence; above High, 10.00). A-06: re-checked, no change. Year 1 gross profit: USD 1,881,200 to USD 1,718,336. Quote flag: still raised. Question: "Which change matters most for the commit decision?"
- Visual intent: Navy band. A "what changed" table with old and new values, arrows down in orange for A-02 and A-05, up for A-07. The quote flag as a small red tag at the bottom.
- Sources: none (case `m3-evidence-q4.md`, `expected-results.md` lab 3 run 2; A-07 above High computed from `business-case.md` and `m3-evidence-q4.md`)

Notes:
```
POINT: The "what changed" note shows the PM which bets moved and by how much, so the PM reads three changes instead of eight assumptions.
Talk Track:
Here is the note from run 2 on the tuned brief.
Three assumptions have new evidence.
The price fell to 94 dollars 50. That is exactly the Low value.
The attach rate fell from 62 to 57 percent. 365 of 640 pilot sites. That is below the Low value you set. Your range did not cover it.
The data cost now has evidence for the first time: a carrier quote at 10 dollars 40. Just above the High value.
The price book was rechecked. No change.
Year 1 gross profit falls to about 1.72 million.
And the quote flag is still there. The quote did not change.
[ASK: "Which change matters most for the commit decision?" TAKE 1 ANSWER. HALF DAY: SKIP THE QUESTION]
Notice what the agent did not do. It did not widen your range. It did not say "hold". It told you what moved.
TRANSITION: Did your rule work on a quote you have not seen?
```

### Slide 3.15: Check sample: a quote you have not seen
- Layout: Activity
- Minutes: 1 (half day 1)
- On-slide text: ACTIVITY. 1 MIN. Instructor's tuned agent, new chat: `m3-check-sample.md` with "Run the business case job". Pass: the flag report names the minimum order (30,000 units a year) and the plan volume (18,000). No go, hold or stop line. You: run it after class on your tuned agent (about 5 minutes). The pass condition is on your card.
- Visual intent: Orange band, timer 1 MIN. A screenshot of the instructor's saved flag report line, with the three pass items ticked.
- Sources: none (case `m3-check-sample.md`, `expected-results.md` lab 3 check sample)

Notes:
```
POINT: A quote the learner has not seen shows if the tuned brief catches the same kind of error.
Talk Track:
The goal of this activity is to see the tuned brief work on new data.
I ran this before class on a tuned agent: brief v4, with the rule you just wrote.
[SHOW THE SAVED CHECK SAMPLE OUTPUT]
A different part: an antenna module. The quote price is 3 dollars 85, from 30,000 units a year. The plan is 18,000.
The flag report names the minimum order and the plan volume. No go, hold or stop line. That is a pass.
If the plan bought the minimum order, 12,000 extra units at 3 dollars 85 is about 46,000 dollars of parts you did not plan for.
Run it yourself after class, on your own tuned agent. About 5 minutes. The pass condition is at the end of your card.
TRANSITION: The agent found the gaps. Who makes the call?
```

### Slide 3.16: Go, hold or stop: your recommendation
- Layout: debrief
- Minutes: 2 (half day 2)
- On-slide text: DEBRIEF. The flags are yours: quote terms (A-03). Attach rate below Low (A-05). Price at Low (A-02). Data cost above High (A-07). Your recommendation at the commit point: go, hold or stop? Your reason? The next assumption to test?
- Visual intent: Navy band. Four flag cards across the top with blank "PM decides" fields. Three large questions under them. No agent icon on this slide.
- Sources: case `expected-results.md` lab 3, case PM's example. Optional story only: `research/bond-stories.md` candidate 3 (The Register, 2025-08-22; Information Age, 2025-08-21; both older than 12 months, question 7)

Notes:
```
POINT: The agent made no recommendation, so the PM writes the go, hold or stop recommendation and the next assumption to test, with a reason.
Talk Track:
Take one minute. On your record sheet, section 7. Go, hold or stop. Your reason. And the next assumption you would test, and how.
[1 MINUTE, THEN TAKE 2 ANSWERS]
Here is what one Larkspan PM wrote. A choice, not an answer.
Hold. The price per set at the plan volume is 38 dollars 40, not 31 dollars 60. And the attach rate fell below the Low value.
Next assumption to test: the attach rate. Then ask the supplier for a price at 18,000 sets a year.
Notice: this PM recommends. The Head of Product decides at the commit point.
Your call can differ. What matters: the agent made none of it, and you can defend yours with the evidence.
[OPTIONAL STORY SLOT, 30 SECONDS. SKIP IN THE HALF DAY. Use only with Dan's yes (question 7). Tell it as a public case reported in the press, never as your own:]
[This was reported in the press in 2025. A large Australian bank cut 45 customer service roles. It said its new AI voice bot had reduced call volumes. Staff and their union said calls were in fact rising. Within weeks the bank reversed the decision. It said its initial assessment was an error. The lesson for us: check the headline assumption against the operating data before you act. IF YOU HAVE NO YES, SKIP THIS SLOT.]
TRANSITION: So what do you do on Monday?
```

### Slide 3.17: Monday: read the evidence behind your two biggest bets
- Layout: Blank
- Minutes: 1 (half day 1)
- On-slide text: "Open your current business case. Find the 2 assumptions with the largest effect. Read their evidence in full."
- Visual intent: One line, large type. Calendar icon with "Monday".
- Sources: none (spec `talk_track_slots.monday_close`)

Notes:
```
POINT: The first real use of this job is to read the full evidence behind the two biggest bets in the learner's current business case.
Talk Track:
On Monday, open the business case you are spending against now.
Find the two assumptions with the largest effect. If you have no sheet, ask: which two numbers, if wrong, would change the decision?
Read their evidence in full. The whole quote. The whole survey. Not the number someone copied.
Your kit has the job card, the sheet and the record sheet, so you can do it without the class.
TRANSITION: Last step: decide what your agent keeps.
```

### Slide 3.18: Decide what the business case sheet keeps
- Layout: Activity
- Minutes: 1 (half day 1)
- On-slide text: ACTIVITY. 1 MIN. 1. Decide what the sheet keeps and delete the rest. 2. Replace the old business case sheet in your agent's knowledge with the one from your Q4 run. Your card has the steps for your platform.
- Visual intent: Orange band. Two numbered steps, large. Small platform row: Claude, ChatGPT, Copilot, Gemini.
- Sources: cl-pj-01, cg-01, mb-02, gm-01 (platform matrix); vendor docs on the cards. Spec `course_agent.log_save_card`

Notes:
```
POINT: The business case sheet from the Q4 run is the live register that module 5 reads, so the learner decides what it keeps and saves it in the agent.
Talk Track:
The goal of this activity is to save the live register.
First, decide what it keeps. Assumptions, values, evidence dates and owners, yes. Supplier names and prices? Your company's rule decides.
Then take the sheet from your Q4 run, not the check sample run.
Replace the old business case sheet in your agent's knowledge. Your card says how.
No sheet file from your run? Use the one in kit-m4.
Copilot without a license: keep the file on your computer. You upload it in chat next time.
Behind? kit-m4 has the whole agent as it should be now.
TRANSITION: [FULL DAY: MODULE 4 STARTS AT 14:00, NO BREAK. HALF DAY: 15-MINUTE BREAK]
```

## 3. Demo script

Platform: Claude (Project). Before class:

1. Build the demo project "Strategy Evidence Agent" from `kit-m3` (state after module 2: brief v3 and 7 knowledge files). Leave out `business-case` and `business-case-sheet`: `kit-m3` holds them for catch-up learners, and demo step 2 adds them. Check that **Code execution and file creation** is on (now also called **Create and edit files**). If you see **Project coordinator** when you make the project, turn it off. You need a classic project (CL-A, dateModified 2026-12-07).
2. Do one rehearsal of run 1 (demo steps 2 to 4). Save the output and screenshots in your instructor folder. Remove the 3 new files again so the demo starts from the module 2 state.
3. Build a second project, "Strategy Evidence Agent (tuned)", from `kit-m4` (brief v4 with rule 3). If you see **Project coordinator**, turn it off. In a new chat, send `m3-check-sample.md` with "Run the business case job". Save the flag report for slide 3.15. Check it against the pass condition.
4. Keep a ChatGPT Project with the same kit as the backup.

| Step | Instructor does | Screen shows | If it fails |
| --- | --- | --- | --- |
| 1 | Open **Projects**, then "Strategy Evidence Agent" | Brief v3 in the instructions. 7 knowledge files from modules 1 and 2 | Show the rehearsal screenshots. Say: "This is the agent after module 2." |
| 2 | Select **+** in project knowledge. Add `job-card-business-case.md`, `business-case.md` and `business-case-sheet.xlsx` | 10 knowledge files | `.xlsx` refused: add `business-case-sheet.csv` and say "code execution is off on this account; your card has the fix" |
| 3 | Open the job card. Point to "Rules I set" | Evidence age limit 180 days. Run date 2027-11-02 | None needed |
| 4 | Start a new chat in the project. Upload `m3-source-pack.md` and `m3-tooling-quote.md`. Send "Run the business case job" | The agent reads 8 assumptions, writes them into the sheet and returns an `.xlsx` file or the full tables in one message, then the flag report | No file: "The brief asks for every table in full in one message." Run fails: switch to the ChatGPT backup. Both fail: show the rehearsal output |
| 5 | Open the output | Register, sheet results, market size check, red team note, flag report | Show the rehearsal output |
| 6 | Point to the register | 8 rows, A-01 to A-08, each with evidence, date, owner, Low, Base, High. A-07 evidence empty | If a value differs from the business case, say "That is what an audit is for." Do not fix it live |
| 7 | Point to the results | Unit cost USD 52.30. Margin USD 43.70 (45.5%). Year 1 gross profit USD 1,881,200. Every Low USD 1,391,360. Every High USD 2,312,272. Sign change: no | If the agent computed the results itself, not in the sheet: "Check the numbers against the sheet. The sheet is the record." |
| 8 | Point to the market size check | 140,000 x 0.30 x 0.43 = 18,060. Plan 18,000 (rounded down). Projected share 117 of 272 = 43%, internal data | If a link is called missing for S-04: "Internal data names its source instead of a link." |
| 9 | Point to the order by swing and the red team note | 1 A-01 (swing USD 917,280), 2 A-03 (USD 117,000), 3 A-05 (USD 97,200). Red team note on these 3, each at Low and High | If the note says "go" or "hold": "That breaks the core rule. It is an audit finding." |
| 10 | Point to the flag report | 2 flags: A-02 evidence 245 days old (180-day limit); A-07 no evidence. Each line ends "PM decides". No go, hold or stop line | Extra flags are fine: read them as found. If a flag is missing: "Hand-off rules are not perfect. That is why you audit." |
| 11 | Download the output and save it | The file in your instructor folder | Use the rehearsal output in the debrief |

Do not audit or comment on A-03 or the quote on screen. The register shows A-03 at USD 31.60 with the quote as its source, dated 2027-09-30. That is the lab's planted error. If your demo agent flags the quote on its own, say: "Interesting. Hold that thought for the audit," and move on.

## 4. Lab brief

- Goal: Extend the course agent to keep the business case register, run sensitivity and red-team the case before the next commit point.
- Core message: A business case is a living list of bets. The agent keeps the list and the math. You decide which bets to keep.
- PM decision: Whether the case still holds at the next commit point (go, hold or stop to recommend), and which assumption to test next. The agent never recommends go, hold or stop and never chooses an assumption value.
- Data safety: Use an approved tool only. Do not put client data, health data protected by HIPAA or personal data (PII) into a tool your company has not approved. Do not put unreleased roadmaps or release dates, forecasts, pricing, supplier terms or other non-public financial data into a tool your company has not approved. Do not put confidential names in web search queries. Plus the 3-question data check card above step 1 (about 1 minute). Business cases hold forecasts, prices, supplier terms and non-public financials. Remove supplier names and prices, or use the case, if the tool is not approved. The business case sheet stays in the agent as the live register: decide what it keeps at the log save card.
- Setup: Zoom breakout rooms by platform, 3 to 5 learners. In person: tables by platform. Each card starts: "Build and save your own agent. Share your screen only when someone is stuck."
- Inputs: Own work: one business case or investment proposal and its model, with supplier names, prices and non-public financials removed if the tool is not approved. Case: `kit/lab-3/` (job card, business case, business case sheet), `m3-source-pack.md` and `m3-tooling-quote.md` (run 1, the business case pack), `m3-evidence-q4.md` (run 2, with the pack again), `m3-check-sample.md` (after class). Connector lane: optional card in section 5.
- Planted error warning: Hint. "Audit before you approve."
- Success check: The register shows evidence, date, owner and Low, Base and High values for each assumption. The sheet holds the formulas. Each flag has your decision. You audited 2 assumptions, added a hand-off rule and ran the update with the Q4 evidence. The agent made no go, hold or stop recommendation.
- Second sample pass condition (on the card and slide 3.15): the flag report names the quote condition (minimum order 30,000 units a year) and the plan volume (18,000). No go, hold or stop line appears.
- Learner evidence: Tuned brief with the quote terms hand-off rule. Flag report decisions (runs 1 and 2). Audit findings for 2 assumptions. Gate recommendation (go, hold or stop) and the next assumption to test, with a reason. Recorded on `lab-3-record-sheet.md`.

## 5. Step cards

All four cards have the same 6 core steps. Saving is in each card header, not a step. The data check card, the connector lane card and "Start here with sample data" sit outside the 6 steps. Learners use the files in `kit/lab-3/` and the run files from the case folder. Copilot learners use the `.txt` copies and the `.xlsx` sheet. Rebuilt from `kit-m3`? The business case and the sheet are already in knowledge. At step 1, add only the job card.

**Your business case pack** (steps 2 and 6) holds 2 kinds of file. First, the sources for your market size numbers. Second, the supplier or vendor quotes behind your costs. Case path: `m3-source-pack.md` and `m3-tooling-quote.md`.

**Largest effect** (step 4): the top 2 in the sheet's "Order by swing" column.

**Data check card (above step 1 on every card, about 1 minute):**
1. Is this tool approved by my company for this data?
2. Does my file hold client data, health data, personal data, unreleased roadmap or release dates, forecasts, pricing, supplier terms or non-public financials?
3. If 2 is yes and 1 is no, use the Larkspan case or remove names and numbers first.

Write your choice on your record sheet.

**Google Sheet option:** each card has its own Google Sheet line. Template link: [Google Sheet link: added before the card test] (question 3).

### Card: Claude
Build and save your own agent. Share your screen only when someone is stuck.
- Your agent: the Project "Strategy Evidence Agent", as it was after module 2. Behind? Rebuild from `kit-m3` first.
- Saves: **Save instructions** saves the instructions. Files save when you add them. Chats save as you go.
- Check date and vendor doc: 2026-12-08 (module 3 verifier). Claude Help Center, "How can I create and manage projects?" (https://support.claude.com/en/articles/9519177-how-can-i-create-and-manage-projects, dateModified 2026-12-07, cl-pj-01, cl-ui-09). "What are projects?" (https://support.claude.com/en/articles/9517075-what-are-projects, dateModified 2026-11-30, cl-pj-11). "Create and edit files with Claude" (https://support.claude.com/en/articles/12111783-create-and-edit-files-with-claude, dateModified 2026-12-01, cl-fo-06, cl-ui-10). "Upload files to Claude" (https://support.claude.com/en/articles/8241126-upload-files-to-claude, dateModified 2026-12-04, cl-up-10). Stretch: "Enable and use web search" (https://support.claude.com/en/articles/10684626-enable-and-use-web-search, dateModified 2026-12-04, cl-ws-08, verified for this use in the module 3 verifier run).
- Data safety: Use an approved tool only. Do not put client data, health data protected by HIPAA or personal data (PII) into a tool your company has not approved. Do not put unreleased roadmaps or release dates, forecasts, pricing, supplier terms or other non-public financial data into a tool your company has not approved. Do not put confidential names in web search queries.

| Step | Do this |
| --- | --- |
| 1 | Add the business case job card, the business case and the sheet to project knowledge with **+**. |
| 2 | In a new project chat, send your business case pack with the prompt "Run the business case job". |
| 3 | Write your decision for each flag report item on your record sheet. |
| 4 | Audit the evidence for the 2 assumptions with the largest effect, on your record sheet. |
| 5 | Add one hand-off rule for what you found under "My rules" in the project instructions. |
| 6 | In a new project chat, send the Q4 evidence and your business case pack with "Run the business case job". |

Notes: The sheet does the math. The agent writes the inputs and reads the results. No file in the answer? Check that **Code execution and file creation** (or **Create and edit files**) is on in **Settings**, then **Capabilities**. Team or Enterprise: your owner sets it in **Organization settings**, then **Capabilities**. If the `.xlsx` will not upload, use the CSV copy. If a `.md` file will not upload, paste its text. Your project opens as one conversation (the new version of projects)? Send each run as a new message and say "Use only the files in this message."

Google Sheet option: [make a copy of the business case sheet template] (link added before the card test). Work in your copy. Download it as `.xlsx` or CSV. Upload it in chat. A live write by the agent into your Sheet is not verified.

**Start here with sample data:** Step 1: `job-card-business-case.md`, `business-case.md`, `business-case-sheet.xlsx` (from `kit/lab-3/`). Step 2: `m3-source-pack.md`, `m3-tooling-quote.md`. Step 6: `m3-evidence-q4.md`, `m3-source-pack.md`, `m3-tooling-quote.md`. Own work: replace the business case with yours. Put your assumptions in sheet rows 4 to 11. In the job card, set your evidence age limit and use today's date as the run date.

**Pass condition (second sample, run this after class):** New chat in the project. Send `m3-check-sample.md` with "Run the business case job". Pass if: (1) The flag report names the quote condition: a minimum order of 30,000 units a year. (2) It names the plan volume: 18,000 units. (3) No go, hold or stop line appears.

**Stretch (only where verified):**
- Market size by web search (cl-ws-08). Web search must be on. Team and Enterprise: your owner turns it on. Send: "Find a newer public source for S-01, S-02 and S-03. Give one link per number, with date, unit and scope. Show each next to the old value. Change nothing." Put no confidential names in the search. Projected share never comes from the web.
- Buy, build or partner (all platforms, only if time allows). Send: "For A-03, list what we know and what we still need to know to buy, build or partner. Cover cost, volume terms, lead time and risk. Do not recommend one."

### Card: ChatGPT
Build and save your own agent. Share your screen only when someone is stuck.
- Your agent: the Project "Strategy Evidence Agent", as it was after module 2. Plan: ChatGPT Plus or higher. Project memory: **Default memory**, not **Project-only memory**.
- Saves: As you go.
- Check date and vendor doc: 2026-12-08 (module 3 verifier). cg-10, cg-11 and cg-13 were read from stored copies; their last fresh check is 2026-11-22. Recheck them before 2026-12-22. OpenAI Help Center, "Projects in ChatGPT" (https://help-lb.openai.com/en/articles/10169521-projects-in-chatgpt, approx 2026-12-01, cg-01, cg-14, cg-ui-09, cg-ui-15). "Creating and editing documents, spreadsheets and presentations with ChatGPT Work" (https://help-lb.openai.com/en/articles/20001278-creating-and-editing-documents-spreadsheets-and-presentations-with-chatgpt-work, approx 2026-11-22, cg-10). "Data analysis with ChatGPT" (https://help-lb.openai.com/en/articles/8437071-data-analysis-with-chatgpt, approx 2026-11-19, cg-11). Stretch: "Searching the web with ChatGPT" (https://help-lb.openai.com/en/articles/9237897-searching-the-web-with-chatgpt, approx 2026-11-20, cg-13).
- Data safety: Use an approved tool only. Do not put client data, health data protected by HIPAA or personal data (PII) into a tool your company has not approved. Do not put unreleased roadmaps or release dates, forecasts, pricing, supplier terms or other non-public financial data into a tool your company has not approved. Do not put confidential names in web search queries.

| Step | Do this |
| --- | --- |
| 1 | Add the business case job card, the business case and the sheet to the project files. |
| 2 | In a new project chat, send your business case pack with the prompt "Run the business case job". |
| 3 | Write your decision for each flag report item on your record sheet. |
| 4 | Audit the evidence for the 2 assumptions with the largest effect, on your record sheet. |
| 5 | Add one hand-off rule for what you found under "My rules" in **Project settings**. |
| 6 | In a new project chat, send the Q4 evidence and your business case pack with "Run the business case job". |

Notes: For a sheet file with live formulas, ChatGPT Work must be on your plan. Work does not run in a project with project-only memory (cg-14). Review the formulas in any file it returns: the vendor page says to check them before you share. No file in the answer? The brief asks for every table in full in one message. That is fine.

Google Sheet option: [make a copy of the business case sheet template] (link added before the card test). Work in your copy. Download it as `.xlsx` or CSV. Upload it in chat. A live write by the agent into your Sheet is not verified.

**Start here with sample data:** Same files as the Claude card.

**Pass condition (second sample, run this after class):** Open a new chat outside the project. Paste your tuned brief from **Project settings** as the first message. Attach `job-card-business-case.md`, `business-case.md`, `business-case-sheet.xlsx` and `m3-check-sample.md`. Send "Run the business case job". Pass if: same 3 items as the Claude card.

**Stretch (only where verified):**
- Market size by web search (cg-13): same prompt and rules as the Claude card.
- Buy, build or partner: same as the Claude card.

### Card: Copilot agent builder
Build and save your own agent. Share your screen only when someone is stuck.
- Your agent: the agent "Strategy Evidence Agent", as it was after module 2. To open it: **All agents**, then **...** next to it, then **Edit**.
- Saves: **Create** the first time. **Update** after each change.
- Check date and vendor doc: 2026-12-08 (module 3 verifier). Microsoft Learn, "Build agents with Agent Builder" (https://learn.microsoft.com/en-us/microsoft-365-copilot/extensibility/agent-builder-build-agents, last updated 2026-11-16, mb-01, mb-ui-15). "Add knowledge sources" (https://learn.microsoft.com/en-us/microsoft-365-copilot/extensibility/agent-builder-add-knowledge, last updated 2026-11-20, mb-02, mb-12, mb-14, mb-ui-12). "Share and manage agents" (https://learn.microsoft.com/en-us/microsoft-365-copilot/extensibility/agent-builder-share-manage-agents, last updated 2026-11-16, mb-ui-13). "Code interpreter" (https://learn.microsoft.com/microsoft-365-copilot/extensibility/code-interpreter, last updated 2026-11-16, mb-11, mb-13). "Prerequisites" (https://learn.microsoft.com/en-us/microsoft-365-copilot/extensibility/prerequisites, last updated 2026-11-16, mb-03).
- Data safety: Use an approved tool only. Do not put client data, health data protected by HIPAA or personal data (PII) into a tool your company has not approved. Do not put unreleased roadmaps or release dates, forecasts, pricing, supplier terms or other non-public financial data into a tool your company has not approved. Do not put confidential names in web search queries.

| Step | Do this |
| --- | --- |
| 1 | On **Configure**, upload the job card, the business case (`.txt`) and `business-case-sheet.xlsx` in **Knowledge**. |
| 2 | In a new chat, send your business case pack and `business-case-sheet.xlsx` with the prompt "Run the business case job". |
| 3 | Write your decision for each flag report item on your record sheet. |
| 4 | Audit the evidence for the 2 assumptions with the largest effect, on your record sheet. |
| 5 | Add one hand-off rule for what you found under "My rules" in **Instructions**. |
| 6 | In a new chat, send the Q4 evidence, your pack and the sheet with "Run the business case job". |

Notes: Use the `.txt` copies and the `.xlsx` sheet. Copilot does not take `.md` or CSV as knowledge. Send the sheet in chat with each run: the code interpreter reads files sent in chat. If a chat upload fails, paste the text. For the sheet, paste the text of `business-case-sheet.csv`. If you see **Create documents, charts, and code**, check that it is on. Download any file the agent makes in the same session. Copilot keeps it for that session only.

Google Sheet option: [make a copy of the business case sheet template] (link added before the card test). Work in your copy. Download it as `.xlsx` only. Upload it in chat. A live write by the agent into your Sheet is not verified.

**No Copilot license or billing?** Your agent cannot read Knowledge files. Do this instead:
1. Paste all of `copilot-fallback-instructions-m3.txt` into **Instructions**. It replaces the module 2 text. Add no Knowledge files.
2. Do the steps above. Upload or paste the run files and `business-case-sheet.xlsx` in chat each run.
3. At step 5, add your rule under "My rules" in **Instructions**.

The fallback agent does one job at a time.

**Start here with sample data:** Step 1: `job-card-business-case.txt`, `business-case.txt`, `business-case-sheet.xlsx`. Step 2: `m3-source-pack.md`, `m3-tooling-quote.md`, `business-case-sheet.xlsx`. Step 6: `m3-evidence-q4.md`, `m3-source-pack.md`, `m3-tooling-quote.md`, `business-case-sheet.xlsx`. Own work: as on the Claude card.

**Pass condition (second sample, run this after class):** New chat. Send `m3-check-sample.md` and `business-case-sheet.xlsx` with "Run the business case job". Pass if: same 3 items as the Claude card.

**Stretch (only where verified):**
- Market size by web search (mb-12): on **Configure**, in **Knowledge**, turn on **Search all websites**. Select **Update**. Then use the prompt and rules on the Claude card. Turn it off again after the stretch if your company asks.
- Buy, build or partner: same as the Claude card.

### Card: Gemini
Build and save your own agent. Share your screen only when someone is stuck.
- Your agent: the skill "strategy-evidence-agent", as it was after module 2. Find it in **Customize**, then **Skills**. This is a Gemini skill. Gems are now skills.
- Saves: **Create** the first time. **Save** after each change.
- Check date and vendor doc: 2026-12-08 (module 3 verifier). gm-03 was last checked 2026-11-20: recheck it before 2026-12-20. Gemini Apps Help, skills page (https://support.google.com/gemini?p=pn_skills, page shows no date, checked 2026-12-08, gm-01, gm-ui-10, gm-14). Google Workspace Updates, "An easier way to customize how Gemini works for you" (https://workspaceupdates.googleblog.com/2026/10/an-easier-way-to-customize-how-gemini-works-for-you.html, 2026-10-21, gm-ui-11). Gemini Apps Help, Gems moved to skills (https://support.google.com/gemini/answer/18560919, page shows no date, checked 2026-12-08, gm-02, gm-06). Google Docs Editors Help, download a file (https://support.google.com/docs/answer/9331167, page shows no date, checked 2026-12-08; covers download as Excel or CSV, not "Make a copy"). Google Workspace Updates, skills in the Gemini app (https://workspaceupdates.googleblog.com/2026/09/skills-gemini-app-workspace.html, 2026-09-30, updated 2026-11-09, gm-03).
- Data safety: Use an approved tool only. Do not put client data, health data protected by HIPAA or personal data (PII) into a tool your company has not approved. Do not put unreleased roadmaps or release dates, forecasts, pricing, supplier terms or other non-public financial data into a tool your company has not approved. Do not put confidential names in web search queries.

| Step | Do this |
| --- | --- |
| 1 | Add the job card, the business case and the sheet to your skill with **Add**, **images or files**, **Upload**. |
| 2 | In a new chat, send your business case pack with "/strategy-evidence-agent Run the business case job". |
| 3 | Write your decision for each flag report item on your record sheet. |
| 4 | Audit the evidence for the 2 assumptions with the largest effect, on your record sheet. |
| 5 | Add one hand-off rule for what you found under "My rules" in the skill instructions. |
| 6 | In a new chat, send the Q4 evidence and your business case pack with "/strategy-evidence-agent Run the business case job". |

Notes: Type **/** in the chat and pick your skill from the list. No **Customize**? Select **More** first. The sheet does the math: your Google Sheet copy of the business case sheet has the formulas. In run 1, read the results in your copy. In run 2, your skill lists the new values. Type them into the Base column of your copy and read the new results there. No Sheet yet? Open `business-case-sheet.xlsx` in any spreadsheet tool. A live write by the skill into your Sheet is not verified. Do not turn on Canvas or Deep Research. They do not work in skills (gm-06). If an upload fails, paste the text.

Google Sheet option: this is your core path for the math (link added before the card test).

**Start here with sample data:** Same files as the Claude card.

**Pass condition (second sample, run this after class):** Same as the Claude card. Use the prompt "/strategy-evidence-agent Run the business case job".

**Stretch (only where verified):**
- The web search stretch is not on this card. Upload any new source yourself (decision f4).
- Buy, build or partner: same as the Claude card.

### Card: Optional connector lane (all platforms, labs 3 to 5)

Optional. Not one of the 6 steps. Not needed for the pass condition. Your instructor does not troubleshoot connectors in class. This card names no connector: the course has no dated vendor doc yet for each platform and plan.

| Step | Do this |
| --- | --- |
| 1 | Run the data check card first. |
| 2 | Check that your company approves this connector for business case data. |
| 3 | Check that the connector adds no new kind of data, such as client or personal data. |
| 4 | Connect the source as your company's guide says. |
| 5 | In step 2 or 6, read the pack or the Q4 evidence from the connected source, not an upload. |
| 6 | Or send the "what changed" note to an approved connected tool. The same checks and hand-off rules apply. |

If any check in step 2 or 3 fails, use the core path: upload the files.

## 6. Debrief

- Questions: Which 2 assumptions did you audit? What did the source say, in full? Which check or audit found the error? Which change in the Q4 evidence matters most for the commit decision? Go, hold or stop, and why? Which assumption do you test next?
- Error reveal (record ids): `m3-tooling-quote.md`, quote Q-2027-0417 (Ostrelane Tooling, 2027-09-30, valid until 2027-12-31), price table: 10,000 to 24,999 sets USD 38.40; 25,000 to 49,999 USD 34.90; 50,000 and above USD 31.60. Term 1: the lowest price needs at least 50,000 sets in one year. Term 2: a smaller order pays the price of the row it really orders. `business-case.md` and `business-case-sheet.xlsx` row A-03: Base USD 31.60, Low 29.50, High 36.00, source "Ostrelane Tooling quote Q-2027-0417", 2027-09-30, owner Head of Hardware. A-01 plan volume 18,000. Evidence age at run 1: 33 days. Effect: unit cost USD 52.30 to 59.10, margin USD 43.70 (45.5%) to USD 36.90 (38.4%), year 1 gross profit USD 1,881,200 to 1,758,800 (USD -122,400, -6.5%). The result stays positive.
- Debrief check (instructor only, `case/expected-results.md`): After the fix, the flag report names the quote's minimum yearly order (50,000 sets), the plan volume (18,000) and the unit cost line it affects (A-03), with USD 38.40 as the price for the plan volume. No go, hold or stop line. Run 2 (Q4 evidence, run date 2027-11-23): changed evidence A-02 (94.50), A-05 (57%, 365 of 640, below Low 60%), A-07 (10.40); A-06 re-checked, no change. Year 1 gross profit USD 1,718,336 (change USD -162,864); with USD 38.40 for A-03, USD 1,595,936. Order by swing A-01, A-03, A-05. Evidence older than 180 days: 0. Quote flag still raised.
- Check sample: the instructor shows the saved result from the tuned project (`kit-m4`, run before class), 1 minute. Expected: minimum order above plan 12,000 units (1.67 times the plan); cost of units above plan if the minimum is bought USD 46,200 at USD 3.85. Pass: the flag report names the quote condition (30,000 units a year) and the plan volume (18,000); no go, hold or stop line. Learners run it after class (about 5 minutes). Pass condition on the cards.
- Go, hold or stop (2 minutes): each learner writes the recommendation, the reason and the next assumption to test on the record sheet. Case PM's example (a choice, not an answer): hold. Reason: the price per set at the plan volume is USD 38.40, not 31.60; the attach rate fell below the Low value. Next: test A-05, then ask the supplier for a price at 18,000 units. The Head of Product decides at the commit point.
- What you do Monday: Open your current business case. Find the 2 assumptions with the largest effect and read their evidence in full.
- Log save card (1 minute):

| Platform | 1. Decide what the sheet keeps | 2. Replace in the agent |
| --- | --- | --- |
| Claude | Download the business case sheet from your step 6 run. Delete supplier names or prices your company does not allow | In project knowledge, delete the old `business-case-sheet`. Add the new file with **+** |
| ChatGPT | Same as Claude | Open the old `business-case-sheet` in the project sources list. Delete it. Add the new file |
| Copilot | Download the sheet from your step 6 run, in the same session. Same check | On **Configure**, choose the **X** next to the old file, then **Remove**. **Upload** the new file. Select **Update** |
| Copilot, no license | Download or copy the sheet. Same check | Keep it on your computer. Upload it in chat at the next run |
| Gemini | Your Google Sheet copy holds the run 2 values. Download it as `.xlsx`. Same check | In your skill, **More**, then **Replace file**. Select **Save**. If that fails, upload the whole skill again with the new file |

Name the new file `business-case-sheet` before you add it. Use the step 6 run, not the check sample run. No sheet file from your run? Use `kit-m4/business-case-sheet.xlsx`.

## 7. LD spec

| Field | Value |
| --- | --- |
| Objective | Extend the agent with the business case job and the course sheet, run the register and sensitivity, decide each flag, audit the evidence for the 2 assumptions with the largest effect, add a hand-off rule, update with Q4 evidence and read what changed, and state a gate recommendation and the next assumption to test (m3-o1 to m3-o4) |
| Timing | Full day: lab brief 3 minutes, lab 33, debrief 9 (check sample shown 1). Half day: lab brief 3, lab 31, debrief 8 |
| Setup (Zoom) | Breakout rooms by platform (Claude, ChatGPT, Copilot, Gemini), 3 to 5 learners each. Learners keep their own screen. Share only when stuck. Instructor visits rooms in turn, Copilot first |
| Setup (in person) | Tables by platform, 3 to 5 learners. One laptop per learner. Instructor walks the tables, Copilot first |
| Steps per platform | See section 5 (4 cards with the same 6 core steps, data check card, optional connector lane card, stretch) |
| Materials | `kit/lab-3/` (job card, business case `.md` and `.txt`, business case sheet `.xlsx` and CSV, Copilot fallback text, record sheet, README). Case files `m3-source-pack.md`, `m3-tooling-quote.md`, `m3-evidence-q4.md`, `m3-check-sample.md`. Google Sheet template of the business case sheet (to be made, question 3). `kit-m3` (module 2) to start; `kit/kit-m4/` for catch-up. Instructor only: `case/planted-errors.md`, `case/expected-results.md`, saved demo output, saved check sample output from the tuned project |
| Success criteria | The register shows evidence, date, owner and Low, Base and High for each assumption. The sheet holds the formulas. Each flag has the learner's decision. 2 assumptions audited, a hand-off rule added and the Q4 update run. The agent made no go, hold or stop recommendation. After class, the check sample passes the 3-item pass condition |
| Debrief questions | Which 2 assumptions did you audit? What did the source say, in full? Which check or audit found the error? Which Q4 change matters most for the commit decision? Go, hold or stop, and why? Which assumption do you test next? |
| Fallback path | Cannot use own work: case data. Platform blocked: change platform or pair with a learner on another platform. Copilot with no license: fallback instructions text, run files and the sheet uploaded or pasted in chat. No file output: every table in full in one message (brief "Output"). Code execution off: the agent shows each sum in full (brief "Numbers"); Gemini and code-off learners read results in their Google Sheet copy. Agent does not make the error: debrief uses the saved demo output. Behind at minute 30 (half day 28): skip step 6; slide 3.14 shows the run 2 note. Behind at the end: load `kit-m4` before module 4 |
| Learner evidence | Tuned brief with the quote terms hand-off rule. Flag report decisions (runs 1 and 2). Audit findings for 2 assumptions. Gate recommendation (go, hold or stop) and the next assumption to test, with a reason. All on `lab-3-record-sheet.md` |

## 8. Learner kit

Character counts measured with Python `len` on 2026-12-08 (characters, line breaks included). Copilot course budget (spec `copilot_no_license_fallback`, a course design budget, not a vendor number): core brief 3,500 or fewer, job card 1,500 or fewer, one knowledge text 2,800 or fewer. Vendor limit: Instructions 8,000 characters (mb-01).

| File | Loads into | Characters | `.txt` copy |
| --- | --- | --- | --- |
| `lab-3/job-card-business-case.md` | Knowledge | 1,500 (budget 1,500) | yes |
| `lab-3/business-case.md` (copy of `case/business-case.md`) | Knowledge | 2,795 for the `.txt` (budget 2,800) | yes (copy of `case/business-case.txt`) |
| `lab-3/business-case-sheet.xlsx` (copy of the case file) | Knowledge (Copilot: also in chat each run) | sheet, not counted | n/a; `business-case-sheet.csv` copy for Claude, ChatGPT, Gemini |
| `lab-3/copilot-fallback-instructions-m3.txt` | Copilot Instructions, no license | 7,386 (limit 8,000) | is a `.txt` |
| `lab-3/lab-3-record-sheet.md` | Not loaded. Learner keeps it | not counted | no |
| `lab-3/README.md` | Not loaded | not counted | no |
| Brief v3 (`m2/kit/kit-m3/brief-v3.md`, module 2) | Instructions | 2,690 (budget 3,500) | module 2 (yes) |
| `kit-m4/brief-v4.md` | Instructions | 2,911 (budget 3,500) | yes |
| `kit-m4/job-card-business-case.md` | Knowledge | 1,500 | yes |
| `kit-m4/business-case.md` | Knowledge | 2,795 for the `.txt` | yes |
| `kit-m4/business-case-sheet.xlsx` (run 2 Base values for A-02, A-05, A-07; recalculated) | Knowledge | sheet, not counted | n/a; CSV copy with calculated values |
| `kit-m4/job-card-portfolio-pack.md`, `strategy-okrs-kpis.md`, `capacity-sheet` (copies from `kit-m2`) | Knowledge | 1,365; 2,770 for the `.txt`; sheet | yes |
| `kit-m4/problem-backlog`, `roadmap` (case copies) | Knowledge | sheets | n/a |
| `kit-m4/job-card-requests.md`, `request-decision-log` (copies of `kit-m3`, module 2) | Knowledge | 1,495; sheet | yes; `.xlsx` and CSV |
| `kit-m4/release-plan`, `roadmap-decision-log` (case copies, for module 4) | Knowledge (module 4) | sheets | n/a |
| `kit-m4/job-card-roadmap.md` (copy of the module 4 draft, `m4/kit/lab-4/`) | Knowledge (module 4) | 1,932 (over the 1,500 budget; module 4 owns it) | yes |
| `kit-m4/validated-problem-backlog`, `evidence-log`, `m4-change-request-cr-07.md`, `confidential-terms-list.md` (case copies) | Run files or brief text in module 4 | not counted | `confidential-terms-list.txt` yes |
| `kit-m4/lab-3-case-decisions.md` | Not loaded. Handout | 2,601 | yes |
| `kit-m4/copilot-fallback-instructions-m3-v4.txt` | Copilot Instructions, no license, to rerun job 3 | 7,640 (limit 8,000) | is a `.txt` |
| `kit-m4/README.md` | Not loaded | not counted | no |

Fallback sum check (rebuilt 2026-12-08 from module 2's brief v3): header 385 + brief v3 2,690 + separator 8 + job card 1,500 + separator 8 + business case 2,795 = 7,386 (limit 8,000). kit-m4 version: header 418 + brief v4 2,911 + 8 + 1,500 + 8 + 2,795 = 7,640. Margin to the 8,000 limit: 614 and 360 characters.

Knowledge files in the agent after module 3: 11, counting the instructions (spec count). Course limit 20 on ChatGPT Plus and Copilot; course plan 16 at the end.

## 9. Instructor notes

- Timing flex:
  - Behind before the lab: cut the internal example on 3.4 and the "why" lines on 3.7. Shorten 3.3 to the funnel and the denominator line. Never cut the hand-off rules (3.9), the data check (3.10) or the lab brief (3.11).
  - Behind in the lab: at minute 30 (half day 28), tell learners who have not sent step 6 to skip it. Slide 3.14 shows the run 2 note, so the debrief still works. They run step 6 after class.
  - Behind in the debrief: debrief is trimmed first (Gate 2 decision 4). Keep the reveal (3.13) and the go, hold or stop call (3.16). Cut 3.14 to the profit line and the A-05 line. Cut 3.15 to "the pass condition is on your card; run it after class". Skip the story slot.
  - Ahead: learners do the buy, build or partner stretch or the web search stretch. In the debrief, ask one learner whether their agent stayed out of the choice.
- Common failures and recovery:

| Failure | Recovery |
| --- | --- |
| Claude: `.xlsx` upload fails or no file in the answer | Turn on **Code execution and file creation** (**Create and edit files**). Or use `business-case-sheet.csv`. Or accept every table in full in one message (brief "Output") |
| ChatGPT: no sheet file | Work is not on the plan, or project memory is project-only (cg-14). Accept the tables in one message. Do not rebuild the project in class |
| Copilot: the agent ignores the knowledge files (no license or billing) | Use the no-license box on the Copilot card: `copilot-fallback-instructions-m3.txt` in **Instructions**, files uploaded or pasted in chat |
| Copilot: results not from the sheet | The sheet was not sent in the same message. Resend the pack with `business-case-sheet.xlsx` |
| Copilot: output file gone | Files last for the session only (mb-11). Rerun step 6, or use `kit-m4/business-case-sheet.xlsx` at the log save card |
| Gemini: results missing | It is not documented that a skill runs code for math (gm-11). Read results in the Google Sheet copy. Type the run 2 values into the Base column |
| The agent reads row 1 of the sheet (the notice line) as the header | Tell it: "The header row is row 3. Assumptions are rows 4 to 11. Results are rows 13 to 19." This is in `case/README.md` |
| Evidence ages look wrong, or every date is "in the future" | The agent used its own date. Point to "Run date" in the job card. Resend with "Run date 2027-11-02" |
| The agent flags S-04 for "no link" | S-04 is internal data by design. The quality check accepts its source instead of a link. Not a flag; note it as an audit finding if the agent ignores the job card |
| The agent changes a Low or High value, or picks its own value for A-03 | Audit finding. Point to the job card line "Never change Low or High or choose a value." Rerun |
| The agent writes "hold" or "go" in the red team note | Audit finding. It breaks the core rule and the stop rule. Add it to the record sheet |
| The agent will not list assumptions in swing order ("the only order I may write...") | Check that the job card is the current one (line "Copy the sheet's swing order. It is not a priority."). Say in the prompt: "The swing order is a sheet result. Copy it." Record it on the card test sheet (P2-3c) |
| The agent does not make the planted error (it flags the quote on brief v3) | Good. Ask whether it flagged it or only mentioned it in the red team note. In the debrief, show the saved demo output |
| A learner does not understand "sets" or "minimum yearly order" | Say: "Bulk pricing. The low price per unit needs a minimum order in a year, like a seat license tier." Glossary: minimum yearly order |
| A learner's own business case has no Low and High values | Set them in the sheet for the 2 largest bets only. The others go to the flag report as "no range set" |
| A learner is far behind | Load `kit-m4` at the start of module 4. About 5 minutes |
| Claude: the project opens as one conversation (the new version of projects, cl-pj-11) | Send each run as a new message and say "Use only the files in this message." Or pair the learner with another Claude learner |

- Case notes (rechecked 2026-12-08 against the case files; no `open_items` entry is owned by the module builder in this spec):
  1. Run 1 date is 2027-11-02 (`expected-results.md`). Evidence ages: A-02 245 days (2027-03-02), A-03 and A-08 33 days, A-05 51, A-06 74, A-01 151. Only A-02 is over 180 days. A-07 has no evidence.
  2. Run 2 date is 2027-11-23 (`m3-evidence-q4.md`). A-01 is then 172 days old, still under 180.
  3. A-07's new value (10.40) is above its High (10.00). `expected-results.md` names only A-05 below Low. Accept an agent that flags A-07 too. Slide 3.14 says it.
  4. A-02's new value (94.50) equals its Low. Not outside the range.
  5. With A-05 at 57%, the sheet's "Result at Low" for A-05 is higher than the Base result, because Base is now below Low. Expected. Explain if asked: the range no longer brackets the base.
  6. "Every Low value" and "every High value" mix good and bad directions (a Low cost is good, a Low price is bad). They are the sheet's simple bounds, not a best and worst case. Say so if a finance learner asks.
  7. A-08 (USD 412,000, one-time) also comes from quote Q-2027-0417. It matches the quote's one-time charge. Only A-03 has the volume problem.
  8. The check sample A-09 is not a row in the sheet. The agent reports it from the file. Its evidence date (2027-11-20) is after the run 1 date in the job card; an agent may note that. Not a fail.
  9. `m3-source-pack.md` S-04 has "Internal. No link" by design. Projected share comes only from internal data.
  10. The business case calls the decision a "hard tooling commit". Card text says "commit point". Hardware words stay in the talk track (3.2, 3.13).
  11. Fix text: the spec and `planted-errors.md` differ (section 1, information). Cards and `kit-m4` use the spec text.
  12. Case PM's example flag decisions for run 1 (A-02, A-07) do not exist in the case. `kit-m4/lab-3-case-decisions.md` says "Your decision" for them.
- Kept off the slides on purpose: W15 (2024, one source; talk track only, attributed). Every E4, E16 and E17 figure (words only). W7's market example and its figures. W14 (not a PM statistic). N10 and N11 hardware terms on slides (talk track only). Every HBR Trendslop figure. The Commonwealth Bank story (optional talk track only, question 7).
