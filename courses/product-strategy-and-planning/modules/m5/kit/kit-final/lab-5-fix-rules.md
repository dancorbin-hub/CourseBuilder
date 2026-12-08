Fictional data for training. Larkspan Systems and all numbers are invented.

# Lab 5 rules (case path, state after module 5)

Keep this on your computer. Do not load it into the agent. It records the Larkspan PM's lab 5 rules and calls, so a learner who rebuilds from kit-final has the same state. These are one PM's choices, not answers.

## The rule values set in lab 5 (step 2)

"Outcome job: Off target means more than 15 percent below target, for 2 months in a row. No change means less than 1 point in 2 months."

## The rule added after the lab 5 audit

"Match each measure to the outcome text in the business case, not to the metric name. Units shipped is an output."

## The flag report after the fix (October and November 2027)

| Flag type | Record | What the agent found | Evidence | PM decides |
| --- | --- | --- | --- | --- |
| Off range, 2 months | OS-1 Active paid Probe X sites | October -25.5%, November -31.5% against target. Source PX-2 (site activations). PX-1 is an output and is not used | `m5-metrics-oct.csv`, `m5-metrics-nov.csv`, `outcome-sheet.xlsx` | Yes. No investment line |
| No current data | OS-4 | No value in October or November. The survey runs each quarter | `m5-metrics-nov.csv` (SV-1) | Yes |

## The Larkspan PM's investment review note

Change. Probe X active paid sites are 31.5% below target in November, two months in a row, while shipped units are above target. Review the activation path with the Install lead before the hard tooling commit.
