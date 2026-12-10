# Ontology prototype on Neo4j Virtual Graph (synthetic data only)

The same small, fully synthetic law-firm model as `neo4j_ontology`, but the data stays in Snowflake and is queried in place through Neo4j Virtual Graph. The ontology and its executable rules live in a regular Aura database, and an agent in Aura Agents answers questions about the Virtual Graph in English. All names, numbers and dates are invented; nothing comes from a real or proprietary source.

## Files

| File | What it is |
|---|---|
| `law_firm_data_generator_sf.ipynb` | Run inside Snowflake. Creates ten tables and one view (`V_MATTERS`) of synthetic data, then checks them against the planted answers |
| `neo4j_ontology_virtual_graph.ipynb` | The prototype: connect, probe what Virtual Graph accepts, load the ontology, check the data against it, run the write-off rule and the conflicts check, prepare Aura Agents, cleanup |
| `aura_agent_config.json` | The agent as JSON, ready to import in the Aura Console (Agents > import an Agent). Private by default |
| `aura_agent_setup.md` | The same system prompt and tools, to paste in by hand with "Create from scratch" |
| `aura_agent_test_sheet.md` | 13 English questions with expected answers, for testing the agent |

The notebook writes the three `aura_agent_*` files next to itself, with your Virtual Graph ID filled in.

## To run

Virtual Graph is a paid-for service.

1. In Snowflake, open `law_firm_data_generator_sf.ipynb` as a Snowflake Notebook, adjust the database and schema in the config cell and run it top to bottom. It ends with a PASS/FAIL table.
2. In the Aura Console, create a Virtual Graph over that schema. Use **Generate with AI** to propose the graph model from the tables, check it and create the graph. `Matter` must come from `V_MATTERS`.
3. Create a second, empty Aura instance for the ontology and the rules.
4. Set these environment variables before starting Jupyter:

   | Variable | Meaning |
   |---|---|
   | `NEO4J_URI`, `NEO4J_USERNAME`, `NEO4J_PASSWORD` | The Virtual Graph endpoint (it has no named database) |
   | `ONT_NEO4J_URI`, `ONT_NEO4J_USERNAME`, `ONT_NEO4J_PASSWORD` | The regular database that holds the ontology |
   | `ONT_NEO4J_DATABASE` | Optional. Defaults to `neo4j` |

5. Open `neo4j_ontology_virtual_graph.ipynb` and run it top to bottom. To reuse an ontology database that already holds the prototype, set `RESET = True` in the guard cell: it wipes every node in that database without asking, so only use it on a database that holds nothing else. Set it back to `False` afterwards.
6. Section 2 shows which Cypher features Virtual Graph accepts. Sections 4 to 7 print PASS/FAIL checks, and section 7 tests each agent template against the Virtual Graph. The summary in section 8 counts them all.
7. In the Aura Console, create an agent on the Virtual Graph, import `aura_agent_config.json`, keep it **private** and ask the questions in the test set. Judge the facts, not the wording.

## Things to know

- Virtual Graph is read-only. There are no stored flags and no refresh step: the figures (work in progress, ages, percent of budget) come from `V_MATTERS` in Snowflake, and the rule's thresholds are passed as parameters.
- The ontology cannot live inside the Virtual Graph, so it sits in a second database. The agent can only see the Virtual Graph, so the notebook writes the rule's thresholds and text into the agent's files. After changing a threshold in the ontology, run section 7 again and update the agent.
- The figures are as at 2026-11-30, the date built into the view.
- The conflicts check uses fixed-length patterns, one per number of hops, because `OPTIONAL MATCH` and `*1..4` are not supported.
- The notebook only reads from Snowflake and the Virtual Graph. The optional cleanup cell removes only the ontology nodes it created.
