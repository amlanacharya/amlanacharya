# Amlan Acharya

AI Platform Lead at Happiest Minds Technologies, based in India. I build multi-agent and retrieval systems for NBFC lenders and FMCG companies, with a rule that the model explains and deterministic tools produce the numbers.

**Portfolio:** [amlanacharya.github.io/portfolio](https://amlanacharya.github.io/portfolio/)

## How I build

1. Business-critical numbers come from deterministic SQL and tools, never from the model.
2. Retrieval finds evidence. The system of record decides.
3. Validation runs before the final answer is composed.
4. Anything that writes state stops at a human approval step.

## Selected work

All of it lives in [amlanacharya/portfolio](https://github.com/amlanacharya/portfolio).

| Project | What it is |
| --- | --- |
| [Advay](https://github.com/amlanacharya/portfolio/tree/main/2026/advay) | Local-first NBFC decision platform. FastAPI, PostgreSQL, Neo4j, Pinecone, LangGraph, Langfuse. Deterministic KPI backbone is built. |
| [Supply chain decision intelligence](https://github.com/amlanacharya/portfolio/tree/main/multi-agent) | LangGraph agents over a knowledge graph: state queries, root cause, simulation, and approval-gated actions. Router and embedding models benchmarked, RAG evaluated across four runs. |
| [Paper2Notebook](https://github.com/amlanacharya/portfolio/tree/main/paper-to-notebook) | Turns a research paper into a runnable PyTorch notebook. |

## Also

- **Data science:** Bayesian hierarchical mixed-effects models in PyMC for trade promotion response, and a hierarchical demand forecasting pipeline ([DS_Forecasting](https://github.com/amlanacharya/DS_Forecasting)).
- **Recommenders:** multi-engine content recommendation from semantic similarity to collaborative filtering to a knowledge graph.
- **Harness engineering:** eval-first RAG benchmarking with bootstrap confidence-interval gates, and agent pipelines traced end to end.

Client work is described without names, and repositories for it are shared only with the client's agreement.

## Stack

LangGraph, hybrid RAG (BM25 and vector search, reciprocal rank fusion, cross-encoder reranking), LangFuse, MLflow, Anthropic SDK, FastAPI, PostgreSQL, Neo4j, Qdrant, Redis, Docker.
