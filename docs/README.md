# Documentation

A guide to the documents in this folder. If you are new to the project, start with the first section.

## Start here

| Document | What it covers |
|---|---|
| [Final report](report/00_index.md) | The full write-up: problem, system, evaluation design, results, limitations |
| [Held-out results](eval/results/heldout-20261204/main_study_report.md) | The main evaluation on 216 held-out cases, with CSVs |
| [System overview](report/03_system.md) | Agent, evidence store, verifier, router, audit log |
| [Motivating case](report/motivating_case.md) | Every recorded run on one incident (`re2-tt-004`) |

## Design and specifications

| Document | What it covers |
|---|---|
| [Evidence store schema](data/STORE_SCHEMA.md) | Tables, evidence IDs, trust tags and known data quirks |
| [Diagnosis schema](agent/DIAGNOSIS_SCHEMA.md) | The versioned JSON a diagnosis must follow |
| [Verdict record](verifier/VERDICT_RECORD.md) | The versioned record each verdict produces |
| [Checks 2 and 3](verifier/CHECKS_2_3.md), [check 4](verifier/CHECK4_STRENGTHEN.md), [check 5](verifier/CHECK5.md), [check 7](verifier/CHECK7_STRENGTHEN.md) | How each verifier check works |
| [Router and retry loop](verifier/ROUTER.md) | Accept / Reject / Not sure rules and the retry loop |
| [Audit log and replay](verifier/AUDIT_REPLAY.md) | How every verdict is rebuilt from stored evidence with no model call |
| [LLM-judge baseline](agent/JUDGE_ARM.md) | The judge arm and its prompt-effort budget |
| [BARO-agreement filter](verifier/baro_filter_plan.md) | The statistical baseline arm |
| [REST API design](agent/REST_API_DESIGN.md) | The optional verification API in `extensions/rest_api/` |

## Evaluation method

| Document | What it covers |
|---|---|
| [Metric definitions](eval/metrics.md) | Accepted precision at matched coverage, risk–coverage curves, bootstrap CIs |
| [Group-split specification](eval/split_spec.md) | How dev and test cases are split without group leakage |
| [Gate 1 rules](eval/gate1_rules.md) and [decision record](eval/gate1_decision_record.md) | Rules written before the model sweep, and the decision they produced |
| [Deviations](eval/deviations.md) | Where the work departed from upstream methods or the plan |
| [Failure modes](eval/failure_modes.md) | Coding of wrong agent runs |
| [Poisoned logs](data/POISONED_LOGS.md) and [poisoning results](eval/results/heldout-20261205-4_1/README.md) | The prompt-injection robustness test |
| [Hidden-fault test](verifier/HIDDEN_FAULT.md) | Accepts when a fault type is removed from the signature library |

## Running it

| Document | What it covers |
|---|---|
| [Data setup](data/DATA_SETUP.md) | Building the evidence store from the RCAEval zips |
| [Agent runbook](agent/RUNBOOK.md) | Pulling and pinning the local Ollama models, running sweeps |
| [Main-study runbook](eval/MAIN_STUDY_RUNBOOK.md) | Running the evaluation driver |
| [Reproducibility appendix](report/12_reproducibility_appendix.md) | Everything needed to reproduce the results |

## Project records

How the team planned and ran the project. These are kept as written at the time.

| Document | What it covers |
|---|---|
| [Project plan](PROJECT_PLAN.md) | Tasks, stages, gates, scope and metrics |
| [Team plan](TEAM_PLAN.md) and [team rules](TEAM_RULES.md) | Who did what, and the rules everyone worked to |
| [Decision log](DECISIONS.md) | Dated team decisions made after the plans |
| `agent/`, `data/`, `eval/`, `verifier/` | Each workstream's README, working notes, tuning runs and handoffs |
