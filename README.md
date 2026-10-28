# Golden dataset builder

Give it source files (JSON records plus a markdown description of the keys, or plain text) and the prompts that
will run on them. It builds a golden dataset: for each prompt and source, cases with the ideal expected output, each
one checked against the source and corrected until it passes, or handed to a human.

Built on LangGraph and LangChain. Luna (`gpt-6-luna`) does the reasoning and the work; the
[OpenAI Decisions API](https://developers.openai.com/api/docs/guides/decisions) (`langchain_openai.OpenAIDecisions`)
is the fast, cheap verification gate.

**Status:** built and tested with a scripted model (19 tests, pyright clean), including a 400-order, 7,400-leaf JSON export. Not yet run against the live API.

## Setup

You need:

- Python 3.13 or newer. uv installs it for you if it is missing.
- [uv](https://docs.astral.sh/uv/), the package manager this project uses.
- An OpenAI API key with access to `gpt-6-luna` and the Decisions API. The tests do not need one.

**1. Install uv** (skip if `uv --version` works):

```bash
curl -LsSf https://astral.sh/uv/install.sh | sh
```

It installs to `~/.local/bin`. Open a new terminal, or run `source ~/.local/bin/env`, so `uv` is on your PATH.

**2. Install the project.** From the repository root:

```bash
uv sync
```

This creates `.venv/` with Python 3.13 and installs the exact versions pinned in `uv.lock`, dev tools included.

**3. Add your API key:**

```bash
cp .env.example .env
```

Then set `OPENAI_API_KEY=` in `.env`. The file is gitignored. Both the CLI and the UI read it, and the UI also
accepts a key in its sidebar for a single run. To trace every model call, set the optional `LANGSMITH_*`
variables.

**4. Check the install.** The tests run the whole pipeline on a scripted model, with no API calls and no cost:

```bash
uv run pytest
```

**5. Run it.** Use the web UI:

```bash
uv run goldset ui
```

It opens on http://127.0.0.1:8501, listening on localhost only; `--port` changes the port. Upload one or more JSON
files (or paste one), upload or write the markdown that explains the keys, add prompts, and press **Build golden
dataset**. Results, coverage, the report and downloads appear below. **Open a previous run** in the sidebar
reloads a finished run.

Or use the CLI:

```bash
uv run goldset run examples/sources examples/prompts
```

Options for `goldset run`:

- `--out runs/my-run` sets the run folder. Run the same command again with the same `--out` to resume.
- `--config other.yaml` uses a different settings file.

To print a finished run's report:

```bash
uv run goldset report runs/my-run
```

**Settings.** Defaults live in `config.yaml`, with every key commented. These control:

- the models and their reasoning effort;
- the gate thresholds;
- case budgets and rounds;
- chunk size and the coverage target;
- the query tool and the sweep.

Every key is optional. For a cheap first live run on a large file, lower `loop.max_rounds` and
`dataset.max_items_large`, or set `sweep.enabled: false`.

**Development:**

```bash
uv run pyright
```

This type-checks `src/` and `tests/` in standard mode. Rebuild the large example with:

```bash
uv run python examples/large/make_orders.py
```

It is seeded, so the default 400 orders always come out the same. The tests expect those 400; pass a count, such
as `1000`, only to try a larger file.

## How it corrects itself

```
plan ──> work ──> verify ──> reconcile ──(open items, rounds left)──> work
                                       └─(otherwise)──> finalize
```

| Step | Who | What |
|---|---|---|
| plan | planner (Luna, high effort) | Per (prompt, source) task: picks **reference** mode (one ideal output per source) or **cases** mode (many input/output cases), then writes the todo list. Each item has a span of the source, a case type, an instruction and 1-5 acceptance criteria. |
| work | workers (Luna, medium) | One candidate per open item: `case_input`, `expected_output`, and evidence (verbatim quotes, or JSON pointers with values). A separate **blind solver** answers the same case without seeing the candidate. |
| verify, layer 1 | code | Quotes must be in the source, pointers must resolve to the cited value, cited queries must re-run to the cited result, JSON output must parse, no duplicate inputs. Free and never wrong about what it checks. |
| verify, layer 2 | Decisions API | Per candidate: predicates *grounded*, *correct*, *format*, *glossary* (JSON), *clear*, *novel*, one per planner acceptance criterion, and a choice for *agreement* with the blind answer. All candidates for one span go in one request; the shared input (source span + prompt) stays the same across rounds, so it is cacheable. |
| verify, layer 3 | adjudicator (Luna, high) | Only for the unsure band (a predicate between `reject` and `accept`, a conflict with the blind answer, or a refusal). It accepts, rejects, or **revises**. A revision is a new candidate and goes through verification again; it is never accepted unchecked. |
| reconcile | code, then planner | Code sends items that are out of attempts to `needs_human`. The planner reads every failure reason and **retries** with concrete feedback, **rewrites** the spec, **splits** the item, or **drops** it, then adds items for coverage gaps. |

Code owns ids, span validation, caps, attempt and round budgets, coverage, and when the run is done. The planner
proposes; code disposes.

## Large inputs

A large JSON never goes to a model whole. Code reads it first, and every model call sees a bounded piece.

1. **Profile (code).** Every field pattern (`/orders/*/status`) with its types, counts, value distribution, nulls,
   missing keys and numeric range. A 400-order export is 7,400 leaves but a 25-line profile. The planner plans from
   the profile and the glossary.
2. **Chunks (code).** Cut along the structure: a subtree that fits (`chunking.json_max_leaves`, default 300) stays
   whole, a larger one is split into its children, and runs of small siblings (consecutive records) are packed
   together. Records are never split. Text is packed paragraph by paragraph, preferring heading boundaries.
3. **Coverage units (code).** What a comprehensive set must test at least once: every chunk, every field, every
   enum value, the min / max / zero of every number, every sometimes-null field, every sometimes-missing key.
   Rare ones (a status in 1.5% of orders) are listed first.
4. **Two-level planning.** The planner spreads a case budget over the chunks from the profile and the uncovered
   units (`allocate`), then plans each chunk with its full content (`plan_chunk`, in parallel). Code refuses spans
   outside their chunk or too large for a worker.
5. **Coverage drives the loop.** After each round code measures which units the accepted cases' evidence touches.
   The reconciler gets the uncovered units with pointers to where they occur and adds cases for them, up to
   `coverage.max_new_per_round` per round and `dataset.max_items_large` in all, until `coverage.target` is met.
6. **Whole-document sweep.** A case is written from one chunk, but another chunk can contradict or complete it
   (another order for the same customer), and an "unanswerable" claim needs the whole source. For every case that
   passes the gate, each other chunk is a Decisions request ("does this part change the case?"). Hits go to the
   adjudicator with the flagged passages. It is input-token-only and the chunk input repeats across rounds, so an
   exhaustive sweep is cheap: about 50 chunks x 40 cases is ~50 requests and ~375k input tokens.

7. **Aggregates are computed by code.** The planner also plans aggregate cases (`aggregate=true`, span = the
   collection, e.g. `/orders`): counts, sums, averages, filters, group-bys. On JSON sources workers, the blind
   solver and the adjudicator get a `query_json` tool (LangChain tool, JMESPath, read-only). They cite each computed
   number as evidence `{query, result_json}`; **code re-runs every cited query** and fails the case if the result
   differs, so an aggregate in the golden set is exactly what the data says. The Decisions gate sees the verified
   results and adds a `query_fits` predicate: does the query select what the question asks, with codes and units
   read as the glossary defines them?

The report and the UI show coverage per task and by kind, and list what is still uncovered.

### The query tool

JMESPath plus a few functions JMESPath lacks:

| Function | Example |
|---|---|
| `count_by(array, &key)` | `count_by(orders, &status)` gives `{"DLV": 256, "CAN": 6, ...}` |
| `sum_by(array, &key, &value)` | `sum_by(orders, &currency, &shipping_minor)` |
| `unique(array)` | `unique(orders[].customer.tier)` |
| `mul`, `div`, `add`, `sub`, `round` | `sum(orders[0].lines[].mul(qty, unit_price_minor))` |
| `before(a, b)`, `after(a, b)` | `length(orders[?delivered_at==null && before(promised_by, '2026-10-26')])` |

Results longer than `tools.max_result_chars` are cut, and the model is told to narrow or aggregate the query.

## Inputs

```
sources/
  orders/order-1001.json
  orders/glossary.md        # explains the keys of every .json in this folder
  travel-policy.md          # plain text is a source too
prompts/
  order_summary.md
  policy_qa.md
```

`examples/large/` holds a generated 400-order export (`orders.json` + `orders.md`) and two prompts;
`make_orders.py` rebuilds it, with an order count as its argument.

- `X.json` takes its description from `X.md`, `X.glossary.md` or `X.schema.md`; failing that, from
  `glossary.md` / `_glossary.md` in its folder. A description file is not a source itself.
- A prompt file can start with YAML front matter: `applies_to` (globs over source paths, default all),
  `output_format` (`text` / `json`; default the planner decides), `cases` (target per source).

## Outputs (`runs/<name>/`)

| File | Contents |
|---|---|
| `golden.jsonl` | Accepted records: `prompt_id`, `source_id`, `case_type`, `case_input` (empty in reference mode), `expected_output`, `evidence`, `span`, and `provenance` (chunk, attempts, round, written by worker or adjudicator, gate scores, agreement, coverage units it covers, models). |
| `coverage.json` | Per task: covered / total units, by kind, and the uncovered unit ids. |
| `needs_human.jsonl` | Items the loop could not settle, with their last candidate, full attempt history and reasons. |
| `report.md` | Accepted on first try vs after correction, per-task coverage, most common problems, model usage. |
| `plan.json`, `rounds/round_NN.json`, `final.json` | The todo list and every attempt, round by round. |
| `cache/` | One file per model call. Re-running into the same folder (`--out`) replays them, so an interrupted run resumes and a finished one costs nothing. |

## Code

| Module | Role |
|---|---|
| `graph.py` | The LangGraph graph: nodes `plan`, `work`, `verify`, `reconcile`, `finalize` |
| `brain.py` | The only code that calls models: `ChatOpenAI` (Responses API, strict structured output), `create_agent` with tools, and `OpenAIDecisions`; the file cache |
| `gate.py` | Builds Decisions questions (gate and sweep); `triage` turns answers into pass / fail / unsure |
| `profile.py` | Schema-level profile of a JSON document |
| `chunks.py` | Structural chunking of JSON and text; chunk rendering |
| `coverage.py` | Coverage units, what a case's evidence covers (pointers and queries), coverage measurement |
| `query.py` | JMESPath query engine with extra functions; the `query_json` LangChain tool |
| `checks.py` | Code checks on evidence and format |
| `sources.py` | Loads sources, descriptions and prompts; JSON pointers; renders spans for the models |
| `prompts.py` | System prompts for planner, worker, solver, adjudicator, reconciler |
| `schemas.py`, `config.py` | Pydantic models; settings (`config.yaml`) |
| `runner.py`, `cli.py`, `ui.py` | Entry points |

`tests/fakes.py` has a scripted brain that walks every correction path with no API calls.

## Open points

- Not run live yet: thresholds (`gate.accept` / `gate.reject`) and efforts are starting values. Tune them on a
  labelled sample before trusting them.
- Code proves a cited query returns the cited number, not that it is the right query for the question. That is
  the `query_fits` and `glossary` predicates' job, and the blind solver's independent query is the cross-check.
- JMESPath cannot join two collections (e.g. orders to a separate customers array) or do date arithmetic beyond
  `before`/`after`. Such questions need a richer tool.
- Coverage credit for queries is by the field names and compared literals they contain (`status=='CAN'`), which
  is close but not exact.
- Reference mode on a source larger than one chunk: the worker sees a capped view; the sweep catches what it missed
  and sends the case to the adjudicator, but the output may need several rounds or a human.
- Text sources get chunk-level coverage only (no per-fact units yet); JSON gets field, value, null and missing units.
- The sweep costs chunks x cases questions per round; turn it off with `sweep.enabled: false` for a cheap first pass.
- Duplicate detection is exact-match in code plus the *novel* predicate against earlier cases; there is no
  embedding-based near-duplicate pass.
