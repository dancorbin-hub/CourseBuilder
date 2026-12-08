# Verifier report: module 3 (Mode 3)

- Course: `product-strategy-and-planning`. Files checked: `modules/m3/module.md`, `modules/m3/kit/lab-3/` and `modules/m3/kit/kit-m4/` (READMEs and character counts), `modules/m3/card-test.md` and `kit-m3-expected.md` (labels only).
- Verifier run: 2026-12-08. All checks in this report are dated 2026-12-08.
- Scope (role Mode 3): claims, studies and statistics not already verified in `research/evidence-ledger.yaml` or `research/platform-matrix.yaml` (E16, E17, the bank story), how the module words the verified ones, and every screen name and feature on the 4 step cards, the Copilot no-license box, the Google Sheet lines, the pass conditions, the stretch steps, the connector lane card and the log save card.
- Method: Claude Help Center pages loaded with curl (page metadata `dateModified` read). Other pages loaded with WebFetch (curl is blocked for OpenAI hosts). Some WebFetch results came from a stored copy; the retrieval date is in the note. Shared with the module 2 run: 19 WebFetch calls, 5 curl page loads, 1 web search.
- Files changed: this report only. No module file, `spec.yaml`, ledger or platform matrix change. Proposed rows are in section 8.

## 1. Result summary

| Area | Rows | Verified | Partly verified | Not verified | Wrong | Not in scope |
| --- | --- | --- | --- | --- | --- | --- |
| Claims and statistics (section 2) | 26 | 15 | 7 | 0 | 1 | 3 |
| Screen names and features (section 3) | 47 | 31 | 13 | 2 | 1 | 0 |

Card check dates: every card says 2026-11-27. That is 11 days old. Pass (30-day rule). Cited rows with older check dates also pass: cl-ws-08, cg-10, cg-11, cg-13, mb-12 (2026-11-22, 16 days); gm-02, gm-03, gm-06 (2026-11-20, 18 days). This run reopened cl-ws-08, mb-12, gm-02 and gm-06 today. cg-10, cg-11 and cg-13 loaded only from stored copies, so their 2026-11-22 check stands: recheck before 2026-12-22. gm-03 was not reopened: recheck before 2026-12-20.

Must-fix: 2. Should-fix: 8. Dan decides: 4.

## 2. Claims and statistics

