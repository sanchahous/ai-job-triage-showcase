# Calibrating a local LLM judge against a frontier model

*Portfolio write-up (B2) · data from a live job-triage inbox · 2026-07-12*

## Problem

A local open-weight model (Qwen via Ollama) screens job postings before an optional frontier-model batch. On paper the local judge looked generous: many roles landed in “shortlist”. Against a frontier final score on the same vacancies, the picture changed.

## Setup

- **N = 124** vacancies with both `local_match_pct` and a final `match_pct` (Sonnet-batch or equivalent).
- Buckets at the *then-current* thresholds: archive `< 40`, watchlist `[40, 60)`, shortlist `≥ 60`.
- Same evidence gate for hard blockers on both paths: a blocker only sticks if the cited quote exists on the page and matches policy regexes (e.g. true US-only eligibility, not “401(k) for US-only employees”).

## Results

| Metric | Value |
|--------|------:|
| Mean bias (local − final) | **+27.8** points |
| MAE | **29.3** |
| Local shortlist → final shortlist | 9 |
| Local shortlist → final watchlist | 14 |
| Local shortlist → final archive | **18** |

Local watchlist almost never “promoted” upward (0 → shortlist); it mostly stayed soft or fell to archive (75). Local archive stayed archive (7).

## Decision

Raise local gates instead of silently trusting the optimistic judge:

| Threshold | Before | After |
|-----------|-------:|------:|
| `archiveBelow` | 40 | **50** |
| `shortlistAt` | 60 | **77** |
| `highAt` | 75 | **82** |

Shift is proportional to observed optimism — no second LLM pass required. Policy Save re-scores non-promoted findings and reclassifies queues.

## Why this is an evaluation artifact

1. **Paired labels** — same item, two judges, fixed schema (`match_pct`, priority, blockers).
2. **Confusion, not vibes** — shortlist/watchlist/archive matrix makes the failure mode obvious (false shortlists).
3. **Operational change** — thresholds moved in the same system that feeds a human apply queue.
4. **Honesty constraint** — ATS keyword coverage still refuses to invent skills the profile does not claim.

## Limits

- Final scores are not a perfect gold standard; they are a stronger reference, not ground truth.
- Sample is inbox-conditioned (what discovery already let through).
- Human fit/rejected labels (n=51) are a separate regression set for scoring/prompts, not a substitute for the dual-LLM matrix.

## Takeaway

Local-first cascades need **calibration loops**, not only cheaper inference. An optimistic local judge without raised gates quietly floods the apply queue; with calibration, the queue becomes honest enough to spend human time on.
