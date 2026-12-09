<div align="center">

<img src="assets/hero.svg" alt="Dinesh Yadav: AI Engineer, Forward Deployed Engineer" width="100%"/>

```
██████╗ ██╗███╗   ██╗███████╗███████╗██╗  ██╗
██╔══██╗██║████╗  ██║██╔════╝██╔════╝██║  ██║
██║  ██║██║██╔██╗ ██║█████╗  ███████╗███████║
██║  ██║██║██║╚██╗██║██╔══╝  ╚════██║██╔══██║
██████╔╝██║██║ ╚████║███████╗███████║██║  ██║
╚═════╝ ╚═╝╚═╝  ╚═══╝╚══════╝╚══════╝╚═╝  ╚═╝
██╗   ██╗ █████╗ ██████╗  █████╗ ██╗   ██╗
╚██╗ ██╔╝██╔══██╗██╔══██╗██╔══██╗██║   ██║
 ╚████╔╝ ███████║██║  ██║███████║██║   ██║
  ╚██╔╝  ██╔══██║██║  ██║██╔══██║╚██╗ ██╔╝
   ██║   ██║  ██║██████╔╝██║  ██║ ╚████╔╝
   ╚═╝   ╚═╝  ╚═╝╚═════╝ ╚═╝  ╚═╝  ╚═══╝
```