| Id | Where | Claim | Result | Note |
| --- | --- | --- | --- | --- |
| C01 | 3.2 talk | W15: Oliver Wight wrote that new product business cases go stale during execution and teams rarely recheck the original assumptions. 2024, one firm's view | verified | Gate 1 (opened 2026-11-22, 2024-02-12, no author). Page says "hypotheses"; "assumptions" is fair. Age flag: Dan kept W15 at Gate 1 (decision i, 2026-11-26). Attributed and dated aloud |
| C02 | 3.2 talk | "We found no 2026 study on this" | verified | Matches the sp-wf-05 open gap in `workflows.yaml` |
| C03 | 3.2 slide line 3 | "Hardware commits in stages. Each later stage costs more to undo." | verified | N10 (Mind the Product, 2026-10-08): stages and "cost of error is nearly vertical after steel tooling". N11 (Bits&Chips, 2026-10-23): late misalignment costs tooling, certification and unsold stock. 2 independent sources |
| C04 | 3.2 talk | "Two 2026 practitioner articles ... say the same thing. Hardware commits in stages: paper, prototype, soft tooling, hard tooling, production." | partly verified | The stage list is in N10 only. N11 says late misalignment is costly; it does not list stages. "Say the same thing" goes past N11 (F1) |
| C05 | 3.2 talk | "Hard tooling is the steel mold that makes a plastic part. You pay for it once. After that, a design change means a new mold." | partly verified | N10 names steel tooling as the point of no return. No source says every design change needs a new mold. Glossary explanation; soften (F2) |
| C06 | 3.3 talk | Published market estimates differ; two research publishers explain why: different layers, scopes and base years | verified | W7 (TQI, 2026-09-15) and W8 (Polaris, 2026-10). Gate 1. Both sell reports (said as "research publishers") |
| C07 | 3.4 talk | NZ Treasury reviews public investments after they go live; 2026 guidance lists weak or outdated evidence and no comparison to the business case baseline | verified | W23 (October 2026, Gate 1). Public sector, said as "an example only" |
| C08 | 3.7 talk | E4: a 2026 ACL paper found language models shift numeric estimates toward numbers in the prompt | verified | Ledger E4, abstract only. Models are open-weight Llama and Qwen, not the chat products. "Can drift" is hedged. OK |
| C09 | 3.7 slide line 4 | "Research shows people pull their own numbers toward an AI's number." | verified | E16 and E17, 2 independent 2026 studies (C10, C11). Neither row is in the ledger yet (F6) |
| C10 | 3.7 talk | E16: a 2026 study with pathology experts; "a small preprint" | verified | arXiv 2603.11821 reopened (v3 2026-09-28; submitted 2026-03-12). n = 28 pathology experts. "Moderate anchoring on AI output", larger under time pressure. Preprint. Health care |
| C11 | 3.7 talk | E17: a 2026 study "with credit analysts" | partly verified | EconPapers reopened: JMS 63(2) 399 to 437, 2026, DOI 10.1111/joms.70009. "Individuals' initial estimates became more similar to AI advice over time" in a corporate credit-rating task. The abstract does not say the participants were credit analysts. "Credit analysts" goes past the source (F3) |
| C12 | 3.7 talk | "Neither is a product team. The direction is what matters." | verified | E16 pathology, E17 credit rating. Accurate limit statement |
| C13 | 3.7 talk | Pragmatic's Capability Standards: data and calculations stay auditable | not in scope | Pragmatic internal source. Matches `outline/development-brief.md` line 29 (2.3 AI text) |
| C14 | 3.16 optional story | 2025: a large Australian bank said its voice bot cut call volumes and acted on that business case | partly verified | The Register (2025-08-22): the bank said AI "reduced call volumes by allowing automation of simple queries" and cut 45 jobs. Information Age (2025-08-21): 45 roles replaced by an "AI-powered 'voice bot'". Age: older than 12 months (rule 5). Dan decides (question 7, D1) |
| C15 | 3.16 optional story | Staff and their union said calls were rising | verified | Both sources quote the Finance Sector Union |
| C16 | 3.16 optional story | "Within weeks the bank reversed the decision" | verified | Announced July 2025; reversed 2025-08-21. Information Age: "weeks of pressure" |
| C17 | 3.16 optional story | The bank "said its assessment had not considered all relevant business considerations" | partly verified | Not in either source as opened today. Information Age quotes "initial assessment" and "this error meant the roles were not redundant". `bond-stories.md` quotes "did not adequately consider all relevant business considerations": the talk track drops "adequately" (M2) |
| C18 | 3.16 optional story | "The headline assumption was wrong, and nobody checked it against the operating data first." | wrong | Not supported. The Register: it is "unclear if the AI failed to perform as hoped, or if the bank botched something else". No source says what the bank checked. A claim about a real, identifiable company (M2) |
| C19 | 3.13 talk; 3.13 slide | Bulk pricing like a seat license tier or an API plan minimum | not in scope | Illustration chosen by Dan (Gate 2 decision 5). No real price claimed |
| C20 | Section 8 | Character counts: 1,500; 2,795; 7,386; 2,911; 2,601; 7,640; 1,932; brief v3 2,690 | verified | Python `len` run 2026-12-08: all match. `kit-m4/job-card-requests.md` equals `kit-m3` (1,495) |
| C21 | Section 8, cards | Instructions limit 8,000 characters | verified | Build agents page (2026-11-16) |
| C22 | ChatGPT card notes | Work does not run in a project with project-only memory; review formulas before sharing (vendor page) | verified | CG-A (approx 2026-12-01): "ChatGPT Work is not available in the project". CG-B (stored copy): "Check the completed file's content, layout, formulas, and charts before sharing or relying on it" |
| C23 | Copilot card notes | Copilot does not take `.md` or CSV as knowledge; files last for the session only | verified | MB-A (2026-11-20) file table. MB-D (2026-11-16) session-only download |
| C24 | Copilot card notes | "The code interpreter reads files sent in chat" | partly verified | MB-D: "Users can also upload data files" (Word, Excel, PowerPoint, PDF, CSV/TSV, TXT). No agent chat steps (mb-ui-14). Card test (G2-PF-02) |
| C25 | Gemini card, section 9 | Canvas and Deep Research do not work in skills; "The skill does not run code for math (gm-11, not documented)" | partly verified | GM-D (undated, stored copy 2026-12-08) lists Canvas and Deep research. For code: GM-A says only that internet scripts are not supported. "Does not run code" goes past "not documented" (F4) |
| C26 | Case notes, slides 3.3 to 3.16 | Case figures | not in scope | Fictional case data |

