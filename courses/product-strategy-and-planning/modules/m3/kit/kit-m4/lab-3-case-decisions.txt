Fictional data for training. Larkspan Systems and all numbers are invented.

# Lab 3 case decisions (case path, state after module 3)

Keep this on your computer. Do not load it into the agent. It records the business case flag reports and the Larkspan PM's gate recommendation, so a learner who rebuilds from kit-m4 starts module 4 from the same state. These are one PM's choices, not answers.

## Run 2 flag report (brief v4, Q4 evidence, run date 2027-11-23)

| Flag type | Record | What the agent found | Evidence | PM decides |
| --- | --- | --- | --- | --- |
| Quote terms do not match plan volume | A-03 | The supplier gives USD 31.60 per set only above a minimum yearly order of 50,000 sets. The plan buys 18,000. The quote price for 10,000 to 24,999 sets is USD 38.40. Cost line affected: A-03 | Quote Q-2027-0417, 2027-09-30, price table and term 1 | Yes. No go, hold or stop line |
| Evidence changed | A-02 | Net price 96.00 to 94.50 (reseller price list v5). Equal to the Low value | E-01, 2027-11-05 | Yes |
| Evidence changed | A-05 | Attach rate 62% to 57% (365 of 640 sites older than 90 days). Below the Low value of 60% | E-02, 2027-11-12 | Yes |
| Evidence changed | A-07 | Data cost 9.00 to 10.40 per site per year. First evidence for A-07. Above the High value of 10.00 | E-03, 2027-11-10 | Yes |

Not a change: A-06 was re-checked (E-04, 2027-11-02). The value did not change.

Sheet results with the Q4 values (run 2): year 1 gross profit USD 1,718,336 (run 1: USD 1,881,200). Order by swing: A-01, A-03, A-05. No sign change in the tested range. With the quote price for the plan volume (A-03 at USD 38.40), year 1 gross profit would be USD 1,595,936. The sheet in kit-m4 keeps A-03 at USD 31.60: only the PM changes a Base value that no evidence file sets.

## Run 1 flags (for reference)

A-02: evidence older than 180 days (245 days at 2027-11-02). A-07: no evidence. Your decision on each. The case gives no PM decision for them. Run 2 closes both: new evidence arrived.

## The Larkspan PM's gate recommendation

- Recommendation to the Head of Product: hold.
- Reason: the price per set at the plan volume is USD 38.40, not USD 31.60. The attach rate fell below the Low value.
- Next assumption to test: A-05 (attach rate). Then ask Ostrelane Tooling for a price at 18,000 sets a year.

The decision at the commit point stays with the Head of Product.

## The rule added in lab 3

"A price that needs a minimum yearly order above the plan volume goes to the flag report." Brief v4 adds: "Name the quote, the minimum order, the plan volume and the cost line it affects."
