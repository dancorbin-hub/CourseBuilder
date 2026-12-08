# Verifier report: module 2 (Mode 3)

- Course: `product-strategy-and-planning`. Files checked: `modules/m2/module.md`, `modules/m2/kit/lab-2/` and `modules/m2/kit/kit-m3/` (READMEs and character counts), `modules/m2/card-test.md` (labels only).
- Verifier run: 2026-12-08. All checks in this report are dated 2026-12-08.
- Scope (role Mode 3): claims and statistics not already verified in `research/evidence-ledger.yaml` or `research/platform-matrix.yaml`, how the module words the verified ones, and every screen name and feature on the 4 step cards, the Copilot no-license box, the Google Sheet option, the pass conditions, the stretch and the log save card. Module 2 has no connector lane (Gate 2 late item 14).
- Method: Claude Help Center pages loaded with curl (page metadata `dateModified` read). Other pages loaded with WebFetch (curl is blocked for OpenAI hosts). Some WebFetch results came from a stored copy; the retrieval date is in the note. Shared with the module 3 run: 19 WebFetch calls, 5 curl page loads, 1 web search.
- Files changed: this report only. No module file, `spec.yaml`, ledger or platform matrix change. Proposed rows are in section 8.

## 1. Result summary

| Area | Rows | Verified | Partly verified | Not verified | Wrong | Not in scope |
| --- | --- | --- | --- | --- | --- | --- |
| Claims and statistics (section 2) | 22 | 13 | 6 | 1 | 0 | 2 |
| Screen names and features (section 3) | 41 | 25 | 14 | 2 | 0 | 0 |

Card check dates: every card says 2026-11-27. That is 11 days old. Pass (30-day rule). Cited rows with older check dates also pass: cg-03 (2026-11-20, 18 days), gm-02 and gm-06 (2026-11-20, rechecked today). cg-03 fails the rule on 2026-12-20 if it is not rechecked.

Must-fix: 0. Should-fix: 6. Dan decides: 4.

## 2. Claims and statistics