## 3. Screen names and features

Rule: 1 dated vendor doc per screen name, checked within 30 days.

Vendor docs used:

| Doc | URL | Date |
| --- | --- | --- |
| CL-A | https://support.claude.com/en/articles/9519177-how-can-i-create-and-manage-projects | dateModified 2026-12-07 |
| CL-B | https://support.claude.com/en/articles/12111783-create-and-edit-files-with-claude | dateModified 2026-12-01 |
| CL-C | https://support.claude.com/en/articles/8241126-upload-files-to-claude | dateModified 2026-12-04 |
| CL-D | https://support.claude.com/en/articles/9517075-what-are-projects | dateModified 2026-11-30 |
| CL-E | https://support.claude.com/en/articles/10684626-enable-and-use-web-search | dateModified 2026-12-04 |
| CG-A | https://help-lb.openai.com/en/articles/10169521-projects-in-chatgpt | approx 2026-12-01 ("Updated: 7 days ago") |
| CG-B | https://help-lb.openai.com/en/articles/20001278-creating-and-editing-documents-spreadsheets-and-presentations-with-chatgpt-work | stored copy, "Updated: 8 hours ago" (same as 2026-11-22). Row cg-10 checked 2026-11-22 |
| CG-C | https://help-lb.openai.com/en/articles/8437071-data-analysis-with-chatgpt | stored copy, "Updated: 3 days ago". Row cg-11 checked 2026-11-22 |
| CG-D | https://help-lb.openai.com/en/articles/9237897-searching-the-web-with-chatgpt | stored copy, "Updated: 2 days ago". Row cg-13 checked 2026-11-22 |
| MB-A | https://learn.microsoft.com/en-us/microsoft-365-copilot/extensibility/agent-builder-add-knowledge | 2026-11-20 (stored copy 2026-12-06) |
| MB-B | https://learn.microsoft.com/en-us/microsoft-365-copilot/extensibility/agent-builder-build-agents | 2026-11-16 (stored copy 2026-12-06) |
| MB-C | https://learn.microsoft.com/en-us/microsoft-365-copilot/extensibility/agent-builder-share-manage-agents | 2026-11-16 (stored copy 2026-12-07) |
| MB-D | https://learn.microsoft.com/microsoft-365-copilot/extensibility/code-interpreter | 2026-11-16 (stored copy 2026-12-07) |
| MB-E | https://learn.microsoft.com/en-us/microsoft-365-copilot/extensibility/prerequisites | 2026-11-16 (stored copy 2026-12-06) |
| GM-A | https://support.google.com/gemini?p=pn_skills | no date on page |
| GM-B | https://workspaceupdates.googleblog.com/2026/10/an-easier-way-to-customize-how-gemini-works-for-you.html | 2026-10-21 |
| GM-C | blog.google, "Let skills in Gemini tackle your most repetitive tasks" (carried, module 1 check 2026-11-27) | 2026-09-30 |
| GM-D | https://support.google.com/gemini/answer/18560919 | no date on page (stored copy 2026-12-08) |
| GM-E | https://workspaceupdates.googleblog.com/2026/09/skills-gemini-app-workspace.html (gm-03, not reopened) | 2026-09-30, updated 2026-11-09 |
| GS-A | https://support.google.com/docs/answer/9331167 | no date on page (stored copy 2026-12-04) |

