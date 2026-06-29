# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

```bash
# Install / sync dependencies
uv sync

# Run Jupyter Lab
uv run jupyter lab

# Execute a notebook non-interactively (CI / verification)
uv run jupyter nbconvert --to notebook --execute experiments/00_naive_rag/notebook.ipynb

# Run a Python script
uv run python src/rag/eval/score.py

# Add a new dependency
uv add <package>
```

## Architecture

This repo has two distinct layers:

**`experiments/`** — One folder per experiment, numbered `00_` through `29_`. Each contains:
- `notebook.ipynb` — the experiment itself, meant to be run top-to-bottom
- `experiment_log.md` — hypothesis, failures, result table, conclusion (fill this during/after running)
- `results/` — saved eval outputs (JSON/CSV) for comparison across experiments

**`src/rag/`** — A shared Python library that grows over time. Code stays in notebooks until a pattern is proven useful across 2+ experiments, then it gets extracted here. Subpackages:
- `loaders/` — document ingestion (PDF, text, web)
- `chunkers/` — chunking strategies (fixed, sentence, semantic)
- `embedders/` — embedding model wrappers (OpenAI, local via Ollama)
- `retrievers/` — retrieval strategies (cosine, BM25, hybrid, reranker)
- `generators/` — LLM call wrappers (OpenAI, Anthropic, Ollama)
- `eval/` — ragas wrappers and custom scorers

**`datasets/`** — Source docs go in `datasets/corpus/`. The hand-labeled eval set lives at `datasets/eval_qa.json` (50 Q&A pairs, built in experiment 01). All retrieval experiments use this same file so scores are comparable.

## Key conventions

- **Experiment log first**: Before running a new experiment, write the Hypothesis section. After running, fill in What Broke and Results. Never leave Results empty.
- **Metrics that matter**: Retrieval experiments use Recall@5 and MRR. Generation experiments use `faithfulness` and `answer_relevancy` from ragas. Always compare against the experiment `00_naive_rag` baseline.
- **No magic**: Phases 0–2 use raw Python + OpenAI SDK only. LangChain/LlamaIndex are introduced in Phase 3+ as a comparison, not a foundation.
- **Local vs cloud LLMs**: Use `OLLAMA_BASE_URL` / `LMSTUDIO_BASE_URL` from `.env` for local models. The `src/rag/generators/` wrappers normalize the interface so experiments can swap providers with one line.
- **Vector DB progression**: Chroma (local, Phase 0–1) → Qdrant (Phase 5) → pgvector (optional). Don't skip ahead — the migration experiments are part of the learning.

## Experiment log template

Every `experiment_log.md` must follow this structure:

```markdown
## Hypothesis
## Baseline
## What I tried
## What broke
## Results  ← metric table with actual numbers
## Conclusion
## Open questions
```