| Id | Where | Claim | Result | Note |
| --- | --- | --- | --- | --- |
| C01 | 2.2 talk | N21: "60.2% of nearly 250 product professionals named 'leadership escalations or new directives' as a factor that most often overrides their prioritization framework. They could pick more than one answer." Fieldwork Q4 2025, ProductPlan sponsored | verified | Primary PDF reopened (stored copy 2026-12-07). Question: "What factors most often override your prioritization framework?" Label: "Leadership escalations or new directives", 60.2%. "N.B. Respondents could select multiple options." "In Q4 2025, we surveyed nearly 250 product professionals." Ledger `gate_3_use` names module 1 only (F4) |
| C02 | 2.2 talk | One guide for internal tools PMs: "even a no is better than silence" | verified | W29 (IdeaPlan, 2026-03-14), verified at Gate 1. Weak publisher, no named author (Gate 1 note) |
| C03 | 2.2 slide line 1, talk | Requests arrive from sales, executives, customers, support and internal teams (many channels) | partly verified | One source family (N9). Gate 1 verifier: "many channels" has 1 source. Also a plain description of the workflow (D1) |
| C04 | 2.2 slide line 2, talk | Every requester thinks theirs is the most urgent | partly verified | One source (W29). Gate 1 verifier listed it as single source (D1) |
| C05 | 2.2 slide line 3, talk | The loudest voice wins | verified | 2 families: W29; W25 with W27 (Gate 1, 2026-11-26) |
| C06 | 2.2 slide line 3, talk | Decisions get reopened | partly verified | W25 only. W29 is close ("roadmap shifts overnight"). Gate 1: "1 source, near 2" (D1) |
| C07 | 2.2 slide line 4, talk | Requesters hear silence, not a reason | verified | 2 families: W29; N9 (Gate 1) |
| C08 | 2.2 talk | Past decisions are hard to find, said as an assumption | verified | No source exists. The talk track says "our assumption, not a fact", as the Gate 1 verifier asked |
| C09 | 2.3 slide, talk | E1: randomized trial; agent's lean moved the final recommendation 54% vs 36%; vendor study of its own model; one task; about 50 analysts | verified | Ledger E1 (opened 2026-11-22). 50 analyzed with the agent. Wording matches spec `voice.claims_on_slides` |
| C10 | 2.3 talk | Most repeated the agent's arguments; few said the agent shaped their view; more experience did not protect them; the authors made the lean stronger than in normal use | verified | E1: 77% repeated, 15% credited the agent, experience did not predict deference, "lean was made stronger than in real use" |
| C11 | 2.3 talk | "Anthropic's research team published a randomized trial in 2026" | verified | E1: Anthropic Alignment team, 2026-10-27 |
| C12 | 2.4 talk | Problem backlog review: "Many teams do it about once a quarter" | not verified | No source in the ledger or workflows. It comes from Dan's Gate 2 cadence decision. Say it as practice advice or add a source (D2) |
| C13 | 2.4 talk | "Review it every week and the team gets whiplash" | not in scope | Dan's SME view (Gate 2 cadence rows). Not a research claim |
| C14 | 2.4 talk | W30: one customer's special request can add a new part variant, "with its own tooling and supply cost" | partly verified | Umbrex page reopened (modified 2026-04-20): a new "bracket, connector, housing, coating, or software variant for a customer request"; the bill of materials becomes "harder to source or support economically". The page does not mention tooling. "Tooling" goes past the source (F1) |
| C15 | 2.9 talk; section 4 data safety | "The request decision log ... keeps data longer than a one-off prompt" | partly verified | Text comes from the approved spec (`data_safety_note`, line 161; m2 `data_safety`). Knowledge files persist and feed every run (CL-A, CG-A). But chats and memory also keep one-off prompts (CL-A memory section; cg-14). Same class of issue as module 1 M2, softer wording (D3) |
| C16 | 2.8 talk | A roadmap timeframe is direction; in a customer reply it reads like a promise | not in scope | PM guidance from the spec reply rules, not a research claim |
| C17 | Section 8 | Character counts: 1,495; 7,124; 2,338; 2,690; 1,365; 2,770; 2,795; 2,959; 7,346 | verified | Python `len` run 2026-12-08: all match |
| C18 | Section 8, Copilot card | Instructions limit 8,000 characters | verified | MB-B (Build agents, 2026-11-16): "Character limit of 8,000 characters" |
| C19 | Copilot card notes | Copilot does not take `.md` or CSV as knowledge | verified | MB-A (2026-11-20) table: .doc, .docx, .html (SharePoint only), .pdf, .ppt, .pptx, .txt, .xls, .xlsx |
| C20 | Copilot card notes, section 9 | Copilot keeps files for the session only | verified | MB-D (2026-11-16): "available for download during the active session only" |
| C21 | Gemini card | Canvas and Deep Research do not work in skills; Gems are now skills | partly verified | GM-D reopened (stored copy 2026-12-08): both tools listed as not working with skills. Personal Gems removed 2026-12-17; Workspace business March 2027. Page undated (gm-06, gm-02) |
| C22 | Section 8 | Course limit 20 files on ChatGPT Plus and Copilot | verified | Conservative. CG-A today: Go and Plus 25 files per project. cg-03 says Plus 20. mb-02: 20. A course limit of 20 fits both |

## 3. Screen names and features

Rule: 1 dated vendor doc per screen name, checked within 30 days.

Vendor docs used:

| Doc | URL | Date |
| --- | --- | --- |
| CL-A | https://support.claude.com/en/articles/9519177-how-can-i-create-and-manage-projects | dateModified 2026-12-07 |
| CL-B | https://support.claude.com/en/articles/12111783-create-and-edit-files-with-claude | dateModified 2026-12-01 |
| CL-C | https://support.claude.com/en/articles/8241126-upload-files-to-claude | dateModified 2026-12-04 |
| CL-D | https://support.claude.com/en/articles/9517075-what-are-projects | dateModified 2026-11-30 |
| CG-A | https://help-lb.openai.com/en/articles/10169521-projects-in-chatgpt | approx 2026-12-01 ("Updated: 7 days ago") |
| MB-A | https://learn.microsoft.com/en-us/microsoft-365-copilot/extensibility/agent-builder-add-knowledge | 2026-11-20 (stored copy 2026-12-06) |
| MB-B | https://learn.microsoft.com/en-us/microsoft-365-copilot/extensibility/agent-builder-build-agents | 2026-11-16 (stored copy 2026-12-06) |
| MB-C | https://learn.microsoft.com/en-us/microsoft-365-copilot/extensibility/agent-builder-share-manage-agents | 2026-11-16 (stored copy 2026-12-07) |
| MB-D | https://learn.microsoft.com/microsoft-365-copilot/extensibility/code-interpreter | 2026-11-16 (stored copy 2026-12-07) |
| MB-E | https://learn.microsoft.com/en-us/microsoft-365-copilot/extensibility/prerequisites | 2026-11-16 (stored copy 2026-12-06) |
| GM-A | https://support.google.com/gemini?p=pn_skills | no date on page |
| GM-B | https://workspaceupdates.googleblog.com/2026/10/an-easier-way-to-customize-how-gemini-works-for-you.html | 2026-10-21 |
| GM-C | blog.google, "Let skills in Gemini tackle your most repetitive tasks" (carried, module 1 check 2026-11-27) | 2026-09-30 |
| GM-D | https://support.google.com/gemini/answer/18560919 | no date on page (stored copy 2026-12-08) |
| GS-A | https://support.google.com/docs/answer/9331167 | no date on page (stored copy 2026-12-04) |

