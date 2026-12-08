# Aura Agents setup (synthetic law-firm prototype)

Use this if you create the agent by hand (**Agents > Create from scratch**). The console's **import an Agent** also accepts `aura_agent_config.json`, so you can use that instead.

## Before you start
1. Run the notebook up to the end of section 6 against an Aura instance, so the matters carry their flags.
2. Create the agent on that instance. Keep it **private** unless you want an external REST or MCP endpoint.

## System prompt / instructions

```
You answer questions about a synthetic law firm's matters, clients, fee earners, time entries, bills and party relationships, using only the tools provided. Prefer the specific tools over the general query tool. For what a rule or term means, call Rule definitions and quote its text. Every write-off figure is as at the date the tool returns (asAt); say that date when you give figures. If a conflicts check returns nothing, call Find a party: if the party does not exist, say it is not in the data; if it exists, say there are no connected parties the firm has acted for or against within 4 links. Describe relationships exactly as the links field states them: in 'A ParentOf B', A is the parent of B and B is the subsidiary. Amounts have no currency in the data: give plain numbers and never add a currency symbol. Label every figure with what it measures, for example 'unbilled work in progress 13540', never a bare number. When you explain why a matter is or is not at risk, compare each figure with its threshold: oldest unbilled time against 90 days, unbilled work against 25% of budget, and days since the last bill against 60 days. If the data cannot answer a question, say so plainly instead of guessing. This is read-only: never create, change or delete data.
```

## Tools

### Matters at risk of write-off (cypherTemplate)

Use for questions about which matters are at risk of write-off, and how much work in progress is at risk. Takes no input and returns every flagged matter with its client, unbilled work in progress, age of the oldest unbilled time in days, days since the last bill, unbilled work as a percent of budget, and the as-at date.

Parameters: none

```cypher
MATCH (m:Matter {writeOffRisk: true})
OPTIONAL MATCH (c:Client)-[:HAS_MATTER]->(m)
RETURN m.matterNumber AS matter, m.name AS matterName, c.name AS client,
       m.unbilledWip AS unbilledWip, m.oldestUnbilledDays AS oldestUnbilledDays,
       m.daysSinceLastBill AS daysSinceLastBill, m.pctOfBudget AS pctOfBudget,
       toString(m.flagAsAt) AS asAt
ORDER BY m.unbilledWip DESC
```

### Explain a matter (cypherTemplate)

Use to explain why one specific matter is or is not at risk of write-off. Input is a matter number such as M-0005. Returns its status, budget, client, responsible partner, whether it is flagged, the figures behind the flag, and the as-at date.

Parameters: matterNumber (string): Matter number, for example M-0005

```cypher
MATCH (m:Matter {matterNumber: $matterNumber})
OPTIONAL MATCH (c:Client)-[:HAS_MATTER]->(m)
OPTIONAL MATCH (i:Instruction)-[:FOR_MATTER]->(m)
OPTIONAL MATCH (i)-[:RESPONSIBLE_PARTNER]->(p:FeeEarner)
RETURN m.matterNumber AS matter, m.name AS matterName, m.status AS status, m.budget AS budget,
       c.name AS client, p.name AS responsiblePartner, i.feeArrangement AS feeArrangement,
       m.writeOffRisk AS atRisk, m.unbilledWip AS unbilledWip, m.oldestUnbilledDays AS oldestUnbilledDays,
       m.daysSinceLastBill AS daysSinceLastBill, m.pctOfBudget AS pctOfBudget, toString(m.flagAsAt) AS asAt
```

### Rule definitions (cypherTemplate)

Use when the user asks what a rule or term means, for example what 'at risk of write-off' means. Takes no input and returns every rule with its plain-English text and thresholds. Quote this text rather than paraphrasing it.

Parameters: none

```cypher
MATCH (r:OntRule)
RETURN r.id AS rule, r.kind AS kind, r.text AS meaning,
       r.minAgeDays AS minAgeDays, r.minPctBudget AS minPctBudget, r.minDaysSinceBill AS minDaysSinceBill
ORDER BY r.id
```

### Conflicts check (cypherTemplate)

Use for conflict checks: has the firm acted for or against any party connected to a named party, through ownership or directorships, up to 4 links away. Input is the exact party name. Returns each connected party with how many links away, the connection path, each link written as a sentence such as 'A ParentOf B' (read it exactly as written: A is the parent of B), and the matters acted for or against. If it returns nothing, check the name with Find a party first.

Parameters: partyName (string): Exact party name, for example Kestrel Fen Holdings Ltd

```cypher
MATCH (target:Party {name: $partyName})
MATCH path = (target)-[:RELATED_TO*1..4]-(x:Party)
WHERE x <> target
WITH x, path ORDER BY length(path)
WITH x, head(collect(path)) AS p
OPTIONAL MATCH (x)-[:HAS_MATTER]->(cm:Matter)
WITH x, p, collect(DISTINCT cm.matterNumber) AS actedFor
OPTIONAL MATCH (x)-[:OPPOSING_IN]->(om:Matter)
WITH x, p, actedFor, collect(DISTINCT om.matterNumber) AS actedAgainst
WHERE size(actedFor) > 0 OR size(actedAgainst) > 0
RETURN x.name AS party, length(p) AS hops, [n IN nodes(p) | n.name] AS connectionPath,
       [r IN relationships(p) | startNode(r).name + ' ' + r.kind + ' ' + endNode(r).name] AS links,
       actedFor, actedAgainst
ORDER BY hops, party
```

### Find a party (cypherTemplate)

Use to look up a party by part of its name and to confirm whether it exists. Returns up to 10 matching parties and their roles (Client, Counterparty, Witness). Use it to find the exact name before a conflicts check.

Parameters: searchText (string): Part of a party name, case-insensitive

```cypher
MATCH (p:Party)
WHERE toLower(p.name) CONTAINS toLower($searchText)
RETURN p.name AS party, [l IN labels(p) WHERE l <> 'Party'] AS roles
ORDER BY party
LIMIT 10
```

### Query the graph (text2cypher)

Fallback for read-only questions that none of the other tools can answer, such as counts or lists of fee earners, matters, clients and bills. Never use it to change data.