![Role](https://img.shields.io/badge/AI_Engineer-22d3ee?style=for-the-badge&labelColor=0b0f1a)
![Role](https://img.shields.io/badge/Forward_Deployed-a78bfa?style=for-the-badge&labelColor=0b0f1a)
![Location](https://img.shields.io/badge/Bengaluru-f472b6?style=for-the-badge&labelColor=0b0f1a)
[![X](https://img.shields.io/badge/X-@dinshydv-ffffff?style=for-the-badge&logo=x&logoColor=white&labelColor=0b0f1a)](https://x.com/dinshydv)

</div>

---

I build AI systems that run for real: agents with memory and human approval, retrieval that cites its sources, and models served fast and cheap. I measure what I claim, say what I haven't measured, and fix bugs upstream in the open-source tools I use.

```text
   ┌──────────────┐     ┌──────────────┐     ┌──────────────┐     ┌──────────────┐
   │    BUILD     │ ──▶ │   MEASURE    │ ──▶ │   ADMIT      │ ──▶ │    SHIP      │
   │ agents · RAG │     │ evals · CI   │     │ what's not   │     │ real systems │
   │ vision       │     │ golden sets  │     │ measured     │     │ real users   │
   └──────────────┘     └──────────────┘     └──────────────┘     └──────────────┘
```

<img src="assets/measure.svg" alt="I measure what I claim" width="100%"/>

<br/>

<img src="assets/cards.svg" alt="Build, measure, ship" width="100%"/>

<br/>

<img src="assets/dots-a.svg" alt="" width="100%"/>

<br/>

<img src="assets/projects.svg" alt="Projects" width="100%"/>

## ◢ The work

### 🪔 [diya](https://github.com/dineshyadav03/diya)
A personal AI assistant that runs on your own computer. Local LLM (Ollama), tool calling, memory that is reviewed before it is trusted, actions that wait for approval, a Next.js voice UI. About 8,200 tests run on every push; built for a 16 GB laptop with no GPU.

```text
   you ──▶ [ local LLM · Ollama ] ──▶ proposal ──▶ ⏸  YOUR APPROVAL ──▶ action
                    │
                    └──▶ memory ──▶ 🔍 reviewed ──▶ trusted
```

### 📚 [taxcite](https://github.com/dineshyadav03/taxcite)
Citation-grounded RAG over Indian income-tax law (the 2025 and 1961 Acts) with exact section numbers. Ten standard RAG patterns plus three original ones, evaluated against a hand-verified golden set.

```text
   question ──▶ [ 10 standard patterns + 3 original ] ──▶ answer ──▶ § Act · Chapter · Section
```

### 🌸 [bloomlens](https://github.com/dineshyadav03/bloomlens)
Flower species from a photo (BioCLIP 2 + Qdrant + a Gemini agent). 82.7% top-1 on a test set evaluated once, with the threshold frozen on a separate dev set first; it declines flowers it doesn't know.

```text
   📷 photo ──▶ BioCLIP 2 ──▶ Qdrant ──▶ candidates ──▶ Gemini agent ──▶ species
                                  │
                                  └── unknown flower? ──▶ ✋ abstain
```

### 🛡️ [aegis](https://github.com/dineshyadav03/aegis)
A 6-stage LangGraph security pipeline with GraphRAG (Neo4j + Voyage AI) over real CVE and MITRE ATT&CK data. 128 tests, 95% coverage. Only one action ever runs without a human.

```text
   INGEST ─▶ DETECT ─▶ CLASSIFY ─▶ REFLECT ─▶ RESPOND ─▶ REPORT
                           ▲          │
                           └──────────┘  self-critique loop
```

### 🔎 [ai-incident-rag](https://github.com/dineshyadav03/ai-incident-rag)
RAG over real AI production postmortems: hybrid retrieval, reranking, a refusal gate, prompt-injection guardrails and a RAGAS evaluation in CI.

```text
   query ──▶ hybrid retrieval ──▶ rerank ──▶ refusal gate ──▶ cited answer
```

### 🧠 [glassbox-md](https://github.com/dineshyadav03/glassbox-md)
A six-agent pipeline that shows every reasoning step from documents to a ranked differential (educational demo, not for clinical use).

```text
   documents ──▶ [ agent 1 → 2 → 3 → 4 → 5 → 6 ] ──▶ ranked differential
                      every step visible
```

<img src="assets/dots-b.svg" alt="" width="100%"/>

<br/>

## ◢ Open source

<img src="assets/opensource.svg" alt="5 merged, 3 in review" width="100%"/>

**Merged**

- **[zed-industries/zed](https://github.com/zed-industries/zed/pull/62859)**: fixed window placement on a secondary monitor with different DPI scaling
- **[home-assistant/core](https://github.com/home-assistant/core/pull/179585)**: added the missing `charged` state to the NUT battery charger integration
- **[pipeshub-ai/pipeshub-ai](https://github.com/pipeshub-ai/pipeshub-ai/pull/3098)**: org signup returns 400 instead of 500 for validation errors
- **[excalidraw/excalidraw](https://github.com/excalidraw/excalidraw/pull/11908)**: removed an obsolete contribution workflow from the docs
- **[mlflow/mlflow](https://github.com/mlflow/mlflow/pull/25521)**: a string `experiment_id` broke evaluation datasets on PostgreSQL (psycopg v3)

**In review**

- **[ggml-org/llama.cpp](https://github.com/ggml-org/llama.cpp/pull/27318)**: server undercounted `completion_tokens` / `total_tokens` when `n > 1`
- **[ollama/ollama](https://github.com/ollama/ollama/pull/17909)**: a stray `LLAMA_API_KEY` reached the llama-server subprocess and caused spurious 401s
- **[anthropics/claude-agent-sdk-python](https://github.com/anthropics/claude-agent-sdk-python/pull/1224)**: `receive_response()` returned before background agent work finished

## ◢ Focus

```text
   ┌─────────────────┬─────────────┬─────────┬─────────┬───────────────────┬──────────────────┐
   │  LLM inference  │   Agents    │   RAG   │  Evals  │  Computer vision  │  Developer tools │
   └─────────────────┴─────────────┴─────────┴─────────┴───────────────────┴──────────────────┘
```

<div align="center">

[![X](https://img.shields.io/badge/follow-@dinshydv-22d3ee?style=for-the-badge&logo=x&labelColor=0b0f1a)](https://x.com/dinshydv)

```text
   ░▒▓█  thanks for stopping by  █▓▒░
```

</div>
