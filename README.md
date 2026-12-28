# Agent Trace Workbench

Find where two agent runs diverged. Store JSON traces in SQLite, replay tool calls with deterministic handlers, and compare results by call identity so an inserted step does not shift every later match.

Replay uses recorded results for unknown tools. Review the [replay and storage limits](REFERENCE.md#limitations) before importing traces.

[Detailed reference](REFERENCE.md) · [Architecture](REFERENCE.md#architecture) · [Trace contract](REFERENCE.md#trace-contract)

[Development plan and acceptance checks](DIRECTION.md)

## Setup

Use Python 3.11 or newer.

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
```

`requirements.txt` pins the application and verification dependencies. `requirements-lock.txt` pins the full resolved tree for reproducible installs.

## Run the sample

Load the bundled traces.

```powershell
python -m agent_trace_workbench.cli ingest fixtures/run_baseline.json
python -m agent_trace_workbench.cli ingest fixtures/run_candidate.json
```

Start the local server.

```powershell
uvicorn agent_trace_workbench.main:app --reload
```

Open `http://127.0.0.1:8000` in a browser.

The dashboard shows both runs. The candidate includes a reservation failure. Its run page marks the failure on the error timeline. The trend panel draws the daily failure rate for the recorded evidence.

Load the second agent to exercise the trend filter.

```powershell
python -m agent_trace_workbench.cli ingest fixtures/run_support.json
```

The dashboard now lists two agents. Filter the trend panel to either one.

## Sample output

The baseline ingestion returns this summary shape:

```json
{
  "run_id": "run-baseline-001",
  "status": "ok",
  "duration_ms": 220.0,
  "tool_count": 2,
  "source_name": "run_baseline.json"
}
```

Replay the baseline from the command line.

```powershell
python -m agent_trace_workbench.cli replay run-baseline-001
```

The replay report contains two matching handler steps.

Compare the baseline with the candidate.

```powershell
python -m agent_trace_workbench.cli compare run-baseline-001 run-candidate-001
```

The comparison reports one changed result and one added failing call.

The report also shows the alignment method and any ambiguous matches.

Watch a folder once.

```powershell
python -m agent_trace_workbench.cli --db data/workbench.db watch fixtures --once
```

The watcher scans top-level JSON files. It stores valid traces and returns file-level errors.

This example shows two valid files and one invalid file.

```json
{
  "discovered_files": 3,
  "processed_files": 3,
  "ingested_files": 2,
  "error_count": 1,
  "errors": [
    {
      "source_name": "broken.json",
      "kind": "invalid_json"
    }
  ]
}
```

Run the watcher continuously by omitting `--once`. It checks for changed files every two seconds.

## Side-effect guard

Each handler declares a side-effect level. The level can be `read_only`, `local_write`, `network`, or `unknown`.

A replay policy sets the allowed budget.

- `strict` runs read_only handlers only.
- `local` runs read_only and local_write handlers.
- `all` runs every handler.

The guard blocks a handler above the policy budget. It uses the recorded result for that step instead. The report marks the step as `guarded`.

Replay with the bundled config.

```powershell
python -m agent_trace_workbench.cli replay run-candidate-001 --config fixtures/handlers.json
```

The strict policy guards the reservation handler. It preserves the recorded failure.

The report shows the guarded step.

```json
{
  "run_id": "run-candidate-001",
  "policy": "strict",
  "total_steps": 3,
  "matched_steps": 2,
  "failed_steps": 1,
  "guarded_steps": 1,
  "steps": [
    {
      "index": 3,
      "tool_name": "reserve_inventory",
      "mode": "guarded",
      "recorded_outcome": "failure",
      "replayed_outcome": "failure",
      "result_match": true,
      "guarded": true,
      "side_effect_level": "local_write",
      "policy": "strict"
    }
  ]
}
```

Raise the budget for one run.

```powershell
python -m agent_trace_workbench.cli replay run-candidate-001 --config fixtures/handlers.json --policy local
```

The reservation handler now runs. It returns the fixed confirmation. The guard clears, and the result no longer matches.

## Test status

The suite covers storage, ingestion, replay, semantic comparison, search, annotations, review, reports, retention, and cleanup.

It covers the CLI, API, dashboard, collector export, scheduler, CSV exports, and review-bundle previews.

Semantic comparison tests cover inserted calls, repeated tool names, nested parents, and missing IDs.

Run the checks with these commands.

```powershell
python -m pytest
ruff check .
python scripts/check_requirements.py
python -m compileall agent_trace_workbench tests
```

CI uses `requirements-lock.txt`.

CI tests Python 3.11, 3.12, and 3.13 on every push and pull request.
