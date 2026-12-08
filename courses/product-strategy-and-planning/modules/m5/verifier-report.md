# Verifier report: module 5 and course close (Mode 3)

- Course: `product-strategy-and-planning`. Files checked: `modules/m5/module.md` (module 5 and section 10, course close), `modules/m5/card-test.md` (labels only), `modules/m5/kit/lab-5/` and `modules/m5/kit/kit-final/` (character counts and copies).
- Verifier run: 2026-12-08. All checks in this report are dated 2026-12-08.
- Scope (role Mode 3): claims and statistics not already verified at Gate 1 or in the module 1 check, and every screen name and feature on the 4 step cards, the 4 connector lane cards, the stretch lines, the demo script and the course close.
- Method: Claude Help Center pages loaded with curl (page metadata `dateModified` read). Other pages loaded with WebFetch. Shared with the module 4 run: 5 curl page loads, 9 vendor WebFetch calls. No extra search for module 5.
- Files changed: this report only. No module file, `spec.yaml`, ledger or matrix change. Proposed rows are in section 8.

## 1. Result summary

| Area | Rows | Verified | Partly verified | Not verified | Wrong | Not in scope |
| --- | --- | --- | --- | --- | --- | --- |
| Claims and statistics (section 2) | 22 | 11 | 5 | 1 | 2 | 3 |
| Screen names and features (section 3) | 34 | 21 | 12 | 1 | 0 | 0 |

Card check dates: every card says 2026-12-08 (builder). That is 0 days old. Pass (30-day rule). This recheck found the labels unchanged. Some doc dates on the card headers have moved (F1).

Must-fix: 2 items (section 4). Should-fix: 8. Dan decides: 2.

## 2. Claims and statistics

