# Agent Trace Workbench development plan

Turn an incident into a repeatable offline regression test. Borrow the dataset and experiment loop from Phoenix and the side-by-side review in [LangSmith](https://docs.langchain.com/langsmith/compare-experiment-results). Keep replay local by default.

**Design reference** · [Arize Phoenix](https://arize.com/docs/phoenix/get-started/get-started-experiments)

These are proposed milestones. Each stage includes a check that demonstrates the result.

## Next · Trace to case

Select a failed span in the timeline, redact inputs and save a versioned example with its expected tool outcome.

**Acceptance check** · Reopen the case after restarting SQLite. Prove the export omits a planted secret and preserves the parent span link.

## Then · Paired experiments

Replay baseline and candidate handlers against the same frozen cases. Show changed outcomes, latency and token usage where available.

**Acceptance check** · Use a fixture with an inserted call, a timeout and missing usage. Keep pairs aligned and show unknown cost separately from zero.

## Later · Regression gate

Export a portable experiment bundle with evaluator versions and a CLI threshold for CI.

**Acceptance check** · A seeded failure must exit nonzero and point to the exact case. A clean offline replay must pass without network access.

[Back to the README](README.md)
