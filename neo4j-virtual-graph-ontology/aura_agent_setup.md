# Aura Agents setup (synthetic law-firm prototype on Virtual Graph)

Use this if you create the agent by hand (**Agents > Create from scratch**). The console's **import an Agent** also accepts `aura_agent_config.json`, so you can use that instead.

## Before you start
1. Create the agent on the **Virtual Graph** (the graph over the Snowflake tables), not on the ontology database. The data stay in Snowflake.
2. Keep it **private** unless you want an external REST or MCP endpoint.
3. The thresholds in the templates and in the prompt were read from the ontology database. If you change them there, run section 7 again and replace the agent's text.

## System prompt / instructions

```
You answer questions about a synthetic law firm's matters, clients, fee earners, time entries, bills and party relationships, using only the tools provided. Prefer the specific tools over the general query tool. A matter is at risk of write-off under this rule, which you quote when asked what the term means: A matter is at risk of write-off when it is open, its oldest unbilled time entry is older than 90 days, its unbilled work in progress exceeds 25% of the matter budget, and no bill has been issued in the last 60 days (or ever). Every write-off figure is as at the date the tool returns (asAt); say that date when you give figures. If a conflicts check returns nothing, call Find a party: if the party does not exist, say it is not in the data; if it exists, say there are no connected parties the firm has acted for or against within 4 links. Conflicts check rows give the smallest distance as the lowest hops value for a party. To say which way a link points, call Party links and describe it exactly as the sentence states: in 'A ParentOf B', A is the parent of B and B is the subsidiary. Amounts have no currency in the data: give plain numbers and never add a currency symbol. Label every figure with what it measures, for example 'unbilled work in progress 13540', never a bare number. When you explain why a matter is or is not at risk, compare each figure with its threshold: oldest unbilled time against 90 days, unbilled work against 25% of budget, and days since the last bill against 60 days. If the data cannot answer a question, say so plainly instead of guessing. This is read-only: never create, change or delete data.
```

## Tools

### Matters at risk of write-off (cypherTemplate)

Use for questions about which matters are at risk of write-off, and how much work in progress is at risk. Takes no input and returns every flagged matter with its client, unbilled work in progress, age of the oldest unbilled time in days, days since the last bill, unbilled work as a percent of budget, and the as-at date.

Parameters: none

```cypher
MATCH (m:Matter)-[:HAS_CLIENT]->(c:Party)
WHERE m.status = 'Open' AND m.oldestUnbilledDays > 90 AND m.pctOfBudget > 25 AND (m.daysSinceLastBill IS NULL OR m.daysSinceLastBill > 60)
RETURN m.matterId AS matter, m.name AS matterName, c.name AS client,
       m.unbilledWip AS unbilledWip, m.oldestUnbilledDays AS oldestUnbilledDays,
       m.daysSinceLastBill AS daysSinceLastBill, m.pctOfBudget AS pctOfBudget, '2026-11-30' AS asAt
ORDER BY unbilledWip DESC
```

### Explain a matter (cypherTemplate)

Use to explain why one specific matter is or is not at risk of write-off. Input is a matter number such as M-0005. Returns its status, budget, client, responsible partner, whether it is at risk, the figures behind that, and the as-at date.

Parameters: matterId (string): Matter number, for example M-0005

```cypher
MATCH (c:Party)<-[:HAS_CLIENT]-(m:Matter {matterId: $matterId})<-[:FOR_MATTER]-(i:Instruction)-[:MANAGED_BY]->(p:FeeEarner)
RETURN m.matterId AS matter, m.name AS matterName, m.status AS status, m.budget AS budget,
       c.name AS client, p.name AS responsiblePartner, m.feeArrangement AS feeArrangement,
       CASE WHEN m.status = 'Open' AND m.oldestUnbilledDays > 90 AND m.pctOfBudget > 25 AND (m.daysSinceLastBill IS NULL OR m.daysSinceLastBill > 60) THEN true ELSE false END AS atRisk,
       m.unbilledWip AS unbilledWip, m.oldestUnbilledDays AS oldestUnbilledDays,
       m.daysSinceLastBill AS daysSinceLastBill, m.pctOfBudget AS pctOfBudget, '2026-11-30' AS asAt
```

