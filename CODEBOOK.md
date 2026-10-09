# Codebook

This codebook accompanies [`data/abac_corpus.csv`](data/abac_corpus.csv). It defines every column, the value labels, the coding rules, and how the corpus was built. It is more detailed than Table 1 of the paper; where the two differ in wording, the labels below are the ones that appear in the file. All counts are computed from the file (476 records).

## 1. File conventions

* One row is one **benchmark release**, identified by its primary paper. The file has 476 rows and 15 columns.
* UTF-8 with a byte-order mark, comma-separated, with a header row.
* Categorical values are lower case. A composite value lists every applicable component in alphabetical order, joined by ` + ` (for example `exact-match + llm-judge`).
* `not stated` means the source does not report the information. It is a value, not a missing cell; no cell is empty.

## 2. Columns

The corpus records eleven coded dimensions in three groups, plus four identification fields.

| Column | Group | Type | Content |
|---|---|---|---|
| `benchmark` | Identification | text | Benchmark name as given by its authors. `[Unnamed] …` marks the 4 releases whose paper gives no name. |
| `full_title` | Identification | text | Title of the primary paper. |
| `url_paper` | Identification | URL | Link to the primary paper. |
| `year` | Identification | integer | Year of the latest release (bibliographic metadata, not a coded dimension). |
| `language_raw` | What a benchmark covers | controlled vocabulary | Natural language(s) of task instructions and expected outputs. |
| `interactivity` | What a benchmark covers | closed set | The interaction a benchmark asks of the agent. |
| `domain` | What a benchmark covers | controlled vocabulary | Deployment domain(s). |
| `task_count` | What a benchmark covers | count (text) | Number of scored task instances, as reported. |
| `verifier` | How it scores and what extending it costs | closed set | Mechanism(s) that decide task success. |
| `task_source` | How it scores and what extending it costs | closed set | Provenance of task instances. |
| `env_release` | How it scores and what extending it costs | closed set | What a third party can obtain. |
| `franchisable` | How it scores and what extending it costs | closed set | Effort to rebuild the benchmark for another language. |
| `family` | Lineage and claims | text | Design lineage. |
| `contributions` | Lineage and claims | free text | What the release claims to add. |
| `key_limitations` | Lineage and claims | free text | Limitations of the release. |

## 3. Value definitions

### `year`

The year of the release's **latest** public version. A benchmark first posted to arXiv in 2023 and accepted at a 2024 venue is coded 2024. The inclusion window applies to this year: January 2022 to July 2026.

| Year | Records |
|---|---|
| 2022 | 1 |
| 2023 | 6 |
| 2024 | 35 |
| 2025 | 105 |
| 2026 | 329 |

### `language_raw`

Language names in lower case. A multilingual benchmark lists its languages separated by `, `, in decreasing order of coverage, so the first-listed language is the one with the most tasks. Programming languages are not coded as natural languages.

* English only: 422 records (88.7%).
* Monolingual in a language other than English: 19 records.
* Multilingual: 35 records.

### `interactivity`

Coded from the interaction the benchmark asks of the agent:

| Label | Definition |
|---|---|
| `stateful sandbox` | The agent's action at step *t* changes environment state that the agent observes at step *t*+1, whether evaluation runs online or offline. |
| `multi-turn` | The agent takes several steps (tool calls, dialogue turns) that leave no such observed state change. |
| `static single-turn` | The agent produces its scored output in one exchange without intermediate actions, even when scoring then executes that output (for example, a patch run against tests). |

A benchmark that defines several evaluation modes or subsets lists each mode it scores (25 records).

| Value | Records |
|---|---|
| `stateful sandbox` | 410 |
| `multi-turn` | 33 |
| `multi-turn + stateful sandbox` | 12 |
| `static single-turn` | 8 |
| `stateful sandbox + static single-turn` | 8 |
| `multi-turn + static single-turn` | 4 |
| `multi-turn + stateful sandbox + static single-turn` | 1 |

### `domain`

One or more deployment domains, separated by `, `. A qualifier in parentheses after `other` names a domain outside the recurring labels. The column holds 922 domain mentions across 476 records; 291 records name a single domain. Recurring labels (mentioned by at least five records):

| Label | Records mentioning it |
|---|---|
| `other` | 246 |
| `code` | 165 |
| `web` | 130 |
| `science` | 87 |
| `finance` | 61 |
| `general assistant` | 58 |
| `os-desktop` | 54 |
| `healthcare` | 37 |
| `customer-service` | 19 |
| `legal` | 14 |
| `administrative-civic` | 11 |
| `telecom` | 7 |

31 further labels occur fewer than five times each. Labels are kept as coded. The domain figures in the paper group them into a 17-term vocabulary.

### `task_count`

The number of independently scored task instances in the main evaluation set, as reported by the paper, excluding training splits. Kept as text because papers report it in different forms (totals, splits, per-environment counts). `not stated` marks 4 releases that report no count.

### `verifier`

The mechanism that decides task success. Every mechanism used anywhere in the scoring pipeline is recorded, so a judge used for only part of a benchmark remains visible.

