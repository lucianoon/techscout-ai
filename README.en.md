# TechScout AI

*[Versão em português](README.md)*

[![CI](https://github.com/lucianoon/techscout-ai/actions/workflows/ci.yml/badge.svg)](https://github.com/lucianoon/techscout-ai/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Python 3.11+](https://img.shields.io/badge/python-3.11+-blue.svg)](https://www.python.org/downloads/)

<!-- DEMO_LINK_START -->
**[🌐 Live demo](https://techscout-demo.onrender.com)** — GraphRAG answering over the sample corpus.
<!-- DEMO_LINK_END -->

A market-intelligence system that treats **relationships** as first-class
citizens. An LLM extracts *subject–relation–object* triples from news articles
and materialises them into a NetworkX graph; in parallel, the same texts go
into a ChromaDB vector index. A query hits both structures, and the answer is
synthesised over both — with the graph facts shown verbatim, so you can see
*why* a connection was asserted.

## Why a graph, when vector search already exists

Vector search retrieves passages *similar* to the question. It does well on
"what is being said about LLM optimisation" and poorly on "what connects
Nebula AI to OldTech" — because the answer lives in no single passage: it
emerges from two sentences in different documents.

That is exactly what the graph solves.
`Pedro Santos --[former_employee_of]--> OldTech` and
`Pedro Santos --[advisor_to]--> Nebula AI` come from separate articles; the
link only exists once both became edges. Neighbourhood expansion walks those
hops; the vector index covers everything else.

## Evidence at a glance

| Evidence | What it demonstrates |
|---|---|
| Measured baseline: Recall@K and MRR | Graph, BM25 and their fusion, over a labelled dataset |
| LLM extraction measured against gold | Triple precision/recall and what its error costs downstream |
| 212 offline tests | Graph, persistence, LLM parsing, ingestion, sources and metrics |
| 82% branch coverage, ≥ 75% gate in CI | Coverage measured, regressions blocked |
| Suite and baseline run without `OPENAI_API_KEY` | Dependency injection plus deterministic retrievers |
| Baseline re-run on every push | A ranking change shows up in the CI log |
| `ruff` + `mypy` as gates | Lint and types enforced, not aspirational |
| JSON persistence, pickle refused | Loading a graph does not execute arbitrary code |

## Retrieval baseline

Both sides return a ranked list of documents and are scored against the same
labels. 15 documents, 15 labelled questions, hand-curated graph — to separate
*retrieval* quality from *extraction* quality.

**Relational questions** (n=10), k=5:

| Retriever | Recall@5 | MRR |
|---|---:|---:|
| BM25 | 0.750 | 0.767 |
| Graph | **0.800** | 0.708 |
| Hybrid (RRF) | **0.800** | **0.850** |

```bash
python -m techscout.evaluation -k 5   # reproduces it, no API key
```

**What the numbers say — and what they don't.** The graph reaches more
relevant documents than BM25, but *ranks them worse*: it finds what matters
and fails to put it first. And that recall advantage is **not stable**: the
graph wins at k=2 and k=5 and loses at k=3. With 15 questions that is noise —
there is no basis to claim the graph beats BM25 on recall.

The finding that does hold is different: **the hybrid matches or beats both at
every k and on both metrics**. That is what justifies keeping both structures
instead of picking one. On the factual control questions BM25 scores
perfectly, as expected — had the graph won there, the dataset would be biased.

### What extraction error costs

The table above uses a curated graph, to isolate retrieval from extraction.
But in production the graph comes from an LLM — so that was measured too:

| | Extraction (pair F1) | Graph Recall@5 | MRR |
|---|---:|---:|---:|
| Curated graph | — | 0.778 | 0.694 |
| Graph extracted by `gpt-3.5-turbo` | 0.857 | 0.778 | 0.799 |

**The cost is close to zero** — and the reason is structural: retrieval
depends on *provenance* (which document asserted the fact), not on the
relation label. A triple with the wrong label still points at the right
document. Even in the first run, at 0.455 strict F1, Recall dropped only
0.056.

The measurement also surfaced a concrete defect: the prompt asked for "short,
descriptive relations" while announcing a closed vocabulary. The model obeyed
the wrong instruction and invented 15 labels. With the contradiction removed,
vocabulary adherence went from 41.4% to 87.0% and **pair-level recall reached
1.000** — every connection in the gold graph found.

```bash
make eval-extraction   # uses the versioned cache, no API calls
```

Methodology, the full prompt A/B and the limitations — including the fact that
the prompt was tuned on the same 15 documents, which makes the numbers
optimistic — in [docs/BENCHMARK_RESULTS.md](docs/BENCHMARK_RESULTS.md). Still
**not** measured: faithfulness of the final synthesised answer.

## Architecture

```
articles (RSS / NewsAPI / file)
        │
        ├──► TripleExtractor ──► validated triples ──► GraphRAG (NetworkX)
        │      (LLM, closed                              │  graph_data.json
        │       relation vocabulary)                     │
        │                                                ├─ search()          textual match + expansion
        │                                                └─ semantic_search() node embeddings
        │
        └──► VectorStore (ChromaDB) ──► similarity_search()
                        │
                        ▼
              LLM synthesis over both contexts
```

| Module | Responsibility |
|---|---|
| `triple_extractor.py` | Extracts and **validates** triples; drops malformed JSON |
| `graph_rag.py` | Graph, textual and semantic search, JSON persistence |
| `vector_store.py` | ChromaDB, lazily built embeddings |
| `ingestion.py` | Orchestrates extraction → graph → index → vectors |
| `data_sources.py` | RSS feeds and NewsAPI, with rate limiting |
| `ui/` | Streamlit: sidebar, form, pyvis visualisation |

## Installation

```bash
git clone https://github.com/lucianoon/techscout-ai.git
cd techscout-ai
uv sync --extra dev --locked   # installs the package and the versions pinned in uv.lock

cp .env.example .env           # fill in OPENAI_API_KEY
```

Versions come from `uv.lock`, so the local environment, CI and the Docker image
resolve exactly the same dependencies. Install [uv](https://docs.astral.sh/uv/) if
you do not have it; the `Makefile` targets already use `uv run`.

## Usage

```bash
# 1. Ingest the sample corpus (4 fictional articles)
python scripts/ingest.py

# or from real RSS feeds
python scripts/ingest_online.py

# 2. Interface
streamlit run streamlit_app.py
```

Questions that exercise the graph, not just the vector index:

- *Who is Ana Souza and what is she involved in?*
- *What links Nebula AI to OldTech?*
- *Which investors appear connected to technical founders?*

### Docker

```bash
docker compose up --build     # http://localhost:8501
```

## Configuration

Every variable is documented in [`.env.example`](.env.example). The ones that
most change behaviour:

| Variable | Default | Effect |
|---|---|---|
| `OPENAI_API_KEY` | — | Required. Without it semantic search degrades to textual |
| `OPENAI_MODEL` | `gpt-3.5-turbo` | Extraction and synthesis model |
| `VECTOR_SEARCH_K` | `3` | Documents returned per query |
| `GRAPH_EXPANSION_DEPTH` | `1` | Degrees of separation walked in the graph |
| `ALLOW_PICKLE_GRAPH_LOAD` | `0` | See [Security](#security) before enabling |

## Development

```bash
make check     # lint + typecheck + test — exactly what CI runs
make test      # pytest with branch coverage and a 75% floor
make eval      # Recall@K and MRR for the graph, BM25 and their fusion
```

Tests must not depend on an API key or the network. `TripleExtractor` and
`VectorStore` accept injected clients; the `no_api_key` fixture covers the
degraded path. See [CONTRIBUTING.md](CONTRIBUTING.md).

## Known limitations

In order of importance to anyone evaluating this project:

1. **The baseline is too small to be conclusive.** 15 questions and 15
   documents: one question more or less moves Recall by ~0.07. Treat gaps
   below ~0.10 as indistinguishable, and read the
   [k=3 inversion](docs/BENCHMARK_RESULTS.md#leitura-honesta) before quoting
   any number.
2. **The extraction prompt was tuned on the same corpus that evaluates it.**
   The prompt-v2 gains are optimistic: a held-out corpus is needed to know how
   much of them survives on unseen text.
3. **Triple quality is LLM quality.** Extraction uses a closed vocabulary
   (`founded`, `invested_in`, `acquired`, …) at temperature 0, which buys
   consistency, not correctness. Wrong triples become wrong edges, and the
   graph cannot tell them apart.
3. **Graphs built before the directed version lost direction.** The graph is now
   a `MultiDiGraph`: it keeps subject and object, and allows several relations
   between the same pair. Old files still load, with a warning, but may contain
   inverted or overwritten relations; re-run ingestion.
4. **Full reindexing.** When the node count diverges from the vector index,
   the index is rebuilt in full — fine at thousands of nodes, not at hundreds
   of thousands.
5. **Minimal sample corpus.** Four fictional articles: enough to demonstrate
   the mechanism, not enough for any conclusion about scale.

## Security

Older versions persisted the graph as `pickle`. Deserialising pickle
**executes code** contained in the file, so that path is disabled by default
and only runs with `ALLOW_PICKLE_GRAPH_LOAD=1`. The current format is JSON.
Prefer re-running ingestion over enabling the flag.

Because the system ingests external text and hands it to an LLM, **prompt
injection through an ingested document** is a real vector. See
[SECURITY.md](SECURITY.md).

## Documentation

- [Retrieval baseline results](docs/BENCHMARK_RESULTS.md)
- [Detailed architecture](docs/ARCHITECTURE.md)
- [Data sources and online ingestion](docs/DATA_SOURCES.md)
- [Interface usage](docs/USAGE.md)
- [Troubleshooting](docs/TROUBLESHOOTING.md)

## License

MIT — see [LICENSE](LICENSE).