| Id | Where | Claim | Result | Note |
| --- | --- | --- | --- | --- |
| C01 | 5.2 slide line 1 | "After approval, few teams compare results with the business case baseline." | not verified | W23 lists "no comparison to the business case baseline" as a warning sign. It gives no frequency. No source says "few teams". The same words are in the approved spec bottleneck (spec line 868). See M1 |
| C02 | 5.2 talk | "In many companies, nobody does." | partly verified | Same gap as C01. It is said as a question to the room first, so it reads as opinion. See M1 |
| C03 | 5.2 talk | The New Zealand Treasury publishes review guidance for digital and equipment investments | verified | W23 (Gate 1, opened 2026-11-22): NZ Treasury, October 2026. Scope "digital, equipment, change" confirmed |
| C04 | 5.2 slide line 3, talk | Warning signs: output measures that only show delivery, old or weak evidence, reports with no action, no comparison to the baseline | verified | W23 claim, word for word in meaning. The slide uses 3 of the 6 signs |
| C05 | 5.2 talk | "Portfolio software vendors describe the same pattern in their own surveys: leaders rely on manual status updates." | partly verified | One vendor study only: W1 and W2 are one Atlassian study (83% rely on manual status updates and personal judgment). "Vendors" and "surveys" go past the source. See F2 |
| C06 | 5.2 talk | "We have no product-team study on this. So no statistic today." | verified | Matches `gaps.md` and the sp-wf-10 open gap |
| C07 | 5.3 talk | Outcome and output definitions | not in scope | Spec glossary. Course definition, not a factual claim |
| C08 | 5.6 talk, cards | "Some platforms have schedules. None is verified for this course yet." | verified | Matrix: cl-sc-07, cg-06, mb-06, mb-07, gm-07, gm-08 are all "not verified". Correct as worded |
| C09 | ChatGPT card notes | "For a sheet file with formulas, ChatGPT Work must be on your plan. Work does not run in a project with project-only memory." | verified | Projects page (approx 2026-12-01): "ChatGPT Work is not available in the project". cg-10 (checked 2026-11-22, 16 days): formulas in .xlsx |
| C10 | Claude card notes | Turn on **Code execution and file creation** (or **Create and edit files**) in **Settings**, then **Capabilities** | verified | Files page (dateModified 2026-12-01): quoted, Free, Pro, Max, Ultra. Team and Enterprise: Organization settings > Capabilities |
| C11 | Copilot card notes, failures table | Copilot keeps output files for the session only; `.md` and CSV not taken as knowledge | verified | Code interpreter page (2026-11-16). Add knowledge page (2026-11-20) |
| C12 | Copilot no-license box | "Your agent cannot read Knowledge files." | verified | mb-03 (2026-11-06, checked 2026-11-20, 18 days) |
| C13 | Gemini card, failures table | Canvas and Deep Research do not work in skills. Upload the whole skill again to update files | partly verified | Gems page ("Starting in November 2026") and skills page (undated). Month only, or no date |
| C14 | ChatGPT connector lane | "The vendor doc does not say which plans have apps such as Google Drive." | verified | Connected apps page ("Updated: yesterday", approx 2026-12-07): "App availability depends on the app, your ChatGPT plan, region, workspace, role, model, and the ChatGPT interface you use." No plan list |
| C15 | Gemini connector lane | "Drive files update live, so next month's run reads the new export." | partly verified | GM-D (2026-11-16): "Drive files and Notebooks update in real time so your skill always works from the latest version." The second half goes past: a new monthly export is a new file, which the skill does not have. Only the same Drive file updates. See F4 |
| C16 | Copilot connector lane | "license or billing only" | partly verified | mb-03 names SharePoint and Copilot connectors as license or billing features. OneDrive is not named on that row. The Add knowledge page refers to licensing in general only |
| C17 | Section 1, start state, section 8 | Brief v5 is 3,733 characters | wrong | Python `len`, 2026-12-08: `modules/m4/kit/kit-m5/brief-v5.md` is 3,732. The fallback sum line in section 8 already says 3,732. Small, but the module gives two numbers. See F6 |
| C18 | Header, section 1 "Start state", question 6, section 8 | "Brief v6 and both Copilot fallback texts now use the module 4 brief v5 text." Kit-final job cards are "copies of kit-m5" | wrong | Checked line by line. Brief v6 and both fallback texts differ from kit-m5 `brief-v5.md` in 2 lines: the "only order" line (v6: "You may write only two orders ... order by swing ...") and request rule 2 (v6 drops "(the Larkspan PM's choice; on your own work, write yours)"). Module 3's `brief-v4.md` has the kit-m5 wording. Also `kit-final/job-card-business-case.md` (1,499) differs from `kit-m5/job-card-business-case.md` (1,500) in 3 lines. Other kit-final job cards, `business-case.md` and `strategy-okrs-kpis.md` match. See M2 |
| C19 | Section 8 | Other character counts | verified | `job-card-outcomes` 1,495; lab 5 fallback 6,325; brief v6 4,187; kit-final fallback 6,801; `job-card-requests` 1,495; `job-card-roadmap` 1,932; `business-case.txt` 2,795. All under 8,000 (MB-A, 2026-11-16) |
| C20 | 5.10, 5.13, section 6 | Case figures (PX-1, PX-2, gaps, USD 412,000) | not in scope | Fictional case data |
| C21 | Course close C.1 to C.4 | No factual claims or statistics | not in scope | Recap and Monday plan only. C.3 and C.4 name no platform feature beyond the 4 instruction fields (section 3, S33) |
| C22 | 5.8 data box, data check card | Health care outcome data can hold patient data | verified | Course data safety rule (spec `data_safety_note`). Plain fact. No fix |

## 3. Screen names and features

Rule: 1 dated vendor doc per screen name, checked within 30 days.

Vendor docs used (all opened 2026-12-08). Same table as the module 4 report, section 3:

