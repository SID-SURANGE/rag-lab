# Datasets

Canonical test corpora used across experiments. The same datasets are reused intentionally so metric scores are comparable across phases.

## eval_qa.json
50 hand-labeled question-answer pairs. Built during experiment `01_chunking_strategies`.
Format: `[{"question": "...", "ground_truth": "...", "source_doc": "..."}]`

This is the single ground-truth dataset used for all retrieval and generation evals through Phase 3.

## corpus/
Source documents the Q&A pairs are derived from. Add PDFs or text files here.
Naming convention: `<topic>_<source>.pdf` e.g. `attention_arxiv.pdf`

## synthetic/
Auto-generated Q&A pairs produced in experiment `19_building_test_datasets`.
Not used as ground truth — used to understand synthetic eval limitations.
