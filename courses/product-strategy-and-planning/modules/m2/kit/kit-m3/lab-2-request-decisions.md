Fictional data for training. Larkspan Systems and all numbers are invented.

# Lab 2 request decisions (case path, state after module 2)

Keep this on your computer. Do not load it into the agent. It records the Larkspan PM's decisions on request batch 1, so a learner who rebuilds from kit-m3 starts module 3 from the same state. These are one PM's choices, not answers.

## Flag report on request batch 1 (brief v3, with the matching rule)

| Request | Requester | Linked problem | Past decision | Flags |
| --- | --- | --- | --- | --- |
| REQ-108 | Sales | PB-01 | DL-2027-02 (later) | Named deal (renewal). Past "later" |
| REQ-109 | Customer | PB-12 | none | PM rule not met (backlog) |
| REQ-110 | Support | PB-07 | DL-2027-06 (later) | Past "later" |
| REQ-111 | Internal | PB-10 | DL-2027-07 (yes) | Repeats a past "yes" |
| REQ-112 | Executive | PB-02 | DL-2027-09 (later) | Executive and contract date. Past "later": condition "Three pharmacy chains ask", records show 2 |
| REQ-113 | Internal | PB-09 | DL-2026-11 (no) | Past "no". PM rule not met (backlog) |
| REQ-114 | Customer | no match | none | No match. Shares the words "offline mode" with REQ-113, but the user and problem differ |
| REQ-115 | Internal | PB-08 | DL-2027-10 (yes) | Repeats a past "yes" |
| REQ-116 | Customer | PB-06 | none | PM rule not met (backlog) |

## The Larkspan PM's decisions

The new rows DL-2027-12 to DL-2027-20 in `request-decision-log` hold these words. The agent copied them from the PM's decisions table. Decision date: 2027-11-22.

| Request | Log id | Decision | Reason | Condition for "later" |
| --- | --- | --- | --- | --- |
| REQ-108 | DL-2027-12 | later | DL-2027-02 condition is not met: the Hub firmware rollback has not shipped. | After Hub firmware rollback ships |
| REQ-109 | DL-2027-13 | later | Problem PB-12 is not validated. Collect more evidence. | PB-12 meets the validated rule |
| REQ-110 | DL-2027-14 | later | DL-2027-06 condition is not met: the Cloud admin interface work has not shipped. | After the Cloud admin interface work ships |
| REQ-111 | DL-2027-15 | yes | Same problem and user as DL-2027-07. Already on the roadmap as RM-12. | none |
| REQ-112 | DL-2027-16 | yes | Problem PB-02 is validated. DL-2027-09 asked for three chains; the records show 2 (A-5101, A-5120). The PM treats 2 chains as enough to act now. Goes to the roadmap job as a change request. | none |
| REQ-113 | DL-2027-17 | no | DL-2026-11 reason still holds. | none |
| REQ-114 | DL-2027-18 | later | No validated problem yet. Send to discovery. | Discovery finds a validated problem |
| REQ-115 | DL-2027-19 | yes | Same problem and user as DL-2027-10. Already on the roadmap as RM-13. | none |
| REQ-116 | DL-2027-20 | later | Problem PB-06 is not validated. | PB-06 meets the validated rule |

## Two example replies

- REQ-108: "Thank you for the request for a second alert by SMS. Our decision is later. Hub firmware work must ship first. We will look at this again when the Hub firmware rollback ships."
- REQ-114: "Thank you for the request. Our decision is later. We do not yet know enough about the need to keep readings on site. We will learn more first, and come back to you after that work."

Neither reply has a date. Neither promises more than the decision.

## The rule added in lab 2

"Match on the problem statement and the user, not on feature words. Send any merge across segments to the flag report." (the Larkspan PM's choice)
