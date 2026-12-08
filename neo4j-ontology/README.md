# Ontology prototype on Neo4j (synthetic data only)

A small, fully synthetic law-firm model that keeps an ontology, executable rules and a conflicts check inside Neo4j and lets an agent in Aura Agents answer questions about it in English. All names, numbers and dates are invented; nothing comes from a real or proprietary source.

## Files

| File | What it is |
|---|---|
| `ontology_neo4j_prototype.ipynb` | The whole prototype: connect, schema, ontology, synthetic data, tests, exploration, Aura Agents preparation, cleanup |
| `aura_agent_config.json` | The agent as JSON, ready to import in the Aura Console (Agents > import an Agent). Private by default |
| `aura_agent_setup.md` | The same system prompt and tools, to paste in by hand with "Create from scratch" |
| `aura_agent_test_sheet.md` | 13 English questions with expected answers, for testing the agent |

The notebook writes the three `aura_agent_*` files next to itself, with your instance ID filled in.

## To run

1. Create an empty Aura instance.
2. Set `NEO4J_URI`, `NEO4J_USERNAME`, `NEO4J_PASSWORD` and `NEO4J_DATABASE` as environment variables before starting Jupyter. On Aura the database name is usually the instance ID, so use the name shown in the console.
3. Open the notebook and run it top to bottom. To reuse a database that already holds the prototype, set `RESET = True` in the guard cell: it wipes every node in that database without asking, so only use it on a database that holds nothing else. Set it back to `False` afterwards.
4. Section 4 prints a PASS/FAIL table and section 6 tests each agent template against the database.
5. In the Aura Console, import `aura_agent_config.json` as an agent, keep it **private** and ask the questions in the test set. Judge the facts, not the wording.

## Things to know

- The write-off flags on the matters are a snapshot as at 2026-11-30. After changing a threshold or the data, run `refresh_flags()` again.
- The agent's "read-only" behavior comes from its instructions. For real data, give it a read-only database login.