| Doc | URL | Date |
| --- | --- | --- |
| CL-A | https://support.claude.com/en/articles/9519177-how-can-i-create-and-manage-projects | dateModified 2026-12-07 |
| CL-B | https://support.claude.com/en/articles/12111783-create-and-edit-files-with-claude | dateModified 2026-12-01 |
| CL-D | https://support.claude.com/en/articles/9517075-what-are-projects | dateModified 2026-11-30 |
| CL-E | https://support.claude.com/en/articles/10166901-use-google-workspace-connectors | dateModified 2026-12-06 |
| CL-F | https://support.claude.com/en/articles/11176164-use-connectors-to-extend-claude-s-capabilities | dateModified 2026-12-07 |
| CG-A | https://help-lb.openai.com/en/articles/10169521-projects-in-chatgpt | approx 2026-12-01 ("Updated: 7 days ago") |
| CG-B | https://help-lb.openai.com/en/articles/11487775 (Connected apps in ChatGPT) | approx 2026-12-07 ("Updated: yesterday") |
| CG-C | https://help-lb.openai.com/en/articles/20001278-creating-and-editing-documents-spreadsheets-and-presentations-with-chatgpt-work | approx 2026-11-22 (checked 2026-11-22, 16 days; not reopened) |
| MB-A | https://learn.microsoft.com/en-us/microsoft-365-copilot/extensibility/agent-builder-build-agents | 2026-11-16 |
| MB-B | https://learn.microsoft.com/en-us/microsoft-365-copilot/extensibility/agent-builder-add-knowledge | 2026-11-20 |
| MB-C | https://learn.microsoft.com/en-us/microsoft-365-copilot/extensibility/agent-builder-share-manage-agents | 2026-11-16 |
| MB-D | https://learn.microsoft.com/microsoft-365-copilot/extensibility/code-interpreter | 2026-11-16 |
| GM-A | https://support.google.com/gemini?p=pn_skills | no date on page |
| GM-B | https://workspaceupdates.googleblog.com/2026/10/an-easier-way-to-customize-how-gemini-works-for-you.html | 2026-10-21 (checked 2026-11-27) |
| GM-D | https://workspaceupdates.googleblog.com/2026/11/share-skills-add-files-from-Drive-Notebook-Photos-to-skills-Gemini-app.html | 2026-11-16 |