| Id | Platform | Name or feature on the card | Result | Doc | Matrix row | Note |
| --- | --- | --- | --- | --- | --- | --- |
| S01 | Claude | **Projects** (demo step 1) | verified | CL-A | cl-ui-09 | "click 'Projects'" |
| S02 | Claude | **+** in project knowledge (step 1, demo step 2, log save) | verified | CL-A | cl-ui-09 | Quoted |
| S03 | Claude | Project instructions, "My rules" (step 5) | verified | CL-A | cl-ui-09 | "Set project instructions" |
| S04 | Claude | **Save instructions** (header) | verified | CL-A | cl-ui-09 | Quoted |
| S05 | Claude | New project chat (steps 2, 6, pass condition) | partly verified | CL-A | cl-ui-09 | Described, no control name. Plain words. OK |
| S06 | Claude | Send the business case pack in chat | verified | CL-C | cl-up-10 | "+" then "Add files or photos". Plain words on the card. OK |
| S07 | Claude | `.xlsx` needs code execution; CSV copy works | verified | CL-C | cl-up-10 | Quoted. CSV listed |
| S08 | Claude | `.md` files in knowledge and in chat (job card, business case, source pack, quote, Q4 evidence, check sample) | partly verified | CL-C | cl-up-10 | `.md` is not in the CL-C document list. `.txt` copies exist for the job card and business case. The run files (`m3-source-pack.md`, `m3-tooling-quote.md`, `m3-evidence-q4.md`, `m3-check-sample.md`) have no `.txt` copy. Card test (F5) |
| S09 | Claude | **Code execution and file creation** (**Create and edit files**) in **Settings**, then **Capabilities** | verified | CL-B | cl-ui-10 | Quoted (2026-12-01) |
| S10 | Claude | Team or Enterprise: **Organization settings**, then **Capabilities** | verified | CL-B | cl-ui-10 | Quoted |
| S11 | Claude | Download the sheet from the step 6 run (log save) | verified | CL-B | cl-fo-06 | "download directly from the conversation". "Files remain available for download throughout your conversation" |
| S12 | Claude | Delete the old sheet in project knowledge (log save) | not verified | none | cl-ui-09 | Not on CL-A. Plain words (D3) |
| S13 | Claude | "Your project opens as one conversation with a Library?" (card notes, section 9) | wrong | CL-D | cl-pj-11 | CL-D (dateModified 2026-11-30) now says "Context collects the files you add and the files Claude produces". "Library" is no longer on the page (M1) |
| S14 | Claude | Demo prep: build two new projects from `kit-m3` and `kit-m4` | partly verified | CL-A, CL-D | cl-ui-09, cl-pj-11 | New on CL-A: "If you see Project coordinator, turn it off to create a classic project." CL-D: the switch shows on Team and Enterprise where owners turn the new version on. The demo prep does not say this (F7) |
| S15 | Claude | Stretch: web search must be on; Team and Enterprise owner turns it on | verified | CL-E | cl-ws-08 | "An Owner or Primary Owner must first enable web search for the entire workspace in Organization settings > Capabilities." Per chat: "+" then "Web search". "If you have the new Claude experience, there's no web search toggle." Projects not mentioned. Row can move to verified for this use (section 8) |
| S16 | ChatGPT | Add to the project files (step 1) | verified | CG-A | cg-ui-09 | Plain words. OK |
| S17 | ChatGPT | **Project settings** (step 5, pass condition) | verified | CG-A | cg-ui-09 | Quoted |
| S18 | ChatGPT | **Default memory**, not **Project-only memory** | verified | CG-A | cg-ui-15 | Quoted |
| S19 | ChatGPT | New project chat (steps 2, 6) | verified | CG-A | cg-ui-09 | "start a new chat in the project instead" |
| S20 | ChatGPT | New chat outside the project; paste the brief; attach 4 files (pass condition) | partly verified | CG-A | cg-01 | Generic chat actions. OK |
| S21 | ChatGPT | ChatGPT Work for a sheet file with live formulas | verified | CG-A, CG-B | cg-10, cg-14 | Plan and memory rules verified. How Work starts in a project chat is not documented. Card test (as module 1 S17) |
| S22 | ChatGPT | Data analysis (header, cg-11) | verified | CG-C | cg-11 | ".xls, .xlsx, and .csv". Stored copy; row checked 2026-11-22. Pass |
| S23 | ChatGPT | Stretch: web search (cg-13) | verified | CG-D | cg-13 | "Web search is available on ChatGPT Free, Go, Plus, Pro, Business, Enterprise, and Edu." "In a managed workspace, ask your administrator". Stored copy; row checked 2026-11-22. Pass |
| S24 | ChatGPT | Project sources list: open, delete; add the new file (log save) | verified | CG-A | cg-ui-09 | Quoted |
| S25 | Copilot | **All agents**, **...**, **Edit** (header) | verified | MB-C | mb-ui-13 | Quoted |
| S26 | Copilot | **Create** the first time | verified | MB-C | mb-ui-13 | Quoted. Position not stated |
| S27 | Copilot | **Update** after each change (header, stretch, log save) | verified | MB-C | mb-ui-13 | "choose Update in the top right corner" |
| S28 | Copilot | **Configure**, **Knowledge** (step 1, stretch, log save) | verified | MB-A, MB-B | mb-ui-12 | Quoted |
| S29 | Copilot | Upload in **Knowledge** (step 1) | verified | MB-A | mb-ui-12 | "Upload - Upload files directly from your device" |
| S30 | Copilot | **Instructions** (step 5, no-license box) | verified | MB-B | mb-ui-12 | Fields table |
| S31 | Copilot | `.txt` job card and business case, `.xlsx` sheet as knowledge | verified | MB-A | mb-14 | File table. One sheet per workbook guidance |
| S32 | Copilot | Send the pack and `business-case-sheet.xlsx` in a new chat (steps 2, 6, pass condition, no-license box) | partly verified | MB-D | mb-ui-14 | Agent chat upload not documented. Core steps depend on it. Card test (G2-PF-02). Paste fallback names the CSV text. OK |
| S33 | Copilot | If you see **Create documents, charts, and code**, check that it is on | partly verified | MB-B, MB-D | mb-ui-15 | MB-B: "select the toggle next to Create documents, charts, and code" and "You automatically get these capabilities". MB-D: "always enabled in Agent Builder". Card wording works in both cases (module 1 F1 applied) |
| S34 | Copilot | Download any file in the same session | verified | MB-D | mb-11 | Quoted |
| S35 | Copilot | No license or billing: agent cannot read Knowledge files | verified | MB-E | mb-03 | "Embedded file content" not in Copilot Chat without billing |
| S36 | Copilot | **X**, then **Remove**; **Upload** (log save) | verified | MB-A | mb-ui-12 | Quoted |
| S37 | Copilot | Stretch: on **Configure**, in **Knowledge**, turn on **Search all websites**, then **Update** | verified | MB-A, MB-C | mb-12 | "On the Configure tab, under Knowledge, choose the toggle next to Search all websites." Web search works with no license (MB-E) |
| S38 | Gemini | **Customize**, then **Skills** (header) | verified | GM-B | gm-ui-11 | Quoted |
| S39 | Gemini | No **Customize**? Select **More** first | partly verified | GM-A | gm-ui-10 | Matches. Undated |
| S40 | Gemini | **Create** the first time, **Save** after each change | partly verified | GM-A | gm-ui-10 | Matches. Undated |
| S41 | Gemini | **Add**, **images or files**, **Upload** (step 1) | partly verified | GM-A | gm-ui-10 | Matches. Undated |
| S42 | Gemini | **/** and the skill name (steps 2, 6) | verified | GM-C, GM-A | gm-ui-10 | Dated by GM-C |
| S43 | Gemini | Skill instructions, "My rules" (step 5) | partly verified | GM-A | gm-ui-10 | Undated |
| S44 | Gemini | **More**, then **Replace file**, or upload the whole skill again (log save) | partly verified | GM-A | gm-ui-10 | Both paths on the page. Undated |
| S45 | Gemini | `.md`, `.xlsx` files in a skill; Gems moved to skills (header, GM-D) | partly verified | GM-A, GM-D, GM-E | gm-14, gm-02, gm-03 | `.md`, `.txt`, `.csv`, `.xlsx` listed (undated). GM-D undated; GM-E dated 2026-09-30, updated 2026-11-09 (not reopened, 18 days) |
| S46 | Google Sheets | Make a copy of the template; download as `.xlsx` or CSV (Google Sheet lines, Gemini core math path, log save) | not verified | GS-A | none | GS-A (undated): "File and then Download as", Excel and CSV listed. Make a copy is not covered. The template does not exist yet. On the Gemini card this is the core path for the math (F8) |
| S47 | All | Connector lane card | partly verified | none | none | Names no connector, as the spec requires (`connector_lane.naming`). It claims no platform feature. Step 6 "send the note to an approved connected tool" is a spec option with no vendor doc for any platform. OK as optional, outside the pass condition |

## 4. Must-fix list

| # | Where | Problem | Fix |
| --- | --- | --- | --- |
| M1 | `module.md` Claude card notes (section 5) and section 9 failures table, last row | Wrong label (S13). The vendor page (dateModified 2026-11-30) calls the file area "Context". "Library" is gone | Change "one conversation with a Library" to "one conversation (the new version of projects)" in both places. Same text is in approved `modules/m1/module.md` (card notes and section 9). Fixing module 1 needs Dan's yes |
| M2 | `module.md` slide 3.16 optional story text | Not supported (C18) and a quote that does not match (C17), about a real bank | Delete "The headline assumption was wrong, and nobody checked it against the operating data first." Replace the quote with the Information Age wording: "the bank said its initial assessment was an error". Optional lesson line: "Check the headline assumption against the operating data before you act." Then Dan decides on the story (D1) |

## 5. Should-fix list

| # | Where | Item |
| --- | --- | --- |
| F1 | 3.2 talk track | "Two 2026 practitioner articles ... say the same thing." N11 does not list stages. Suggest: "Two 2026 practitioner articles, in Mind the Product and Bits and Chips, say a late hardware change is costly. One lists the stages: paper, prototype, soft tooling, hard tooling, production." |
| F2 | 3.2 talk track | "After that, a design change means a new mold." Suggest: "After that, a design change can mean a costly rework or a new mold." |
| F3 | 3.7 talk track | E17 does not say the participants were credit analysts. Suggest: "Two 2026 studies, one with pathology experts and one on corporate credit ratings, found ..." |
| F4 | Section 9, Gemini row | "The skill does not run code for math (gm-11, not documented)." Suggest: "It is not documented that a skill runs code for math (gm-11)." |
| F5 | All cards; card test | `.md` is not on the Claude upload page list (S08). The 4 run files have no `.txt` copy. Add to the card test: "`.md` run files upload in a Claude chat." Fallback: paste the text |
| F6 | `research/evidence-ledger.yaml` | Add E16 and E17 (module question 8, change 4). Proposed rows in section 8 |
| F7 | Section 3 demo prep, steps 1 and 3 | Add: "If you see **Project coordinator**, turn it off. You need a classic project." (CL-A, 2026-12-07) |
| F8 | All 4 card headers; card test | Update the vendor doc dates: CL-A 2026-12-07; CL-B 2026-12-01; CL-C 2026-12-04 (card says 2026-07-23); CL-E 2026-12-04 (card says approx 2026-11-14, partly verified: now verified); CG-A approx 2026-12-01; MB-A 2026-11-20 (card says 2026-11-16). New check date 2026-12-08. Add to the card test: the Google Sheet template "make a copy" link works and the formulas in columns J to O and rows 13 to 19 survive the copy (S46; module question 3) |

## 6. Dan decides

| # | Item | Recommendation |
| --- | --- | --- |
| D1 | Bank story (3.16, module question 7). Two independent news sources (2025-08-21, 2025-08-22), older than 12 months (rule 5). Sensitive: job cuts. House rule 17 asks for stories from client teams, executives and Pragmatic's work with companies; this is a press story | If kept, apply M2 first and say "reported in the press". Otherwise use the skip path (B in question 7) |
| D2 | Gemini labels from the undated skills page: **More**, **Create**, **Save**, **Add**, **images or files**, **Upload**, **Replace file**, file types | Accept with the 2026-12-08 check date, as module 1 D7. The card test confirms |
| D3 | Plain-word step with no vendor doc: Claude delete a knowledge file (S12) | Keep as plain words, as module 1 D2 |
| D4 | Gemini math path depends on a Google Sheet copy (S46). No dated Google doc for make a copy or download | Keep. The card test confirms with the template link (module question 3) |

## 7. Card test items from this check

1. Claude: `.md` run files upload in chat and in project knowledge (S08).
2. Claude: a learner on the new version of projects can run steps 2 and 6 (S13).
3. ChatGPT: Work makes the sheet file in a default-memory project chat (S21).
4. Copilot: the pack and `business-case-sheet.xlsx` upload in the agent chat, and code interpreter reads the sheet (S32, G2-PF-02).
5. Copilot: the toggle shows, or code interpreter is always on (S33, G2-PF-03).
6. Gemini: **More**, **Replace file** works for the sheet (S44).
7. Google Sheet template: make a copy keeps the formulas; download as `.xlsx` and CSV works (S46).

## 8. Proposed ledger and platform matrix rows

Not written. Each needs the research owner and Dan's yes.

| File | Row | Proposed change |
| --- | --- | --- |
| `evidence-ledger.yaml` | new E16 | Copy from `rerun-track-4.yaml`. Status "verified (abstract only)". `checked_on` 2026-12-08 (arXiv v3 2026-09-28, n = 28 pathology experts, moderate anchoring, larger under time pressure, preprint). `gate_3_use`: "Module 3, slide 3.7, words only, no figure" |
| `evidence-ledger.yaml` | new E17 | Copy from `rerun-track-4.yaml`. Status "verified (abstract only)". `checked_on` 2026-12-08 (JMS 63(2) 399 to 437, 2026, DOI 10.1111/joms.70009). Add note: "Abstract does not name the participants. Do not say 'credit analysts'; say 'a corporate credit-rating task'". `gate_3_use`: "Module 3, slide 3.7, words only, no figure" |
| `research/bond-stories.md` (owner: researcher) | Candidate 3 | Note: "Rechecked 2026-12-08. The Register: bank said AI 'reduced call volumes'; 'unclear if the AI failed ... or if the bank botched something else'. Information Age: 'initial assessment', 'this error meant the roles were not redundant'. 'Did not adequately consider' not found in either page today" |
| `platform-matrix.yaml` | cl-ws-08 | Status partly verified to verified (for Team and Enterprise owner turn-on and the per-chat toggle). `recheck_2026_12_08`: "curl, dateModified 2026-12-04. 'Organization settings > Capabilities'; '+' then 'Web search'; new experience has no toggle. Plans still not listed; Projects not mentioned" |
| `platform-matrix.yaml` | cl-pj-11 | `recheck_2026_12_08`: "dateModified 2026-11-30. 'Context' replaces 'Library'. Team and Enterprise beta where owners allow; Project coordinator switch at New project" |
| `platform-matrix.yaml` | new cl-ui-11 | Feature: "Project coordinator switch at New project; turn it off for a classic project". URL CL-A (dateModified 2026-12-07) and CL-D (2026-11-30). Plans: Team and Enterprise where owners turn on the new version; Pro, Max, Ultra with the beta. Status verified |
| `platform-matrix.yaml` | cl-up-10, cl-fo-06, cl-ui-09, cl-ui-10 | Same rechecks as in the module 2 report, section 8 |
| `platform-matrix.yaml` | mb-12 | `recheck_2026_12_08`: "Add knowledge page last updated 2026-11-20. 'On the Configure tab, under Knowledge, choose the toggle next to Search all websites.' 4 URLs, two levels, no query parameters unchanged" |
| `platform-matrix.yaml` | cg-10, cg-11, cg-13 | `recheck_2026_12_08`: "WebFetch stored copy; relative dates match 2026-11-22. Text unchanged: review formulas before sharing; .xls, .xlsx, .csv inputs; web search plan sentence. Fresh copy not loaded (curl blocked). Recheck before 2026-12-22" |
| `platform-matrix.yaml` | mb-ui-12, mb-ui-13, mb-ui-15, mb-03, mb-11, gm-ui-10, gm-14, gm-02, gm-06 | Same rechecks as in the module 2 report, section 8 |
| `platform-matrix.yaml` | new gs-ui-01 | Same as the module 2 report, section 8 |

## 9. Gaps

- No 2026 source from product teams on stale business cases (sp-wf-05 gap stands; W15 is 2024).
- No source for "a design change means a new mold" as a general rule.
- No dated Google doc for Gemini skill labels, or for Google Sheets make a copy and download.
- No Microsoft doc gives steps to upload a file in a chat with an Agent Builder agent.
- No vendor doc names a connector for the connector lane on any platform (as the spec expects).

## 10. Sources opened

- https://support.claude.com/en/articles/9519177-how-can-i-create-and-manage-projects
- https://support.claude.com/en/articles/12111783-create-and-edit-files-with-claude
- https://support.claude.com/en/articles/8241126-upload-files-to-claude
- https://support.claude.com/en/articles/9517075-what-are-projects
- https://support.claude.com/en/articles/10684626-enable-and-use-web-search
- https://help-lb.openai.com/en/articles/10169521-projects-in-chatgpt
- https://help-lb.openai.com/en/articles/20001278-creating-and-editing-documents-spreadsheets-and-presentations-with-chatgpt-work
- https://help-lb.openai.com/en/articles/8437071-data-analysis-with-chatgpt
- https://help-lb.openai.com/en/articles/9237897-searching-the-web-with-chatgpt
- https://learn.microsoft.com/en-us/microsoft-365-copilot/extensibility/agent-builder-add-knowledge
- https://learn.microsoft.com/en-us/microsoft-365-copilot/extensibility/agent-builder-build-agents
- https://learn.microsoft.com/en-us/microsoft-365-copilot/extensibility/agent-builder-share-manage-agents
- https://learn.microsoft.com/microsoft-365-copilot/extensibility/code-interpreter
- https://learn.microsoft.com/en-us/microsoft-365-copilot/extensibility/prerequisites
- https://support.google.com/gemini?p=pn_skills
- https://workspaceupdates.googleblog.com/2026/10/an-easier-way-to-customize-how-gemini-works-for-you.html
- https://support.google.com/gemini/answer/18560919
- https://support.google.com/docs/answer/9331167
- https://arxiv.org/abs/2603.11821
- https://econpapers.repec.org/RePEc:bla:jomstd:v:63:y:2026:i:2:p:399-437
- https://www.theregister.com/2025/08/22/commonwealth_ban_chatbot_fail_rehiring/
- https://ia.acs.org.au/article/2025/cba-reverses-ai-driven-job-cuts--admits--error-.html
