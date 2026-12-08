# Verifier report: module 4 (Mode 3)

- Course: `product-strategy-and-planning`. Files checked: `modules/m4/module.md`, `modules/m4/card-test.md` (labels only), `modules/m4/kit/lab-4/` and `modules/m4/kit/kit-m5/` (character counts).
- Verifier run: 2026-12-08. All checks in this report are dated 2026-12-08.
- Scope (role Mode 3): claims and statistics not already verified at Gate 1 or in the module 1 check, the optional Apple Siri story slot, and every screen name and feature on the 4 step cards, the stretch cards, the connector lane card, the log save card and the demo script.
- Method: Claude Help Center pages loaded with curl (page metadata `dateModified` read). Other pages loaded with WebFetch. 4 curl page loads, 14 WebFetch calls, 3 web searches.
- Files changed: this report only. No module file, `spec.yaml`, ledger or matrix change. Proposed rows are in section 8.

## 1. Result summary

| Area | Rows | Verified | Partly verified | Not verified | Wrong | Not in scope |
| --- | --- | --- | --- | --- | --- | --- |
| Claims and statistics (section 2) | 26 | 16 | 5 | 1 | 1 | 3 |
| Screen names and features (section 3) | 36 | 23 | 10 | 2 | 1 | 0 |

Card check dates: every card says 2026-11-27. That is 11 days old. Pass (30-day rule). This recheck (2026-12-08) found the labels unchanged, except one Claude label (M2).

Must-fix: 2 items (section 4). Should-fix: 8. Dan decides: 3.

## 2. Claims and statistics

