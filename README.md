# Muhammad Kashif Irshad

AI and data engineer. I build AI products end to end on my own stack — retrieval engines, MCP connectors for Claude, ERP systems, data pipelines — and send fixes upstream to the data tools I use.

## Open-source contributions

| Project | Contribution | Status |
|---|---|---|
| [apache/airflow](https://github.com/apache/airflow/pull/77764) | Add option to include resolved requirement versions in the venv cache | Open |
| [sqlfluff/sqlfluff](https://github.com/sqlfluff/sqlfluff/pull/9364) | RF01: resolve references using the dialect's identifier casefold | Open |
| [dbt-labs/dbt](https://github.com/dbt-labs/dbt/pull/17310) | Cite the failing SQL when a non-main statement fails in a materialization | Open |
| [SQLMesh/sqlmesh](https://github.com/SQLMesh/sqlmesh/pull/6279) | Warn when multi-repo projects resolve to different state connections or gateways | Open |
| [frappe/erpnext](https://github.com/frappe/erpnext/issues/70075) | Diagnosed an unbalanced "Exchange Gain Or Loss" journal entry that breaks the trial balance; fix built and offered | Issue open |

## Products

- **Irshad AI Employee** — a legal AI for Pakistan law with a public Claude connector (MCP): it searches a library of case law and statutes and answers with citations. [Connect it to Claude](https://IrshadOS.com/apps/irshad-ai-employee/claude/).
- **Irshad AI ERP** — an ERPNext-based ERP for small manufacturers, delivered as a managed product under [IrshadOS](https://IrshadOS.com/).

## Selected work

- [batchgate](https://github.com/mkirshad/batchgate) — block bad data batches on broken rules, not on ordinary change: learns the rules that held in every past batch, freezes them, and gates each new load. On PyPI (`pip install batchgate`), tested on pandas 1.5, 2 and 3.
- [grounded-rag-engine](https://github.com/mkirshad/grounded-rag-engine) — a grounded-or-silent RAG engine: hybrid BGE-M3 + SQLite FTS5 retrieval, provenance-first ingestion, MCP connector, built demo KB.
- [sms-semantic-filter](https://github.com/mkirshad/sms-semantic-filter) — filter SMS by meaning, not keywords: local embeddings + local LLM, byte-preserving XML round-trip.
- [DLMS-COSEM-Smart-Energy-Meter-Library](https://github.com/mkirshad/DLMS-COSEM-Smart-Energy-Meter-Library) — DLMS/COSEM library used in a production MDC/MDM for smart energy meters.