| Id | Platform | Name or feature on the card | Result | Doc | Matrix row | Note |
| --- | --- | --- | --- | --- | --- | --- |
| S01 | Claude | **Projects** (demo step 1) | verified | CL-A | cl-ui-09 | "click 'Projects'" |
| S02 | Claude | **+** in project knowledge (step 1, demo step 2, log save) | verified | CL-A | cl-ui-09 | "Click on the '+' button to add content to the project" |
| S03 | Claude | Project instructions, "My rules" (step 4) | verified | CL-A | cl-ui-09 | "Set project instructions" |
| S04 | Claude | **Save instructions** (header) | verified | CL-A | cl-ui-09 | Quoted |
| S05 | Claude | New project chat (step 2, pass condition) | partly verified | CL-A | cl-ui-09 | "initiate chats with Claude within the project". No control name. Plain words. OK |
| S06 | Claude | Send the batch file in chat (step 2) | verified | CL-C | cl-up-10 | "+" then "Add files or photos". Card uses plain words. OK |
| S07 | Claude | `.xlsx` upload needs code execution; CSV copy works | verified | CL-C | cl-up-10 | "You must enable code execution and file creation in your account to upload XLSX files." CSV listed |
| S08 | Claude | `job-card-requests.md` in project knowledge | partly verified | CL-C | cl-up-10 | `.md` is not in the CL-C document list (PDF, DOCX, CSV, TXT, HTML, ODT, RTF, EPUB, JSON, XLSX). Module 1 also loads `.md` files. The card test has not run yet. The `.txt` copy is in the kit. Card test (F5) |
| S09 | Claude | Download the full log from the step 6 answer (log save) | verified | CL-B | cl-fo-06 | "Claude will generate the file, which you can then download directly from the conversation" |
| S10 | Claude | Delete the old log in project knowledge (log save) | not verified | none | cl-ui-09 | Still not on CL-A (2026-12-07). Plain words (D4) |
| S11 | Claude | New version of projects (one conversation) | partly verified | CL-D, CL-A | cl-pj-11 | No note on the m2 card. CL-D now: on Team and Enterprise the new version is on where owners allow it; Pro, Max, Ultra moves continue. Steps 2 and 6 ("new project chat", "same chat") do not fit it (F2) |
| S12 | ChatGPT | Add to the project files (step 1) | verified | CG-A | cg-ui-09 | Upload files to the project. No button name. Plain words. OK |
| S13 | ChatGPT | **Project settings** (step 4, pass condition) | verified | CG-A | cg-ui-09 | "select the more options menu (•••) in the upper-right corner, and select Project settings". Field "Instructions" |
| S14 | ChatGPT | **Default memory**, not **Project-only memory** | verified | CG-A | cg-ui-15 | Both labels quoted. "Changes may take a few hours to take effect" |
| S15 | ChatGPT | New project chat (step 2) | verified | CG-A | cg-ui-09 | New on the page: "start a new chat in the project instead". Closes the module 1 D2 item for ChatGPT |
| S16 | ChatGPT | New chat outside the project; paste the brief; attach 4 files (pass condition) | partly verified | CG-A | cg-01 | Generic chat actions. No label used. OK |
| S17 | ChatGPT | Project sources list: open, delete; add the new file (log save) | verified | CG-A | cg-ui-09 | "open it from the project sources list to preview, download, or delete it" |
| S18 | ChatGPT | "File upload limits" (header, cg-03) | partly verified | not reopened | cg-03 | Checked 2026-11-20 (18 days). Pass. Conflict with cg-01 (Plus 20 or 25) stands. No card step depends on it |
| S19 | Copilot | **All agents**, **...**, **Edit** (header) | verified | MB-C | mb-ui-13 | "Select All agents in the left pane"; "Choose Edit (the pencil icon) from the More ellipses (...) menu" |
| S20 | Copilot | **Create** the first time | verified | MB-C | mb-ui-13 | "select Create". Position not stated |
| S21 | Copilot | **Update** after each change | verified | MB-C | mb-ui-13 | "choose Update in the top right corner" |
| S22 | Copilot | **Configure** (step 1, log save) | verified | MB-B, MB-A | mb-ui-12 | "Agent Builder opens the Configure tab" |
| S23 | Copilot | **Knowledge** (step 1) | verified | MB-A | mb-ui-12 | "In the Knowledge section" |
| S24 | Copilot | **Upload** (step 1, log save) | verified | MB-A | mb-ui-12 | "Upload - Upload files directly from your device" |
| S25 | Copilot | **Instructions** (step 4, no-license box) | verified | MB-B | mb-ui-12 | Fields table |
| S26 | Copilot | `.txt` job card and `.xlsx` sheets as knowledge | verified | MB-A | mb-14 | File type table. "data is in one sheet within a workbook" |
| S27 | Copilot | **X**, then **Remove** (log save) | verified | MB-A | mb-ui-12 | "choose the X next to the file, and choose Remove" |
| S28 | Copilot | New chat with the agent; send `m2-requests-batch-1.xlsx` in chat (step 2, pass condition) | partly verified | MB-D | mb-ui-14 | MB-D: "Users can also upload data files" (Excel, CSV/TSV, TXT). No control name, no agent chat steps. Card test (G2-PF-02) |
| S29 | Copilot | No license or billing: agent cannot read Knowledge files | verified | MB-E | mb-03 | Table: "Embedded file content" not in Copilot Chat without billing. Instructions work. Page date 2026-11-16 (row says 2026-11-06) |
| S30 | Copilot | Download the new log in the same session | verified | MB-D | mb-11 | Session-only download quoted |
| S31 | Copilot | If a chat upload fails, paste the CSV text | partly verified | none | none | Plain chat action. Fixed after module 1 F10. OK |
| S32 | Gemini | **Customize**, then **Skills** (header) | verified | GM-B | gm-ui-11 | "open the left navigation menu and select Customize". GM-A agrees |
| S33 | Gemini | No **Customize**? Select **More** first | partly verified | GM-A | gm-ui-10 | Matches. Undated |
| S34 | Gemini | **Add**, **images or files**, **Upload** (step 1) | partly verified | GM-A | gm-ui-10 | Matches. Undated. Module 1 M3 fix is in place |
| S35 | Gemini | **Save** after each change | partly verified | GM-A | gm-ui-10 | "When editing, click Save". Undated |
| S36 | Gemini | **/** and the skill name in chat (steps 2, 6) | verified | GM-C, GM-A | gm-ui-10 | Dated by GM-C. GM-A also names **@** |
| S37 | Gemini | Skill instructions, "My rules" (step 4) | partly verified | GM-A | gm-ui-10 | "Instructions" field. Undated |
| S38 | Gemini | **More**, then **Replace file**, or upload the whole skill again (log save, notes) | partly verified | GM-A | gm-ui-10 | Both paths on the page. Undated |
| S39 | Gemini | `.md`, `.xlsx`, `.csv` files in a skill | partly verified | GM-A | gm-14 | `.csv` and `.xlsx` under spreadsheets; `.md` and `.txt` under documents. Undated |
| S40 | Google Sheets | Download a Sheet as `.xlsx` or CSV (Google Sheet option, Gemini log save) | partly verified | GS-A | none | GS-A: "In Sheets, click File and then Download as", Excel and CSV listed. Undated. Plain words on the card. OK |
| S41 | Google Sheets | Template "make a copy" link (question 2) | not verified | none | none | GS-A does not cover Make a copy. Template does not exist yet. Card test (F6) |

## 4. Must-fix list

None.

## 5. Should-fix list

| # | Where | Item |
| --- | --- | --- |
| F1 | 2.4 talk track | W30 does not mention tooling. Suggest: "A consulting firm notes that one customer's special request can add a new part variant. Over time, parts get harder to source and support." |
| F2 | Claude card notes; section 9 failures table | Add the new-version recovery that module 3 has, without the word "Library" (see module 3 M1). For example: "Your project opens as one conversation? Send each run as a new message in the project. Say 'Use only the files in this message.'" Steps 2 and 6 rely on chats that the new version does not have (S11) |
| F3 | All 4 card headers | Update the vendor doc dates. CL-A dateModified 2026-12-07; "Upload files to Claude" dateModified 2026-12-04 (card says 2026-07-23); CG-A approx 2026-12-01; Add knowledge 2026-11-20 (card says 2026-11-16). Labels did not change. New check date 2026-12-08. Also update section 1 "Information only": labels rechecked 2026-12-08 |
| F4 | `research/evidence-ledger.yaml` N21 | Add module 2 to `gate_3_use` (module question 5 and change 6). Proposed text in section 8 |
| F5 | Claude card, card test | `.md` is not on the Claude upload page list (S08). Add to the card test: "`.md` job card adds to project knowledge." Fallback: the `.txt` copy. Add one line to the card notes: "If the `.md` file will not add, use the `.txt` copy." |
| F6 | Card test | Check the Google Sheet template "make a copy" link and the download as `.xlsx` and CSV (S40, S41). `card-test.md` already has the download row |


## 6. Dan decides

| # | Item | Recommendation |
| --- | --- | --- |
| D1 | Slide 2.2 lines 1, 2 and the "reopened" half of line 3 rest on one source family each (C03, C04, C06). The Gate 1 verifier recorded this. Line 4 and "loudest voice" have 2 families | Keep. They describe the workflow and the row's bottleneck that Dan approved at Gate 1. Or soften line 2: "Many requesters think theirs is the most urgent." |
| D2 | 2.4 talk track: "Many teams do it about once a quarter" has no source (C12) | Say it as advice: "A common choice is once a quarter." Dan, as SME, owns the cadence point |
| D3 | "Keeps data longer than a one-off prompt" (C15) is spec text. Chats and memory also keep data | Keep the spec text for now. Or change the spec line to: "The log stays in the agent and feeds every run. Decide what it keeps." This needs a spec change (Dan's yes) |
| D4 | Plain-word steps with no vendor doc: Claude delete a knowledge file (S10) | Keep as plain words. The card test confirms. Same as module 1 D2 |

## 7. Card test items from this check

1. Claude: the `.md` job card adds to project knowledge (S08).
2. Claude: a learner on the new version of projects can run steps 2 and 6 (S11).
3. Copilot: `m2-requests-batch-1.xlsx` uploads in the agent chat (S28, G2-PF-02).
4. Gemini: **More**, **Replace file** works for the log, or a whole-skill upload is needed (S38).
5. Google Sheet template: make a copy, then download as `.xlsx` and CSV (S40, S41).

## 8. Proposed ledger and platform matrix rows

Not written. Each needs the research owner and Dan's yes.

| File | Row | Proposed change |
| --- | --- | --- |
| `evidence-ledger.yaml` | N21 `gate_3_use` | Add: "Module 2, slide 2.2 talk track only: 60.2% name 'leadership escalations or new directives' (multi-select; question 'What factors most often override your prioritization framework?'). Say 'fieldwork Q4 2025' and the sponsor. Rechecked 2026-12-08" |
| `evidence-ledger.yaml` | W30 (copy from `rerun-replacement-02.yaml` if module 2 keeps it) | Note: "Page does not mention tooling. Use 'harder to source and support'. Rechecked 2026-12-08 (modified 2026-04-20)" |
| `platform-matrix.yaml` | cl-ui-09 | `recheck_2026_12_08`: "curl, dateModified 2026-12-07T22:43:03Z. Labels unchanged. New: 'This article describes classic projects'; 'If you see Project coordinator, turn it off to create a classic project.' Delete a knowledge file still not described" |
| `platform-matrix.yaml` | cl-up-10 | `recheck_2026_12_08`: "dateModified 2026-12-04. Chat upload: '+' then 'Add files or photos'. Document list: PDF, DOCX, CSV, TXT, HTML, ODT, RTF, EPUB, JSON, XLSX. .md not listed. Limits unchanged (500 MB chat, 30 MB project)" |
| `platform-matrix.yaml` | cl-pj-11 | `recheck_2026_12_08`: "dateModified 2026-11-30. The file area is now 'Context', not 'Library'. Also in beta on Team and Enterprise where owners turn it on; a 'Project coordinator' switch shows at New project. Team and Enterprise existing projects stay classic unless the creator upgrades" |
| `platform-matrix.yaml` | cl-fo-06, cl-ui-10 | `recheck_2026_12_08`: "dateModified 2026-12-01. Settings > Capabilities, 'Code execution and file creation (called Create and edit files in the updated Settings layout)', Organization settings > Capabilities quoted. Download from the conversation quoted" |
| `platform-matrix.yaml` | cg-ui-09, cg-ui-15, cg-14 | `recheck_2026_12_08`: "WebFetch, 'Updated: 7 days ago' (approx 2026-12-01). Labels unchanged. New: 'start a new chat in the project instead'. Plus 25 files per project" |
| `platform-matrix.yaml` | mb-ui-12, mb-12, mb-14 | `recheck_2026_12_08`: "Add knowledge page last updated 2026-11-20 (stored copy 2026-12-06). Upload, X then Remove, file table, one-sheet guidance quoted. Manual path now reads 'choose New agent ... and choose Skip' (Build agents page still says Skip to configure)" |
| `platform-matrix.yaml` | mb-ui-13, mb-11, mb-ui-15 | `recheck_2026_12_08`: "Share and manage, code interpreter and Build agents pages last updated 2026-11-16. Labels and session-only download unchanged. Toggle conflict unchanged" |
| `platform-matrix.yaml` | mb-03 | `recheck_2026_12_08`: "Prerequisites page last updated 2026-11-16 (row says 2026-11-06). Instructions, code interpreter, web search in all 3 states; embedded file content not in Copilot Chat without billing" |
| `platform-matrix.yaml` | gm-ui-10, gm-14, gm-02, gm-06 | `recheck_2026_12_08`: "Still undated. Labels unchanged. .md and .txt listed as supported skill files. Canvas and Deep research do not work with skills. Personal Gems removed 2026-12-17" |
| `platform-matrix.yaml` | new gs-ui-01 | Google Sheets download: "File, then Download as" (Excel, CSV). URL https://support.google.com/docs/answer/9331167. Undated. Status partly verified. Make a copy not covered |

## 9. Gaps

- No dated Google doc names the Gemini skill labels (create, add, upload, save, replace). Same as module 1.
- No Microsoft doc gives steps to upload a file in a chat with an Agent Builder agent.
- No dated Google doc for Google Sheets "Make a copy" or "Download as".
- No source for a typical problem backlog review cadence (C12).

## 10. Sources opened

- https://support.claude.com/en/articles/9519177-how-can-i-create-and-manage-projects
- https://support.claude.com/en/articles/12111783-create-and-edit-files-with-claude
- https://support.claude.com/en/articles/8241126-upload-files-to-claude
- https://support.claude.com/en/articles/9517075-what-are-projects
- https://help-lb.openai.com/en/articles/10169521-projects-in-chatgpt
- https://learn.microsoft.com/en-us/microsoft-365-copilot/extensibility/agent-builder-add-knowledge
- https://learn.microsoft.com/en-us/microsoft-365-copilot/extensibility/agent-builder-build-agents
- https://learn.microsoft.com/en-us/microsoft-365-copilot/extensibility/agent-builder-share-manage-agents
- https://learn.microsoft.com/microsoft-365-copilot/extensibility/code-interpreter
- https://learn.microsoft.com/en-us/microsoft-365-copilot/extensibility/prerequisites
- https://support.google.com/gemini?p=pn_skills
- https://workspaceupdates.googleblog.com/2026/10/an-easier-way-to-customize-how-gemini-works-for-you.html
- https://support.google.com/gemini/answer/18560919
- https://support.google.com/docs/answer/9331167
- https://3434168.fs1.hubspotusercontent-na1.net/hubfs/3434168/SPM26/State%20of%20Product%20Management%202026_Final.pdf
- https://umbrex.com/resources/the-sku-rationalization-playbook/sku-rationalization-in-industrial-manufacturing/
