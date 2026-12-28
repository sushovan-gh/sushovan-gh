# Sushovan Mandal

Software & AI engineer and independent researcher working on local LLM systems, agent security and verification, and data-intensive infrastructure.

---

## AI Engineering Portfolio

Full index, setup guide, and roadmap: [**ai-engineering-portfolio**](https://github.com/sushovan-gh/ai-engineering-portfolio)

![Python](https://img.shields.io/badge/Python-3.13-3776AB?logo=python&logoColor=white)
![Ollama](https://img.shields.io/badge/Ollama-Local%20LLMs-000000?logo=ollama&logoColor=white)
![Qdrant](https://img.shields.io/badge/Qdrant-Vector%20DB-DC244C)
![FastAPI](https://img.shields.io/badge/FastAPI-Serving-009688?logo=fastapi&logoColor=white)
![LangGraph](https://img.shields.io/badge/LangGraph-Agents-1C3C3C)
![Docker](https://img.shields.io/badge/Docker-Compose-2496ED?logo=docker&logoColor=white)

> 100% local, open-source models, no paid APIs, real CPU numbers (8-core Xeon, 15 GB RAM, no GPU).

| Project | What it shows | Key finding |
| --- | --- | --- |
| [**rag-at-scale**](https://github.com/sushovan-gh/rag-at-scale) | Local RAG with Qdrant pre-filtered document-level ACLs, fixed vs. semantic chunking, and refusal eval at 100 / 1k / 5k docs | Dense Recall@5 dropped from 100% to 90.0% at 5k docs before hybrid reranking restored 100%, with 0% hallucination on 10 unanswerable questions and verified ACL isolation. |
| [**single-vs-multi-agent**](https://github.com/sushovan-gh/single-vs-multi-agent) | Single ReAct agent vs. 4-role LangGraph pipeline (Planner, Researcher, Writer, Critic) on 15 local synthesis topics | On CPU, multi-agent was 40.4% slower with 56.2% lower quality (3.07 vs. 7.00; 13.3% vs. 66.7% success) as sequential multi-file calls timed out. |
| [**llm-serving-benchmark**](https://github.com/sushovan-gh/llm-serving-benchmark) | OpenAI-compatible FastAPI streaming wrapper over Ollama, load-tested for 1–50 concurrent users with Q4 vs. Q8 and cost modeling | One CPU runner saturated at 1 user (20%–92% errors at 5–50 users for Q4), and `q8_0` decoded faster than `q4_K_M` on this Xeon (1.62 vs. 0.98 tok/s) with higher judge score (8.9 vs. 8.3). |

**Coming next:** a local LLM red-team & guardrails benchmark, a structured-output / tool-calling reliability benchmark, and a per-file Researcher fix for `single-vs-multi-agent`.

---

## Independent Research & Systems Prototypes

| Repository | Description |
| --- | --- |
| [**neuronpager**](https://github.com/sushovan-gh/neuronpager) | Sub-expert 32 KB SSD paging (`.npg`) and standalone C99/AVX-512 runtime for running Mixture-of-Experts LLMs beyond physical RAM. |
| [**cap-weave**](https://github.com/sushovan-gh/cap-weave) | Decentralized, sender-constrained Ed25519 cryptographic capability delegation and cascade-revocation engine for multi-agent AI systems. |
| [**claim-proof**](https://github.com/sushovan-gh/claim-proof) | Execution-time provenance, silent-assumption auditing, and deterministic invariant verification proxy/MCP server (DuckDB/PostgreSQL + `sqlglot`) for autonomous analytics agents. |
| [**dataflow-guard**](https://github.com/sushovan-gh/dataflow-guard) | Lakehouse/SQL-to-MCP runtime information-flow control and quantitative declassification firewall. |
| [**merkletape**](https://github.com/sushovan-gh/merkletape) | Tamper-evident Merkle-chained deterministic replay, side-effect-safe time-travel forking, and controlled fault injection for tool-using AI agents. |

---

## Applications & Prototypes

| Repository | Description |
| --- | --- |
| [**aurora-stay-qna**](https://github.com/sushovan-gh/aurora-stay-qna) | RAG-based Q&A assistant for hotel staff answering guest policy questions with source citations (Docling, FAISS, Flask, Streamlit, Docker). |
