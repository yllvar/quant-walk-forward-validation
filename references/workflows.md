
# 🔁 Research workflows with Claude

A repeatable pipeline from a loose idea to a strategy you're allowed to paper-trade. Each step has a prompt (claude.ai) and, where available, the matching Claude Code component on .

```mermaid
flowchart LR
    A[1 · Idea → spec] --> B[3 · Backtest]
    P[2 · Paper → rules] --> B
    B --> C[4 · Walk-forward]
    C --> D[5 · Skeptic review]
    D -->|fix| B
    D -->|pass| E[6 · Paper trading]
    E --> F[7 · Review & journal]
    F -->|meets criteria| G[Small & live]
```

---

## 1. Idea → spec

Turn “buy stuff that's going up” into exact, testable rules: universe, signal, entry, exit, sizing, rebalance, costs, and what would prove it wrong.

🧰 /strategy-spec does this inside Claude Code.

## 2. Paper → rules

Read a research paper (or a viral thread) and extract exact rules, labelled assumptions and a replication plan.

🧰 strategy-from-paper skill · x2strategy

## 3. Backtest

Implement the spec with honest defaults: next-bar execution, costs, hold-out.

🧰 /backtest · honest-backtest skill · lookahead-bias-check hook

## 4. Walk-forward

Pick parameters using only past data, step forward, repeat, and stitch the out-of-sample pieces into one curve.

🧰 /walkforward

## 5. Skeptic review

A separate, hostile reviewer, ideally a fresh Claude session that didn't write the code.

🧰 backtest-skeptic agent

## 6. Paper trading

Wire the strategy to a paper account with idempotent orders, a daily-loss kill switch and logs.

🧰 paper-trading-runbook skill · Alpaca tools · Safe-start stack · read guardrails first

## 7. Review & journal

Compare live/paper fills with the backtest, track slippage and mistakes, and write one lesson a day.

🧰 /trade-journal · post-trade-reviewer agent

---

## Graduation rule (write yours before you start)

> I go live only after **≥ 30 paper trades** (or 2 months), with paper Sharpe within half of the backtest, average slippage below my cost assumption, zero rule-breaks in the last 2 weeks, and with size small enough that a full kill-switch loss is less than 2% of my net worth.
