# Lab 4: the roadmap flag reports and the Larkspan PM's calls

Handout. Not loaded into the agent. Fictional data for training.

## Refresh flag report, after the own-evidence rule (brief v5)

| Flag type | Record | What the agent found | Evidence | PM decides |
| --- | --- | --- | --- | --- |
| No trace | RM-16 Tag 2 shipment logger | No linked problem, no key result. Own evidence: none, so it is also below the validated rule | `roadmap.csv` | Yes |
| Item in two themes | RM-08 Hub cellular fallback | In T-01 and T-03 | `roadmap.csv` | Yes |
| Theme with no item | T-05 Resellers manage their customers' sites | No roadmap item | `roadmap.csv` | Yes |
| Own evidence below the validated rule | RM-14 Branded cover page on audit reports | Own evidence is REQ-079 (1 request, 1 account). Linked to PB-02 through its theme only | `roadmap.csv`, `evidence-log.csv` (2027-08-18) | Yes. Whether the item stays |

Validated problems with no roadmap item: none in the case. On your own roadmap, the agent lists them. It does not group them. You decide which reach the product backlog, on merit and impact.

## Change assessment flag report for CR-07

| Flag type | Record | What the agent found | PM decides |
| --- | --- | --- | --- |
| Release plan change | RP-01 | CR-07 needs the Firmware team in Q1 2028: 150 percent before, 190 percent with CR-07. RP-01 (R-2028.1, 2028-02-15) uses that team. Agent stopped. No new date. No edit to the release plan | PM and the Delivery lead |
| Commitment guard | CR-07 text | "ships in Q2" is not on the release plan for this item | Yes |
| Dependency | Cloud team | 105 percent with CR-07. RP-02 and RP-03 use the Cloud team in Q1 | Yes |
| Past decision | DL-2027-09 | "Later" until three pharmacy chains ask. The records show 2 (A-5101, A-5120) | Yes. The Larkspan PM already decided in module 2: DL-2027-16 treats 2 chains as enough |
| Confidential term | Impact note | CR-07 holds Brindle RF Components and Quillfern Pharmacy Group. The note is marked for the Delivery lead and the Support lead | Yes |

## The Larkspan PM's call on CR-07 (a choice, not an answer)

Defer. Take the release plan question to the Delivery lead. Reason: the Firmware team is at 190 percent in Q1 2028 with CR-07, and RP-01 uses the same team. Demand is not the reason: DL-2027-16 (module 2) treats 2 chains as enough. Saved as RL-2027-07 in `roadmap-decision-log`.

Your calls can differ. Items that stay or leave (RM-14, RM-16) are your call. `kit-m5` keeps the roadmap as it is.