| Label | Definition | Name in the paper | Records containing it |
|---|---|---|---|
| `simulator-state` | The evaluator inspects post-action environment state (a database row, file system, GUI element) or milestone completion against a reference trace. | Simulator-state (environment state) | 302 |
| `exact-match` | String, token, or set equality. | Exact | 181 |
| `ast` | Structural equivalence of code or formal expressions. | Syntax (AST) | 7 |
| `llm-judge` | A language model is prompted to score the output. | LLM-judge | 208 |

190 records combine two or more mechanisms.

### `task_source`

| Label | Definition | Records containing it |
|---|---|---|
| `hand-written` | Composed from scratch by the benchmark's authors or annotators. | 328 |
| `procedural` | Generated by program or template, including LLM-assisted generation with human review. | 242 |
| `logged` | Derived from recorded traces, whether real user sessions or annotated agent trajectories. | 65 |
| `translated` | Translated or adapted from an existing suite. | 14 |

Of the 14 `translated` records, 9 involve a language other than English and 5 adapt an English suite.

### `env_release`

What a third party can obtain, coded against the release's linked repository at coding time. The repository was checked for the presence of the environment and scoring harness, not executed or audited for completeness. Claims made only in the paper, and "available on request", are coded `closed`.

| Value | Definition | Records |
|---|---|---|
| `full` | Environment and scoring harness are both released. | 361 |
| `partial` | Some components are released. | 57 |
| `closed` | Described but not released. | 56 |
| `leaderboard-only` | Evaluation only through hosted submission. | 2 |

### `franchisable`

Effort to rebuild the benchmark for another language. It codes construction cost only, not benchmark quality.

| Value | Definition | Records |
|---|---|---|
| `easy` | An automated pipeline suffices. | 34 |
| `medium` | Largely automated, but requires human review or scenario authoring. | 246 |
| `hard` | Expert manual construction of most instances. | 196 |

### `family`

The benchmark whose environment, task format, or scoring harness a release inherits, coded from explicit statements of derivation (such as "built on" or "extends") rather than thematic similarity.

| Pattern | Meaning | Records |
|---|---|---|
| `standalone` | No stated lineage. | 336 |
| `<name>-family (parent)` | The originator of family `<name>`. | 25 |
| `<name>-family` | A derivative of family `<name>`. The originator may lie outside the corpus. | 115 |

### `contributions`

A summary of what the release claims to add, in one to three items, recorded as claims rather than verified facts.

### `key_limitations`

A summary of the release's limitations, in two to four items. Each item is tagged with its source: `(author-stated)` when the paper states it (448 records contain at least one such item) and `(additional observation)` when the annotators observed it (323 records). `none stated` is reserved for releases that concede no limitation and does not occur in this version.

## 4. Native grounding

The paper attributes native grounding per release with one rule: a release is natively grounded only in its first-listed language, and only if its `task_source` contains no `translated` component. All language-coverage figures in the paper use this rule.

## 5. How the corpus was built

**Inclusion criteria.** A release qualifies if it (i) includes an agentic construct (tool invocation, interactive environment operation, or multi-turn execution with state); (ii) has a documented protocol, meaning its sources allow every dimension to be coded except `task_count` and `key_limitations`; (iii) has its latest release between January 2022 and July 2026; and (iv) is an evaluation instrument rather than a training dataset, agent framework, or method paper. Borderline cases were excluded rather than kept as a separate tier.

**Search.** Two streams, reported in the paper's PRISMA flow diagram.

* *Database search.* arXiv and OpenAlex were queried on 20 August 2026 for titles or abstracts matching an agent-facet term and an evaluation-facet term, returning 40,684 records. Agent-facet terms: `"llm agent(s)"`, `"ai agent(s)"`, `"autonomous agent(s)"`, `"language model agent(s)"`, `agentic`, `"web agent(s)"`, `"gui agent(s)"`, `"computer-use agent(s)"`, `"coding agent(s)"`, `"swe agent(s)"`, `"multi-agent"`, `"multi-agent system(s)"`. Evaluation-facet terms: `benchmark`, `benchmarking`, `evaluation`, `evaluating`, `environment`. After keyword and duplicate filtering, an LLM classifier screened 3,306 titles and abstracts as include, exclude, or uncertain, keeping uncertain records (98% recall and 95% precision against a manual review of 100 records). 1,036 reports were assessed manually, leaving 360 records.
* *Hand search.* Citation tracking (55) and keyword search (100) yielded 155 records, of which 116 were retained. The 49 database-search records that duplicated a hand-search record were removed from the database stream.

The two streams contribute 360 + 116 = 476 distinct releases.

**Coding.** Three annotators hand-coded every release against this codebook. A second annotator then audited each record and could revise any field; at least one field was revised in about 4% of records. Because the audit was sequential rather than blind, no chance-corrected agreement statistic is reported for the corpus coding. Disagreements that reflected genuine ambiguity were resolved as rulings in this codebook.

## 6. Limitations of the data

* **English-language search.** Both search streams ran in English, so absence from the corpus reflects what such a search can find, not what exists.
* **Latest-release year.** `year` follows the latest version, so counts by year mix new benchmarks with revised versions of older ones.
* **Annotator judgment.** `env_release` and `franchisable` are annotator assessments. Repositories were checked once at coding time and may have changed since.
* **Free-text fields.** `contributions` and `key_limitations` are annotators' summaries; consult the source papers for authoritative wording.
