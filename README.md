# Sushovan Mandal

AI engineer building 100% local, open-source LLM systems with reproducible, honest benchmarks.

![Python](https://img.shields.io/badge/Python-3.13-3776AB?logo=python&logoColor=white)
![Ollama](https://img.shields.io/badge/Ollama-Local%20LLMs-000000?logo=ollama&logoColor=white)
![Qdrant](https://img.shields.io/badge/Qdrant-Vector%20DB-DC244C)
![FastAPI](https://img.shields.io/badge/FastAPI-Serving-009688?logo=fastapi&logoColor=white)
![LangGraph](https://img.shields.io/badge/LangGraph-Agents-1C3C3C)
![Docker](https://img.shields.io/badge/Docker-Compose-2496ED?logo=docker&logoColor=white)

> **Principle:** 100% local, no paid APIs, real CPU numbers — every table and chart is generated from reproducible scripts run on an 8-core Xeon CPU (no GPU).

## Featured Projects

| Project | What it shows | Key finding |
| --- | --- | --- |
| [**rag-at-scale**](https://github.com/sushovan-gh/rag-at-scale) | Local RAG pipeline with Qdrant pre-filtered document-level ACLs, fixed vs. semantic chunking, and refusal testing at 100 / 1k / 5k docs | Dense Recall@5 fell from 100% to 90.0% at 5k docs before hybrid reranking restored 100%, with 0% hallucination on 10 unanswerable questions and verified ACL isolation. |
| [**single-vs-multi-agent**](https://github.com/sushovan-gh/single-vs-multi-agent) | Head-to-head benchmark of a single ReAct agent vs. a 4-role LangGraph workflow (Planner, Researcher, Writer, Critic) across 15 local synthesis topics | On CPU, multi-agent was 40.4% slower with 56.2% lower quality (3.07 vs. 7.00; 13.3% vs. 66.7% success) as sequential multi-file calls hit timeouts. |
| [**llm-serving-benchmark**](https://github.com/sushovan-gh/llm-serving-benchmark) | OpenAI-compatible FastAPI streaming wrapper over Ollama, load-tested for 1–50 concurrent users with Q4 vs. Q8 quantization and cost modeling | One CPU runner saturated at 1 user (20%–92% errors at 5–50 users for Q4), and `q8_0` decoded faster than `q4_K_M` on this Xeon (1.62 vs. 0.98 tok/s) with higher quality (8.9 vs. 8.3). |

## Coming Next

- **Local LLM Red-Team & Guardrails Benchmark:** Measuring prompt-injection and jailbreak success rates on local models before and after a defense layer.
- **Tool-Calling & Structured-Output Reliability Benchmark:** Measuring JSON schema adherence and function-calling accuracy across local models with and without constrained decoding.
