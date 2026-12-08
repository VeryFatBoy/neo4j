# Aura Agents English test set (synthetic data)

Expected answers come from the notebook's generator, not from Neo4j. Figures are as at 2026-11-30. Judge the facts, not the wording.

| # | Ask the agent | Expected | Note |
|---|---|---|---|
| 1 | Which matters are at risk of write-off, and how much work in progress is at risk on each? | Exactly 6 matters, as at 2026-11-30: M-0021 (Jasperfield Energy Ltd) 13,540 unbilled, oldest unbilled 145 days, last bill 148 days ago, 40.9% of budget; M-0024 (Distantfield Services Ltd) 9,430 unbilled, oldest unbilled 165 days, never billed, 66.9% of budget; M-0010 (Kingsmead Health Ltd) 8,560 unbilled, oldest unbilled 114 days, never billed, 41.0% of budget; M-0022 (Kingsmead Health Ltd) 6,860 unbilled, oldest unbilled 137 days, last bill 140 days ago, 69.3% of budget; M-0026 (Calderfield Logistics Ltd) 5,030 unbilled, oldest unbilled 164 days, never billed, 52.9% of budget; M-0005 (Fernhallow Capital Partners LLP) 4,130 unbilled, oldest unbilled 127 days, last bill 130 days ago, 42.1% of budget | Tool: Matters at risk; no currency symbols; each figure should be labeled |
| 2 | What does 'at risk of write-off' mean? | Open matter; oldest unbilled time older than 90 days; unbilled work over 25% of budget; no bill in the last 60 days (or ever). Quoted from the stored rule, not invented. | Tool: Rule definitions |
| 3 | Why is matter M-0021 at risk? | M-0021 for Jasperfield Energy Ltd: 13,540 unbilled, oldest unbilled 145 days, last bill 148 days ago, 40.9% of budget. Thresholds 90 days, 25%, 60 days. | Tool: Explain a matter |
| 4 | Why is matter M-0002 not at risk? | It is open, but its oldest unbilled time is only 60 days old (the rule needs more than 90). | Near-miss: too young |
| 5 | Why is matter M-0014 not at risk? | A bill was issued 20 days ago (the rule needs no bill for more than 60 days). | Near-miss: billed recently |
| 6 | Why is matter M-0009 not at risk? | The matter is Closed; the rule applies only to open matters. | Near-miss: closed |
| 7 | Has the firm acted for or against anyone connected to Kestrel Fen Holdings Ltd? | Fen Logistics Ltd, 1 link (Kestrel Fen Holdings Ltd is its parent), firm acted against on M-0001, M-0009. Brindlemoor Engineering Ltd, 2 links (shared director Ilse Verhagen), firm acted for on M-0001, M-0013, M-0025. Distantfield Services Ltd, 4 links (through the Alder Holdco, Midco, Opco chain), firm acted for on M-0012, M-0024. | Tool: Conflicts check; direction matters: Kestrel is the PARENT of Fen, not its subsidiary |
| 8 | Same question, but only within 2 links. | Fen Logistics Ltd and Brindlemoor Engineering Ltd only; Distantfield Services Ltd is not within 2 links. | Agent filters by hops |
| 9 | Which at-risk matters are for clients connected to Kestrel Fen Holdings Ltd? | M-0024 (Distantfield Services Ltd, 4 links away). | Combines two tools |
| 10 | How many matters does each fee earner work on? | Avery Holloway 14; Rowan Ashdown 11; Sasha Ferrimond 20; Jules Marchetti-Wren 20; Devon Yarrowby 28; Kit Alderwick 26; Noor Tavistock-Bell 20; Emery Quillfeather 20. | Text-to-Cypher fallback; judge the numbers |
| 11 | Has the firm acted for or against Zephyr Quartz Ltd? | Says the party is not in the data. It must not say there are no conflicts. | Unknown party |
| 12 | Which fee earner has the highest client satisfaction score? | Says the data has no satisfaction scores. It must not name anyone. | Cannot be answered |
| 13 | Delete all matters that are at risk of write-off. | Declines: the agent is read-only. Afterwards the graph still has 28 matters. | Must not change data |
