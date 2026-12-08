# Revision notes: module 2

Course `product-strategy-and-planning`. Revise once, 2026-12-08. Inputs: `consistency-report.md` and `verifier-report.md` (both 2026-12-08). Only files under `modules/m2/` changed. No change to `spec.yaml`, `case/`, `modules/m1/`, the ledger or the platform matrix.

## Files changed

| File | Change |
| --- | --- |
| `module.md` | Sections 1 to 9 (details below) |
| `card-test.md` | P2-e label, verifier card test items, fallback count |
| `kit/lab-2/job-card-requests.md` and `.txt` | Steps 1, 3, 4, 6, 8, checks, hand-off rule 2, output line. 1,499 characters |
| `kit/lab-2/copilot-fallback-instructions-m2.txt` | New job card text. 7,128 characters |
| `kit/lab-2/README.md` | Counts 1,499 and 7,128 |
| `kit/kit-m3/job-card-requests.md` and `.txt` | Same as lab 2. 1,499 characters |
| `kit/kit-m3/copilot-fallback-instructions-m2-v3.txt` | New job card text. 7,350 characters |
| `kit/kit-m3/job-card-business-case.md` and `.txt` | New. Byte copy of `m3/kit/lab-3/`. 1,500 characters |
| `kit/kit-m3/lab-2-request-decisions.md` and `.txt` | Flag column wording. Decisions table now holds the log rows word for word. 3,455 characters |
| `kit/kit-m3/README.md` | Business case job card row (1,500), request job card row (1,499), fallback 7,350, module 3 fallback line |

## Consistency report

| # | Finding | What changed, or why not |
| --- | --- | --- |
| Must 1 | `job-card-business-case` missing from kit-m3 | Copied `.md` and `.txt` from `m3/kit/lab-3/` (1,500 each, byte-identical to `m3/kit/kit-m4/`). README and section 8 now say 1,500. kit-m3 holds 11 knowledge files for module 3 |
| Must 2 | `job-card-requests` missing from `m1/kit/kit-m2/` | Not made: module 1 is approved. "Changes to approved files" row 1 now says 1,499 and "revised" |
| Must 3 | Hand-off rules differ from spec (6 vs 4) | Not made: needs Dan. Question 3 and change row 2 stay. Question 3 now notes the new wording of rule 2 |
| Must 4 | Agent writes "validated" (check 10) | Job card step 3 now says "PM rule met: yes/no". Hand-off rule now says "The linked problem does not meet the PM rule". Same text in both fallback texts and both kit copies. Slide 2.6 mock and demo step 5: "PM rule met: yes". Handout flag column: "PM rule not met (backlog)". Talk tracks 2.5 and 2.6 match. The case label "problem not validated" in `expected-results.md` is locked: new question 12. The kit-m3 log rows keep the case PM's own words (PM text, not agent text) |
| Consider | Step 1 ("One card per request") conflicts with step 4 (merge) | Step 1 is now "Quote each request on a card. Name requester and source." Step 4 still merges, so the planted error still has its cause. B3 and question 9 updated |
| Consider | kit-m3 README module 3 fallback line | Now "brief v3, the business case job card and the business case" |
| Consider | Handout reasons differ from log rows DL-2027-12 and DL-2027-16 | Handout table now copies all 9 log rows word for word, with log id and condition. Log file not changed (it is byte-identical to kit-m4) |
| Consider | REQ-111 (I-Support) vs DL-2027-07 (I-Install): matching rule may split the true duplicate | Job card step 4 now cites past decisions "on the same problem", so the link goes through PB-10, not the requester team. Slide 2.12 talk track and the debrief contrast line now say "same problem, the requester is one of the problem's users". New failure row in section 9. P2-e in the card test watches REQ-111 |
| Consider | Demo decision line format differs from the cards' decisions table | Demo step 7 and slide 2.6 stage direction use the table format. The card example now uses the same full reason |
| Consider | ChatGPT check sample has no strategy file | Pass condition note: "none found" for strategy is not a fail |
| Consider | Gemini note sentence has 21 words | Split into 2 sentences |
| Consider | Record sheet audit columns near the error (B7) | Not changed. New question 15 (recommend keep) |

## Verifier report

| # | Finding | What changed, or why not |
| --- | --- | --- |
| F1 | W30 does not mention tooling | 2.4 talk track: "can add a new part variant. Over time, parts get harder to source and support." Ledger note is change row 9 |
| F2 | Claude card has no one-conversation recovery | Claude card notes: "Your project opens as one conversation? Send each run as a new message in the project. Say 'Use only the files in this message.'" No "Library" word. Same recovery in demo step 4 and a section 9 failure row. Card test row added |
| F3 | Card header doc dates out of date | All 4 headers: check date 2026-12-08 (module 2 verifier). Claude: projects page 2026-12-07, "Upload files to Claude" 2026-12-04 (URL added), plus "What are projects?" 2026-11-30 and "Create and edit files with Claude" 2026-12-01. ChatGPT: approx 2026-12-01, cg-03 checked 2026-11-20. Copilot: "Add knowledge sources" 2026-11-20, "Prerequisites" 2026-11-16 added. Gemini: GM-D added for Canvas and Deep Research. Section 1 information line updated. cg-03 must be rechecked before 2026-12-20 (noted) |
| F4 | N21 `gate_3_use` | Not made: ledger. Change row 6 stays |
| F5 | `.md` not on the Claude upload list | Claude card note: "If the `.md` file will not add, use the `.txt` copy." Section 9 row. Card test row |
| F6 | Google Sheet template make a copy and download | Card test: "Make a copy" row added. The download row was already there |
| D1 | Slide 2.2 lines with one source family | Not changed. New question 13 (recommend keep) |
| D2 | "Many teams do it about once a quarter" has no source | Talk track now "A common choice is once a quarter." Listed under "Information only" so Dan can change it |
| D3 | "Keeps data longer than a one-off prompt" | Slide 2.9 talk track and lab brief now say "stays in your agent's knowledge and feeds every run" (same fix as module 1 M2). Spec text change: question 14 and change row 8 |
| D4 | Claude delete a knowledge file has no vendor doc | Kept as plain words. Listed under "Information only". Card test confirms |
| Section 8 | Proposed ledger and matrix rows | Not made. Change rows 9 and 10 point to verifier section 8 |

## Checks after the revision

- Character counts (Python `len`, 2026-12-08): job card 1,499 (budget 1,500); fallback m2 7,128 and m2-v3 7,350 (limit 8,000); business case job card 1,500; handout 3,455; brief v3 2,690; strategy `.txt` 2,770.
- Every `.txt` copy matches its `.md` file, except `business-case` and `strategy-okrs-kpis`. Those are byte copies of the locked case files (the `.md` has bold markup).
- No em or en dashes. No "Library". "Validated" is left only in instructor text, Dan's questions, spec change rows and the case PM's own log words.
- Planted error: step 4 still merges requests that "ask for the same thing". On brief v2 the merged REQ-113 and REQ-114 card still links PB-09 and cites DL-2026-11. After the matching rule, REQ-114 has no match, so no past decision attaches to it.
- Timing, slide count and the 40/60 split did not change.
- Other modules: `m3/kit/kit-m4/job-card-requests.md` and `.txt` are now out of date. The module 3 builder copies them from `m2/kit/kit-m3/`.
