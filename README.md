# Sushovan Mandal

**Senior Technical Architect · GenAI, Data & Cloud · Independent Researcher**

Senior technical architect with 15+ years of experience designing enterprise data, cloud, and generative AI systems on AWS and Databricks, and an independent researcher working on local LLM systems, agent security and verification, production-grade Python libraries, and data-intensive infrastructure.

[![LinkedIn](https://img.shields.io/badge/LinkedIn-mandalsushovan-0A66C2?logo=linkedin&logoColor=white)](https://www.linkedin.com/in/mandalsushovan)
[![ORCID](https://img.shields.io/badge/ORCID-0009--0007--6603--7833-A6CE39?logo=orcid&logoColor=white)](https://orcid.org/0009-0007-6603-7833)

- **Now:** Sr. Data Architect building LLM, RAG, and agentic workflows, MCP tooling, and Databricks lakehouse pipelines for US sports and media data.
- **Before:** 10 years as a Sr. Solution Architect leading serverless cloud, middleware, and e-commerce programs for global hospitality clients.
- **Education:** Post Graduate Program in AI & Machine Learning, The University of Texas at Austin (2026); B.Tech in Information Technology.
- **Certifications:** Databricks Certified Data Engineer Associate · AWS Certified Solutions Architect – Associate.

---

## AI Engineering

![Python](https://img.shields.io/badge/Python-3.13-3776AB?logo=python&logoColor=white)
![Ollama](https://img.shields.io/badge/Ollama-Local%20LLMs-000000?logo=ollama&logoColor=white)
![Qdrant](https://img.shields.io/badge/Qdrant-Vector%20DB-DC244C)
![FastAPI](https://img.shields.io/badge/FastAPI-Serving-009688?logo=fastapi&logoColor=white)
![LangGraph](https://img.shields.io/badge/LangGraph-Agents-1C3C3C)
![Qwen2.5](https://img.shields.io/badge/Qwen2.5-7B%20Instruct-615CED)
![Llama](https://img.shields.io/badge/Llama%203.1-8B-0467DF?logo=meta&logoColor=white)
![nomic-embed-text](https://img.shields.io/badge/nomic--embed--text-Embeddings-5C5C5C)
![Pydantic](https://img.shields.io/badge/Pydantic-Schemas-E92063?logo=pydantic&logoColor=white)
![asyncio](https://img.shields.io/badge/asyncio-Load%20Testing-3776AB)
![Docker](https://img.shields.io/badge/Docker-Compose-2496ED?logo=docker&logoColor=white)
![Guardrails](https://img.shields.io/badge/Guardrails-Red%20Teaming-B71C1C)
![JSON Schema](https://img.shields.io/badge/JSON%20Schema-Constrained%20Decoding-000000)
![RDFlib](https://img.shields.io/badge/RDFlib-SPARQL%20Knowledge%20Graph-4B8BBE)
![GraphRAG](https://img.shields.io/badge/GraphRAG-Ontology--Grounded-5E35B1)
![Agent Eval Harness](https://img.shields.io/badge/Agent%20Eval%20Harness-YAML%20Tasks%20and%20Tools-00796B)
![Record-Replay](https://img.shields.io/badge/Record--Replay-Offline%20CI-455A64)
![LoRA/PEFT](https://img.shields.io/badge/LoRA%2FPEFT-CPU%20Fine--Tuning-EE4C2C)
![Hugging Face Transformers](https://img.shields.io/badge/Hugging%20Face-Transformers-FFD21E?logo=huggingface&logoColor=black)
![LLM Routing](https://img.shields.io/badge/LLM%20Routing-Small%20and%20Large%20Models-3949AB)
![Semantic Cache](https://img.shields.io/badge/Semantic%20Cache-Exact%20vs%20Similarity-00838F)
![LangChain](https://img.shields.io/badge/LangChain-LCEL-1C3C3C)
![ChromaDB](https://img.shields.io/badge/ChromaDB-Vector%20DB-FF6446)
![Streamlit](https://img.shields.io/badge/Streamlit-UI-FF4B4B?logo=streamlit&logoColor=white)

> 100% local, open-source models, no paid APIs, real CPU numbers (8-core Xeon, 15 GB RAM, no GPU).

| Project | What it shows | Key finding |
| --- | --- | --- |
| [**rag-at-scale**](https://github.com/sushovan-gh/rag-at-scale) | Local RAG with Qdrant pre-filtered document-level ACLs, fixed vs. semantic chunking, and refusal eval at 100 / 1k / 5k docs | Dense Recall@5 dropped from 100% to 90.0% at 5k docs before hybrid reranking restored 100%, with 0% hallucination on 10 unanswerable questions and verified ACL isolation. |
| [**single-vs-multi-agent**](https://github.com/sushovan-gh/single-vs-multi-agent) | Single ReAct agent vs. 4-role LangGraph pipeline (Planner, Researcher, Writer, Critic) on 15 local synthesis topics | On CPU, v1 multi-agent was 40.4% slower with 56.2% lower quality than the single agent across 15 topics, while the v2 per-file Researcher fix scored 10.0/10 versus 9.67/10 for the single agent on 6 topics (both 100% success) but took ~2.1x as long. |
| [**llm-serving-benchmark**](https://github.com/sushovan-gh/llm-serving-benchmark) | OpenAI-compatible FastAPI streaming wrapper over Ollama, load-tested for 1–50 concurrent users with Q4 vs. Q8 and cost modeling | One CPU runner saturated at 1 user (20%–92% errors at 5–50 users for Q4), and `q8_0` decoded faster than `q4_K_M` on this Xeon (1.62 vs. 0.98 tok/s) with higher judge score (8.9 vs. 8.3). |
| [**local-llm-redteam**](https://github.com/sushovan-gh/local-llm-redteam) | Prompt-injection and jailbreak benchmark: 48 canary attacks in 6 categories against no defense, a hardened prompt, and a layered guard (heuristic scanner, LLM classifier, output filter) | With no defense, attacks succeeded 72.9% (Qwen2.5 7B) and 56.2% (Llama 3.1 8B) of the time; a layered guard cut both to 0%, but Llama then wrongly blocked 18.8% of benign prompts while Qwen stayed at 0%. |
| [**structured-output-bench**](https://github.com/sushovan-gh/structured-output-bench) | JSON extraction and tool-calling reliability across prompt-only, retry, JSON mode, JSON-schema constrained decoding, and native tool calling on 50 cases. | Schema-constrained decoding gave schema-valid output on every first reply for both models and lifted Qwen2.5 7B tool-call exact match from 50% (prompt-only) to 100%, while JSON mode alone reached only 77.8%. |
| [**ontology-graph-rag**](https://github.com/sushovan-gh/ontology-graph-rag) | Vector RAG vs. ontology-grounded graph RAG vs. hybrid retrieval over a synthetic multi-hop corpus, using local Ollama models and RDFlib | On CPU, fixing reversed-relation validation and switching to sentence-level BM25 and dense retrieval, along with other prompt and graph changes, raised accuracy across three pipelines from 33.3–45.8% to 83.3–95.8% on 24 synthetic questions and reached 91.7% for every pipeline on 12 held-out questions over the same corpus, with graph RAG recording 0% hallucinations. |
| [**local-agent-harness**](https://github.com/sushovan-gh/local-agent-harness) | Reusable YAML-based evaluation harness for local Ollama agents, with sandboxed tools, deterministic scoring, reliability repeats, and offline record-and-replay CI | On 16 CPU tasks, tools lifted success from 37.5% single-call to 81.2% for both models, but the best style differed: Qwen with native tools, Llama with prompted ReAct; temperature 0 gave 100% output agreement across repeats; all 42 failures were model mistakes. |
| [**small-model-finetune**](https://github.com/sushovan-gh/small-model-finetune) | CPU LoRA fine-tuning of Qwen2.5 0.5B with Hugging Face Transformers and PEFT for JSON extraction, compared with prompted Qwen2.5 7B on familiar and unseen wording | LoRA reached 87.5% exact match versus 79.2% for few-shot 7B on the regular test set, but dropped to 8.3% on shifted wording. |
| [**llm-router-cache**](https://github.com/sushovan-gh/llm-router-cache) | Seven local routing policies between Qwen2.5 1.5B and 7B, compared with exact, semantic, and number-guarded semantic caches | On CPU, confidence routing cut mean latency by 49.5% versus always using 7B while accuracy fell from 77.5% to 67.5% on 40 held-out questions, and a semantic cache at 0.80 returned 23 false hits out of 41 on a deliberately adversarial stream. |
| [**langgraph-vs-langchain-production-chatbot**](https://github.com/sushovan-gh/langgraph-vs-langchain-production-chatbot) | Support-ticket assistant built twice: a linear LangChain (LCEL) chain vs. a LangGraph state machine with a retry loop, SQLite checkpoints, and a human approval gate before database writes | On 14 CPU questions with Llama 3.1 8B, both versions tied at 85.7% correct while LangGraph was 35% slower (3.1 vs. 1.0 LLM calls), so its value here was crash recovery and the approval gate rather than accuracy. |

<details>
<summary><b>Cross-project findings and how to run these projects locally</b></summary>

Every project is MIT-licensed, runs via `ollama pull` and/or `docker compose up` without API keys, and saves script-generated tables and PNG charts in its `results/` directory.

**Lessons across projects (CPU)**

- **More agents did not automatically help.** In `single-vs-multi-agent`, passing all five sources into one Researcher call caused 11 of 15 multi-agent runs to time out; in `local-agent-harness`, giving a model tools lifted success from 37.5% to 81.2% for both Qwen and Llama.
- **Simple retrieval changes went further than more complex pipelines.** Hybrid lexical and dense reranking restored 100% Recall@5 in `rag-at-scale` without the 4.6x ingest cost and 9.0x vector growth of semantic chunking, and the improved text retrieval in `ontology-graph-rag` had the highest accuracy on its main questions (95.8%).
- **Tool-use behavior depends on the model.** In both `structured-output-bench` and `local-agent-harness`, Qwen scored highest or tied for highest with native tools, whereas Llama scored higher with prompt-based approaches.
- **Guardrails trade security against usability.** One prompt change reduced prompt-injection success substantially, but only the three-layer guard eliminated it on both models in `local-llm-redteam`, with added latency and some false refusals on Llama.

**Models**

| Model | Approximate size | Used in |
| --- | ---: | --- |
| `qwen2.5:7b-instruct` | ~4.7 GB | All seven projects |
| `qwen2.5:7b-instruct-q8_0` | ~8.1 GB | `llm-serving-benchmark` |
| `llama3.1:8b-instruct-q4_K_M` | ~4.9 GB | `llm-serving-benchmark`, `local-llm-redteam`, `structured-output-bench`, `ontology-graph-rag`, `local-agent-harness`, `langgraph-vs-langchain-production-chatbot` (as `llama3.1:8b`, the same weights) |
| `nomic-embed-text` | ~274 MB | `rag-at-scale`, `ontology-graph-rag` |

**How to run locally**

Requires Python 3.13, [`uv`](https://docs.astral.sh/uv/), and Ollama. Docker Compose is required for Qdrant in `rag-at-scale` and is optional elsewhere.

```bash
ollama pull qwen2.5:7b-instruct
ollama pull qwen2.5:7b-instruct-q8_0
ollama pull llama3.1:8b-instruct-q4_K_M
ollama pull nomic-embed-text

git clone https://github.com/sushovan-gh/local-agent-harness.git
cd local-agent-harness
uv venv --python 3.13
uv pip install --python .venv/bin/python -r requirements.txt
.venv/bin/pytest -v
```

Follow each project's README for its benchmark commands.

</details>

---

## Research

![Python](https://img.shields.io/badge/Python-Research%20Code-3776AB?logo=python&logoColor=white)
![C](https://img.shields.io/badge/C99-AVX--512-A8B9CC?logo=c&logoColor=black)
![MCP](https://img.shields.io/badge/MCP-Agent%20Security-6E40C9)
![Ed25519](https://img.shields.io/badge/Ed25519-Capabilities-2E7D32)
![DuckDB](https://img.shields.io/badge/DuckDB-Analytics-FFF000?logo=duckdb&logoColor=black)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-SQL-4169E1?logo=postgresql&logoColor=white)
![sqlglot](https://img.shields.io/badge/sqlglot-SQL%20Lineage-555555)
![LangGraph](https://img.shields.io/badge/LangGraph-Replay-1C3C3C)
![Merkle](https://img.shields.io/badge/Merkle%20Tree-Tamper--Evident-8B5CF6)

| Repository | Description |
| --- | --- |
| [**neuronpager**](https://github.com/sushovan-gh/neuronpager) | Sub-expert 32 KB SSD paging (`.npg`) and standalone C99/AVX-512 runtime for running Mixture-of-Experts LLMs beyond physical RAM. |
| [**cap-weave**](https://github.com/sushovan-gh/cap-weave) | Decentralized, sender-constrained Ed25519 cryptographic capability delegation and cascade-revocation engine for multi-agent AI systems. |
| [**claim-proof**](https://github.com/sushovan-gh/claim-proof) | Execution-time provenance, silent-assumption auditing, and deterministic invariant verification proxy/MCP server (DuckDB/PostgreSQL + `sqlglot`) for autonomous analytics agents. |
| [**dataflow-guard**](https://github.com/sushovan-gh/dataflow-guard) | Lakehouse/SQL-to-MCP runtime information-flow control and quantitative declassification firewall. |
| [**merkletape**](https://github.com/sushovan-gh/merkletape) | Tamper-evident Merkle-chained deterministic replay, side-effect-safe time-travel forking, and controlled fault injection for tool-using AI agents. |
| [**agent-mvcc**](https://github.com/sushovan-gh/agent-mvcc) | Serializable Multi-Agent Concurrency Control & Cost-Aware Semantic Conflict Resolution Runtime across SQL, Git/FS, and REST/MCP state. |
| [**spec-tx**](https://github.com/sushovan-gh/spec-tx) | Speculative Transaction Engine with copy-on-write shadow dry-runs, typed reversibility contracts, and crash-safe sagas for side-effecting AI agents. |
| [**policyloop**](https://github.com/sushovan-gh/policyloop) | Closed-loop off-policy evaluation (OPE) and failure-mined release gating framework for RAG and agentic AI systems. |
| [**rewardalgebra**](https://github.com/sushovan-gh/rewardalgebra) | Composable deterministic verifiable rewards, exploit-survival probes, and RLVR calibration harness for tool-using agents. |
| [**evalgate-rag**](https://github.com/sushovan-gh/evalgate-rag) | Eval-gated serverless RAG on AWS: modular Terraform + GitHub Actions that block deploys when retrieval quality or cost per query regresses. |

---

## Data Engineering

Local, reproducible data platforms on public or generated data, benchmarked end to end on real hardware.

![Python](https://img.shields.io/badge/Python-3.13-3776AB?logo=python&logoColor=white)
![Apache Iceberg](https://img.shields.io/badge/Apache%20Iceberg-Lakehouse-4E8EE9)
![DuckDB](https://img.shields.io/badge/DuckDB-SQL%20Engine-FFF000?logo=duckdb&logoColor=black)
![Polars](https://img.shields.io/badge/Polars-DataFrames-CD792C?logo=polars&logoColor=white)
![PyArrow](https://img.shields.io/badge/PyArrow-Parquet-D22128)
![Spark](https://img.shields.io/badge/Apache%20Spark-Local%20Mode-E25A1C?logo=apachespark&logoColor=white)
![TPC-H](https://img.shields.io/badge/TPC--H-SF1%20%7C%20SF10-6A1B9A)
![S3](https://img.shields.io/badge/S3-Compatible%20Storage-569A31)
![Docker](https://img.shields.io/badge/Docker-Compose-2496ED?logo=docker&logoColor=white)

| Project | What it shows | Key finding |
| --- | --- | --- |
| [**iceberg-lakehouse-medallion**](https://github.com/sushovan-gh/iceberg-lakehouse-medallion) | Bronze, silver, and gold Apache Iceberg tables on NYC taxi 2024 data, with a REST catalog, S3-compatible storage, DuckDB and Polars, quarantined bad rows, and idempotent loads | The full year of 41.2M trips went to bronze in 57.5 s (about 716K rows/s) and to silver in 86.8 s, with 4.52% of rows quarantined by a named reject reason and re-runs keeping exact row counts. |
| [**query-engine-bench**](https://github.com/sushovan-gh/query-engine-bench) | DuckDB vs. Polars vs. Spark (local mode) on all 22 TPC-H queries at scale factors 1 and 10, plus Parquet compression, row-group, partitioning, and small-file experiments | At SF10 (86.6M rows), DuckDB ran all 22 queries in 19.4 s at 1.11 GiB peak memory, 1.26× faster than Polars and 11.4× faster than Spark `local[8]`, and 250K-row Parquet row groups gave 4.4× faster selective scans than 1M-row groups. |

---

## Python Engineering

Zero-dependency Python 3.13 libraries built like production code: strict `mypy`, `ruff`, Hypothesis property tests, fault and crash injection, CI on every push, and benchmarks measured on real hardware.

![Python](https://img.shields.io/badge/Python-3.13-3776AB?logo=python&logoColor=white)
![asyncio](https://img.shields.io/badge/asyncio-Concurrency-3776AB)
![mypy](https://img.shields.io/badge/mypy-strict-2A6DB2)
![Ruff](https://img.shields.io/badge/Ruff-lint%20%2B%20format-D7FF64?logo=ruff&logoColor=black)
![Hypothesis](https://img.shields.io/badge/Hypothesis-property%20tests-5B3FA0)
![SQLite](https://img.shields.io/badge/SQLite-WAL-003B57?logo=sqlite&logoColor=white)
![uv](https://img.shields.io/badge/uv-packaging-DE5FE9)

| Project | What it shows | Key finding |
| --- | --- | --- |
| [**asyncguard**](https://github.com/sushovan-gh/asyncguard) | Rate limiters (token bucket, sliding window), retry with jittered backoff, and circuit breakers for async and sync code, with an injectable clock and cancellation-safe permits | The injectable fake clock makes all 30 tests, including concurrency and property tests, run deterministically with zero real sleeps, and an uncontended token-bucket acquire costs about 0.87 µs (1.15M ops/s). |
| [**kvlite**](https://github.com/sushovan-gh/kvlite) | Bitcask-style storage engine: append-only log, CRC-checked records, torn-write crash recovery, crash-safe compaction, and hint files | `fsync` policy dominates write speed (10.1k puts/s with fsync on every write vs. 257k/s with none), and compaction reclaimed 46.8 MB of 150.5 MB under 50% overwrite churn. |
| [**sqlq**](https://github.com/sushovan-gh/sqlq) | Durable SQLite job queue with atomic claims, leases, retries, a dead-letter queue, and thread, process, and asyncio workers that survive SIGKILL | WAL mode made enqueue about 7× faster than the default journal (18.5k vs. 2.5k jobs/s), while end-to-end throughput stays flat at 1.5k–1.9k jobs/s from 1 to 8 workers because SQLite allows one writer at a time. |