| Id | Where | Claim | Result | Note |
| --- | --- | --- | --- | --- |
| C01 | 4.2 slide line 1, talk | A roadmap that nobody governs becomes a historical record (W19) | verified | Reopened. Umbrex, last modified 2026-09-20: "A roadmap that is not actively governed quickly becomes a historical record rather than a management tool." Publisher is a network of independent management consultants, so "a consultancy playbook" is fair |
| C02 | 4.2 slide line 3 | Every change needs a decision log and one version of the plan (W19) | verified | Same page: "Decision logs should form part of the toolkit". Plans, budgets and customer communications "should be reconciled to the same version" |
| C03 | 4.2 slide line 2, talk | A roadmap vendor writes that the disclaimer goes, the expectation stays; sales and customer success act on implied dates (W20) | verified | Gate 1 verifier opened it (ProdPad, 2026-04-23). The claim words are confirmed. Only the W20 figures are not verified, and the module does not use them. Attributed to "a roadmap vendor", so one source is enough for the wording |
| C04 | 4.2 talk | "These are practitioner and vendor sources. There is no study behind them." | verified | Matches the ledger and `gaps.md` |
| C05 | 4.2 story | "At its 2024 developer conference, Apple showed a more personal Siri." | verified | MacRumors 2026-05-05: "shown off at WWDC 2024". TechCrunch 2026-05-06: Apple touted a more advanced Siri since it unveiled Apple Intelligence at WWDC 2024 |
| C06 | 4.2 story | "It used those features in iPhone 16 ads." | verified | MacRumors 2026-05-05: features "promoted in ads and videos when the iPhone 16 launched in September 2024". 9to5Mac 2025-03-07: the pulled iPhone 16 ad showed a personal-context Siri |
| C07 | 4.2 story | "In March 2025 Apple delayed the features and pulled the ads." | verified | 9to5Mac 2025-03-07: delay announced that day, "Apple has pulled the ad in question". MacRumors 2026-05-05 repeats both. Age flag: the 2025 source is 21 months old. The 2026 source restates it. Dan decides (question 8) |
| C08 | 4.2 story | "In 2026 Apple agreed to pay 250 million dollars to settle a class action" | partly verified | Amount confirmed by MacRumors (2026-05-05), TechCrunch (2026-05-06) and 9to5Mac (2026-07-24). Timing is not clean. AppleInsider (2026-05-05) reports, citing the Financial Times, that the settlement was reached in December 2025 and made public in May 2026. Preliminary approval: July 2026. Final approval is not done. Reported hearing dates differ: 2027-02-24 (MacRumors 2026-08-17) or 2027-09-29 (9to5Mac 2026-07-24). See F1 |
| C09 | 4.2 story | "with no admission of wrongdoing" | verified | TechCrunch: "Apple did not admit to wrongdoing in court". 9to5Mac: "Apple is admitting no wrongdoing". MacRumors: "not found guilty of any wrongdoing" |
| C10 | 4.2 story note | "Check before class whether the features have shipped since May 2026." | partly verified | Now answered. iOS 27 shipped 2026-09-14 with "Siri AI", including personal context and on-screen awareness (Digital Trends 2026-09-14; Macworld, updated 2026-12-02). Macworld: "Siri AI remains a beta feature", in-app actions only "partially available", not available in the EU or mainland China. The story as written stops before this. Learners may know it. See F1 |
| C11 | 4.4 talk | N21: top causes of roadmap misalignment, resource or capacity limits 49.2%, short-term priority shifts 47.5%. Fieldwork Q4 2025. ProductPlan sponsored it | verified | Ledger N21 (primary PDF p. 35, verified 2026-11-22). New use of a verified row. Rule 4: fieldwork Q4 2025, so Dan decides, as at Gate 1 decision i and module 1 D6. Change 5 records the use |
| C12 | 4.4 talk | "Most teams review the roadmap about once a quarter." | not verified | No source. Ledger N21 note: "No figure on roadmap update frequency". W20 has a 41% figure on quarterly time-based roadmaps, which is about roadmap format, and it is not verified. The approved spec line (spec line 851) says "often each quarter", not "most teams". See M1 |
| C13 | 4.4 talk | "Review too often and the team gets whiplash." | not in scope | Approved course theme (spec `voice`, line 40). Opinion, not a factual claim |
| C14 | 4.8 slide line 3, talk | The terms check "misses paraphrases" | partly verified | No source. It is a reasonable statement about a text match, and the card test will show it. "Misses" is absolute. A model can catch some paraphrases. The talk track already says "can pass" for short forms and typos. See F5 |
| C15 | 4.8 talk | "The control is your own choice before you upload, and the tools your company approves." | not in scope | Course data safety rule (spec `data_safety_note`) |
| C16 | Claude stretch | "Free plan: 5 projects at most." | verified | Projects page (dateModified 2026-12-07): "Free users can create a maximum of five projects" |
| C17 | Claude card note | "Your project opens as one conversation with a Library?" | wrong | "What are projects?" (dateModified 2026-11-30) now says "Context collects the files you add". The word "Library" is not on the page. See M2 |
| C18 | Copilot card notes | Copilot does not take `.md` or CSV as knowledge | verified | Add knowledge page (last updated 2026-11-20): table lists .doc, .docx, .html (SharePoint only), .pdf, .ppt, .pptx, .txt, .xls, .xlsx |
| C19 | Copilot card notes | "Download any file the agent makes in the same session." | verified | Code interpreter page (2026-11-16): "available for download during the active session only" |
| C20 | Copilot no-license box | "Your agent cannot read Knowledge files." | verified | mb-03 (prerequisites, 2026-11-06, checked 2026-11-20, 18 days): embedded file content needs a license or billing |
| C21 | Gemini card | "Gems are now skills." | verified | Gems page (now says "Starting in November 2026"): Gems are recreated as skills. Workspace business accounts move in March 2027, so some 2027 learners may still see Gems |
| C22 | Gemini card notes | Canvas and Deep Research do not work in skills (gm-06) | partly verified | Gems page: skills "do not yet work with features like Canvas and Deep Research". Month only (November 2026), no full date |
| C23 | Section 1, B14, connector lane | "No dated vendor doc for a connector is in the course platform matrix yet." | partly verified | True of the matrix today (mb-10 and gm-05 are "not verified"). But dated vendor docs now exist for 3 platforms (section 3, S33 to S36), and module 5 names connectors on its lane cards. See D2 |
| C24 | Section 8 | Character counts | verified | Python `len`, 2026-12-08: job card 1,932; brief v5 3,732; lab 4 fallback 6,003; kit-m5 fallback 6,849; terms list `.txt` 748; record sheet 2,492; checklist 1,497; `lab-4-roadmap-decisions` 2,508; kit-m5 job cards 1,495 and 1,500; business case `.txt` 2,795. All match. 8,000 limit on Build agents page (2026-11-16) |
| C25 | Section 1, Screen names | Core screen names checked 2026-11-27, 11 days old | verified | Inside the 30-day rule. Rechecked today (section 3) |
| C26 | 4.4, 4.6, 4.13, section 6 | Case figures (16 items, 150 and 190 percent, RM-14 evidence) | not in scope | Fictional case data |

