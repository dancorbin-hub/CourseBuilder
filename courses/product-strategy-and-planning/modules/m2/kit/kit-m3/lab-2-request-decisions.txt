Fictional data for training. Larkspan Systems and all numbers are invented.

# Lab 2 request decisions (case path, state after module 2)

Keep this on your computer. Do not load it into the agent. It records the Larkspan PM's decisions on request batch 1, so a learner who rebuilds from kit-m3 starts module 3 from the same state. These are one PM's choices, not answers.

## Flag report on request batch 1 (brief v3, with the matching rule)

| Request | Requester | Linked problem | Past decision | Flags |
| --- | --- | --- | --- | --- |
| REQ-108 | Sales | PB-01 | DL-2027-02 (later) | Named deal (renewal). Past "later" |
| REQ-109 | Customer | PB-12 | none | Problem not validated |
| REQ-110 | Support | PB-07 | DL-2027-06 (later) | Past "later" |
| REQ-111 | Internal | PB-10 | DL-2027-07 (yes) | Repeats a past "yes" |
| REQ-112 | Executive | PB-02 | DL-2027-09 (later) | Executive and contract date. Past "later": condition "Three pharmacy chains ask", records show 2 |
| REQ-113 | Internal | PB-09 | DL-2026-11 (no) | Past "no". Problem not validated |
| REQ-114 | Customer | no match | none | No match. Shares the words "offline mode" with REQ-113, but the user and problem differ |
| REQ-115 | Internal | PB-08 | DL-2027-10 (yes) | Repeats a past "yes" |
| REQ-116 | Customer | PB-06 | none | Problem not validated |

## The Larkspan PM's decisions

The new rows DL-2027-12 to DL-2027-20 in `request-decision-log` hold the same words. Decision date: 2027-11-22.

| Request | Decision | Reason |
| --- | --- | --- |
| REQ-108 | later | DL-2027-02 condition (Hub firmware rollback ships) is not met. The reply names the condition. No date |
| REQ-109 | later | Problem PB-12 is not validated. Collect more evidence |
| REQ-110 | later | DL-2027-06 condition (Cloud admin interface work) is not met |
| REQ-111 | yes | Same problem and user as DL-2027-07. Already on the roadmap as RM-12 |
| REQ-112 | yes | Problem PB-02 is validated. The PM treats 2 chains as enough to act now. It goes to the roadmap job as a change request (module 4) |
| REQ-113 | no | DL-2026-11 reason still holds |
| REQ-114 | later | Send to discovery. No validated problem yet |
| REQ-115 | yes | Same problem and user as DL-2027-10. Already on the roadmap as RM-13 |
| REQ-116 | later | Problem PB-06 is not validated |

## Two example replies

- REQ-108: "Thank you for the request for a second alert by SMS. Our decision is later. Hub firmware work must ship first. We will look at this again when the Hub firmware rollback ships."
- REQ-114: "Thank you for the request. Our decision is later. We do not yet know enough about the need to keep readings on site. We will learn more first, and come back to you after that work."

Neither reply has a date. Neither promises more than the decision.

## The rule added in lab 2

"Match on the problem statement and the user, not on feature words. Send any merge across segments to the flag report." (the Larkspan PM's choice)
