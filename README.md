# Dinesh Yadav

**Forward Deployed Engineer · AI Engineer**

I build and ship real-world AI systems — LLMs, agentic workflows, computer vision, and robotics — and work close to the problem: deploying, debugging, and hardening AI products in production. I also contribute fixes upstream to the open-source tools that power that work.

## Projects

- **[taxcite](https://github.com/dineshyadav03/taxcite)** — citation-grounded RAG over Indian income tax law, implementing all ten standard RAG architectural patterns plus three original ones over a shared retrieval substrate, evaluated against a hand-verified golden set.
- **[ai-incident-rag](https://github.com/dineshyadav03/ai-incident-rag)** — citation-grounded RAG over real AI/LLM production incident postmortems, with hybrid retrieval, reranking, CI-gated generation quality, and prompt-injection guardrails on free-tier infra.
- **[fineai](https://github.com/dineshyadav03/fineai)** — full-stack platform for fine-tuning Cohere models on custom datasets, with real API integration and a training dashboard.

## Merged

- **[pipeshub-ai/pipeshub-ai](https://github.com/pipeshub-ai/pipeshub-ai/pull/3098)** — fixed org signup returning HTTP 500 instead of 400 for validation errors (weak password, duplicate org, invalid domain)
- **[zed-industries/zed](https://github.com/zed-industries/zed/pull/62859)** — fixed a multi-monitor DPI window-placement bug

## In review

- **[anthropics/claude-agent-sdk-python](https://github.com/anthropics/claude-agent-sdk-python/pull/1224)** — fixed `ClaudeSDKClient.receive_response()` returning before background agent work finishes
- **[mlflow/mlflow](https://github.com/mlflow/mlflow/pull/25521)** — fixed a GenAI evaluation-dataset bug where a type mismatch broke Postgres tracking backends
- **[griptape-ai/griptape](https://github.com/griptape-ai/griptape/pull/2289)** — fixed image/audio MIME-format corruption in the MCP tool integration (approved, pending merge)
- **[ggml-org/llama.cpp](https://github.com/ggml-org/llama.cpp/pull/27318)** — fixed `completion_tokens`/`total_tokens` undercount in the server when `n > 1`
- **[home-assistant/core](https://github.com/home-assistant/core/pull/179585)** — added a missing device-state enum value to the NUT integration
- **[astral-sh/ruff](https://github.com/astral-sh/ruff/pull/27896)** — fixed a FURB103 lint false positive using type-inference analysis
- **[ollama/ollama](https://github.com/ollama/ollama/pull/17909)** — fixed a stray environment variable causing spurious 401 errors in the local LLM server
- **[excalidraw/excalidraw](https://github.com/excalidraw/excalidraw/pull/11908)** — removed obsolete contribution docs

## Focus areas

`LLMs` `Agents` `Computer Vision` `Robotics` `AEC` `Developer Tooling`