## 3. Screen names and features

Rule: 1 dated vendor doc per screen name, checked within 30 days.

Vendor docs used (all opened 2026-12-08):

| Doc | URL | Date |
| --- | --- | --- |
| CL-A | https://support.claude.com/en/articles/9519177-how-can-i-create-and-manage-projects | dateModified 2026-12-07 |
| CL-B | https://support.claude.com/en/articles/12111783-create-and-edit-files-with-claude | dateModified 2026-12-01 |
| CL-D | https://support.claude.com/en/articles/9517075-what-are-projects | dateModified 2026-11-30 |
| CL-E | https://support.claude.com/en/articles/10166901-use-google-workspace-connectors | dateModified 2026-12-06 |
| CL-F | https://support.claude.com/en/articles/11176164-use-connectors-to-extend-claude-s-capabilities | dateModified 2026-12-07 |
| CG-A | https://help-lb.openai.com/en/articles/10169521-projects-in-chatgpt | approx 2026-12-01 ("Updated: 7 days ago") |
| CG-B | https://help-lb.openai.com/en/articles/11487775 (Connected apps in ChatGPT) | approx 2026-12-07 ("Updated: yesterday") |
| MB-A | https://learn.microsoft.com/en-us/microsoft-365-copilot/extensibility/agent-builder-build-agents | 2026-11-16 |
| MB-B | https://learn.microsoft.com/en-us/microsoft-365-copilot/extensibility/agent-builder-add-knowledge | 2026-11-20 (was 2026-11-16) |
| MB-C | https://learn.microsoft.com/en-us/microsoft-365-copilot/extensibility/agent-builder-share-manage-agents | 2026-11-16 |
| MB-D | https://learn.microsoft.com/microsoft-365-copilot/extensibility/code-interpreter | 2026-11-16 |
| GM-A | https://support.google.com/gemini?p=pn_skills | no date on page |
| GM-B | https://workspaceupdates.googleblog.com/2026/10/an-easier-way-to-customize-how-gemini-works-for-you.html | 2026-10-21 (checked 2026-11-27, 11 days; not reopened) |
| GM-D | https://workspaceupdates.googleblog.com/2026/11/share-skills-add-files-from-Drive-Notebook-Photos-to-skills-Gemini-app.html | 2026-11-16 |
| GM-E | https://support.google.com/gemini/answer/18560919 | "Starting in November 2026" |

