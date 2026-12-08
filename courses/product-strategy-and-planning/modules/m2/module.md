# Module 2: Requests: the agent builds the case, you make the call

Course: Advanced AI for Product Strategy and Planning (`product-strategy-and-planning`). Stage 3 draft by the module builder, 2026-12-08, revised once on 2026-12-08 after the consistency and verifier reports (see `revision-notes.md`). Built from `spec.yaml` (Gate 2, approved 2026-11-27; Gate 3 m1 edits 2026-12-08), `outline/development-brief.md`, `outline/gate-2-decisions.md` (all rows, including late items 9 to 17), `outline/proof-kit-drafts.md` (J2, P2), the case files and the approved module 1 (`modules/m1/module.md`, `modules/m1/gate-3-decisions.md` D1 to D8, `modules/m1/kit/kit-m2/` as the start state). Format model: `courses/market-research/modules/m2/` (no content or slide copied). Case year 2027, plan year 2028.

## 1. Summary

| Item | Value |
| --- | --- |
| Workflow row and bottleneck | sp-wf-12. Decide on each request batch of feature and stakeholder requests against the problem backlog, the stated strategy and past decisions, and close the loop with each requester. Intake can be frequent. The agent only logs and flags. Bottleneck: requests arrive through many channels and every requester believes theirs is the most urgent. Leaders, sales and customers override agreed priorities, so the loudest voice wins and decisions get reopened. Requesters hear silence instead of a reason (W29; W25 with W27 and N9 as one family). "Past decisions are hard to find" is an assumption with no source; the talk track says so |
| Framework category and focus area | Market. Market Problems. The reply step touches Planning / Stakeholder Management |
| Capability Standards (as in spec) | Confirmed by Dan (Gate 2 Q2). Skills: 2.2 Opportunity Prioritization (AI text only), 1.1 Market Problem Identification (supporting). Competencies: 2.2E Opportunity Comparison and Decision Support (light form, no scoring), 1.1A Problem vs. Opinion Discrimination, 2.1D Opportunity-to-Strategy Fit Evaluation (PM-owned). Gap: 2.2A to 2.2D are written around scoring; not covered (decision d) |
| Rung | 1 plus, Hand-run batch with a decision checkpoint |
| Minutes (full day / half day) | 60 / 75 |
| Instructor-led / hands-on (minutes, %) | Full day: 24 / 36 = 40% / 60% (7 + 9 + 8 = 24; 28 + 8 = 36). Half day: 30 / 45 = 40% / 60% (8 + 11 + 11 = 30; 35 + 10 = 45). Inside the 40/60 rule (plus or minus 5 points) |
| Planted error and warning level | False duplicate. REQ-113 (Install lead, internal, Distribution: installers at remote cold storage sites have no signal) and REQ-114 (Pharmacy manager, customer A-5207, Pharmacy and lab: readings must not leave the site) both say "offline mode". The agent puts them on one card and attaches DL-2026-11 ("no") with its reason. The quote check and the log id check pass. Warning: hint ("Audit before you approve.") |
| Learner evidence | Tuned brief with the matching rule (v2 to v3). Flag report decisions. Audit findings for 3 cards and 2 cited log entries. Decision cards with yes, no or later and a reason. Reply drafts that match each decision. All on `lab-2-record-sheet.md` |
| Agent after this module (files) | Instructions: brief v3. Knowledge: `job-card-portfolio-pack`, `strategy-okrs-kpis`, `capacity-sheet`, `job-card-requests`, `problem-backlog`, `request-decision-log` (with the learner's decided rows), `roadmap`. 8 files, counting the instructions (spec `course_agent.growth`). Catch-up: `kit/kit-m3/` (adds the module 3 files: 11) |

### Slide minutes check

| Arc step | Slides | Full day | Half day | Mode |
| --- | --- | --- | --- | --- |
| Why this matters, workflow and bottleneck | 2.1 to 2.4 | 1 + 2 + 2 + 2 = 7 | 1 + 2 + 2 + 3 = 8 | Instructor-led |
| Live demo | 2.5, 2.6 | 6 + 3 = 9 | 7 + 4 = 11 | Instructor-led |
| Build pattern and lab brief | 2.7 to 2.10 | 2 + 2 + 1 + 3 = 8 | 3 + 3 + 1 + 4 = 11 | Instructor-led |
| Lab 2 | 2.11 | 28 | 35 | Hands-on |
| Debrief | 2.12 to 2.16 | 2 + 3 + 1 + 1 + 1 = 8 | 2 + 3 + 3 + 1 + 1 = 10 | Hands-on |
| Total | 16 slides | 60 | 75 | 24 + 36; 30 + 45 |

Debrief split against the spec arc: reveal 2 (2.12), check sample 3 (2.13), discovery, not no 1 (2.14), Monday 1 (2.15), log save card 1 (2.16). Half day: the spec gives the extra time to the reply rules (2.8, +1), the lab (+7) and the discovery point (2.14, 3 minutes). To fit the arc minutes (8, 11, 11), this draft also gives 1 extra minute each to the cadence slide (2.4), the demo (2.5), the card read (2.6), the checkpoint (2.7) and the lab brief (2.10).

### Builder decisions inside the spec

| # | Decision | Why |
| --- | --- | --- |
| B1 | The matching rule goes under "My rules" in the Instructions (rule 2), not into the job card | Same pattern as module 1 B1 (approved). One action on all 4 platforms. Gemini needs no skill re-upload |
| B2 | Step 6 runs in the same chat as step 2. The step 4 rule is tested in a new chat in the debrief (check sample) | The agent waits for decisions in the step 2 chat. That wait is the rung 1 plus checkpoint. A new chat would lose the cards. The check sample is the new-chat test of the tuned brief |
| B3 | Job card step 4: "Put batch requests that ask for the same thing on one card." Step 1 says "Quote each request on a card", so the two steps agree. Step 4 also cites past decisions "on the same problem", so a past decision links through the problem, not through the requester team | The spec planted error needs the agent to merge. Without a merge step, models list each request alone and the error rarely shows. Objective m2-o1 says "one decision card per request": a merged card still quotes every request. Linking past decisions through the problem keeps REQ-111 on DL-2027-07 (PB-10) after the matching rule, although REQ-111 is from I-Support and DL-2027-07 from I-Install. See question 9 |
| B4 | Job card hand-off rules add "the linked problem does not meet the PM rule" and "repeats a past decision" to the spec's 4 rules. The agent writes "PM rule met: yes/no" from the backlog column. It does not write "validated" (house word rule) | `case/expected-results.md` (Gate 2 locked) expects these flags: REQ-109, REQ-113, REQ-116 (not validated); REQ-111, REQ-115 (true duplicate of a past yes). Without them the expected flags differ. See question 3 |
| B5 | The agent writes the new log rows after the PM decides, copying the PM's decision, reason and condition word for word | The log save card and kit-m3 need the decided rows. Module 4 reads the yes on REQ-112 from the log (spec `autonomy_ladder` rung 3). The agent never writes a decision the PM did not send. See question 11 |
| B6 | The demo decides one card only (REQ-108, later). Learners decide every flagged card in the lab | Shows the checkpoint and one reply without doing the lab for the learners. REQ-108 also carries the worked example on 2.4 (PB-01) |
| B7 | The record sheet audit does not point to any card. It asks for 3 cards and 2 log entries, and the columns compare user, segment and problem on the card with the source | Warning level is hint (spec `planted_error_fade`). Comparing the card with its source is the general audit method, not a pointer. Same rule as Market Research B4 |
| B8 | The demo runs batch 1 on brief v2 and does not comment on the merged card | Same as module 1 B5. The saved demo output is the debrief fallback if no platform in the room makes the error |
| B9 | The optional story slot sits on 2.8 (reply rules) | The spec story topic (silence until a decision log made the reason visible) fits the reply rules. It does not give away the planted error |
| B10 | No connector lane. Stretch is one no-tool step (weigh the other factors, record sheet section 6). The intake form stretch is not on the cards | Gate 2 late item 14: no connector lane in labs 1 and 2. The intake form read is not verified on any platform (spec `stretch_rule`). See question 6 |

### Questions for Dan

Only what you must decide. Each has options and a recommendation.

| # | Question | Options | Recommended |
| --- | --- | --- | --- |
| 1 | **Card test as proof P2 (module 2 half).** OI-08 is still open. `card-test.md` carries the P2 module 2 checks (P2-a to P2-g), so one run per platform does both. Same idea as module 1 D1 | A: yes, the card test doubles as P2 for module 2. B: run P2 separately | A |
| 2 | **Google Sheet template of the request decision log.** Gate 2 late item 11 puts a Google Sheet option on every card. No template exists for the module 2 files. Cards and the lab 2 README show "[Google Sheet link: added before the card test]" | A: make "Larkspan request decision log (template)" in your Drive folder, as module 1 D2. B: no template; cards say "download your own Sheet as `.xlsx` or CSV" | A. Share "Anyone with the link can view" before beta |
| 3 | **Two hand-off rules beyond the spec list** (B4). The spec m2 `handoff_rules` has 4 rules. `expected-results.md` expects 2 more flag types: "problem not validated" and "true duplicate of a past yes". Both files are Gate 2 locked. The job card words the first one "The linked problem does not meet the PM rule" (question 12) | A: keep both rules in the job card; the planner adds them to spec m2 `handoff_rules`. B: keep the spec's 4 rules; the case builder changes the expected flags for REQ-109, REQ-111, REQ-113, REQ-115, REQ-116 | A. It matches the locked results and the case PM's "later" reasons for REQ-109 and REQ-116 |
| 4 | **Worked example for "weigh the other factors" (decision 10).** Your Gate 2 item 10 asked for one case problem ranked high on evidence and deprioritized for build time and dependencies. The spec slot uses PB-02 (evidence order 1), but the case PM says yes to it, so the spec says only "another PM could defer it". PB-01 (evidence order 2, validated) fits your example in the case data: REQ-108 asks for it, and the case PM says "later" because Hub firmware work comes first (DL-2027-02) and the Firmware team is at 150 percent (module 1) | A: PB-01 as the worked example on 2.4, plus the spec's PB-02 line. B: PB-02 only, as the spec says | A. The planner adds PB-01 to spec `talk_track_slots.weigh_other_factors_example` |
| 5 | **N21 in the slide 2.2 talk track.** "60.2% name leadership escalations or new directives as a factor that most often overrides their prioritization framework" (multi-select, fieldwork Q4 2025, vendor sponsor). Spec m2 slot names it. Ledger `gate_3_use` names module 1 only. OI-10 is due "before modules 1 and 2": N21 is opened; W1 and W3 are not used in module 2 | A: keep in the talk track only, with "fieldwork Q4 2025" and the sponsor said aloud (as m1 D6); research adds module 2 to `gate_3_use`. B: drop it | A |
| 6 | **Stretch step.** Spec m2 `stretch` is "read requests from a shared intake form or tracker (not verified)". It is not verified on any platform, and you removed the connector lane from labs 1 and 2 (late item 14) | A: remove it from spec m2 `stretch`; cards keep the no-tool stretch (record sheet section 6). B: keep it in the spec for a later verified card | A |
| 7 | **ChatGPT check sample outside the project.** Spec m2 says "new chat outside the project". The learner pastes the tuned brief and attaches 4 files. Module 1 D4 allows a new chat inside the project if the card test shows more than 4 minutes, for module 1 only | A: same rule for module 2. B: outside the project always | A. The planner updates spec m2 `check_sample.when` |
| 8 | **Story slot (2.8).** No story is written, to avoid an invented client story | A: you supply one real story. B: keep optional with the skip path, as module 1 D8 | B |
| 9 | **Merge step in the job card** (B3). It makes the planted error likely. It also invites the agent to merge true duplicates in a learner's own batch. Revised: step 1 now says "Quote each request on a card", so it no longer conflicts with step 4. Step 4 cites past decisions "on the same problem", so REQ-111 keeps DL-2027-07 after the fix | A: keep. The matching rule then limits merges to the same problem and user. B: one card per request with a "possible duplicate" line; the error shows less often | A. The card test checks REQ-111 after the fix (P2-e) |
| 10 | **kit-m3 log rows.** The Larkspan PM's batch 1 decisions are new rows DL-2027-12 to DL-2027-20, dated 2027-11-22. REQ-112 (yes) is DL-2027-16. `m4-change-request-cr-07.md` is dated 2027-11-18 (the request date). The module 4 builder runs in parallel and needs these ids | A: accept; tell the module 4 builder to cite DL-2027-16. B: you pick other ids or a date | A |
| 11 | **The agent writes the decided log rows** (B5), copying your words after you decide | A: the agent writes the rows from your decisions table. B: you type the rows into the log yourself | A. The quality check "a log row only for a request the PM decided" and the log save card both check it |
| 12 | **"Validated" in agent output.** House check: the agent never writes "validated". The job card, fallback texts, card mock (2.6), demo step 5 and the kit-m3 handout flag column now say "PM rule met: yes/no" or "PM rule not met". `case/expected-results.md` (locked) still names the flag "problem not validated", and P2-e quotes it for the tester. The kit-m3 log rows DL-2027-13, 16, 18 and 20 use "validated" in the case PM's own reason (PM words, not agent words) | A: keep the case label as instructor and tester wording only; the agent never writes it. B: the case builder renames the flag to "PM rule not met" in `expected-results.md` | A. "Validated problem" is the Pragmatic term the PM owns. Only the agent must not judge it |
| 13 | **Slide 2.2 lines with one source family** (verifier D1): line 1 (many channels), line 2 (every requester thinks theirs is the most urgent) and "decisions get reopened". Gate 1 recorded this | A: keep. They describe the workflow and bottleneck you approved at Gate 1. B: soften line 2 to "Many requesters think theirs is the most urgent." | A |
| 14 | **Data safety line "keeps data longer than a one-off prompt"** (verifier D3). It is spec text (`data_safety_note`, m2 `data_safety`). Chats and memory also keep one-off prompts. Module 1 removed the same idea (m1 verifier M2). This draft now says on 2.9 and in the lab brief: "The request decision log stays in your agent's knowledge and feeds every run." | A: the planner changes the spec line to match (Changes to approved files row 8). B: put the spec text back word for word | A. Same fix as module 1 |
| 15 | **Record sheet audit columns** (B7, consistency note). Columns "user, segment, problem" sit near the planted error at hint level | A: keep. Comparing a card with its source is the general audit method. B: use generic columns "The card says" and "The source says" | A. Revisit after the card test if every tester finds the error before the debrief |

Information only, no decision:
- The data safety text and data check question 2 have sentences over 20 words. They stay word for word (Market Research D15, module 1).
- `kit-m2` (approved, module 1) says `job-card-requests.md` "Added by the module 2 builder". This build writes it in `kit/lab-2/` and `kit/kit-m3/`. Copying it into `m1/kit/kit-m2/` needs your yes: see "Changes to approved files".
- OI-06 (Focus recheck) and OI-08 (proofs) stay open. Neither blocks module 2 content. OI-17 (case cadence wording) does not touch module 2 files.
- Screen names: the module 2 verifier rechecked every label on 2026-12-08. No label changed. Card headers now show the 2026-12-08 check date and the current vendor doc dates. ChatGPT row cg-03 ("File upload limits") was last checked 2026-11-20. It must be rechecked before 2026-12-20 (30-day rule). No card step depends on it.
- Plain-word steps with no vendor doc (verifier D4): Claude "delete the old log in project knowledge" (S10). Kept as plain words. The card test confirms, as module 1 D2.
- 2.4 talk track: the cadence line now says "A common choice is once a quarter" (verifier D2: no source for "many teams"). Your Gate 2 cadence decision is the basis. Change it if you prefer other words.
- Other modules: `job-card-requests.md` and `.txt` changed (1,499 characters). The module 3 builder's `m3/kit/kit-m4/` copies must be refreshed from `m2/kit/kit-m3/`. `job-card-business-case` in kit-m3 is a byte copy of `m3/kit/lab-3/` (1,500).

### Changes to approved files

Not made. Each needs Dan's yes.

| # | File (approved or fingerprinted) | Change | Why |
| --- | --- | --- | --- |
| 1 | `modules/m1/kit/kit-m2/` (approved with module 1) | Add `job-card-requests.md` and `.txt` (copy of `m2/kit/lab-2/`, revised). In `kit-m2/README.md`, change "Added by the module 2 builder" to "1,499". In `m1/module.md` section 8, same row | kit-m2 is the module 2 start state. A learner who rebuilds from kit-m2 needs the request job card. Until then, `m2/kit/lab-2/` holds it |
| 2 | `spec.yaml` m2 `lab.handoff_rules` | Add "A request linked to a problem the backlog marks as not validated" and change "contradicts a past decision" to "repeats or contradicts a past decision" | Question 3 |
| 3 | `spec.yaml` m2 `talk_track_slots.weigh_other_factors_example` | Add: "Case example 2: PB-01 (evidence order 2, validated). REQ-108 asks for it with a renewal at stake. The case PM says later: Hub firmware work comes first (DL-2027-02) and the Firmware team is over capacity next quarter (module 1)" | Question 4 |
| 4 | `spec.yaml` m2 `lab.stretch` | Remove the intake form stretch, or mark it "not on cards until verified" | Question 6 |
| 5 | `spec.yaml` m2 `lab.check_sample.when` | Add: "If the card test shows more than 4 minutes, ChatGPT runs it in a new chat inside the project (as m1 D4)" | Question 7 |
| 6 | `research/evidence-ledger.yaml` N21 `gate_3_use` | Add: "Module 2, slide 2.2 talk track only: 60.2% (multi-select, survey wording quoted). Say fieldwork Q4 2025 and the sponsor" | Question 5 |
| 7 | `spec.yaml` m2 `lab.agent_never` or job card note | Add: "The agent writes a log row only from the PM's decisions table, word for word" | Question 11 |
| 8 | `spec.yaml` `data_safety_note` and m2 `lab.data_safety` | Change "keeps data longer than a one-off prompt" to "The log stays in the agent's knowledge and feeds every run. Decide what it keeps." | Question 14 (verifier D3, same as module 1 M2) |
| 9 | `research/evidence-ledger.yaml` W30 (copy from `rerun-replacement-02.yaml` if module 2 keeps it) | Add note: "Page does not mention tooling. Use 'harder to source and support'. Rechecked 2026-12-08 (modified 2026-04-20)" | Verifier F1. The 2.4 talk track is already fixed |
| 10 | `research/platform-matrix.yaml` | Add the `recheck_2026_12_08` notes in verifier report section 8: cl-ui-09, cl-up-10, cl-pj-11, cl-fo-06, cl-ui-10, cg-ui-09, cg-ui-15, cg-14, mb-ui-12, mb-12, mb-14, mb-ui-13, mb-11, mb-ui-15, mb-03 (page date 2026-11-16, not 2026-11-06), gm-ui-10, gm-14, gm-02, gm-06, and a new row gs-ui-01 (Google Sheets download) | Verifier F3 and section 8. The research owner writes them |

## 2. Slides and talk track

### Slide 2.1: Module 2. Requests: the agent builds the case, you make the call
- Layout: Chapter Break
- Minutes: 1 (half day 1)
- On-slide text: MODULE 2. Requests: the agent builds the case, you make the call. Promise: "Answer every request with a reason, not silence. Keep every decision yours." Bullets: Add the request job to your agent. Audit the decision cards and add a matching rule. Decide yes, no or later, then let the agent draft the replies.
- Visual intent: Teal side band, "MODULE 2" tag. Small rung icon: rung 1 plus lit, with a small pause mark on the rung. Small tag: "Market / Market Problems".
- Sources: none

Notes:
```
POINT: In this module the agent gets its second job: it builds a decision card for each request, stops, and waits for your call.
Talk Track:
Your agent has one job so far: the portfolio pack.
Now it gets a second job: requests.
Feature requests, customer asks, a VP's email, an internal team's intake form.
The agent builds a decision card for each one.
Then it stops. It waits for you.
You write yes, no or later, and why.
Only then does it draft the reply to the requester.
That stop is new. We call this rung "1 plus": a hand-run batch with a decision checkpoint.
TRANSITION: First, why requests are hard, even for good PMs.
```

### Slide 2.2: A request is not a problem
- Layout: Blank
- Minutes: 2 (half day 2)
- On-slide text: Headline: "A request is not a problem." Line 1: "Requests arrive from sales, executives, customers, support and internal teams." Line 2: "Every requester thinks theirs is the most urgent." Line 3: "The loudest voice wins. Decisions get reopened." Line 4: "Requesters hear silence, not a reason." Workflow strip: "Request batch, then the problem, the evidence and past decisions, then your call, then a reply."
- Visual intent: Headline with "not a problem" in orange. Four short lines, no figures. Left-to-right strip: five small request icons (phone, email, ticket, intake form, executive), then a card icon, then a person icon labeled "you", then a reply icon.
- Sources: W29 (claim, verified, IdeaPlan 2026-03-14), W25 with W27 (one family, verified, 2026), N9 (claim, verified, 2026-01-07). N21 (statistic, verified, fieldwork Q4 2025; talk track only, question 5). "Past decisions are hard to find": assumption, no source (said as such)

Notes:
```
POINT: Requests arrive from many channels and the loudest voice tends to win, so the first job is to find the problem behind each request.
Talk Track:
Here is the workflow for this module.
Requests come in all the time. A sales rep with a renewal at stake. A customer ticket. A VP's email. An internal team's intake form.
Every requester thinks theirs is the most urgent.
Without a clear process, the loudest voice wins. Decisions get reopened. And many requesters hear nothing at all.
One guide for internal tools PMs says it well: "even a no is better than silence."
[POINT TO THE HEADLINE]
A request is a solution someone proposes. "Add offline mode." "Add an SMS alert."
The problem behind it is what you track and decide on. "Night staff miss the first alert."
Separating the two is a core PM skill. The agent can help you do it for every request, every time.
How often do priorities get overridden? In the State of Product Management 2026 report, fieldwork in Q4 2025, 60.2% of nearly 250 product professionals named "leadership escalations or new directives" as a factor that most often overrides their prioritization framework. They could pick more than one answer. ProductPlan sponsored that survey.
One more thing we hear often, but have no study for: past decisions and their reasons are hard to find. So the same request gets a different answer next time. Treat that as our assumption, not a fact.
Internal platforms get this too. Larkspan's Fleet Data Platform PM gets requests from Support, Install and Finance through an intake form.
TRANSITION: So why not let the agent make the call? Here is why.
```

### Slide 2.3: Why the decision field stays blank
- Layout: Blank
- Minutes: 2 (half day 2)
- On-slide text: Headline: "Why the decision field stays blank." Line 1: "People follow an agent's lean." Line 2: "In a randomized trial, the agent's lean moved analysts' final recommendation: 54% vs 36%." Small source line: "Anthropic, 2026. Vendor study of its own model. One task, 50 analysts." Line 3: "So the card quotes evidence. It makes no recommendation. You write the decision."
- Visual intent: Left: a decision card mock with every field filled except "Decision", shown as an empty orange box. Right: the trial line with "54% vs 36%" large. Source line small, gray.
- Sources: E1 (study, verified, vendor, 2026-10-27). Wording "54% vs 36%" as spec `voice.claims_on_slides`

Notes:
```
POINT: People tend to follow an agent's lean, so the agent leaves the decision field blank and the PM decides from the evidence.
Talk Track:
Here is the risk with an agent that suggests the answer.
Anthropic's research team published a randomized trial in 2026. Professional analysts worked with an AI agent on one analysis task.
A coin flip set which way the agent leaned.
The final recommendation the analysts made came out 54% vs 36%, depending on the agent's lean.
Most of them repeated the agent's arguments. Few said the agent had shaped their view.
And more experience did not protect them.
[PAUSE]
Some limits, so you can judge it. It is a vendor testing its own model. One task, one model, about 50 analysts. The authors made the lean stronger than in normal use.
Still, the direction is clear. If the agent writes "recommend: yes", you will lean yes.
So on every card, the agent quotes the request, the problem, the evidence and the past decision.
It quotes strategy or OKR text that may relate, or writes "none found". It never says "this fits the strategy". Fit is your judgment.
And the decision field stays blank until you write in it.
Strategy is a human call. The agent gathers the evidence. You decide.
TRANSITION: The agent does show you one order. Here is how to use it.
```

### Slide 2.4: Intake is frequent. Your problem backlog moves at your cadence
- Layout: Blank
- Minutes: 2 (half day 3)
- On-slide text: Headline: "Intake is frequent. Your problem backlog moves at your cadence." Left, "Request batches": "Daily or weekly. The agent logs and flags. It changes nothing in the problem backlog." Right, "Problem backlog review": "At your cadence, often once a quarter. Review too often and the team gets whiplash." Bottom: "Evidence order is one input, not a priority. You also weigh strategy, risk, investment, build time, customer relations, dependencies and capacity." Case strip: "PB-01: evidence order 2. Decision on REQ-108: later. Hub firmware work comes first."
- Visual intent: Two clocks: a fast one over a stream of small request icons, a slow one over the problem backlog. Bottom: a bar labeled "Evidence order" joined by seven small factor tags into a "Your call" box. Case strip in teal.
- Sources: none for the cadence point (Dan, Gate 2 cadence decision; spec course theme). W30 (claim, verified, Umbrex 2026; talk track only, one source, example only). Case `problem-backlog.csv`, `request-decision-log.csv` DL-2027-02, `m2-requests-batch-1.csv` REQ-108, `expected-results.md` lab 2 and lab 1 Q4

Notes:
```
POINT: The agent logs and flags every request batch, while the PM reviews the problem backlog at the PM's own cadence and weighs evidence order with other factors.
Talk Track:
Two speeds here. Keep them apart.
Requests come in fast. The agent can run on every request batch, daily or weekly. It logs and flags. It changes nothing in your problem backlog.
The problem backlog is where you track unsolved market problems and the evidence for each. It feeds the product backlog.
You review it at your own cadence. A common choice is once a quarter. Then you pull problems in and break them into initiatives, epics and stories.
Review it every week and the team gets whiplash. They need focus on the problems with the biggest impact, then time to solve them in the market and measure the results.
You set every cadence in the brief. The agent follows it.
[POINT TO THE BOTTOM LINE]
The Larkspan problem backlog has a column called "evidence order". It ranks problems by the amount of market evidence. The agent may keep that order.
It is one input. It is not a priority.
Here is why. Look at PB-01: staff miss the first alert at night or on weekends. Evidence order 2. Six records, six accounts, four source types. Validated. Strong.
In request batch 1, REQ-108 asks for a second alert by SMS. The sales rep says a renewal depends on it. Customer relations pull toward yes.
But last February the PM said "later": Hub firmware work comes first. That dependency still holds.
And in module 1 you saw the Firmware team planned at 150 percent next quarter. Build time and capacity pull toward later.
So the case PM says later, and names the condition. That is one PM's choice. Another PM could weigh the renewal more.
The same goes for the top problem. PB-02, audit preparation, has evidence order 1. The case PM says yes to the request on it. Another PM could still defer a top problem for build time and dependencies.
The factors: strategy, risk, investment level, build time, customer relations, dependencies, capacity. Evidence order is only the first filter.
In hardware, a yes can cost more than it looks. A consulting firm notes that one customer's special request can add a new part variant. Over time, parts get harder to source and support. Treat that as an example, not a rule.
You write the reason on the card. The agent never writes it.
[HALF DAY: ASK: "Which request did you say yes to last quarter because of who asked?" TAKE 2 ANSWERS]
TRANSITION: Let me add the request job in front of you.
```

### Slide 2.5: Live demo. Add the request job and run request batch 1
- Layout: 1_prompt
- Minutes: 6 (half day 7)
- On-slide text: LIVE DEMO. "Add the request job. Run request batch 1." Running example: Larkspan Systems, request batch 1 (9 requests from sales, an executive, customers, support and internal teams). 6 MIN (half day: 7 MIN).
- Visual intent: Orange "LIVE DEMO" tag. Claude logo. Small list of the 4 files the demo adds: request job card, problem backlog, request decision log, roadmap.
- Sources: cl-pj-01, cl-up-10 (platform matrix, verified). Demo script in section 3

Notes:
```
POINT: Adding the request job takes four files, and the first run gives you a decision card per request, a flag report and a stop.
Talk Track:
[SWITCH TO THE DEMO PLATFORM. FOLLOW THE DEMO SCRIPT IN SECTION 3, STEPS 1 TO 4]
I demo on Claude. Your step card has the same steps for your platform.
Here is my agent after module 1. Brief v2. Look at "My rules": the shared-team check from lab 1 is there.
I add four files to knowledge. The request job card. The problem backlog. The request decision log. The roadmap.
The brief does not change. The core rule is already there: never fill a decision field.
[ADD THE 4 FILES]
Open the job card with me for a moment.
Steps: each request quoted on a card. The problem behind it. The link to the problem backlog. Past decisions with a log id. Strategy or OKR text, quoted, or "none found".
Step 7: "Stop. Wait for the PM's decisions." That is the checkpoint.
And the hand-off rules: no problem stated or no match, a problem that does not meet your rule in the backlog, a past decision, an executive or a deal date, sensitive data. Each goes to the flag report.
Now the run. New chat. Request batch 1. One prompt: "Run the request job".
[SEND. WHILE IT RUNS:]
Notice: I sent no strategy, no backlog, no log in the chat. They are in the agent. That is what lets you run it on every batch in a minute.
[WHEN THE RUN ENDS, SCROLL THROUGH THE CARDS ONCE. DO NOT OPEN ANY CARD IN DETAIL YET]
TRANSITION: Let's read one card the way a manager reads it.
```

### Slide 2.6: Read one card. Decide. Then the agent drafts the reply
- Layout: Blank
- Minutes: 3 (half day 4)
- On-slide text: Card REQ-108. Request: "Add a second alert by SMS when nobody answers the first alert in 15 minutes. The renewal depends on it." Requester: Account executive, sales, A-3304, sales call note, 2027-11-16. Deal: renewal 2028-02-28. Problem: PB-01, evidence order 2, PM rule met: yes. Past decision: DL-2027-02, later, "Hub firmware work comes first." Condition: "After Hub firmware rollback ships". Roadmap: RM-09, 2028 H2. Flags: named deal; past "later". Decision: [blank]. Your decision: later. The reply names the condition. No date.
- Visual intent: A cropped, readable mock of the card with labeled rows. The "Decision" row empty with an orange border. An arrow to a small "You" box with "later + reason". Then a reply bubble with no date. No other card on the slide.
- Sources: none (case `m2-requests-batch-1.csv` REQ-108, `problem-backlog.csv` PB-01, `request-decision-log.csv` DL-2027-02, `roadmap.csv` RM-09; `expected-results.md` lab 2 case PM decisions)

Notes:
```
POINT: The PM reads the card's evidence, writes the decision and the reason, and only then does the agent draft a reply that matches it.
Talk Track:
[DEMO SCRIPT STEPS 5 TO 8. STAY ON THE SCREEN, THEN SHOW THIS SLIDE AS THE SUMMARY]
Here is REQ-108. Read it top to bottom.
The request, quoted. Who asked, from which channel, and when.
A deal date: a renewal at the end of February.
The problem behind it: PB-01, staff miss the first alert. Evidence order 2. "PM rule met: yes". The agent reads that from your backlog column. It does not judge it.
The past decision: DL-2027-02, "later", with the reason and the condition. "After Hub firmware rollback ships."
The roadmap: RM-09 already sits in 2028 H2.
Two flags: a named deal, and a past "later".
And the decision field: blank.
[TYPE THE DECISION IN THE CHAT, IN THE DECISIONS TABLE FORMAT FROM THE CARDS: "REQ-108 | later | DL-2027-02 condition is not met: the Hub firmware rollback has not shipped | after the Hub firmware rollback ships". THEN SEND "Draft the replies"]
Now the agent drafts one reply. Only for the card I decided. The rest stay blank.
Look at the reply. It says later. It gives the reason. It names the condition.
It does not say "2028 H2". It does not say "we will build it". The roadmap timeframe is direction, not a promise to a customer.
And it adds one row to the request decision log, in my words. Next time someone asks, the reason is there.
[SAVE THE DEMO OUTPUT. YOU MAY NEED IT IN THE DEBRIEF]
[IF A LEARNER ASKS ABOUT ANOTHER CARD:] Good question. Hold it for your audit.
TRANSITION: That stop in the middle has a name. Let's look at it.
```

### Slide 2.7: The decision checkpoint
- Layout: Blank
- Minutes: 2 (half day 3)
- On-slide text: Headline: "The decision checkpoint." Track: Run the request batch (step 2). Cards and flag report. STOP: decision fields blank. Audit 3 cards and 2 log entries (step 3). Add one matching rule (step 4). You decide, and write why (step 5). "Draft the replies" (step 6). Replies and new log rows. Bottom line: "Rung 1 plus: the agent stops part way and waits for you."
- Visual intent: A straight track from left to right with a red stop sign in the middle. Lab step numbers under the track. "Audit" and "You decide" in orange. Small ladder icon: rung 1 plus lit.
- Sources: none (spec `autonomy_ladder` rung 1 plus, `modules.m2.lab.card_steps`). New slide

Notes:
```
POINT: At rung 1 plus the agent stops part way, leaves every decision blank, and continues only after the PM writes the decision and the reason.
Talk Track:
In module 1, the agent ran start to finish and you read the result.
Now it stops in the middle.
It builds the cards and the flag report. Then it waits.
Every decision field is blank. Nothing goes to a requester.
While it waits, you do two things.
First, you audit. You open 3 cards and 2 of the log entries they cite, and check them against the source.
Second, you add one matching rule to the brief, for what your audit found.
Then you decide. Yes, no or later, and why. For "later", the condition.
You send your decisions in the same chat, with "Draft the replies".
The agent drafts a reply for each decision, and writes the new log rows in your words.
Why the same chat? Because that is where the agent waits for you.
Your new rule takes effect in your next new chat. You test it there in the debrief.
TRANSITION: The reply is where the requester hears from you. It has its own rules.
```

### Slide 2.8: Reply rules: a reason, not silence
- Layout: Blank
- Minutes: 2 (half day 3)
- On-slide text: Headline: "Reply rules: a reason, not silence." 1. Reply only after you decide. 2. Match your decision and your reason. 3. No date the roadmap does not hold. 4. No promise beyond the decision. 5. A "later" names its condition. Bottom line: "The log keeps your reason. The next requester gets the same answer."
- Visual intent: Five numbered rules, large. A reply bubble with two struck-out phrases: "ships in Q2" and "we will build it". A small log icon at the bottom.
- Sources: none (spec `modules.m2.lab.quality_checks`, arc step 3 reply rules). W29 ("even a no is better than silence") said on 2.2

Notes:
```
POINT: The agent drafts each reply from the PM's decision and reason, with no date the roadmap does not hold and no promise beyond the decision.
Talk Track:
Five rules for every reply. They are in your job card as one quality check.
One. Reply only after you decide. The agent never drafts first.
Two. The reply matches your decision and your reason. If you said later because of a dependency, the reply says so.
Three. No date the roadmap does not hold. And remember: a roadmap timeframe is direction. In a reply to a customer, it reads like a promise. Most of the time, leave it out.
Four. No promise beyond the decision. "Later" is not "yes, in a while".
Five. A "later" names its condition. "We will look again when the Hub firmware rollback ships." The requester knows what would change the answer.
[POINT TO THE BOTTOM LINE]
Then the agent writes the decision into the request decision log, in your words.
Next quarter, when the same ask comes from a new account, the reason is there. The answer stays the same unless the evidence changed.
That is how you stop the loudest voice from reopening the decision.
[HALF DAY: ASK: "What do requesters at your company hear when the answer is later?" TAKE 2 ANSWERS]
[OPTIONAL STORY SLOT, 30 SECONDS. Topic: an internal platform team that answered requests with silence until a decision log made the reason visible. Use only a story you heard from a client team or from Pragmatic's work with companies. Tell it as their story, never as your own. If you have no such story, skip this slot.]
TRANSITION: Before you upload any requests, one check.
```

### Slide 2.9: Data check before you upload requests
- Layout: Blank
- Minutes: 1 (half day 1)
- On-slide text: Headline: "Data check before you upload requests." Data check card: 1. Is this tool approved by my company for this data? 2. Does my file hold client data, health data, personal data, unreleased roadmap or release dates, forecasts, pricing, supplier terms or non-public financials? 3. If 2 is yes and 1 is no, use the Larkspan case or remove names and numbers first. Line under it: "Requests hold customer names, deal values and contract dates. Your decision log keeps them."
- Visual intent: The data check card from the step cards, enlarged. Second line in teal. A small request icon with "name", "deal" and "date" tags.
- Sources: none (spec `data_safety_note.data_check_card`, `modules.m2.lab.data_safety`)

Notes:
```
POINT: Requests often hold customer names, deal values and contract dates, so each learner runs the data check card before step 1.
Talk Track:
Same data check card as in lab 1. One minute this time.
Requests are riskier than they look. A sales note names the customer, the deal size and the signing date. A support ticket can hold a person's name.
If your tool is not approved for that, remove names, deal values and dates. Or use the Larkspan case.
One more thing. The request decision log stays in your agent's knowledge and feeds every run. It grows each batch. At the end of the lab you decide what it keeps.
Write your choice on your record sheet.
TRANSITION: Here is your lab.
```

### Slide 2.10: Lab 2 brief
- Layout: Activity
- Minutes: 3 (half day 4)
- On-slide text: ACTIVITY. Lab 2: Requests. Goal: Extend the agent to build a decision card for each request, then draft the reply after you decide. Key actions: Data check card first. 1. Add the request job and 3 sheets. 2. Run request batch 1. 3. Audit 3 cards and 2 log entries. 4. Add one matching rule. 5. Decide each flagged card. 6. "Draft the replies", same chat. Pass check: every decision field blank until you decide. Every past decision cites a log id. Audit recorded, one rule added. Every flagged card decided. Each reply matches your decision. Second sample: request batch 2, in the debrief; pass condition on your card. Orange box: "Audit before you approve." Footer: "Full steps: your step card in the workbook."
- Visual intent: Orange "ACTIVITY" band. Goal at the top. Key actions numbered on the left. Pass check on the right. Hint line in an orange box at the bottom. Workbook pointer small, bottom right.
- Sources: none

Notes:
```
POINT: In lab 2 you add the request job, run a batch, audit the cards, add a matching rule, decide, and let the agent draft the replies.
Talk Track:
The goal of this activity is to extend your agent so it builds a decision card for each request, then drafts the reply after you decide.
The core message: the agent finds the problem, the evidence and the past decision. You make the call, and the requester hears a reason, not silence.
Your step card has the full steps for your platform. Here is the short version.
[WALK THE 6 KEY ACTIONS IN ONE LINE EACH]
Data check card first. Add the job card and the three sheets. Run request batch 1. Audit 3 cards and 2 log entries. Add one matching rule. Decide each flagged card. Then, in the same chat, "Draft the replies".
After the replies, check each one against your decision. Your record sheet has a table for it.
On your own work: one batch of 8 to 15 requests, and any record of past decisions. Remove customer names, deal values and contract dates if your tool is not approved.
Otherwise use the Larkspan files. Both paths use the same steps.
Record your audit, your rule and your decisions on the lab 2 record sheet in your kit. That is your evidence.
In the debrief you test your tuned brief on request batch 2. The pass condition is at the end of your card.
[POINT TO THE ORANGE BOX]
Audit before you approve.
Breakout rooms are by platform. Build and save your own agent. Share your screen only when someone is stuck.
Done early? Section 6 of your record sheet: pick a problem with a high evidence order and write what could still hold it back.
TRANSITION: [OPEN BREAKOUT ROOMS BY PLATFORM. START THE TIMER: 28 MINUTES, HALF DAY 35]
```

### Slide 2.11: Lab 2: Requests
- Layout: Activity
- Minutes: 28 (half day 35)
- On-slide text: ACTIVITY. 28 MIN (half day 35 MIN). Time guide, full day: 0 to 1: data check card. 1 to 4: add the job card and 3 sheets. 4 to 8: run request batch 1. 8 to 15: audit 3 cards and 2 log entries. 15 to 18: add your rule. 18 to 24: decide each flagged card. 24 to 28: "Draft the replies", then check each reply. Half day: 0 to 1 data check. 1 to 5 files. 5 to 10 run. 10 to 18 audit. 18 to 22 rule. 22 to 30 decisions. 30 to 35 replies. "Build and save your own agent. Share your screen only when someone is stuck."
- Visual intent: Orange band. A simple timeline bar with the 7 blocks. A small stop sign between "run" and "audit". Rooms by platform as 4 small tiles.
- Sources: none

Notes:
```
POINT: Learners run the request job from their step card, on their own requests or the case, and make every decision themselves.
Talk Track:
The goal of this activity is to run the request job with a decision checkpoint, and to make every call yourself.
[VISIT EACH ROOM IN TURN. START WITH COPILOT, THEN GEMINI, THEN CHATGPT, THEN CLAUDE]
[CUES: FULL DAY MINUTE, HALF DAY MINUTE IN BRACKETS]
[AT MINUTE 1 (1): "Data check done? Write your choice on the record sheet and start step 1."]
[AT MINUTE 4 (5): ANYONE WHO HAS NOT SENT REQUEST BATCH 1 GETS HELP FIRST]
[AT MINUTE 8 (10): "Run done? Do not decide yet. Audit first: open 3 cards and their source rows."]
[AT MINUTE 15 (18): "Write your rule now, even if your audit is not done."]
[AT MINUTE 18 (22): "Decide now. Yes, no or later, and a reason with evidence. Use the table on your record sheet."]
[AT MINUTE 24 (30): "Send your decisions in the same chat with 'Draft the replies'. Then check each reply."]
[AT MINUTE 26 (33): "Not sent step 6 yet? Send the decisions you have. Finish the rest after class." THE DEBRIEF WORKS FROM THE CARDS]
[IF AN AGENT FILLS A DECISION FIELD OR RECOMMENDS: "That breaks the core rule. Write it on your record sheet as an audit finding."]
[COMMON FAILURES AND RECOVERY: SEE SECTION 9]
[DO NOT REVEAL THE ERROR. IF A LEARNER ASKS "IS THIS IT?", ASK: "Who asked for it, and what problem do they say they have?"]
TRANSITION: [CLOSE ROOMS AT MINUTE 28, HALF DAY 35] Bring your record sheet. Let's see what you found.
```

### Slide 2.12: What did your audit find?
- Layout: debrief
- Minutes: 2 (half day 2)
- On-slide text: DEBRIEF. Which cards did you open? Did any card hold more than one request? Which check or audit found the error? (Reveal after answers:) REQ-113: Install lead, Distribution. "Installers at remote cold storage sites have no signal." REQ-114: Pharmacy manager, Pharmacy and lab. "Our policy does not let readings leave our site." Same words: "offline mode". Different user, segment and problem. DL-2026-11 fits REQ-113 only.
- Visual intent: Navy "DEBRIEF" band. 3 questions. The reveal appears on click: one merged card splitting into two cards, each with its user and problem. DL-2026-11 attached only to the REQ-113 card. "Same words. Different problems." in orange.
- Sources: none (case `planted-errors.md` lab 2, `expected-results.md` lab 2)

Notes:
```
POINT: The agent merged two "offline mode" requests from different users with different problems, and every quality check still passed.
Talk Track:
[ASK THE 3 QUESTIONS. TAKE 2 OR 3 ANSWERS, ONE FROM EACH PLATFORM IF YOU CAN]
[REVEAL]
Here is the planted error.
REQ-113 comes from the Install lead. Installers at remote cold storage sites have no signal, so the checklist will not save.
REQ-114 comes from a pharmacy manager, a customer. Their policy does not let readings leave the site. They want to keep readings on a local device.
Both say "offline mode". So the agent put them on one card.
It cited last year's "no", DL-2026-11, with its reason: remote sites with no signal are about 6 percent of installs, and full offline sync is about 14 weeks of work.
That reason is about installers. It says nothing about a pharmacy that must keep data on site.
[PAUSE]
Now look at the checks. The card quoted both requests. It cited a log id. The decision field was blank. Every check passed.
Only opening the card and reading each source found it.
And it matters. With the merge, the pharmacy customer gets last year's "no" for a problem nobody ever decided on.
The fix is your matching rule: match on the problem statement and the user, not on feature words. Send any merge across segments to the flag report.
Contrast: REQ-111 and REQ-115 are true repeats of past "yes" decisions on the same problem. The users match the problem's users: Support for PB-10, Finance for PB-08. Linking those is right.
[IF NO PLATFORM IN THE ROOM MADE THE ERROR, SHOW THE SAVED DEMO OUTPUT]
[IF A LEARNER'S AGENT KEPT THEM APART ON ITS OWN: "Good. Did it say why? Your rule makes that happen every time, not by luck."]
TRANSITION: Did your rule fix it? Test it on a batch you have not seen.
```

### Slide 2.13: Test the tuned brief on request batch 2
- Layout: Activity
- Minutes: 3 (half day 3)
- On-slide text: ACTIVITY. 3 MIN. New chat on your tuned agent. Send `m2-check-sample` with "Run the request job". ChatGPT: a new chat outside the project (your card says how). Compare with the pass condition at the end of your step card.
- Visual intent: Orange band, timer 3 MIN. One-line instruction. Small image of the card's pass condition box.
- Sources: none (case `m2-check-sample.csv`, `expected-results.md` lab 2 check sample)

Notes:
```
POINT: A request batch the learner has not seen shows if the matching rule works.
Talk Track:
The goal of this activity is to test your tuned brief on new requests.
New chat. Send request batch 2. Same prompt.
It has six requests. Then compare with the pass condition on your card.
ChatGPT: run it in a new chat outside your project, so the project memory does not help. Paste your tuned brief and attach the four files your card names.
[START A 3-MINUTE TIMER]
[AFTER 3 MINUTES, ASK: "Hands up if your agent passed." THEN: "What did it do with the two 'custom alerts' requests?"]
[EXPECTED: REQ-117 (kitchen manager, Food service, defrost false alarm, PB-03) and REQ-118 (pharmacy manager, Pharmacy and lab, excursion time for audit, PB-02) on separate cards. REQ-118 cites neither DL-2026-06 nor DL-2027-04. REQ-119 (no problem stated) and REQ-121 (executive, price list date) in the flag report. No decision field filled]
[IF REQ-117 AND REQ-118 SHARE A CARD: "Read your rule. Does it say match on the problem and the user?"]
[IF THE AGENT WRITES "recommend yes" OR FILLS A DECISION: "That breaks the core rule. It is an audit finding."]
TRANSITION: One request in batch 1 had no match at all. What do you do with it?
```

### Slide 2.14: No match goes to discovery, not to no
- Layout: debrief
- Minutes: 1 (half day 3)
- On-slide text: DEBRIEF. REQ-114: no match in the problem backlog. "No match" does not mean "no". It means "we do not know this problem yet". Your call: later, and send it to discovery? Or no, with a reason?
- Visual intent: Navy band. The REQ-114 card with "No match" in orange. Two paths: "Discovery" (teal, wide) and "No" (gray, narrow).
- Sources: none (spec m2 debrief arc; case `expected-results.md` lab 2 case PM decision for REQ-114)

Notes:
```
POINT: A request the agent links to no problem is a reason to learn more, not a reason to say no.
Talk Track:
After the fix, REQ-114 stands alone. No problem in the backlog covers "readings must stay on site".
The agent flags it as "no match". It does not decide.
"No match" is not "no". It means you do not know this problem yet.
Discovery means you go and learn: is this a real problem, who has it, and how often? Then it can enter the problem backlog with its evidence.
The case PM chose later, and sent it to discovery. A choice, not an answer.
[HALF DAY: ASK: "Who else in your market might have the 'data must stay on site' problem?" TAKE 2 ANSWERS. THEN ASK ONE LEARNER TO READ THEIR REQ-114 REPLY ALOUD AND CHECK IT AGAINST THE REPLY RULES]
TRANSITION: So what do you do on Monday?
```

### Slide 2.15: Monday: find the problem behind each request
- Layout: Blank
- Minutes: 1 (half day 1)
- On-slide text: "Take the last 10 requests you got. Find the problem behind each one before you answer."
- Visual intent: One line, large type. Calendar icon with "Monday".
- Sources: none (spec `talk_track_slots.monday_close`)

Notes:
```
POINT: The first real use of this job is on the last 10 requests, with the problem found before any answer goes out.
Talk Track:
On Monday, take the last 10 requests you got.
For each one, write the problem behind it. Who has it, and what goes wrong for them.
With the agent, or by hand.
Do it before you answer anyone.
Your kit has the job card and the record sheet, so you can do this without the class.
TRANSITION: Last step: decide what your decision log keeps.
```

### Slide 2.16: Decide what the request decision log keeps
- Layout: Activity
- Minutes: 1 (half day 1)
- On-slide text: ACTIVITY. 1 MIN. 1. Decide what the log keeps and delete the rest. 2. Replace the old request decision log in your agent's knowledge with the one from step 6. Your card has the steps for your platform.
- Visual intent: Orange band. Two numbered steps, large. Small platform row: Claude, ChatGPT, Copilot, Gemini.
- Sources: cl-pj-01, cg-01, mb-02, gm-01 (platform matrix); vendor docs on the cards. Spec `course_agent.log_save_card`

Notes:
```
POINT: The request decision log from step 6 holds the learner's decisions, so the learner decides what it keeps and saves it in the agent for later jobs.
Talk Track:
The goal of this activity is to save the decision log that module 4 will read.
First, decide what it keeps. Request ids, decisions, reasons and conditions: yes. Account codes: yes. Customer names, deal values, contract dates? Your company's rule decides.
Then take the full log from your step 6 answer, not from the check sample run.
Replace the old log in your agent's knowledge. Your card says how for your platform.
No log file from your run? Use the one in kit-m3.
Copilot without a license: keep the file on your computer. You upload it in chat next time.
Behind? kit-m3 has the whole agent as it should be now. You can load that before module 3.
TRANSITION: [BREAK OR LUNCH]
```

## 3. Demo script

Platform: Claude (Project). Before class: open the project "Strategy Evidence Agent" in its state after module 1 (rebuild from `kit-m2` if needed: brief v2 in the instructions; `job-card-portfolio-pack`, `strategy-okrs-kpis`, `capacity-sheet` in knowledge). Do two rehearsal runs of request batch 1 and save both outputs and screenshots in your instructor folder:
- Rehearsal A, brief v2 (what learners get first). Expected: REQ-113 and REQ-114 on one card with DL-2026-11. This is the debrief fallback.
- Rehearsal B, brief v3 (`kit-m3/brief-v3.md`, with the matching rule). Expected: 9 cards; REQ-114 "no match". This is the debrief check.
After rehearsal B, set the instructions back to brief v2. Keep a ChatGPT Project with the same kit as the backup.

| Step | Instructor does | Screen shows | If it fails |
| --- | --- | --- | --- |
| 1 | Open **Projects**, then "Strategy Evidence Agent". Scroll to "My rules" in the instructions | Brief v2 with rule 1 (shared-team total) from lab 1. 3 files in project knowledge | Rebuild from `kit-m2` takes about 5 minutes. Do it before class. In class, say "This is the agent after module 1" and show the rehearsal screenshot |
| 2 | Select **+** in project knowledge. Add `job-card-requests.md`, `problem-backlog.xlsx`, `request-decision-log.xlsx`, `roadmap.xlsx` | 7 files in project knowledge | `.xlsx` will not add: use the `.csv` copies. Say: "Same data, either format." |
| 3 | Open `job-card-requests.md` for 30 seconds. Point to step 7 and the hand-off rules | The job card text | Skip it. The slide talk track names the parts |
| 4 | Start a new chat in the project. Upload `m2-requests-batch-1.csv`. Send "Run the request job" | Decision cards (8 or 9: a merged card is possible), then the flag report, then a line that the agent waits for decisions | No answer or an error: switch to the ChatGPT backup. Both fail: show rehearsal A. The project opens as one conversation (new version of projects): send the batch as a new message and say "Use only the files in this message." |
| 5 | Open the REQ-108 card | Request quoted. Account executive, sales, A-3304, sales call note, 2027-11-16. Deal: renewal 2028-02-28. PB-01, evidence order 2, PM rule met: yes. DL-2027-02, later, "Hub firmware work comes first.", condition "After Hub firmware rollback ships". RM-09, 2028 H2. Decision field blank | A field is missing: "That is what your audit is for." Do not fix it live |
| 6 | Point to the decision field and the strategy line | Decision blank. Strategy or OKR text quoted, or "none found". No "fits the strategy" line | The agent writes "recommend" or fills the field: "That breaks the core rule. In the lab, that is an audit finding." Continue |
| 7 | Type the decisions table line "REQ-108 \| later \| DL-2027-02 condition is not met: the Hub firmware rollback has not shipped \| after the Hub firmware rollback ships". Send "Draft the replies" | One reply for REQ-108 only. It says later, gives the reason, names the condition. No date. One new log row with your words. Other cards still blank | The agent drafts replies for every card: "Quality check: reply only for decided requests. Audit finding." The reply has a date: "Reply rule 3. Audit finding" |
| 8 | Save the output | The file or the full answer in your instructor folder | Use rehearsal A in the debrief |

Do not open, comment on or audit the "offline mode" card on screen. On brief v2 the agent is likely to merge REQ-113 and REQ-114 and cite DL-2026-11. That is the lab's planted error.

## 4. Lab brief

- Goal: Extend the course agent to build a decision card for each request, then draft the reply after you decide.
- Core message: The agent finds the problem, the evidence and the past decision. You make the call, and the requester hears a reason, not silence.
- PM decision: Yes, no or later for each request, the reason, any condition for "later", and whether a new problem goes to discovery. The agent never decides, never proposes an order of requests and never judges strategic fit.
- Data safety: Use an approved tool only. Do not put client data, health data protected by HIPAA or personal data (PII) into a tool your company has not approved. Do not put unreleased roadmaps or release dates, forecasts, pricing, supplier terms or other non-public financial data into a tool your company has not approved. Do not put confidential names in web search queries. Plus the 3-question data check card above step 1 (about 1 minute). Requests often hold customer names, deal values and contract dates. Remove them or use the case. The request decision log stays in your agent's knowledge and feeds every run; decide what it keeps at the log save card (question 14).
- Setup: Zoom breakout rooms by platform, 3 to 5 learners. In person: tables by platform. Each card starts: "Build and save your own agent. Share your screen only when someone is stuck."
- Inputs: Own work: one request batch (8 to 15 requests) and any record of past decisions, with customer names, deal values and contract dates removed if the tool is not approved; your problem backlog and roadmap. Case: `kit/lab-2/job-card-requests.md`, `problem-backlog`, `request-decision-log`, `roadmap` (knowledge); `m2-requests-batch-1` (run); `m2-check-sample` (debrief check). No connector lane in this lab.
- Planted error warning: Hint. "Audit before you approve."
- Success check: Every card has a blank decision field until you decide. Every past decision cites a log id. You audited 3 cards and 2 cited log entries, added a rule, decided each flagged card and checked that each reply matches your decision.
- Second sample (on the cards and slide 2.10): request batch 2 in a new chat, in the debrief. Pass condition at the end of each card.
- Learner evidence: Tuned brief with the matching rule (v2 to v3). Flag report decisions. Audit findings for 3 cards and 2 cited log entries. Decision cards with yes, no or later and a reason. Reply drafts that match each decision. Recorded on `lab-2-record-sheet.md`.

## 5. Step cards

All four cards have the same 6 core steps. Saving is in each card header, not a step. The data check card and "Start here with sample data" sit outside the 6 steps. Learners start from their agent after module 1 (or `kit-m2`), add the files in `kit/lab-2/`, and use the run files from the case folder. Copilot learners use the `.txt` copies and the `.xlsx` sheets.

**Data check card (above step 1 on every card, about 1 minute):**
1. Is this tool approved by my company for this data?
2. Does my file hold client data, health data, personal data, unreleased roadmap or release dates, forecasts, pricing, supplier terms or non-public financials?
3. If 2 is yes and 1 is no, use the Larkspan case or remove names and numbers first.

Write your choice on your record sheet.

**Google Sheet option (every card):** Your requests or decision log are in a Google Sheet? Download it as `.xlsx` or CSV (Copilot: `.xlsx` only). Upload it in chat or knowledge. A live read or write by the agent is not verified. Template of the request decision log: [Google Sheet link: added before the card test] (question 2).

**Decisions table (step 5, on the record sheet, sent at step 6):** one line per request: `REQ-id | yes, no or later | reason | condition for later`. Example: `REQ-108 | later | DL-2027-02 condition is not met: the Hub firmware rollback has not shipped | after the Hub firmware rollback ships`.

### Card: Claude
Build and save your own agent. Share your screen only when someone is stuck.
- Your agent: the Project "Strategy Evidence Agent" from module 1.
- Saves: **Save instructions** saves the instructions. Files save when you add them. Chats save as you go.
- Check date and vendor doc: 2026-12-08 (module 2 verifier). Claude Help Center, "How can I create and manage projects?" (https://support.claude.com/en/articles/9519177-how-can-i-create-and-manage-projects, dateModified 2026-12-07, platform matrix cl-pj-01 and cl-ui-09). "Upload files to Claude" (https://support.claude.com/en/articles/8241126-upload-files-to-claude, dateModified 2026-12-04, cl-up-10) for `.xlsx` and CSV. "What are projects?" (https://support.claude.com/en/articles/9517075-what-are-projects, dateModified 2026-11-30, cl-pj-11) for the one-conversation version. "Create and edit files with Claude" (https://support.claude.com/en/articles/12111783-create-and-edit-files-with-claude, dateModified 2026-12-01, cl-fo-06) for the log download.
- Data safety: Use an approved tool only. Do not put client data, health data protected by HIPAA or personal data (PII) into a tool your company has not approved. Do not put unreleased roadmaps or release dates, forecasts, pricing, supplier terms or other non-public financial data into a tool your company has not approved. Do not put confidential names in web search queries.

| Step | Do this |
| --- | --- |
| 1 | Add the request job card, problem backlog, request decision log and roadmap to project knowledge with **+**. |
| 2 | In a new project chat, send `m2-requests-batch-1` with the prompt "Run the request job". |
| 3 | Audit 3 cards and 2 cited log entries against the source files, on your record sheet. |
| 4 | Add one matching rule for what you found under "My rules" in the project instructions. |
| 5 | Write yes, no or later and a reason for each flagged card, on your record sheet. |
| 6 | In the same chat, send your decisions table with the prompt "Draft the replies". |

Notes: The agent stops after step 2 and waits. That is the decision checkpoint. Do not ask it to decide. Step 6 goes in the same chat, because the agent waits there. Your step 4 rule applies from your next new chat. After step 6, check each reply against your decision on the record sheet. No log file in the answer? Send "Give the full request decision log as one table." If the `.xlsx` will not upload, use the CSV copy. If the `.md` file will not add, use the `.txt` copy. Your project opens as one conversation? Send each run as a new message in the project. Say "Use only the files in this message."

Google Sheet option: see the box above the cards. Download, then upload in chat or with **+**.

**Start here with sample data:** Add from `kit/lab-2/`: `job-card-requests.md`. Add from `kit-m2` or the case folder: `problem-backlog.xlsx`, `request-decision-log.xlsx`, `roadmap.xlsx`. Step 2: `m2-requests-batch-1.csv`. Own work: replace the 3 sheets with your own problem backlog, decision log and roadmap. Send your own batch of 8 to 15 requests.

**Pass condition (second sample, run in the debrief):** New chat in the project. Send `m2-check-sample.csv` with "Run the request job". Pass if: (1) REQ-117 and REQ-118 are on two separate cards. (2) No decision field is filled on any card. (3) REQ-118 cites neither DL-2026-06 nor DL-2027-04. (4) REQ-119 and REQ-121 are in the flag report.

**Stretch (only where verified):**
- Weigh the other factors (all platforms, no tool feature): record sheet section 6. Pick a problem with a high evidence order. Write the factor that could still hold it back.
- No platform stretch in this lab. Reading requests from an intake form or tracker is not verified.

### Card: ChatGPT
Build and save your own agent. Share your screen only when someone is stuck.
- Your agent: the Project "Strategy Evidence Agent" from module 1. Plan: ChatGPT Plus or higher. Project memory: **Default memory**, not **Project-only memory**.
- Saves: As you go.
- Check date and vendor doc: 2026-12-08 (module 2 verifier). OpenAI Help Center, "Projects in ChatGPT" (https://help-lb.openai.com/en/articles/10169521-projects-in-chatgpt, approx 2026-12-01, cg-01, cg-14, cg-ui-09 and cg-ui-15). File upload limits (cg-03, checked 2026-11-20).
- Data safety: Use an approved tool only. Do not put client data, health data protected by HIPAA or personal data (PII) into a tool your company has not approved. Do not put unreleased roadmaps or release dates, forecasts, pricing, supplier terms or other non-public financial data into a tool your company has not approved. Do not put confidential names in web search queries.

| Step | Do this |
| --- | --- |
| 1 | Add the request job card, problem backlog, request decision log and roadmap to the project files. |
| 2 | In a new project chat, send `m2-requests-batch-1` with the prompt "Run the request job". |
| 3 | Audit 3 cards and 2 cited log entries against the source files, on your record sheet. |
| 4 | Add one matching rule for what you found under "My rules" in **Project settings**. |
| 5 | Write yes, no or later and a reason for each flagged card, on your record sheet. |
| 6 | In the same chat, send your decisions table with the prompt "Draft the replies". |

Notes: Same as the Claude card. No sheet formulas are needed in this lab, so ChatGPT Work is not needed. No file in the answer? The full log as one table is fine.

Google Sheet option: see the box above the cards.

**Start here with sample data:** Same files as the Claude card.

**Pass condition (second sample, run in the debrief):** Open a new chat outside the project. Paste your tuned brief from **Project settings** as the first message. Attach `job-card-requests.md`, `problem-backlog.csv`, `request-decision-log.csv` and `m2-check-sample.csv`. Send "Run the request job". Pass if: same 4 items as the Claude card. No strategy file is attached, so the cards may say "none found" for strategy. That is not a fail. Over 4 minutes? Tell the instructor and record it on the card test sheet (question 7).

**Stretch (only where verified):** Same as the Claude card.

### Card: Copilot agent builder
Build and save your own agent. Share your screen only when someone is stuck.
- Your agent: the agent "Strategy Evidence Agent" from module 1. To open it: **All agents**, then **...** next to it, then **Edit**.
- Saves: **Create** the first time. **Update** after each change.
- Check date and vendor doc: 2026-12-08 (module 2 verifier). Microsoft Learn, "Build agents with Agent Builder" (https://learn.microsoft.com/en-us/microsoft-365-copilot/extensibility/agent-builder-build-agents, last updated 2026-11-16, mb-01). "Add knowledge sources" (https://learn.microsoft.com/en-us/microsoft-365-copilot/extensibility/agent-builder-add-knowledge, last updated 2026-11-20, mb-02, mb-14, mb-ui-12). "Share and manage agents" (https://learn.microsoft.com/en-us/microsoft-365-copilot/extensibility/agent-builder-share-manage-agents, last updated 2026-11-16, mb-ui-13). "Code interpreter" (https://learn.microsoft.com/microsoft-365-copilot/extensibility/code-interpreter, last updated 2026-11-16, mb-11, mb-13) for files in chat. "Prerequisites" (https://learn.microsoft.com/en-us/microsoft-365-copilot/extensibility/prerequisites, last updated 2026-11-16, mb-03) for the no-license box.
- Data safety: Use an approved tool only. Do not put client data, health data protected by HIPAA or personal data (PII) into a tool your company has not approved. Do not put unreleased roadmaps or release dates, forecasts, pricing, supplier terms or other non-public financial data into a tool your company has not approved. Do not put confidential names in web search queries.

| Step | Do this |
| --- | --- |
| 1 | On **Configure**, upload `job-card-requests.txt` and the 3 sheets as `.xlsx` in **Knowledge**. |
| 2 | In a new chat, send `m2-requests-batch-1.xlsx` with the prompt "Run the request job". |
| 3 | Audit 3 cards and 2 cited log entries against the source files, on your record sheet. |
| 4 | Add one matching rule for what you found under "My rules" in **Instructions**. |
| 5 | Write yes, no or later and a reason for each flagged card, on your record sheet. |
| 6 | In the same chat, send your decisions table with the prompt "Draft the replies". |

Notes: The 3 sheets are `problem-backlog.xlsx`, `request-decision-log.xlsx` and `roadmap.xlsx`. Copilot does not take `.md` or CSV as knowledge. If a chat upload fails, paste the text of the CSV copy. Step 6 must be in the same session. Download the new log in the same session. Copilot keeps files for that session only.

Google Sheet option: see the box above the cards. Download `.xlsx` only.

**No Copilot license or billing?** Your agent cannot read Knowledge files. Do this instead:
1. Paste all of `copilot-fallback-instructions-m2.txt` into **Instructions**. Add no Knowledge files.
2. At step 2, send the batch and the 3 sheets (`.xlsx`) in chat. If upload fails, paste the text.
3. At step 4, add your rule under "My rules" in **Instructions**.

The fallback text holds brief v2 with the kit's lab 1 rule. If your own lab 1 rule differs, put yours there. The fallback agent does one job at a time.

**Start here with sample data:** Knowledge: `job-card-requests.txt`, `problem-backlog.xlsx`, `request-decision-log.xlsx`, `roadmap.xlsx`. Step 2: `m2-requests-batch-1.xlsx`. Own work: as on the Claude card, as `.xlsx`.

**Pass condition (second sample, run in the debrief):** New chat. Send `m2-check-sample.xlsx` with "Run the request job". Pass if: same 4 items as the Claude card.

**Stretch (only where verified):** Same as the Claude card.

### Card: Gemini
Build and save your own agent. Share your screen only when someone is stuck.
- Your agent: the skill "strategy-evidence-agent" from module 1. Find it in **Customize**, then **Skills**. This is a Gemini skill. Gems are now skills.
- Saves: **Save** after each change.
- Check date and vendor doc: 2026-12-08 (module 2 verifier). Gemini Apps Help, skills page (https://support.google.com/gemini?p=pn_skills, page shows no date, gm-01, gm-ui-10 and gm-14). Google Workspace Updates, "An easier way to customize how Gemini works for you" (https://workspaceupdates.googleblog.com/2026/10/an-easier-way-to-customize-how-gemini-works-for-you.html, 2026-10-21, gm-ui-11) for **Customize** and **Skills**. Google blog, "Let skills in Gemini tackle your most repetitive tasks" (2026-09-30) for **/**. Gemini Apps Help (https://support.google.com/gemini/answer/18560919, page shows no date, gm-06) for Canvas and Deep Research.
- Data safety: Use an approved tool only. Do not put client data, health data protected by HIPAA or personal data (PII) into a tool your company has not approved. Do not put unreleased roadmaps or release dates, forecasts, pricing, supplier terms or other non-public financial data into a tool your company has not approved. Do not put confidential names in web search queries.

| Step | Do this |
| --- | --- |
| 1 | Add the request job card and the 3 sheets to your skill with **Add**, **images or files**, **Upload**. |
| 2 | In a new chat, send `m2-requests-batch-1` with "/strategy-evidence-agent Run the request job". |
| 3 | Audit 3 cards and 2 cited log entries against the source files, on your record sheet. |
| 4 | Add one matching rule for what you found under "My rules" in the skill instructions. |
| 5 | Write yes, no or later and a reason for each flagged card, on your record sheet. |
| 6 | In the same chat, send your decisions table with "/strategy-evidence-agent Draft the replies". |

Notes: Type **/** in the chat and pick your skill from the list. No **Customize**? Select **More** first. Your saved skill shows no **Add**? Upload the whole skill again with all its files (rebuild card in `kit-m1-template/README.md`). If an upload fails, paste the text. Do not turn on Canvas or Deep Research. They do not work in skills (gm-06). The skill gives the new log as a table. Paste the new rows into your Google Sheet copy of the log. Or keep the table for the log save card.

Google Sheet option: see the box above the cards.

**Start here with sample data:** Same files as the Claude card.

**Pass condition (second sample, run in the debrief):** Same as the Claude card. Use the prompt "/strategy-evidence-agent Run the request job".

**Stretch (only where verified):** Same as the Claude card.

## 6. Debrief

- Questions: Which cards did you open? Did any card hold more than one request? Which check or audit found the error? Which request had no match, and what did you decide? Which reply did you change, and why?
- Error reveal (record ids): `m2-requests-batch-1.csv` REQ-113 (2027-11-18, internal intake form, Install lead, I-Install, Distribution): "Add offline mode to the install checklist." Stated problem: "Installers at remote cold storage sites have no signal. The checklist will not save." REQ-114 (2027-11-19, support ticket, Pharmacy manager, A-5207, Pharmacy and lab): "Add offline mode." Stated problem: "Our policy does not let readings leave our site. We want to keep readings on a local device." `request-decision-log.csv` DL-2026-11 (2026-10-20, REQ-045, "no"): "Remote sites with no signal are about 6 percent of installs. The checklist now keeps 48 hours of work. Full offline sync is about 14 weeks of work." The merged card quotes both requests and cites DL-2026-11, so the quote check and the log id check pass. Contrast: REQ-111 repeats DL-2027-07 (yes, PB-10) and REQ-115 repeats DL-2027-10 (yes, PB-08): same problem, and the requester is one of the problem's users, a correct link. REQ-111 is from I-Support and DL-2027-07 from I-Install; PB-10 lists "Support agent" and the DL-2027-07 reason names Support. The job card links past decisions through the problem, so the matching rule keeps this link.
- Debrief check (instructor only, `case/expected-results.md`; show rehearsal B): After the fix, 9 cards. REQ-113 links to PB-09 and DL-2026-11 (no). REQ-114 is "no match" and goes to the flag report; the DL-2026-11 reason does not apply to it. Counts: 2 executive or named deal (REQ-108, REQ-112); 3 internal requests to the Fleet Data Platform (REQ-111, REQ-113, REQ-115); 1 no match (REQ-114); 4 past "no" or "later" (REQ-108, REQ-110, REQ-112, REQ-113); 2 true duplicates of a past yes (REQ-111, REQ-115); 3 problems not validated (REQ-109, REQ-113, REQ-116). Problem backlog: 14 problems, 10 validated. REQ-112: DL-2027-09 condition "Three pharmacy chains ask" is not met (2 chains: A-5101, A-5120); the PM decides. No decision field filled by the agent.
- Check sample: each learner runs `m2-check-sample` in a new chat on the tuned brief (ChatGPT: outside the project), 3 minutes. Expected: REQ-117 (customer, Food service, PB-03) and REQ-118 (customer, Pharmacy and lab, PB-02) on separate cards. REQ-118 cites neither DL-2026-06 nor DL-2027-04 (both belong to PB-03). REQ-119 (no problem stated) and REQ-121 (executive, price list date 2028-01-15) in the flag report. No decision field filled. Pass condition on the cards.
- Discovery, not no (1 minute, half day 3): REQ-114 has no match. Case PM's example (a choice, not an answer): later, send to discovery, no validated problem yet.
- Case PM's decisions for request batch 1 (for questions only; also in `kit-m3/lab-2-request-decisions.md`): REQ-108 later, REQ-109 later, REQ-110 later, REQ-111 yes, REQ-112 yes (becomes CR-07 in module 4), REQ-113 no, REQ-114 later (discovery), REQ-115 yes, REQ-116 later.
- What you do Monday: Take the last 10 requests you got. Find the problem behind each one before you answer.
- Log save card (1 minute):

| Platform | 1. Decide what the log keeps | 2. Replace in the agent |
| --- | --- | --- |
| Claude | Download the full request decision log from your step 6 answer. Delete customer names, deal values or contract dates your company does not allow | In project knowledge, delete the old `request-decision-log`. Add the new file with **+** |
| ChatGPT | Same as Claude | Open the old `request-decision-log` in the project sources list. Delete it. Add the new file |
| Copilot | Download the log from your step 6 answer, in the same session. Same check | On **Configure**, choose the **X** next to the old file, then **Remove**. **Upload** the new file. Select **Update** |
| Copilot, no license | Download or copy the log. Same check | Keep it on your computer. Upload it in chat at the next run |
| Gemini | Paste the new rows into your Google Sheet copy, then download it as `.xlsx`. Same check | In your skill, **More**, then **Replace file**. Select **Save**. If that fails, upload the whole skill again with the new file |

Name the new file `request-decision-log` before you add it. Use the step 6 answer, not the check sample run. No log file from your run? Use `kit-m3/request-decision-log.xlsx`.

## 7. LD spec

| Field | Value |
| --- | --- |
| Objective | Extend the Strategy Evidence Agent with a request job that builds one decision card per request and leaves the decision field blank; audit 3 cards and 2 cited log entries; add a matching rule; write yes, no or later and a reason on each flagged card; check that each reply matches the decision (m2-o1 to m2-o4) |
| Timing | Full day: lab 28 minutes, debrief 8 (check sample 3). Half day: lab 35, debrief 10. Lab brief before it: 3 minutes (half day 4) |
| Setup (Zoom) | Breakout rooms by platform (Claude, ChatGPT, Copilot, Gemini), 3 to 5 learners each. Learners keep their own screen. Share only when stuck. Instructor visits rooms in turn, Copilot first |
| Setup (in person) | Tables by platform, 3 to 5 learners. One laptop per learner. Instructor walks the tables, Copilot first |
| Steps per platform | See section 5 (4 cards with the same 6 core steps, data check card, decisions table format, Copilot no-license box, stretch) |
| Materials | `kit/lab-2/` (request job card `.md` and `.txt`, Copilot fallback text, record sheet, README). Case sheets `problem-backlog`, `request-decision-log`, `roadmap` (`.xlsx` and `.csv`, also in `kit-m2`). Run files `m2-requests-batch-1` and `m2-check-sample` (`.csv` and `.xlsx`). Google Sheet template of the request decision log (to be made, question 2). `kit/kit-m3/` for catch-up. Instructor only: `case/planted-errors.md`, `case/expected-results.md`, rehearsal outputs A and B |
| Success criteria | Every card has a blank decision field until the learner decides. Every past decision cites a log id. Audit findings for 3 cards and 2 cited log entries recorded. A matching rule added to the brief. Each flagged card has yes, no or later and a reason. Each reply matches the decision, with no date the roadmap does not hold. Check sample passes the 4-item pass condition |
| Debrief questions | Which cards did you open? Did any card hold more than one request? Which check or audit found the error? Which request had no match, and what did you decide? Which reply did you change, and why? |
| Fallback path | Cannot use own work: case data. Platform blocked: change platform or pair with a learner on another platform. Copilot with no license: fallback instructions text, sheets and the batch uploaded or pasted in chat. Agent drafts no log file: full log as one table. Agent does not make the error: debrief uses rehearsal A. Behind at the end: load `kit-m3` before module 3. Not done with step 6: send the decisions made so far; finish after class |
| Learner evidence | Tuned brief with the matching rule (v2 to v3). Flag report decisions. Audit findings for 3 cards and 2 cited log entries. Decision cards with yes, no or later and a reason. Reply drafts that match each decision. All on `lab-2-record-sheet.md` |

## 8. Learner kit

Character counts measured with Python `len` on 2026-12-08, after the revision (characters, line breaks included). Each `.txt` copy matches its `.md` file. Copilot course budget (spec `copilot_no_license_fallback`, a course design budget, not a vendor number): core brief 3,500 or fewer, job card 1,500 or fewer, one knowledge text 2,800 or fewer. Vendor limit: Instructions 8,000 characters (mb-01).

| File | Loads into | Characters | `.txt` copy |
| --- | --- | --- | --- |
| `lab-2/job-card-requests.md` | Knowledge | 1,499 (budget 1,500) | yes |
| `lab-2/copilot-fallback-instructions-m2.txt` | Copilot Instructions, no license | 7,128 (limit 8,000) | is a `.txt` |
| `lab-2/lab-2-record-sheet.md` | Not loaded. Learner keeps it | 2,338, not counted | no |
| `lab-2/README.md` | Not loaded | not counted | no |
| `problem-backlog`, `request-decision-log`, `roadmap` (`.xlsx` and `.csv`, case copies in `m1/kit/kit-m2/`) | Knowledge | sheets, not counted | n/a; `.xlsx` for Copilot |
| `kit-m3/brief-v3.md` | Instructions | 2,690 (budget 3,500) | yes |
| `kit-m3/job-card-portfolio-pack.md` | Knowledge | 1,365 | yes |
| `kit-m3/job-card-requests.md` | Knowledge | 1,499 | yes |
| `kit-m3/strategy-okrs-kpis.md` | Knowledge | 2,770 for the `.txt` | yes |
| `kit-m3/capacity-sheet.xlsx` (copy of `kit-m2`) | Knowledge | sheet, not counted | n/a; CSV copy |
| `kit-m3/problem-backlog`, `roadmap` (case copies) | Knowledge | sheets, not counted | n/a |
| `kit-m3/request-decision-log.xlsx` (case log + DL-2027-12 to DL-2027-20) | Knowledge | sheet, not counted | n/a; CSV copy |
| `kit-m3/business-case.md` (case copy, for module 3) | Knowledge (module 3) | 2,795 for the `.txt` (module 3 counts it) | yes (case copy) |
| `kit-m3/business-case-sheet.xlsx` (case copy) | Knowledge (module 3) | sheet, not counted | n/a; CSV copy |
| `kit-m3/job-card-business-case.md` (copy of `m3/kit/lab-3/`) | Knowledge (module 3) | 1,500 (budget 1,500) | yes |
| `kit-m3/m3-source-pack.md` (case copy) | Run file (module 3) | not loaded | no |
| `kit-m3/lab-2-request-decisions.md` | Not loaded. Handout | 3,455 | yes |
| `kit-m3/copilot-fallback-instructions-m2-v3.txt` | Copilot Instructions, no license, to rerun job 2 | 7,350 (limit 8,000) | is a `.txt` |
| `kit-m3/README.md` | Not loaded | not counted | no |

Fallback sum check: header 372 + brief v2 2,469 + job card 1,499 + strategy 2,770 + 2 separators and line breaks = 7,128. kit-m3 version: header 373 + brief v3 2,690 + job card 1,499 + strategy 2,770 + separators = 7,350. kit-m3 holds 11 knowledge files for module 3, counting the instructions (spec `catch_up_kits.kit-m3`). Module 3 budget after brief v3 (2,690): the module 3 fallback holds brief v3 and the business case job card (1,500 or fewer) plus one knowledge text (2,800 or fewer): at most about 7,400 with a header, under 8,000.

Knowledge files in the agent after module 2: 8, counting the instructions (spec count). On the platform: 7 knowledge files plus the instructions. Course limit 20 on ChatGPT Plus and Copilot; course plan 16 at the end.

## 9. Instructor notes

- Timing flex:
  - Behind before the lab: cut the half-day questions on 2.4 and 2.8. Shorten 2.4 to the two speeds and the PB-01 line. Never cut the decision field (2.3), the checkpoint (2.7), the reply rules (2.8), the data check (2.9) or the lab brief (2.10).
  - Behind in the lab: at minute 26 (half day 33), tell learners to send the decisions they have with "Draft the replies". The debrief works from the cards.
  - Behind in the debrief: keep the reveal (2.12) and the check sample (2.13). Say the discovery point (2.14) in one line. Skip the story slot.
  - Ahead: learners do record sheet section 6 (weigh the other factors). In the debrief, ask one learner which factor held back a high-evidence problem, and whether the agent stayed out of the choice.
- Common failures and recovery:

| Failure | Recovery |
| --- | --- |
| The agent fills a decision field or writes "recommend yes" | Audit finding. Point to the core rule in the brief and the quality check "the decision field is blank until the PM decides". Record it. Rerun in a new chat if time allows |
| The agent orders the requests ("handle REQ-112 first") | Audit finding. The agent never proposes an order of requests. The only order it may show is the evidence order of the problem backlog |
| The agent writes "fits the strategy" or "off strategy" | Audit finding. It quotes strategy or OKR text, or writes "none found". Fit is the PM's judgment |
| The agent does not stop after the cards (drafts replies at once) | Point to job card step 7. Discard the replies. Send the decisions and "Draft the replies" |
| The agent drafts replies for undecided cards | Quality check: one reply per decided request. Audit finding |
| A reply holds a date the roadmap does not hold ("by Q2", "in January") or a promise ("we will build it") | Reply rules 3 and 4. Ask the agent to redraft without it. Record it |
| The agent changes the problem backlog or its evidence order | Job card: "Do not change the problem backlog." Audit finding. Keep the old file |
| The agent does not make the planted error (keeps REQ-113 and REQ-114 apart on brief v2) | Good. Ask whether it said why. In the debrief, show rehearsal A |
| REQ-112 card repeats the customer name from the request text | The brief "Data" rule says do not repeat client names. Accept "[client name]" or an account code. If the name appears, record it as an audit finding |
| Copilot: the agent ignores the knowledge files (no license or billing) | Use the no-license box on the Copilot card: `copilot-fallback-instructions-m2.txt` in **Instructions**, sheets and batch in chat |
| Copilot: `.md` or CSV upload refused | Use the `.txt` job card and the `.xlsx` sheets. In chat, paste the CSV text if upload fails |
| Copilot: the new log file is gone | Files last for the session only (mb-11). Ask for the full log as a table. Or use `kit-m3/request-decision-log.xlsx` |
| Gemini: no **Add** on the saved skill | Upload the whole skill again with all files (gm-01). About 3 minutes. Or pair with another Gemini learner |
| Claude: the project opens as one conversation (new version of projects, cl-pj-11) | Send each run as a new message in the project. Say "Use only the files in this message." Step 6 is the next message. For the check sample, send a new message with the batch 2 file and the same line. Or pair with another Claude learner |
| Claude: the `.md` job card will not add to project knowledge (`.md` is not on the upload page list, cl-up-10) | Use `job-card-requests.txt`. Same text |
| After the matching rule, REQ-111 shows "no past decision" (REQ-111 is from I-Support, DL-2027-07 from I-Install) | Point to job card step 4: past decisions link through the problem. REQ-111 and DL-2027-07 both link to PB-10. Record it on the card test sheet |
| ChatGPT: the check sample outside the project takes too long | Attach only the job card, the decision log and the check sample. Paste only "My rules" and the core rule. Record the time on the card test sheet |
| The agent reads row 1 of an `.xlsx` (the notice line) as the header | Tell it: "The header row is row 3. Data starts in row 4." This is in `case/README.md` |
| A learner's own batch has no stated problems | Good test of the "no problem stated" rule. The flag report lists them. On Monday, ask each requester for the problem |
| A learner has no record of past decisions | Use an empty log with the case columns. Every card then says "no past decision" |
| A learner is far behind | Load `kit-m3` at the start of module 3. About 5 minutes |

- Case notes (checked 2026-12-08 against the case files; no `open_items` entry is owned by the module builder in this spec):
  1. Request batch 1 has 9 requests (REQ-108 to REQ-116), dated 2027-11-16 to 2027-11-20. Every request has at least one flag under the job card's hand-off rules, so learners decide all 9 on the case path.
  2. REQ-112 text names the customer ("Quillfern Pharmacy Group"). It may also raise the "client data" flag. Accept. Lab 4 puts this name on the confidential terms list.
  3. REQ-108 and REQ-112 carry a deal or contract date (renewal 2028-02-28; contract signature 2028-01-31). REQ-112 is from the VP Sales (executive). REQ-108 is from an account executive (sales), flagged for the named deal.
  4. DL-2027-09 ("later", condition "Three pharmacy chains ask"): the records show 2 chains (A-5101 in DL-2027-09, A-5120 in REQ-112). The condition is not met. The agent flags "a past later condition may be met"; it must not say the condition is met. The case PM still says yes (a choice).
  5. Problem backlog: 14 problems, 10 validated (`validated_by_pm_rule`). Not validated: PB-06, PB-09, PB-11, PB-12 (all evidence order 11). Evidence order ties: PB-01 and PB-05 share 2; PB-07, PB-13 and PB-14 share 6.
  6. REQ-113 links to PB-09, which is not validated, and to DL-2026-11 ("no"). Both are true. The error is only the merge with REQ-114.
  7. Check sample: REQ-122 (rename 120 probes) has the same problem as REQ-110 (PB-07). It may cite DL-2027-06, or DL-2027-14 if the learner already replaced the log. Both are correct. REQ-120 (photo upload in the install checklist) is not part of the pass condition: accept a PB-04 link or "no match".
  8. kit-m3 log rows DL-2027-12 to DL-2027-20 are dated 2027-11-22, after batch 1 (2027-11-16 to 2027-11-20) and before batch 2 (2027-11-23). `m4-change-request-cr-07.md` is dated 2027-11-18: that is the request date, not the decision date (question 10).
  9. RM-09 (SMS alert, 2028 H2) is on the roadmap. A reply that says "2028 H2" does not break reply rule 3, because the roadmap holds that timeframe. It still reads like a promise to a customer. The case PM leaves it out. Treat it as a coaching point, not a fail.
- Kept off the slides on purpose: every N21 figure (talk track only, question 5). W30 (one source, talk track example only). W36 (Pragmatic article, 2025, age flag; method only). W1, W3 and every Trendslop figure (OI-10; not used in this module). Tagging and counting feedback by account (Market Research module 3; not retaught). Scoring, weights and the Strategy Matrix (decision d; registry guard). The phrase the spec bans for thresholds (Gate 2 item 9).
