# RAG — From Zero to Production

A hands-on learning repository built by doing, breaking things, and measuring what actually improves.

## What makes this different

Most RAG repos show you the happy path. This one starts by building the simplest possible thing, documenting exactly how it fails, then fixing each failure with evidence. Every technique has a before/after eval score — no claims without numbers.

## Learning arc

| Phase | Focus | Experiments |
|---|---|---|
| 0 | Foundations — build RAG from scratch | 00–02 |
| 1 | Retrieval quality | 03–07 |
| 2 | Generation quality | 08–11 |
| 3 | Advanced architectures | 12–16 |
| 4 | Evaluation as a system | 17–19 |
| 5 | Production patterns | 20–24 |
| 6 | Frontier techniques (2025–2026) | 25–29 |

## Setup

```bash
cp .env.example .env
# Fill in your API keys

uv sync
uv run jupyter lab
```

## How to read this repo

1. Start at `experiments/00_naive_rag/notebook.ipynb`
2. Read the `experiment_log.md` in each folder — hypothesis → failures → results → conclusions
3. `src/rag/` is the shared library that grows as patterns are extracted from notebooks
4. `datasets/eval_qa.json` is the single ground-truth dataset used for all retrieval evals

## Experiment log template

Each experiment folder contains an `experiment_log.md` with:
- **Hypothesis** — what I expected before running
- **What broke** — failures encountered (the most valuable section)
- **Results** — metric table with actual numbers
- **Conclusion** — what moved the needle and why
- **Open questions** — what I still don't understand
