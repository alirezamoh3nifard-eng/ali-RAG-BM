# RAGScope

[![CI](https://github.com/alirezamoh3nifard-eng/rag-scope/actions/workflows/ci.yml/badge.svg)](https://github.com/alirezamoh3nifard-eng/rag-scope/actions/workflows/ci.yml)
[![Python 3.10+](https://img.shields.io/badge/python-3.10%2B-blue.svg)](https://www.python.org/)
[![License: MIT](https://img.shields.io/badge/license-MIT-green.svg)](LICENSE)

**Measure retrieval before optimizing generation.**

RAGScope is a small, transparent Python toolkit for benchmarking the retrieval component of retrieval-augmented generation (RAG) systems. It combines runnable lexical baselines, standard ranking metrics, query-level bootstrap intervals, paired comparisons, and reproducible JSON/Markdown reports—without requiring an API key or external service.

The project is intentionally scoped: it evaluates **retrieval**, not answer correctness or faithfulness. That makes results easier to inspect and reproduce.

## Features

- **Three working retrievers:** Okapi BM25, cosine-normalized sublinear TF-IDF, and weighted reciprocal rank fusion (RRF).
- **Six ranking metrics:** hit rate, precision, recall, MRR, average precision, and nDCG at a configurable cutoff.
- **Uncertainty estimates:** nonparametric query-level bootstrap confidence intervals with a fixed seed.
- **Paired comparisons:** candidate-minus-baseline deltas computed on identical queries.
- **Unicode support:** the tokenizer handles English, Persian, Arabic, and other Unicode scripts.
- **Traceable chunking:** token windows include stable ids, source ids, and offsets.
- **Strict JSONL validation:** duplicate ids, unknown relevance labels, and malformed records fail with useful line numbers.
- **Automation-ready output:** JSON for pipelines and Markdown for pull requests or benchmark artifacts.
- **No hidden network calls:** indexing, search, and evaluation run locally.

## Quick start

Requires Python 3.10 or newer.

```bash
git clone https://github.com/alirezamoh3nifard-eng/rag-scope.git
cd rag-scope
python -m venv .venv
source .venv/bin/activate       # Windows PowerShell: .venv\Scripts\Activate.ps1
python -m pip install -e ".[dev]"
```

Run the included benchmark:

```bash
rag-scope evaluate \
  --corpus examples/corpus.jsonl \
  --queries examples/queries.jsonl \
  --retriever hybrid \
  --k 3 \
  --json artifacts/evaluation.json \
  --markdown artifacts/evaluation.md
```

Compare hybrid retrieval against BM25 on exactly the same queries:

```bash
rag-scope compare \
  --corpus examples/corpus.jsonl \
  --queries examples/queries.jsonl \
  --baseline bm25 \
  --candidate hybrid \
  --k 3 \
  --markdown artifacts/comparison.md
```

Search interactively from the terminal:

```bash
rag-scope search \
  --corpus examples/corpus.jsonl \
  --query "How does reciprocal rank fusion work?" \
  --retriever hybrid \
  --k 3
```

The module entry point is equivalent: replace `rag-scope` with `python -m ragscope`.

Reproducible outputs from the included toy dataset are checked in: [evaluation report](examples/evaluation.md) and [paired comparison](examples/comparison.md). Their perfect or zero-delta results describe only this small lexical example—not production performance.

## Data format

### Corpus (`corpus.jsonl`)

One document per line. `metadata` is optional.

```json
{"id":"doc-001","text":"BM25 ranks documents using lexical evidence.","metadata":{"source":"handbook","page":12}}
```

### Labeled queries (`queries.jsonl`)

`relevant_ids` must contain **all** known relevant document ids for the query. Metrics assume binary relevance.

```json
{"id":"query-001","question":"How does BM25 rank documents?","relevant_ids":["doc-001"]}
```

Do not put train/test examples in the same benchmark without documenting the split. Keep a held-out query set when tuning chunking, retrieval parameters, or fusion weights.

## Python API

```python
from ragscope import (
    Document,
    HybridRetriever,
    QuerySample,
    evaluate,
)

documents = [
    Document(id="a", text="BM25 is a lexical ranking function."),
    Document(id="b", text="Dense retrieval uses embedding vectors."),
]
queries = [
    QuerySample(id="q1", question="lexical ranking", relevant_ids=("a",)),
]

retriever = HybridRetriever(documents)
report = evaluate(retriever, queries, k=2, bootstrap_samples=500, seed=42)
print(report.metrics)
print(report.confidence_intervals["mrr"])
```

Custom retrievers can subclass `BaseRetriever` and return ranked `SearchHit` objects. This keeps evaluation independent from a specific vector database or embedding provider.

## Metric definitions

All metrics are computed at cutoff `k` with binary relevance:

| Metric | Definition |
|---|---|
| Hit rate@k | 1 if at least one relevant document appears in the top k; otherwise 0 |
| Precision@k | Relevant documents in the top k divided by k |
| Recall@k | Retrieved relevant documents divided by all labeled relevant documents |
| MRR@k | Reciprocal rank of the first relevant result, averaged over queries |
| AP@k | Precision at relevant ranks, normalized by min(total relevant, k) |
| nDCG@k | Discounted cumulative gain divided by ideal DCG, using binary gains |

For confidence intervals, complete queries—not individual documents—are resampled with replacement. Reported 95% intervals use the 2.5th and 97.5th percentiles of bootstrap metric means. Comparisons resample paired per-query deltas.

**Interpretation caution:** an interval describes variation over this labeled query sample. It does not establish production generalization, user impact, or answer quality. A comparison interval crossing zero should not be presented as a reliable improvement.

## Repository layout

```text
src/ragscope/
├── retrieval.py     # BM25, TF-IDF, hybrid RRF
├── evaluation.py    # metrics, bootstrap, paired comparison
├── chunking.py      # traceable token windows
├── io.py            # strict JSONL loading and JSON reports
├── reporting.py     # Markdown reports
└── cli.py           # evaluate, compare, search
examples/            # runnable corpus and labeled queries
tests/               # unit and end-to-end CLI tests
docs/                # architecture and benchmark guidance
```

## Development

```bash
pytest --cov=ragscope --cov-report=term-missing
ruff check .
```

CI runs the test suite and static lint checks on Python 3.10, 3.11, and 3.12 for every push and pull request.

See [CONTRIBUTING.md](CONTRIBUTING.md) for the pull-request workflow and [docs/benchmarking.md](docs/benchmarking.md) for dataset design guidance.

## Limitations and roadmap

RAGScope currently provides lexical baselines, not neural embeddings, LLM-as-a-judge scoring, or a vector database. Small example data demonstrates the workflow but is **not** evidence of state-of-the-art performance.

Planned next steps:

1. Optional `sentence-transformers` adapter with cached embeddings.
2. Graded relevance labels and explicit qrels import.
3. Latency and index-memory measurements.
4. Regression thresholds for CI benchmark gates.
5. Additional public benchmark presets with documented licenses.

## راهنمای کوتاه فارسی

این پروژه بخش بازیابی اطلاعات در سامانه‌های RAG را ارزیابی می‌کند. برای شروع، پس از نصب وابستگی‌ها، دستور زیر را اجرا کنید:

```bash
rag-scope evaluate --corpus examples/corpus.jsonl --queries examples/queries.jsonl --retriever hybrid --k 3
```

خروجی شامل شش معیار رتبه‌بندی، نتیجه هر پرسش و بازه اطمینان Bootstrap است. داده‌های فارسی نیز با tokenizer پروژه پشتیبانی می‌شوند. برای ارائه نتیجه معتبر، از پرسش‌های نماینده و برچسب‌های مرتبط کامل استفاده کنید و عدد حاصل روی مثال کوچک را به‌عنوان معیار عملکرد واقعی معرفی نکنید.

## Contributing and security

Bug reports, reproducible benchmarks, documentation improvements, and focused pull requests are welcome. See [CONTRIBUTING.md](CONTRIBUTING.md). Please do not open public issues for suspected vulnerabilities; use the process in [SECURITY.md](SECURITY.md).

## License

MIT © 2026 [alirezamoh3nifard-eng](https://github.com/alirezamoh3nifard-eng). See [LICENSE](LICENSE).