### Conflicts check (cypherTemplate)

Use for conflict checks: has the firm acted for or against any party connected to a named party, through ownership or directorships, up to 4 links away. Input is the exact party name. Returns one row per connected party and matter: the party, how many links away (hops), whether the firm acted for or against it, the matter, the connection path and the kind of each link. A party can appear at several distances: report the smallest. The rows do not say which way a link points; use Party links to find that out. If it returns nothing, check the name with Find a party first.

Parameters: partyName (string): Exact party name, for example Kestrel Fen Holdings Ltd

```cypher
MATCH (t:Party {name: $partyName})-[r1:RELATED_TO]-(p1:Party)<-[:HAS_CLIENT]-(m:Matter)
WHERE p1.partyId <> t.partyId
RETURN p1.name AS party, 1 AS hops, 'for' AS actedAs, m.matterId AS matter,
       t.name + ' > ' + p1.name AS connectionPath, r1.kind AS linkKinds
UNION ALL
MATCH (t:Party {name: $partyName})-[r1:RELATED_TO]-(p1:Party)<-[:HAS_COUNTERPARTY]-(m:Matter)
WHERE p1.partyId <> t.partyId
RETURN p1.name AS party, 1 AS hops, 'against' AS actedAs, m.matterId AS matter,
       t.name + ' > ' + p1.name AS connectionPath, r1.kind AS linkKinds
UNION ALL
MATCH (t:Party {name: $partyName})-[r1:RELATED_TO]-(p1:Party)-[r2:RELATED_TO]-(p2:Party)<-[:HAS_CLIENT]-(m:Matter)
WHERE p1.partyId <> t.partyId
  AND p2.partyId <> t.partyId
  AND p1.partyId <> p2.partyId
RETURN p2.name AS party, 2 AS hops, 'for' AS actedAs, m.matterId AS matter,
       t.name + ' > ' + p1.name + ' > ' + p2.name AS connectionPath, r1.kind + ', ' + r2.kind AS linkKinds
UNION ALL
MATCH (t:Party {name: $partyName})-[r1:RELATED_TO]-(p1:Party)-[r2:RELATED_TO]-(p2:Party)<-[:HAS_COUNTERPARTY]-(m:Matter)
WHERE p1.partyId <> t.partyId
  AND p2.partyId <> t.partyId
  AND p1.partyId <> p2.partyId
RETURN p2.name AS party, 2 AS hops, 'against' AS actedAs, m.matterId AS matter,
       t.name + ' > ' + p1.name + ' > ' + p2.name AS connectionPath, r1.kind + ', ' + r2.kind AS linkKinds
UNION ALL
MATCH (t:Party {name: $partyName})-[r1:RELATED_TO]-(p1:Party)-[r2:RELATED_TO]-(p2:Party)-[r3:RELATED_TO]-(p3:Party)<-[:HAS_CLIENT]-(m:Matter)
WHERE p1.partyId <> t.partyId
  AND p2.partyId <> t.partyId
  AND p3.partyId <> t.partyId
  AND p1.partyId <> p2.partyId
  AND p1.partyId <> p3.partyId
  AND p2.partyId <> p3.partyId
RETURN p3.name AS party, 3 AS hops, 'for' AS actedAs, m.matterId AS matter,
       t.name + ' > ' + p1.name + ' > ' + p2.name + ' > ' + p3.name AS connectionPath, r1.kind + ', ' + r2.kind + ', ' + r3.kind AS linkKinds
UNION ALL
MATCH (t:Party {name: $partyName})-[r1:RELATED_TO]-(p1:Party)-[r2:RELATED_TO]-(p2:Party)-[r3:RELATED_TO]-(p3:Party)<-[:HAS_COUNTERPARTY]-(m:Matter)
WHERE p1.partyId <> t.partyId
  AND p2.partyId <> t.partyId
  AND p3.partyId <> t.partyId
  AND p1.partyId <> p2.partyId
  AND p1.partyId <> p3.partyId
  AND p2.partyId <> p3.partyId
RETURN p3.name AS party, 3 AS hops, 'against' AS actedAs, m.matterId AS matter,
       t.name + ' > ' + p1.name + ' > ' + p2.name + ' > ' + p3.name AS connectionPath, r1.kind + ', ' + r2.kind + ', ' + r3.kind AS linkKinds
UNION ALL
MATCH (t:Party {name: $partyName})-[r1:RELATED_TO]-(p1:Party)-[r2:RELATED_TO]-(p2:Party)-[r3:RELATED_TO]-(p3:Party)-[r4:RELATED_TO]-(p4:Party)<-[:HAS_CLIENT]-(m:Matter)
WHERE p1.partyId <> t.partyId
  AND p2.partyId <> t.partyId
  AND p3.partyId <> t.partyId
  AND p4.partyId <> t.partyId
  AND p1.partyId <> p2.partyId
  AND p1.partyId <> p3.partyId
  AND p1.partyId <> p4.partyId
  AND p2.partyId <> p3.partyId
  AND p2.partyId <> p4.partyId
  AND p3.partyId <> p4.partyId
RETURN p4.name AS party, 4 AS hops, 'for' AS actedAs, m.matterId AS matter,
       t.name + ' > ' + p1.name + ' > ' + p2.name + ' > ' + p3.name + ' > ' + p4.name AS connectionPath, r1.kind + ', ' + r2.kind + ', ' + r3.kind + ', ' + r4.kind AS linkKinds
UNION ALL
MATCH (t:Party {name: $partyName})-[r1:RELATED_TO]-(p1:Party)-[r2:RELATED_TO]-(p2:Party)-[r3:RELATED_TO]-(p3:Party)-[r4:RELATED_TO]-(p4:Party)<-[:HAS_COUNTERPARTY]-(m:Matter)
WHERE p1.partyId <> t.partyId
  AND p2.partyId <> t.partyId
  AND p3.partyId <> t.partyId
  AND p4.partyId <> t.partyId
  AND p1.partyId <> p2.partyId
  AND p1.partyId <> p3.partyId
  AND p1.partyId <> p4.partyId
  AND p2.partyId <> p3.partyId
  AND p2.partyId <> p4.partyId
  AND p3.partyId <> p4.partyId
RETURN p4.name AS party, 4 AS hops, 'against' AS actedAs, m.matterId AS matter,
       t.name + ' > ' + p1.name + ' > ' + p2.name + ' > ' + p3.name + ' > ' + p4.name AS connectionPath, r1.kind + ', ' + r2.kind + ', ' + r3.kind + ', ' + r4.kind AS linkKinds
```