| Id | Platform | Name or feature on the card | Result | Doc | Matrix row | Note |
| --- | --- | --- | --- | --- | --- | --- |
| S01 | Claude | **Projects** (demo) | verified | CL-A | cl-ui-09 | Quoted |
| S02 | Claude | **+** in project knowledge (step 1, demo) | verified | CL-A | cl-ui-09 | Quoted |
| S03 | Claude | **Save instructions** (header, demo, 5.11) | verified | CL-A | cl-ui-09 | Quoted |
| S04 | Claude | Project instructions, "My rules" (step 2) | verified | CL-A | cl-ui-09 | "Set project instructions" panel. Plain words on the card |
| S05 | Claude | New project chat (step 3, pass condition) | partly verified | CL-A | cl-ui-09 | No control name. Plain words (module 1 D2) |
| S06 | Claude | **Code execution and file creation** (**Create and edit files**), **Settings**, **Capabilities** | verified | CL-B | cl-ui-10 | Quoted |
| S07 | Claude | Connector lane: **+**, then **Add from Google Drive** | verified | CL-E | new row (section 8) | "Click the plus sign in the chat interface. Select 'Add from Google Drive.'" Available "for all users" |
| S08 | Claude | Connector lane: "Pick your two exports from an approved Drive folder" | partly verified | CL-E | new row | The page says "Search through your recently accessed documents or paste the document's URL". No folder browse. CSV is not named; the Drive connector reads "Sheets, Slides, PDFs, images, and MS Office files". See F3 |
| S09 | Claude | Connector lane: **Organization settings**, then **Connectors** (Team, Enterprise) | verified | CL-F | new row | "Navigate to Organization settings > Connectors." "an Owner or Primary Owner needs to enable them". The card says "an Owner". Close enough |
| S10 | Claude | Rebuild from kit-m5 (**+ New Project** via module 1 card) | partly verified | CL-A, CL-D | cl-ui-09 | Team and Enterprise with the beta show a **Project coordinator** switch. "Turn it off to create a classic project." Not on any card. See F5 |
| S11 | ChatGPT | **Project settings** (step 2, pass condition) | verified | CG-A | cg-ui-09 | Quoted, from "•••" |
| S12 | ChatGPT | **Default memory**, not **Project-only memory** (header) | verified | CG-A | cg-ui-15 | Both quoted |
| S13 | ChatGPT | Add files to the project files (step 1) | verified | CG-A | cg-ui-09 | Upload or paste. Plain words |
| S14 | ChatGPT | New project chat (step 3) | not verified | none | cg-ui-09 | No control named. Plain words (module 1 D2) |
| S15 | ChatGPT | New chat outside the project, paste the brief, attach 3 files (pass condition) | partly verified | CG-A | cg-01 | Generic chat actions. No label used. OK |
| S16 | ChatGPT | ChatGPT Work for a sheet file (notes) | partly verified | CG-A, CG-C | cg-14, cg-10 | Plan and memory rules verified. How Work starts in a project chat is not documented (same as module 1 S17) |
| S17 | ChatGPT | Connector lane: **+** in the chat, choose the app | verified | CG-B | new row | "select + and choose it from the available menu", or "@". Apps in projects: cg-14 (projects page) |
| S18 | ChatGPT | Connector lane: "Business or Enterprise: if your admin enabled an app" | verified | CG-B | new row | "In ChatGPT Business, many apps are enabled by default, but administrators can change workspace access." Enterprise starts "with a selected set of enabled apps" |
| S19 | Copilot | **All agents**, **...**, **Edit** (header) | verified | MB-C | mb-ui-13 | Quoted |
| S20 | Copilot | **Update** (header, 5.11) | verified | MB-C | mb-ui-13 | "choose Update in the top right corner" |
| S21 | Copilot | **Configure**, **Knowledge**, upload (step 1) | verified | MB-B | mb-ui-12 | Quoted. Last updated 2026-11-20 |
| S22 | Copilot | **Instructions** (step 2, no-license box) | verified | MB-A | mb-01 | 8,000 characters |
| S23 | Copilot | New chat, send exports and `outcome-sheet.xlsx` (step 3, pass condition) | partly verified | MB-A, MB-D | mb-ui-14 | Agent chat upload still not documented. Card test (G2-PF-02) |
| S24 | Copilot | "If you see **Create documents, charts, and code**, check that it is on." | partly verified | MB-A, MB-D | mb-ui-15 | Label quoted on MB-A. MB-D: "always enabled in Agent Builder". The card wording handles both (module 1 F1) |
| S25 | Copilot | Connector lane: On **Configure**, in **Knowledge**, add the OneDrive or SharePoint folder | partly verified | MB-B | mb-10 | Supported: "Enter a URL for a SharePoint site, folder, or file". OneDrive: "enter a shareable link to a file or folder". Or the **Attach cloud files** icon. Limits 100 SharePoint files, 50 OneDrive files. New files can take "up to several minutes". The card names no control for the add. License line: C16 |
| S26 | Gemini | **Customize**, then **Skills**; **More** if no Customize (header, notes) | verified | GM-B, GM-A | gm-ui-11 | Customize and Skills dated by GM-B. More from GM-A (undated, D1) |
| S27 | Gemini | **Add**, **images or files**, **Upload** (step 1) | partly verified | GM-A | gm-ui-10 | Matches. Undated (module 1 D7) |
| S28 | Gemini | Skill instructions (step 2) | partly verified | GM-A | gm-ui-10 | Field "Instructions". Undated |
| S29 | Gemini | **/** in chat (step 3, pass condition) | verified | GM-A, blog.google 2026-09-30 | gm-ui-10 | Quoted, with "@" for the updated shortcut |
| S30 | Gemini | **Save** (header, 5.11) | partly verified | GM-A | gm-ui-10 | Matches. Undated |
| S31 | Gemini | `outcome-sheet.xlsx` in a skill | partly verified | GM-A | gm-14 | ".csv, .ods, .xlsx" supported. Undated |
| S32 | Gemini | Connector lane: add the export from Google Drive to the skill files | verified | GM-D, GM-A | gm-05 | GM-D: "include files from Google Drive ... alongside files from your device". Available "to all Google Workspace customers and users with personal Google accounts". GM-A lists "Drive" as a source. No UI label on the card. Live update wording: C15 |
| S33 | All | Course close: copy the instructions text (Claude **Save instructions** field, ChatGPT **Project settings**, Copilot **Instructions**, Gemini skill instructions) | verified | CL-A, CG-A, MB-A, GM-A | cl-ui-09, cg-ui-09, mb-01, gm-ui-10 | Labels as above. Gemini undated. Note: the Claude field is the project instructions panel; **Save instructions** is its button, not the field. See F7 |
| S34 | All | Stretch lines: monthly schedule not verified (cl-sc-07, cg-06, mb-06, mb-07, gm-07, gm-08) | verified | matrix | as named | All 6 rows are "not verified". The cards claim nothing more |

## 4. Must-fix list

| # | Where | Problem | Fix |
| --- | --- | --- | --- |
| M1 | `module.md` slide 5.2 line 1 and its talk track ("In many companies, nobody does.") | Not verified (C01, C02). No source says few teams compare results with the baseline. W23 names it as a warning sign only. The same words are in the approved spec (line 868), so the spec change is Dan's call | Slide line 1: "A common warning sign: no comparison with the business case baseline." Talk: "Many teams never run that check. This guidance names it as a warning sign." If Dan keeps the spec words, record it as a Dan decision |
| M2 | `kit/kit-final/brief-v6.md` and `.txt`, `kit/lab-5/copilot-fallback-instructions-m5.txt`, `kit/kit-final/copilot-fallback-instructions-m5-v6.txt`, `kit/kit-final/job-card-business-case.md` and `.txt`; module header and section 1 "Start state" | Wrong (C18). The kit does not match what the module says. Brief v6 and both fallback texts use an older brief text in 2 lines. Kit-final `job-card-business-case` is not a copy of kit-m5. A learner who rebuilds from kit-final gets rules that differ from the module 4 brief | Rebuild brief v6 as kit-m5 `brief-v5.md` plus rules 6 and 7. Rebuild both fallback texts from it. Recopy `job-card-business-case` from kit-m5. Recount (question 6). Or, if the brief v6 lines are the newer text, module 3 and 4 must take them. The coordinator decides which version is current |

## 5. Should-fix list

| # | Where | Item |
| --- | --- | --- |
| F1 | Card header lines, "Check date and vendor doc" | Doc dates have moved: Claude projects page dateModified 2026-12-07 (card says 2026-11-06), files page 2026-12-01 (2026-11-24), connectors page dateModified 2026-12-06 ("Updated this week"). ChatGPT projects approx 2026-12-01 (approx 2026-11-27). ChatGPT connected apps approx 2026-12-07. Copilot "Add knowledge sources" 2026-11-20 (2026-11-16). Replace "(builder; verifier to recheck)" with "(verifier, 2026-12-08)" |
| F2 | 5.2 talk track | C05. Change to: "A portfolio software vendor describes the same pattern in its own survey: leaders rely on manual status updates." |
| F3 | Claude connector lane | S08. Change "Pick your two exports from an approved Drive folder" to "Search for each export by name, or paste its Drive link." Add to the card test: does **Add from Google Drive** offer a CSV file? |
| F4 | Gemini connector lane | C15. Change to: "Drive files update live. Put next month's numbers in the same Drive file, and the skill reads them." Also add from GM-D: "If you share the skill, share the Drive files too." |
| F5 | Rebuild path ("Rebuild it from kit-m5 first") on all Claude cards | S10. The rebuild card (`modules/m1/kit/kit-m1-template/README.md`, approved) needs: "If you see **Project coordinator**, turn it off." Ask Dan before the change. Same item as module 4 F3 |
| F6 | Section 1 "Start state", section 8 kit table, question 6 | C17. Brief v5 is 3,732, not 3,733. Use one number |
| F7 | Course close LD spec, "Steps per platform" | S33. "Claude **Save instructions** field" is a button name. Write "Claude project instructions". Same fix on C.3 talk if it says the field name |
| F8 | Copilot connector lane | C16 and S25. Write "license or billing" only for SharePoint. For OneDrive add "check with IT". Add the control name from MB-B: "enter the folder link, or select **Attach cloud files**" |

## 6. Dan decides

| # | Item | Recommendation |
| --- | --- | --- |
| D1 | Gemini labels from an undated page (S26 to S28, S30, S31) | Keep under module 1 D7, with the 2026-12-08 check date. The card test confirms |
| D2 | Connector lanes named per platform (question 3, option A). The docs now meet the spec naming rule for Claude (CL-E, CL-F), Copilot (MB-B) and Gemini (GM-D). ChatGPT names none, which matches CG-B | A, after F3, F4 and F8. Mark each lane "not tested by the course team", as drafted. Align module 4 (module 4 report D2) |

## 7. Card test items from this check

1. Copilot: `.xlsx` upload in the agent chat works, and code interpreter computes the gaps (S23, G2-PF-02).
2. Claude: **Add from Google Drive** offers a CSV export (S08).
3. Claude: on a Team or Enterprise plan with the beta, check what **+ New Project** shows (S10).
4. ChatGPT: ChatGPT Work makes the sheet file in a default-memory project chat (S16).
5. Gemini: `outcome-sheet.xlsx` adds to the skill (S31).

## 8. Proposed rows (not written; for the coordinator and Dan)

Platform matrix (`research/platform-matrix.yaml`). Module 4 report section 8 lists the rechecks of existing rows. New or changed rows for module 5:

| Row | Platform | Feature | Url | Source date | Status | Note |
| --- | --- | --- | --- | --- | --- | --- |
| cl-cn-12 (new) | claude | Google Workspace connectors. Drive in chat: + > "Add from Google Drive", search recent documents or paste a URL. Drive in project files: Files > + > "Drive", private projects only. All users. Team and Enterprise: Owner or Primary Owner enables first | https://support.claude.com/en/articles/10166901-use-google-workspace-connectors | 2026-12-06 (dateModified) | verified | Reads Sheets, Slides, PDFs, images, MS Office files. CSV not named. Data retrieved is stored with the chat on Anthropic servers. Connector lane only |
| cl-cn-13 (new) | claude | Organization enable path: Organization settings > Connectors > "Browse connectors" > "Add to your team" | https://support.claude.com/en/articles/11176164-use-connectors-to-extend-claude-s-capabilities | 2026-12-07 (dateModified) | verified | Each person still authenticates. Users can "Request" a connector |
| cg-cn-16 (new) | chatgpt | Connected apps. Settings > Plugins. In chat: + or @. Plans not stated. Business: many apps on by default. Enterprise and Edu: a selected set | https://help-lb.openai.com/en/articles/11487775 | approx 2026-12-07 ("Updated: yesterday") | verified (labels); plans not stated | Old mobile apps may show "Apps" not "Plugins". Page does not mention projects (see cg-14) |
| mb-10 (update) | copilot | SharePoint and OneDrive as knowledge. SharePoint site, folder or file URL. OneDrive shareable link to a file or folder. "Attach cloud files" icon. 100 SharePoint, 50 OneDrive files | https://learn.microsoft.com/en-us/microsoft-365-copilot/extensibility/agent-builder-add-knowledge | 2026-11-20 | verified (labels and limits); license partly verified | New files can take several minutes to appear. Renames and deletes are picked up. Restricted SharePoint Search blocks it. OneDrive license not named on mb-03 |
| gm-05 (update) | gemini | Drive files in a skill, live updates | https://workspaceupdates.googleblog.com/2026/11/share-skills-add-files-from-Drive-Notebook-Photos-to-skills-Gemini-app.html | 2026-11-16 | verified | "Drive files and Notebooks update in real time". All Workspace customers and personal accounts. Rollout from 2026-11-12, up to 15 days. 100 MB per skill. Share the Drive files with skill recipients. No UI label in the post; GM-A (undated) lists "Drive" |

Ledger: no new statistic in module 5. W1 and W23: no change. If Dan keeps 5.2 line 1 (M1), add a note to sp-wf-10 that "few teams" has no source.

## 9. Gaps

- No 2026 product-team source on how often teams compare results with the business case (C01). Recorded at Gate 1. Gap, not a failure.
- No Microsoft doc gives steps to upload a file in a chat with an Agent Builder agent (S23).
- No Claude doc says if **Add from Google Drive** lists CSV files (S08).
- No dated Google doc names the Gemini add, upload or save labels (D1).

## 10. Sources opened

Vendor docs: see section 3 table (all opened 2026-12-08, except CG-C and GM-B, checked within 30 days). Shared with `modules/m4/verifier-report.md`, section 10.
