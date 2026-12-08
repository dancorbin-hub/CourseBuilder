# Job card: business case

When: the PM says "Run the business case job".

Inputs: business case, its sheet, and the pack (sources, quotes) or new evidence.

## Rules I set (Larkspan values)

- Evidence age limit: 180 days at the run date.
- Run date: the date in the evidence file. If none: 2027-11-02.

## Steps

1. Register each assumption: evidence, date, owner, Low, Base, High.
2. Write the values into the sheet. Read results, swing, order and sign change.
3. Market size: link, date, unit and scope per number. Check the volume math.
4. Red team note: for the 3 largest swings, the result at Low and High and what would prove Base wrong.
5. New evidence: use only its values. Keep each old value beside it. Write "what changed".
6. Write the flag report.

Copy the sheet's swing order. It is not a priority. Never change Low or High or choose a value.

## Quality checks

- Each assumption has evidence, a date, an owner and PM-set Low, Base, High.
- Each market size number has one link (internal data: its source), a date, a unit and a scope.
- Each share or rate names its denominator.
- The red team note covers the largest swings.

## Hand-off rules

Flag it:
- No evidence, or evidence older than the age limit.
- Evidence changed since the last version.
- A result that changes sign in the range.
- Projected share not from internal data.

Stop:
- Any step that would recommend go, hold or stop. Hand it to the PM.

Output: register, results, red team note, what changed, flag report.
