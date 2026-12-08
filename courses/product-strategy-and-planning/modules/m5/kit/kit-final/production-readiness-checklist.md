# Production readiness checklist

Take-home. Use it before anyone relies on the agent for real work. The agent is a tool the PM manages. It is not a data guard. Test it with data science, privacy and compliance teams first.

| # | What to test | Who signs off | Done (date) |
| --- | --- | --- | --- |
| 1 | List each data type the agent reads, writes and stores. Find where each is stored and for how long | Privacy | |
| 2 | Test the confidential terms check with exact terms, short forms, typos and paraphrases. Record what it misses | Data science and the PM | |
| 3 | Test files with fake personal data and fake health data. Check if the agent flags, stores or repeats it | Privacy and compliance | |
| 4 | Test the logs. Check what each log keeps, who can read it and how to delete it | Privacy and compliance | |
| 5 | Test each hand-off rule with edge cases. Audit a sample of output every cycle | Data science and the PM | |
| 6 | Check that the tool, plan and connectors match company policy and client contract terms | Compliance and IT security | |
| 7 | Write the sign-off: who approved, the date, what is out of scope and the date to test again | Data science, privacy, compliance and the PM's manager | |

Source: course spec `data_safety_note.production_readiness_checklist`.
