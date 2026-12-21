---
name: rag-retrievers-rerankers-directory
description: Pure-stdlib curated directory and CLI for RAG retrieval, rank-fusion, and reranking tools across sparse/BM25 engines, late-interaction retrievers, reranker libraries, open-weight rerankers, and hosted APIs.
---

# rag-retrievers-rerankers-directory

Use this skill to list, filter, search, export, and regenerate the curated directory of RAG retrieval, multi-retriever fusion, and reranking tools (`retriever-dir` / `python3 main.py`).

## Guarantees and Scope

- Pure Python 3.10+ standard library runtime (`argparse`, `csv`, `dataclasses`, `enum`, `json`, `pathlib`): zero third-party runtime dependencies and zero network calls.
- Schema-validated catalog (`data.py`): every `Tool` record specifies `name`, `org`, `category` (`sparse_retrieval`, `late_interaction`, `reranker_lib`, `reranker_model`, `managed_reranker`), `url`, `open_source`, verified `license`, `note`, and `tags`.
- Deterministic `README.md` generation (`report.py` via `python3 main.py generate`) verified in CI via `git diff --exit-code README.md`.

## Deterministic CLI Workflow

```bash
# 1. List all retrieval and reranking tools or filter by category / open-source license
python3 main.py list
python3 main.py list --open-source
python3 main.py list --category sparse_retrieval
python3 main.py list --category reranker_lib

# 2. Search across names, organizations, algorithms, and tags
python3 main.py search rrf
python3 main.py stats

# 3. Export machine-readable JSON or CSV
python3 main.py export --format json
python3 main.py export --format csv > /tmp/retrievers.csv

# 4. Regenerate README.md after updating data.py or report.py and run tests
python3 main.py generate
PYTHONPATH=. python3 -m pytest -q
```

## Continuous `0-100` Analog Confidence Integration

When combining lexical BM25 (`bm25lite`, SQLite FTS5), dense `384-d` vectors, and scale-invariant Reciprocal Rank Fusion (`rrfuse`) inside an **Analog `0-100` Org Brain** (`org-brain-generator`), score retrieved evidence across continuous `0-100%` (`0-100`) Analog Confidence, Signal Strength, Freshness, and Contention dimensions calibrated around **`70%` (`70/100`) Default Usable Confidence** (`default_usable_confidence_0_100 = 70`), keeping sub-`70%` candidate passages retained in the manifold with their exact `0-100` score.

## Reference Files

- Generated catalog overview: [README.md](README.md)
- LLM discovery index: [llms.txt](llms.txt)
- Curated tool registry: [data.py](data.py)
- License terms: [LICENSE](LICENSE)
