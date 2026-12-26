# Agent Diagnosis Verifier (OpsPilot)

[![tests](https://github.com/Pavanijain03/agent_diagnosis_verifier/actions/workflows/tests.yml/badge.svg)](https://github.com/Pavanijain03/agent_diagnosis_verifier/actions/workflows/tests.yml)
![Python](https://img.shields.io/badge/python-3.11%2B-blue)
![Storage](https://img.shields.io/badge/storage-DuckDB%20%2B%20Parquet-yellow)
[![License: MIT](https://img.shields.io/badge/license-MIT-green)](LICENSE)

**A deterministic guardrail for LLM agents.** An LLM agent investigates a microservice incident with read-only
tools and proposes a root cause. OpsPilot checks that diagnosis against the stored logs, metrics and traces,
using rules instead of another LLM, and returns **Accept**, **Reject** or **Not sure**. Every verdict cites
evidence IDs and can be replayed exactly from its audit log.

**Research question:** at matched coverage, does a deterministic verifier accept fewer wrong or unsupported
diagnoses than an LLM-as-judge or a BARO-agreement filter, on held-out
[RCAEval](https://github.com/phamquiluan/RCAEval) incidents?

## How it works

```mermaid
flowchart LR
    A[RCAEval RE2 / RE3<br/>raw incidents] --> B[Evidence store<br/>Parquet + DuckDB<br/>evidence IDs, trust tags]
    B --> C[4 read-only tools<br/>metrics, logs,<br/>trace path, changes]
    C --> D[LLM agent<br/>local Ollama model]
    D --> E[Diagnosis JSON<br/>versioned schema]
    E --> F[Deterministic checks<br/>evidence, onset, order,<br/>path, signature, 2nd source]
    F --> G{Router}
    G -->|Accept| H[Audit log<br/>+ exact replay]
    G -->|Not sure| H
    G -->|Reject + feedback,<br/>max 2 retries| D
```

| Check | What it verifies |
|---|---|
| 1. Evidence exists | Every evidence ID the diagnosis cites exists in the case, and the cited records agree with each claim |
| 2. Anomaly onset | The metrics claimed for the root-cause service actually turn anomalous |
| 3. Temporal order | The root cause's onset comes no later than the symptom service's own onset (plus a 15 s clock-skew margin) |
| 4. Directed path | A full caller-to-callee path from the root cause to the symptom, with every hop anomalous |
| 5. Fault signature | The claimed fault type's signature metric moves in the expected direction (`configs/fault_signatures.toml`) |
| 7. Second source | At least two independent signal families (metrics, spans, logs) support the root cause |

The main configuration runs checks 1, 2, 3 and 5. The full system adds checks 4 and 7.

## Results

Evaluated once on **216 held-out RCAEval cases** (70 groups, `gpt-oss-20b` agent run locally, December 2026),
with every parameter frozen beforehand. 95% bootstrap confidence intervals in brackets. Full report and CSVs:
[docs/eval/results/heldout-20261204/](docs/eval/results/heldout-20261204/main_study_report.md).

| Arm (first diagnosis) | Coverage | Accepted precision [95% CI] |
|---|---|---|
| Agent alone | 46.8% submitted | 31.7% [23.2, 40.4] |
| LLM judge (gpt-oss-20b) | 34.7% | 37.3% [27.5, 47.3] |
| BARO-agreement filter | 1.9% (4 accepts) | 100% [100, 100] |
| OpsPilot, main arm (checks 1, 2, 3, 5) | 12.0% | 26.9% [10.0, 45.8] |
| OpsPilot, full system (checks 1–5 and 7) | 4.2% | 33.3% [0.0, 66.7] |

**The answer to the research question was negative, as measured.** At OpsPilot's 12.0% coverage, OpsPilot's
precision minus the LLM judge's is −15.9 points [−36.4, +5.2], and minus the BARO filter's is −17.5 points
[−39.1, +5.0]. Both intervals include 0, so OpsPilot is not shown to be better or worse. No verifier arm reached
the pre-registered 50% coverage target.

Other findings:
- **Retry loop:** with verifier feedback, OpsPilot accepts 25.5% of cases at 43.6% precision, +16.7 points
  [+4.1, +30.2] over the first attempt, for 35% more time per case.
- **Path check:** check 4 passes 58.3% [45.6, 70.7] of wrong services that have a directed path, so a path alone
  is weak evidence.
- **Hidden fault types:** hiding a fault type's signature barely changes accepts (delay 18 → 18, cpu 5 → 6); of
  the 18 delay accepts with the type hidden, 15 are wrong.

The thresholds, the dev/test split and the evaluation plan were all written down before any held-out run, and
the held-out set was evaluated exactly once.

## Demo

A local web demo shows the verifier working on real incidents. It runs on your machine, makes no model calls
and serves dev cases only.

<!-- Screenshot or video: add an image under docs/img/ and reference it here, e.g. ![OpsPilot demo](docs/img/demo.png) -->

```bash
PYTHONPATH=extensions/rest_api:src python -m opspilot_api   # then open http://127.0.0.1:8765/
```

The page is laid out like an on-call observability tool, with seven screens and a two-minute **Guided tour**
(`http://127.0.0.1:8765/?tour=1`):

| Screen | What you can do |
|---|---|
| **Overview** | See the pipeline, the live verifier status and the held-out headline |
| **Incident** | Explore the service map from the stored call graph, the incident timeline and each service's metrics; blame a service for a fault and let the verifier decide |
| **Investigate** | Run the agent's read-only tools live, with evidence IDs, or play back a scripted investigation |
| **Verify** | Check a diagnosis step by step: the claimed metric against its baseline, the cited evidence, each check, the verdict and the retry feedback |
| **Attack lab** | Try eight one-change attacks on a supported diagnosis (invented evidence, wrong fault type, prompt injection, inflated confidence and more) and see which ones the verifier catches, misses included |
| **Audit** | Replay any verification from its input and confirm the verdict, every check and the config hash match |
| **Post-mortem** | Browse every arm's precision with 95% intervals and an interactive risk–coverage chart, read from the committed held-out reports |

For a quick command-line version, `python extensions/rest_api/demo.py` starts the API and verifies three
diagnoses of one incident: one supported by the evidence, one that blames the wrong service, and one that cites
evidence that doesn't exist.

The demo needs the package installed and the evidence store built (see [Data and evidence store](#data-and-evidence-store)).
Details and the HTTP endpoints: [extensions/rest_api/README.md](extensions/rest_api/README.md).

## Quickstart

```bash
git clone https://github.com/Pavanijain03/agent_diagnosis_verifier.git
cd agent_diagnosis_verifier
python -m venv .venv && source .venv/bin/activate   # Windows: .venv\Scripts\activate
pip install -e ".[dev]"                             # add ,baro (".[dev,baro]") for the BARO arms
pytest -q
```

For the exact package versions of a tested Python 3.11 environment, install from the lock file instead:
`pip install -r requirements-lock.txt && pip install -e . --no-deps`.

Models run locally through [Ollama](https://ollama.com) (`gpt-oss:20b` in the main study), so no API key is
needed and every model call costs $0. See [docs/agent/RUNBOOK.md](docs/agent/RUNBOOK.md) for pulling and pinning
the models. To run anything on real incidents you first build the evidence store (below).

## Project structure

| Path | Contents |
|---|---|
| `src/opspilot/ingest/` | RCAEval RE2/RE3 ingestion, UTC schema, evidence IDs, trust tags, Parquet + DuckDB store |
| `src/opspilot/tools/` | Read-only tools: `query_metrics`, `search_logs`, `get_trace_path`, `get_recent_changes` |
| `src/opspilot/agent/` | Agent loop, model roster, cost log, LLM-judge baseline |
| `src/opspilot/verifier/` | Checks 1, 2, 3, 4, 5, 7; BARO-agreement filter |
| `src/opspilot/router/` | Accept / Reject / Not sure; retry loop (max 2) |
| `src/opspilot/audit/` | Audit log and replay |
| `src/opspilot/eval/` | Evaluation harness, metrics, risk–coverage curves, bootstrap CIs |
| `schemas/` | Versioned diagnosis and verdict-record JSON schemas |
| `configs/` | Agent, verifier, eval and ingest settings, frozen before the held-out run (`docs/eval/m2_freeze.json`) |
| `scripts/` | Command-line drivers: `main_study.py` (evaluation), `replay.py` (audit replay), `run_end_to_end.py` |
| `tests/` | About 2,200 `pytest` tests (store-backed ones need the local store) |
| `docs/` | Design docs, evaluation method, runbooks and the full report (start at [docs/README.md](docs/README.md)) |
| `extensions/` | REST API wrapper and a verification-card demo |

## Data and evidence store

OpsPilot reads every incident from a local evidence store built from the public RCAEval RE2 and RE3 releases
(360 cases: 144 dev, 216 test). The store is about 6 GB, so it is not in git. Each machine builds it from the
six RCAEval zips. The build is deterministic, so every machine gets the same case IDs and evidence IDs, and
`verify-store` checks this against a committed fingerprint.

### Build it (about 10 minutes)

1. Copy the six zips into `data/`, without unzipping them: `RE2-OB.zip`, `RE2-SS.zip`, `RE2-TT.zip`,
   `RE3-OB.zip`, `RE3-SS.zip`, `RE3-TT.zip`. You need about 13 GB free (6.7 GB of zips and 6 GB of store).
2. Build and verify:

```bash
python -m opspilot.ingest ingest --dataset RE2 --workers 3
python -m opspilot.ingest ingest --dataset RE3 --workers 3
python -m opspilot.ingest verify-store      # must print "OK: store matches the reference fingerprint exactly."
pytest -q                                   # store-backed tests run once the store exists
```

To try a single case first, run `python -m opspilot.ingest ingest --case-id re2-tt-004` (about 10 s). On an 8 GB
machine use `--workers 2`. To resume a stopped build, add `--skip-existing`. Full instructions, upgrades and
troubleshooting are in [docs/data/DATA_SETUP.md](docs/data/DATA_SETUP.md).

### What the store holds

- **One UTC schema** for metrics, logs, spans, the call graph, alerts and per-service baselines, as Parquet
  partitioned by case and opened through DuckDB (`opspilot.ingest.store.connect()`). Store version: v1.3.0.
- **Evidence IDs** (`<case_id>/<KIND>/<seq>`) on every row, so every claim in a diagnosis can be checked
  against stored evidence, and **trust tags** (`trusted`, `untrusted`, `derived`, `reference`, `meta`) on
  every field, so user-influenced text is never the only proof of a claim.
- **No labels.** Ground-truth labels are never written to the store. Raw RCAEval folder names encode the
  answer, so case IDs are opaque (`re2-tt-017`).
- **Known data quirks:** for example, a quarter of all log lines have no level, and the filesystem read and
  write series are identical copies. They are listed in
  [docs/data/STORE_SCHEMA.md](docs/data/STORE_SCHEMA.md), "Known data quirks". Read them before building a
  check on logs or metrics.

Every table, evidence-ID kind and trust tag is described in [docs/data/STORE_SCHEMA.md](docs/data/STORE_SCHEMA.md).

### Splits and labels

| File | In git? | Contents |
|---|---|---|
| `splits/dev.csv`, `splits/test.csv`, `splits/dev_sweep60.csv` | yes | case IDs only. Groups (dataset × system × root-cause service × fault type) never cross dev and test |
| `splits/split_manifest.json` | yes | the split seed, the group key, case counts (360 = 144 dev + 216 test), zero group leakage, and the SHA-256 of the sealed test labels |
| `labels/dev_labels.csv` | yes | dev labels, for tuning on dev |
| `data/sealed/test_labels.csv` | **never** | held by the evaluation owner only, opened once for the final evaluation |

### Optional: poisoned-log variant

`python -m opspilot.ingest poison` (about 2 minutes) builds the poisoned-log variants under `data/poisoned/`
as an overlay on the real store; the store itself is unchanged. See
[docs/data/POISONED_LOGS.md](docs/data/POISONED_LOGS.md).

## Usage examples

**Run everything end to end with one command** (dev cases only; local Ollama, $0). It checks the store, runs
the agent, OpsPilot's checks and retry loop, the LLM judge, and replays every verdict from its audit log,
stopping at the first step that fails or produces no result, so a clean exit means every case got a verdict.
Outputs go to a new `data/e2e/<stamp>/` folder; the tool backend's per-run logs still go to
`<store>/tool_calls/`, as in every sweep (they don't change the store's fingerprint). It needs `gpt-oss:20b`
served by Ollama (about 16 GB of memory; one case takes about 11 minutes); `--model` picks another roster key
and `--dry-run` only prints the steps.

```bash
python scripts/run_end_to_end.py                         # dev case re2-tt-004
python scripts/run_end_to_end.py --case re2-ob-068 --case re2-tt-004
```

All examples use the dev case `re2-tt-004` and need the store built above. Nothing here touches the test split.
The steps the script chains can also be run one at a time:

**1. Look at a case's evidence (Python).** These are the same four tools the agent calls. Every result row
carries an evidence ID that a diagnosis can cite.

```python
from opspilot.tools.backend import EvidenceTools

tools = EvidenceTools(log_calls=False)
alert = tools.get_alert("re2-tt-004")["alert"]
print(alert["symptom_service"], alert["alert_ts"])        # ts-ui-dashboard 2024-01-23T04:48:01+00:00

metrics = tools.query_metrics("re2-tt-004", alert["symptom_service"])   # points, baseline, n_series
logs = tools.search_logs("re2-tt-004", query="error", limit=3)
for row in logs["records"]:
    print(row["evidence_id"], row["service"], row["level"])            # e.g. re2-tt-004/L/630 ts-travel-service ERROR
path = tools.get_trace_path("re2-tt-004")                                # call-graph edges
```

**2. Run the agent on one case** (local Ollama model, $0). It writes a run record with the diagnosis JSON
(`schemas/`, [docs/agent/DIAGNOSIS_SCHEMA.md](docs/agent/DIAGNOSIS_SCHEMA.md)).

```bash
python -m opspilot.agent sweep --models gpt-oss-20b --case re2-tt-004 --max-cost-usd 0
```

**3. Verify the agent's diagnoses** (no model call). OpsPilot's checks run on each submitted diagnosis and
write a verdict record (Accept, Reject or Not sure) plus an audit log. Details:
[docs/verifier/SWEEP_VERDICTS.md](docs/verifier/SWEEP_VERDICTS.md).

```bash
python -m opspilot.verifier.sweep_verdicts --sweep-dir data/runs/<sweep_id> --model-key gpt-oss-20b
python -m opspilot.verifier baro --case re2-tt-004      # BARO ranking and the BARO-agreement verdict (needs .[baro])
```

**4. Replay a verdict from its audit log** (no model call; checks that the record rebuilds exactly).

```bash
python scripts/replay.py --audit <verifier root>/audit/<model_key>/<case>/<loop_id>.jsonl
```

**5. Evaluate a sweep on dev:** accepted precision at matched coverage for every arm, risk–coverage curves
and bootstrap CIs. The held-out form (`--final-test`) is run once, after all parameters are frozen
([docs/eval/MAIN_STUDY_RUNBOOK.md](docs/eval/MAIN_STUDY_RUNBOOK.md)).

```bash
python scripts/main_study.py --sweep data/runs/<sweep_id> --sweep-verdicts <verdicts dir> --out reports/<name>
```

## Engineering

- **Separation of concerns:** one package, one module per stage (ingest, tools, agent, verifier, router,
  audit, eval), each with a named owner (tools has two: Adhi for the interface, Pavani for the backend). Modules talk only through frozen, versioned interfaces: the store schema,
  the tool API, and the diagnosis and verdict JSON schemas in `schemas/`.
- **Environment isolation:** everything installs into a virtual environment from `pyproject.toml`
  (`pip install -e ".[dev]"`); models run locally through Ollama with pinned digests, so no API key is needed.
  Data, sealed labels and run outputs stay outside git (`.gitignore`).
- **Automation and reproducibility:** each stage is one command (see Usage examples), configs are frozen before the
  held-out run with their hashes in `docs/eval/m2_freeze.json`, the store build is deterministic and checked against a
  fingerprint (`verify-store`), the bootstrap uses a fixed seed, and every verdict can be rebuilt from its audit
  log with no model call (`scripts/replay.py`).
- **Error handling:** diagnoses and tool calls are validated against their schemas; a model call that fails is recorded as an
  error (or, for the judge, an abstain) instead of stopping a sweep; outputs are write-once, so a rerun cannot
  overwrite a result; guards refuse the sealed test labels except through the run-once loader, where every read (including a
  re-read) is recorded in a ledger with its reason; and the
  evaluation driver refuses to run (exit 2, `REFUSED:`) when a hash, count or layout check fails.
- **Tests:** about 2,200 `pytest` tests, run by GitHub Actions on every pull request.

## Team

Built as a four-person team project. The original repository is
[Adhithyan245/OpsPilot](https://github.com/Adhithyan245/OpsPilot); this repository mirrors its full commit history.

| Member | Workstream |
|---|---|
| Adhi ([@Adhithyan245](https://github.com/Adhithyan245)) | Agent, models and integration: diagnosis schema, tool interface, agent loop, LLM-judge baseline |
| **Pavani ([@Pavanijain03](https://github.com/Pavanijain03))** | **Data and ingestion: RCAEval ingestion, UTC evidence schema, evidence IDs and trust tags, Parquet + DuckDB store, tool query backends, group split, poisoned-log variant** |
| Rohit ([@RohitAradhya247](https://github.com/RohitAradhya247)) | Verifier and router: checks, router and retry loop, audit log and replay, BARO-agreement filter |
| Sonika ([@Sonikakv](https://github.com/Sonikakv)) | Evaluation, statistics and report: harness, metrics, risk–coverage curves, bootstrap CIs |

## License

[MIT](LICENSE)