| Id | Platform | Name or feature on the card | Result | Doc | Matrix row | Note |
| --- | --- | --- | --- | --- | --- | --- |
| S01 | Claude | **Projects** (demo, stretch) | verified | CL-A | cl-ui-09 | "click 'Projects'" |
| S02 | Claude | **+** in project knowledge (step 1, demo, stretch) | verified | CL-A | cl-ui-09 | "Click on the '+' button to add content to the project" |
| S03 | Claude | **Set project instructions** (demo, stretch) | verified | CL-A | cl-ui-09 | Quoted |
| S04 | Claude | **Save instructions** (header, demo) | verified | CL-A | cl-ui-09 | Quoted |
| S05 | Claude | Project instructions, "My rules" (steps 1, 4) | verified | CL-A | cl-ui-09 | Plain words. Instructions panel is on the page |
| S06 | Claude | **+ New Project** (stretch) | partly verified | CL-A, CL-D | cl-ui-09 | Label quoted. New on CL-A: "If you see Project coordinator, turn it off to create a classic project." CL-D: Team and Enterprise users with the beta see a Project coordinator switch. The card does not say this. See F3 |
| S07 | Claude | New project chat (steps 2, 5, rerun, pass condition) | partly verified | CL-A | cl-ui-09 | "initiate chats with Claude within the project". No control name. Plain words. OK (module 1 D2) |
| S08 | Claude | **Code execution and file creation** (**Create and edit files**) (demo) | verified | CL-B | cl-ui-10 | Both names quoted, Settings > Capabilities |
| S09 | Claude | Delete the old file in project knowledge (log save) | not verified | none | cl-ui-09 | Still not on CL-A. Plain words. Module 1 D2 accepted this. Card test confirms |
| S10 | Claude | One conversation with a "Library" (card note) | wrong | CL-D | cl-pj-11 | Now "Context". See M2 and C17 |
| S11 | ChatGPT | **Project settings** from **•••** (steps 1, 4, notes) | verified | CG-A | cg-ui-09 | "more options menu (•••) in the upper-right corner", then "Project settings", field "Instructions" |
| S12 | ChatGPT | **Default memory** (header) | verified | CG-A | cg-ui-15 | Quoted, with "Project-only memory" |
| S13 | ChatGPT | Add files to the project (step 1, stretch) | verified | CG-A | cg-ui-09 | Upload or paste. No button name. Plain words |
| S14 | ChatGPT | **+** next to **Projects**, then **Create project** (stretch) | verified | CG-A | cg-ui-09 | "hover over Projects in the sidebar and select the plus icon (+) for New project", then "Create project" |
| S15 | ChatGPT | Open the old file in the project sources list, delete it (log save) | verified | CG-A | cg-ui-09 | "open it from the project sources list to preview, download, or delete it" |
| S16 | ChatGPT | New project chat (steps 2, 5) | not verified | none | cg-ui-09 | No control named on CG-A. Plain words (module 1 D2) |
| S17 | Copilot | **All agents**, **...**, **Edit** (header) | verified | MB-C | mb-ui-13 | "Select All agents in the left pane". "Choose Edit (the pencil icon) from the More ellipses (...) menu" |
| S18 | Copilot | **Update** (header, log save) | verified | MB-C | mb-ui-13 | "choose Update in the top right corner" |
| S19 | Copilot | **Knowledge**, upload (step 1) | verified | MB-B | mb-ui-12 | "In the Knowledge section ... Upload - Upload files directly from your device" |
| S20 | Copilot | **Instructions** (steps 1, 4, no-license box) | verified | MB-A | mb-01 | Fields table, 8,000 characters |
| S21 | Copilot | **Configure**, **X**, **Remove**, **Upload** (log save) | verified | MB-B | mb-ui-12 | "choose the X next to the file, and choose Remove". Configure tab shows "Uploaded files" |
| S22 | Copilot | New chat, upload files in the agent chat (steps 2, 5, pass condition) | partly verified | MB-A, MB-D | mb-ui-14 | MB-A names **New chat** in the Try it tab. MB-D: "Users can also upload data files" (Word, Excel, PowerPoint, PDF, CSV/TSV, TXT). No agent chat upload steps. Card test (G2-PF-02), as in module 1 |
| S23 | Copilot | `.txt` and `.xlsx` as knowledge | verified | MB-B | mb-02, mb-14 | Table, 2026-11-20 |
| S24 | Copilot | Code interpreter totals `capacity-sheet.xlsx` sent in chat (B9) | partly verified | MB-D | mb-13 | Excel input named. Reading knowledge files is still not documented. B9 design is right |
| S25 | Gemini | **Customize**, then **Skills** (header) | verified | GM-B, GM-A | gm-ui-11 | Dated by GM-B. GM-A unchanged |
| S26 | Gemini | **More** when **Customize** is missing (notes) | partly verified | GM-A | gm-ui-10 | On the page. Undated (module 1 D7) |
| S27 | Gemini | **Add**, **images or files**, **Upload** (step 1) | partly verified | GM-A | gm-ui-10 | Matches. Undated (D7) |
| S28 | Gemini | Skill instructions (steps 1, 4) | partly verified | GM-A | gm-ui-10 | Field is "Instructions". Undated (D7) |
| S29 | Gemini | **/** in chat (steps 2, 5) | verified | GM-A, blog.google 2026-09-30 | gm-ui-10 | "enter / (or @, if you have the updated shortcut)" |
| S30 | Gemini | **Save** (header, log save) | partly verified | GM-A | gm-ui-10 | Matches. Undated (D7) |
| S31 | Gemini | **More**, **Replace file**, or upload the whole skill again (log save, failures table) | partly verified | GM-A | gm-ui-10 | Both paths on the page. The page still says a file update needs a whole-skill upload. The card keeps both. Undated (D7) |
| S32 | Gemini | `.xlsx` or CSV in a skill | partly verified | GM-A | gm-14 | "Spreadsheets & data tables: .csv, .ods, .xlsx". Undated |
| S33 | Claude | Connector lane: plain words, no connector named | verified | CL-E, CL-F | none | Card is correct as written. Dated docs now exist (D2) |
| S34 | ChatGPT | Connector lane: plain words | verified | CG-B | none | CG-B does not name plans for apps. Plain lane is right for Plus |
| S35 | Copilot | Connector lane: plain words | verified | MB-B | mb-10 | Dated doc exists (2026-11-20). See D2 |
| S36 | Gemini | Connector lane: plain words | verified | GM-D | gm-05 | Dated doc exists (2026-11-16). See D2 |

Count note: S33 to S36 are rows for the connector lane, which names no feature. They pass because the card claims nothing a doc must support.

## 4. Must-fix list

| # | Where | Problem | Fix |
| --- | --- | --- | --- |
| M1 | `module.md` slide 4.4 talk track, line "Most teams review the roadmap about once a quarter." | Not verified (C12). No source for how often most teams review a roadmap. The approved spec says "often each quarter" | Replace with: "Many PMs choose each quarter. You set your own cadence." Or use the spec words: "Review it at your own cadence, often each quarter." |
| M2 | `module.md` Claude card notes: "Your project opens as one conversation with a Library? Tell the instructor." | Wrong label (C17, S10). The vendor page now says "Context", not "Library" | Change to: "Your project opens as one conversation, not a list of chats? Tell the instructor." This names no label that can change again |

## 5. Should-fix list

| # | Where | Item |
| --- | --- | --- |
| F1 | 4.2 story slot (talk track) and question 8 | Two changes. (a) The settlement timing is not clean (C08). Say: "In May 2026, reports said Apple would pay 250 million dollars to settle a class action, with no admission of wrongdoing." (b) The features shipped as a beta in iOS 27 on 2026-09-14 (C10). Add: "In September 2026, Apple released them in iOS 27, still marked beta." Change the instructor note to: "Check the iOS 27 Siri status before class." The story still works: the ads ran about 18 months before the features shipped |
| F2 | Card header lines, "Check date and vendor doc" | Doc dates have moved: Claude projects page dateModified 2026-12-07 (card says 2026-11-06), files page 2026-12-01 (2026-11-24), "What are projects?" 2026-11-30 (2026-10-30). ChatGPT projects approx 2026-12-01. Copilot "Add knowledge sources" 2026-11-20 (2026-11-16). Labels did not change, except M2. Change the check date to 2026-12-08 and replace "Module 4 verifier rechecks" with "Module 4 verifier, 2026-12-08" |
| F3 | Claude stretch step 1, and the rebuild path ("Rebuild it from `kit-m4`") | New on the vendor page: on Team and Enterprise with the beta, a **Project coordinator** switch shows at **+ New Project**. Add to the stretch step 1: "If you see **Project coordinator**, turn it off." The rebuild card is in `modules/m1/kit/kit-m1-template/README.md` (approved). Ask Dan before that change |
| F4 | `module.md` section 1 "Screen names" table | Copilot chat upload row says "approx 2026-11-18". mb-ui-14 is ms.date 2026-11-18, checked 2026-11-27. Write "2026-11-18 (ms.date)". No other change |
| F5 | 4.8 slide line 3 and talk track | "It misses paraphrases" is absolute (C14). Use "It can miss paraphrases." The talk track can keep the pharmacy chain example |
| F6 | Question 8 and section 9 "Kept off the slides" | Add the age flag for the 2025 delay source (21 months, rule 5). The 2026 sources restate the delay, so the slot can cite only 2026 sources if Dan wants |
| F7 | 4.4 Sources line | Add C11 status: "N21 49.2% and 47.5% verified, p. 35. Fieldwork Q4 2025, Dan decides (change 5)" so the Mode 2 trace finds it |
| F8 | Module 1 kit README (information for the coordinator, not a module 4 change) | The Add knowledge page (2026-11-20) now says "choose New agent from the left pane, and choose Skip", not "Skip to configure". The Build agents page was not checked for this label today. Recheck module 1 S20 before the module 1 card test |

## 6. Dan decides

| # | Item | Recommendation |
| --- | --- | --- |
| D1 | Gemini labels from an undated page (S26 to S28, S30 to S32) | Keep under module 1 D7, with the 2026-12-08 check date. The card test confirms |
| D2 | Connector lane naming. Module 4 names no connector (B14). Module 5 names one per platform with dated docs. Dated docs now exist: Claude (CL-E 2026-12-06, CL-F 2026-12-07), Copilot (MB-B 2026-11-20), Gemini (GM-D 2026-11-16). ChatGPT: no plan named (CG-B) | Pick one rule for labs 3 to 5. Option A: keep module 4 generic (correct, low risk). Option B: copy the module 5 lane text after its fixes (module 5 report F2 to F4). Recommend A for module 4 at Gate 3, then align at Stage 4 |
| D3 | Story slot source age (C07) | Keep. Cite MacRumors 2026-05-05 for the full timeline. The 2025 source is backup only |

## 7. Card test items from this check

1. Copilot: `.xlsx` upload in the agent chat works and code interpreter totals it (S22, S24, G2-PF-02).
2. Claude: delete a file from project knowledge, then add the new one (S09).
3. Claude: on a Team or Enterprise plan with the beta, check what **+ New Project** shows (S06).
4. Gemini: **More**, **Replace file** works, or a whole-skill upload is needed (S31).
5. Any platform: the terms check with a paraphrase (C14).

## 8. Proposed rows (not written; for the coordinator and Dan)

Platform matrix updates (`research/platform-matrix.yaml`):

| Row | Change |
| --- | --- |
| cl-ui-09 | Add `recheck_2026_12_08`: dateModified 2026-12-07. Labels unchanged. New line: "If you see Project coordinator, turn it off to create a classic project." Deleting a knowledge file still not described |
| cl-ui-10 | Add `recheck_2026_12_08`: dateModified 2026-12-01. Both toggle names unchanged |
| cl-pj-11 | Update: dateModified 2026-11-30. Files sit in "Context", not "Library". Beta also on Team and Enterprise, owner controlled, with a Project coordinator switch at "New project". Team and Enterprise projects stay classic unless the creator upgrades them |
| cg-ui-09, cg-ui-15 | Add `recheck_2026_12_08`: "Updated: 7 days ago" (approx 2026-12-01). Labels unchanged |
| mb-ui-12 | Add `recheck_2026_12_08`: Add knowledge page last updated 2026-11-20. Step 1 now says "choose Skip". Upload, Configure, Uploaded files, X, Remove unchanged |
| mb-ui-13, mb-01, mb-11, mb-13, mb-ui-15 | Add `recheck_2026_12_08`: pages still 2026-11-16. Text unchanged. mb-ui-15 conflict still open |
| gm-ui-10, gm-14 | Add `recheck_2026_12_08`: labels and file types unchanged. Still undated |
| gm-02, gm-06 | Add `recheck_2026_12_08`: page now says "Starting in November 2026". Skills "do not yet work with features like Canvas and Deep Research" |

Evidence rows (for `research/bond-stories.md` or the ledger, Dan's choice):

| Id | Source | Date | Use |
| --- | --- | --- | --- |
| S-S4 | TechCrunch, "Apple to pay $250M to settle lawsuit over Siri's delayed AI features". https://techcrunch.com/2026/05/06/apple-to-pay-250m-to-settle-lawsuit-over-siris-delayed-ai-features/ | 2026-05-06 | Amount, no admission of wrongdoing, WWDC 2024 |
| S-S5 | 9to5Mac, "Apple pulls ad that showed Siri being useful ...". https://9to5mac.com/2025/03/07/apple-pulls-ad-that-showed-siri-being-useful-after-delaying-feature-that-could-make-siri-useful/ | 2025-03-07 (age flag, 21 months) | Delay and pulled iPhone 16 ad |
| S-S6 | 9to5Mac, "Apple's $250 million Siri settlement just got approved". https://9to5mac.com/2026/07/24/apples-250-million-siri-settlement-just-got-approved-heres-who-gets-paid/ | 2026-07-24 | Preliminary approval, no wrongdoing admitted |
| S-S7 | MacRumors, "Siri AI settlement final approval in 2027". https://macrumors.com/2026/08/17/siri-ai-settlement-final-approval-in-2027 | 2026-08-17 | Final approval hearing 2027-02-24 (conflicts with S-S6: 2027-09-29) |
| S-S8 | Macworld, "iOS 27: What's new ...". https://www.macworld.com/article/2986799/ios-27-features-compatiblity-siri-ai-updates.html | updated 2026-12-02 | iOS 27 released 2026-09-14. Siri AI beta. Not in the EU or mainland China |
| S-S9 | Digital Trends, "Siri AI is finally here with iOS 27". https://www.digitaltrends.com/phones/siri-ai-ios-27-launch/ | 2026-09-14 | Personal context and on-screen awareness shipped, English first |

Ledger: N21 `gate_3_use` addition as in module change 5 (C11). W19: add `recheck_2026_12_08` with the quote in C01.

## 9. Gaps

- No 2026 source on how often product teams review a roadmap (C12). Searched the ledger rows N21, W3, W20. Gap, not a failure.
- No Claude doc on deleting a file from project knowledge (S09).
- No Microsoft doc gives steps to upload a file in a chat with an Agent Builder agent (S22).
- No dated Google doc names the Gemini add, upload, save or replace labels (D1).

## 10. Sources opened

- https://support.claude.com/en/articles/9519177-how-can-i-create-and-manage-projects
- https://support.claude.com/en/articles/12111783-create-and-edit-files-with-claude
- https://support.claude.com/en/articles/9517075-what-are-projects
- https://support.claude.com/en/articles/10166901-use-google-workspace-connectors
- https://support.claude.com/en/articles/11176164-use-connectors-to-extend-claude-s-capabilities
- https://help-lb.openai.com/en/articles/10169521-projects-in-chatgpt
- https://help-lb.openai.com/en/articles/11487775
- https://learn.microsoft.com/en-us/microsoft-365-copilot/extensibility/agent-builder-build-agents
- https://learn.microsoft.com/en-us/microsoft-365-copilot/extensibility/agent-builder-add-knowledge
- https://learn.microsoft.com/en-us/microsoft-365-copilot/extensibility/agent-builder-share-manage-agents
- https://learn.microsoft.com/microsoft-365-copilot/extensibility/code-interpreter
- https://support.google.com/gemini?p=pn_skills
- https://support.google.com/gemini/answer/18560919
- https://workspaceupdates.googleblog.com/2026/11/share-skills-add-files-from-Drive-Notebook-Photos-to-skills-Gemini-app.html
- https://umbrex.com/resources/rd-playbooks/the-product-development-roadmap-playbook/operating-and-refreshing-the-roadmap/
- https://www.macrumors.com/2026/05/05/apple-class-action-siri-lawsuit-settlement/
- https://appleinsider.com/articles/26/05/05/lawsuit-over-delayed-siri-features-reaches-massive-250m-settlement
- https://techcrunch.com/2026/05/06/apple-to-pay-250m-to-settle-lawsuit-over-siris-delayed-ai-features/
- https://9to5mac.com/2025/03/07/apple-pulls-ad-that-showed-siri-being-useful-after-delaying-feature-that-could-make-siri-useful/
- https://9to5mac.com/2026/07/24/apples-250-million-siri-settlement-just-got-approved-heres-who-gets-paid/
- https://macrumors.com/2026/08/17/siri-ai-settlement-final-approval-in-2027
- https://www.macworld.com/article/2986799/ios-27-features-compatiblity-siri-ai-updates.html
- https://www.digitaltrends.com/phones/siri-ai-ios-27-launch/
