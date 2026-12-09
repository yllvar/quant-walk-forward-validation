---
name: walk-forward-validation
description: Validate a strategy walk-forward — choose parameters on past data only, step the window forward, stitch the out-of-sample curve, and compare in-sample vs out-of-sample degradation. Use when someone is tuning lookbacks/thresholds, asks about overfitting protection, or wants parameter stability across sub-periods.
license: MIT (code) / CC BY 4.0 (prose) — see LICENSE.md
---

# Walk-forward validation

## When to use / when not

- Use when: parameters must be selected without peeking at the evaluation period, or stability across regimes must be shown.
- Do not use for: first-pass backtest implementation (use `honest-backtest`); a pure significance question (use `is-edge-real`); ML feature validation mechanics (use `leakage-safe-ml-validation`).

## Workflow

1. **Freeze the design space first.** Candidate parameters (few, round), selection metric (e.g. net Sharpe or t-stat), window lengths. Write them down before running anything; count every variant.
2. **Split anchored.** Train window (e.g. 3–5y) → test window (e.g. 1y) → roll both forward by the test length. At each step, select parameters on train only, then freeze and apply to the next test window. Parameters are never chosen using test data.
3. **Stitch the OOS curve** from the frozen test windows only. Report OOS net/gross, full-span t-stat, max drawdown, turnover — alongside the in-sample numbers so degradation is visible.
4. **Judge stability, not the peak.** Prefer a plateau of neighbouring parameters with similar OOS results over a spike at one setting. If OOS ≈ 0 while in-sample shines, the verdict is overfit — say so plainly.
5. **Stress it.** Double the costs on the OOS curve; split OOS by regime (crisis/sideways/bull). An edge that dies at 2× costs or in one regime is not graduated.

## Rules

- The hold-out is touched once, at the end; walk-forward windows are the training protocol, not a licence to peek repeatedly.
- Log every variant tried (selection bias compounds); demand t-stat ≥ 3 when many variants were searched.
- Next-bar execution and costs on every trade, always.

## References

- `references/workflows.md` — pipeline context (step 4).
- `references/checklist.md` — Evaluation group this skill enforces.
- `references/glossary.md` — plain-English terms, when present.