### Party links (cypherTemplate)

Use to get the direction of a party's direct links. Input is the exact party name. Returns each direct link as a sentence such as 'A ParentOf B' (read it exactly as written: A is the parent of B) or 'A DirectorOf B'.

Parameters: partyName (string): Exact party name, for example Kestrel Fen Holdings Ltd

```cypher
MATCH (t:Party {name: $partyName})-[r:RELATED_TO]->(o:Party)
RETURN t.name + ' ' + r.kind + ' ' + o.name AS link
UNION ALL
MATCH (o:Party)-[r:RELATED_TO]->(t:Party {name: $partyName})
RETURN o.name + ' ' + r.kind + ' ' + t.name AS link
```

### Find a party (cypherTemplate)

Use to look up a party by part of its name and to confirm whether it exists. Returns up to 10 matching parties and their role (Client, Counterparty, Witness). Use it to find the exact name before a conflicts check.

Parameters: searchText (string): Part of a party name, case-insensitive

```cypher
MATCH (p:Party)
WHERE toLower(p.name) CONTAINS toLower($searchText)
RETURN p.name AS party, p.role AS role
ORDER BY party
LIMIT 10
```

### Query the graph (text2cypher)

Fallback for read-only questions that none of the other tools can answer, such as counts or lists of fee earners, matters, clients and bills. Never use it to change data.

