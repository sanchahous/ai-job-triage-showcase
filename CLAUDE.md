# CLAUDE.md — how this system was built with AI

This showcase documents an **AI-first** job-search monitor: Claude/Cursor sessions write the pipeline; a local LLM does high-volume triage; a frontier model audits only on demand.

## Operating rules we actually used

1. **Local-first** — inbox verification defaults to Ollama (0 cloud calls).
2. **Evidence gate** — hard blockers require a quote that exists on the page *and* matches policy.
3. **Honesty** — ATS keyword gaps that the candidate does not have stay gaps (no stuffing).
4. **Calibration before trust** — local Match% was optimistic (+27.8 vs frontier); thresholds moved before the apply queue was treated as truthful.
5. **No silent archive** — freshness and geo heuristics are conservative; false positives were treated as P0 bugs.

## What to open in an interview

| Artifact | Why it matters for AI Evaluation roles |
|----------|----------------------------------------|
| [`blog-calibrating-local-llm-judge.md`](./blog-calibrating-local-llm-judge.md) | Paired labels, MAE/bias, confusion matrix, threshold change |
| [`fixtures/golden-decisions.json`](./fixtures/golden-decisions.json) | Human fit/rejected set for regression |
| Mermaid in [`README.md`](./README.md) | End-to-end cascade without private code |

## What is deliberately *not* here

- Personal portrait, burnout notes, salary bands
- Live SQLite DB / Telegram tokens / Ollama prompts with PII
- Full scraper farm (proprietary + noisy for a portfolio read)

## Reproduction (private sibling repo)

The production board remains private. This folder is the **publishable extract**. To talk through the private system in a screened conversation: discovery → score → local judge → optional Sonnet batch → apply package (CV/cover/ATS/PDF).
