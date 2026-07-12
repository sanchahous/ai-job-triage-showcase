# Showcase extract — AI job-search monitor

Sanitized portfolio slice of a private job-search system. **No personal portrait, salary expectations, or live credentials.**

## What this demonstrates (AI Evaluation track)

- **24/7 discovery** — GitHub Actions cron + ~20 sources (ATS APIs, boards, RSS, Telegram)
- **Title-level scoring** with word-boundary keywords (no `rust`⊂`Trust & Safety` false positives)
- **Local-first LLM judge** (Ollama) → optional Sonnet batch, with **evidence-gated** hard blockers
- **Calibration** of local Match% against a frontier model (see blog draft)
- **Human golden labels** for regression (`fixtures/golden-decisions.json`)

## Architecture (simplified)

```mermaid
flowchart LR
  A[Sources] --> B[Score + seen]
  B --> C[Inbox]
  C --> D[Local Qwen]
  D --> E{Evidence gate}
  E -->|hard / low conf archive| X[Archive]
  E -->|watch / shortlist| F[Optional Sonnet batch]
  F --> G[Apply queue]
  G --> H[CV + cover + ATS + PDF]
```

## Numbers (snapshot 2026-07-12)

| Signal | Value |
|--------|------:|
| Findings in funnel | ~670 |
| Dual local↔cloud verdicts | 124 |
| Local bias vs final Match% | +27.8 pts (MAE 29.3) |
| Human fit/rejected labels | 51 |
| Cloud calls in local-only verify | 0 |

## Repo map (private → public)

| Private system | Public showcase |
|----------------|-----------------|
| Full SQLite board | This README + fixtures |
| `PORTRAIT.md` / `PROFILE.md` | Synthetic persona only (not included) |
| Live `applications/` | Omitted |
| Calibration report | [`blog-calibrating-local-llm-judge.md`](./blog-calibrating-local-llm-judge.md) |

## How to talk about it in interviews

1. Problem: discovery worked; conversion and judge calibration did not.
2. Method: dual verdicts → MAE/bias → raise local archive/shortlist thresholds.
3. Guardrails: quote-must-exist evidence for hard blockers; honesty rule in ATS (no keyword stuffing).
4. Proof: golden human labels + scoring regression tests in the main repo.

## Demo (B4)

Record a 2-minute walkthrough: inbox → local verify → shortlist → generate package → ATS report. Drop `demo.gif` here when ready. Shot list: [`DEMO.md`](./DEMO.md).

## Publish

## License note

Patterns inspired by public MIT tooling (e.g. jobs-guest LinkedIn search, freehire API) adapted into a Node pipeline — not a fork of a full application framework.

