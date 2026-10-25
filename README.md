# Dinesh Yadav

**AI Engineer · Forward Deployed Engineer** · Bengaluru

I build AI systems that run for real: agents with memory and human approval, retrieval that cites its sources, and models served fast and cheap. I measure what I claim, say what I haven't measured, and fix bugs upstream in the open-source tools I use.

**Now:** building [Token Lens](#now-building) in public: watch an LLM choose each word. Studying inference engineering.

## Projects

- **[diya](https://github.com/dineshyadav03/diya)**: a personal AI assistant that runs on your own computer. Local LLM (Ollama), tool calling, memory that is reviewed before it is trusted, actions that wait for approval, a Next.js voice UI. About 8,200 tests run on every push; built for a 16 GB laptop with no GPU.
- **[taxcite](https://github.com/dineshyadav03/taxcite)**: citation-grounded RAG over Indian income-tax law (the 2025 and 1961 Acts) with exact section numbers. Ten standard RAG patterns plus three original ones, evaluated against a hand-verified golden set.
- **[bloomlens](https://github.com/dineshyadav03/bloomlens)**: flower species from a photo (BioCLIP 2 + Qdrant + a Gemini agent). 82.7% top-1 on a test set evaluated once, with the threshold frozen on a separate dev set first; it declines flowers it doesn't know.
- **[aegis](https://github.com/dineshyadav03/aegis)**: a 6-stage LangGraph security pipeline with GraphRAG (Neo4j + Voyage AI) over real CVE and MITRE ATT&CK data. 128 tests, 95% coverage. Only one action ever runs without a human.
- **[ai-incident-rag](https://github.com/dineshyadav03/ai-incident-rag)**: RAG over real AI production postmortems: hybrid retrieval, reranking, a refusal gate, prompt-injection guardrails and a RAGAS evaluation in CI.
- **[glassbox-md](https://github.com/dineshyadav03/glassbox-md)**: a six-agent pipeline that shows every reasoning step from documents to a ranked differential (educational demo, not for clinical use).

## Open source

**Merged**

- **[zed-industries/zed](https://github.com/zed-industries/zed/pull/62859)**: fixed window placement on a secondary monitor with different DPI scaling
- **[home-assistant/core](https://github.com/home-assistant/core/pull/179585)**: added the missing `charged` state to the NUT battery charger integration
- **[pipeshub-ai/pipeshub-ai](https://github.com/pipeshub-ai/pipeshub-ai/pull/3098)**: org signup returns 400 instead of 500 for validation errors
- **[excalidraw/excalidraw](https://github.com/excalidraw/excalidraw/pull/11908)**: removed an obsolete contribution workflow from the docs

**In review**

- **[ggml-org/llama.cpp](https://github.com/ggml-org/llama.cpp/pull/27318)**: server undercounted `completion_tokens` / `total_tokens` when `n > 1`
- **[ollama/ollama](https://github.com/ollama/ollama/pull/17909)**: a stray `LLAMA_API_KEY` reached the llama-server subprocess and caused spurious 401s
- **[mlflow/mlflow](https://github.com/mlflow/mlflow/pull/25521)**: a string `experiment_id` broke evaluation datasets on PostgreSQL (psycopg v3)
- **[anthropics/claude-agent-sdk-python](https://github.com/anthropics/claude-agent-sdk-python/pull/1224)**: `receive_response()` returned before background agent work finished

## Now building

**Token Lens**: a small language model running in your browser that shows the top next words, their odds, the KV cache filling up, and what temperature really does. Built in public; follow along on [X](https://x.com/dinshydv).

## Focus

`LLM inference` `Agents` `RAG` `Evals` `Computer vision` `Developer tooling`

[X @dinshydv](https://x.com/dinshydv)
