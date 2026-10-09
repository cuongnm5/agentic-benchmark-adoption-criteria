# Agentic Benchmark Adoption Criteria (ABAC): corpus and codebook

> **Anonymised for double-blind review.** Author names and affiliations have been removed.
> Attribution will be added after the review period.

This repository releases the corpus behind the paper *The Reach of Agentic Benchmarks: Coverage,
Adaptation, and Criteria for Use*: **476 agentic benchmarks** whose latest release falls between
January 2022 and July 2026, each coded along **eleven dimensions** covering what a benchmark covers,
how it scores and what extending it costs, and its lineage and claims.

The paper uses the corpus to measure how far published benchmarks reach beyond the environment,
language, and domain in which they were built, and to derive the Agentic Benchmark Adoption Criteria
(ABAC), eight checks for selecting and interpreting a benchmark. The corpus is released so that these
analyses can be audited and extended.

## Contents

```
.
├── data/
│   └── abac_corpus.csv   the coded corpus: 476 rows, 15 columns
├── CODEBOOK.md           column definitions, value labels, coding rules, and construction
└── LICENSE               CC BY 4.0
```

## What each record contains

| Group | Columns |
|---|---|
| Identification | `benchmark`, `full_title`, `url_paper`, `year` |
| What a benchmark covers | `language_raw`, `interactivity`, `domain`, `task_count` |
| How it scores and what extending it costs | `verifier`, `task_source`, `env_release`, `franchisable` |
| Lineage and claims | `family`, `contributions`, `key_limitations` |

The last eleven columns are the coded dimensions. [CODEBOOK.md](CODEBOOK.md) defines every column and
value label, gives the count of each value, and states the coding rules. It is more detailed than
Table 1 of the paper.

## Reading the file

The file is UTF-8 with a byte-order mark. Categorical values are lower case, and a composite value
lists its components in alphabetical order, joined by ` + `.

```python
import pandas as pd
df = pd.read_csv("data/abac_corpus.csv")
df["verifier"].str.contains("llm-judge").mean()   # share using an LLM judge anywhere in scoring
```

```r
df <- read.csv("data/abac_corpus.csv", fileEncoding = "UTF-8-BOM")
```

## How the corpus was built

1. **Search.** arXiv and OpenAlex were queried on 20 August 2026 for titles or abstracts matching an
   agent-facet and an evaluation-facet term, alongside a hand search by citation tracking and keyword
   search.
2. **Screening.** LLM-assisted title and abstract screening, then manual assessment against four
   inclusion criteria: an agentic construct, a documented protocol, a latest release between
   January 2022 and July 2026, and status as an evaluation instrument.
3. **Coding.** Three annotators hand-coded every release against the codebook, and a second annotator
   audited each record.

The query terms, screening counts, and coding rules are in [CODEBOOK.md](CODEBOOK.md#5-how-the-corpus-was-built).

## Before using the data

* **Search coverage.** Both search streams ran in English. Absence of a benchmark from the corpus
  reflects what an English-language search can find, not what exists.
* **Year.** `year` is the year of each release's latest version, so counts by year mix new benchmarks
  with revised versions of older ones.
* **Environment release.** `env_release` records what the linked repository contained at coding time.
  Repositories were checked for presence, not executed or audited for completeness, and may have
  changed since.
* **Annotator judgment.** `env_release` and `franchisable` are annotator assessments; `franchisable`
  estimates construction effort, not benchmark quality.
* **Labels as coded.** `domain` keeps the labels as coded; the paper's domain figures group them into
  a 17-term vocabulary. `task_count` is kept as reported text.
* **Third-party works.** The corpus contains bibliographic metadata and annotators' summaries only.
  The benchmarks and papers it describes remain the property of their authors.

## Versioning and corrections

This is version 1.0, the snapshot on which the paper's analyses were computed. Later versions will be
released separately, with a record of what changed. After the review period, corrections can be
proposed by citing the benchmark, the column, the proposed value, and the evidence for it.

## License

The corpus and codebook are released under [CC BY 4.0](LICENSE).

## Citation

```bibtex
@misc{abac_corpus,
  title  = {The Reach of Agentic Benchmarks: Coverage, Adaptation, and Criteria for Use},
  author = {Anonymous},
  year   = {2026},
  note   = {Corpus and codebook, version 1.0. Anonymised for double-blind review}
}
```
