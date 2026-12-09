<sub>[Claude for trading](README.md)</sub>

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

[![Ask Claude](https://img.shields.io/badge/Ask_Claude-→-D97757?style=for-the-badge&logo=claude&logoColor=white)](https://claude.ai/new?q=Help%20me%20turn%20a%20trading%20idea%20into%20a%20one-page%20strategy%20spec.%20Ask%20me%20one%20question%20at%20a%20time%20about%3A%20universe%2C%20signal%20%28exact%20formula%29%2C%20entry%2C%20exit%2C%20position%20sizing%2C%20rebalance%20frequency%2C%20costs%2C%20data%20source%2C%20benchmark%2C%20and%20what%20result%20would%20make%20me%20reject%20the%20idea.%20When%20done%2C%20output%20the%20full%20spec%20in%20markdown)

🧰 /strategy-spec does this inside Claude Code.

## 2. Paper → rules

Read a research paper (or a viral thread) and extract exact rules, labelled assumptions and a replication plan.

[![Ask Claude](https://img.shields.io/badge/Ask_Claude-→-D97757?style=for-the-badge&logo=claude&logoColor=white)](https://claude.ai/new?q=I%27ll%20paste%20a%20quant%20research%20paper%20%28or%20its%20abstract%20and%20method%20section%29.%20Extract%3A%20the%20exact%20trading%20rules%2C%20the%20data%20and%20universe%20used%2C%20the%20sample%20period%2C%20reported%20performance%20%28Sharpe%2C%20returns%2C%20t-stats%29%2C%20every%20assumption%20I%27d%20have%20to%20make%20to%20replicate%20it%2C%20the%20economic%20story%20for%20why%20it%20works%2C%20and%20a%20replication%20plan%20with%20an%20out-of-sample%20test.%20Flag%20anything%20that%20smells%20like%20data%20mining.%20Wait%20for%20me%20to%20paste)

🧰 strategy-from-paper skill · x2strategy

## 3. Backtest

Implement the spec with honest defaults: next-bar execution, costs, hold-out.

[![Open in Claude Code](https://img.shields.io/badge/Open_in_Claude_Code-→-191919?style=for-the-badge&logo=claude&logoColor=D97757)](https://claude.ai/code/new?q=Read%20backtesting%2Fchecklist.md%20and%20code%2Fqtlib.py.%20Ask%20me%20for%20my%20strategy%20spec%20%28or%20use%20my-strategy-spec.md%20if%20it%20exists%29.%20Implement%20the%20strategy%20as%20a%20new%20script%20in%20code%2Fstrategies%2F%20using%20qtlib%2C%20run%20it%20with%20--synthetic%20first%20and%20then%20with%20real%20data%2C%20and%20show%20me%20the%20results%20table.)

🧰 /backtest · honest-backtest skill · lookahead-bias-check hook

## 4. Walk-forward

Pick parameters using only past data, step forward, repeat, and stitch the out-of-sample pieces into one curve.

[![Ask Claude](https://img.shields.io/badge/Ask_Claude-→-D97757?style=for-the-badge&logo=claude&logoColor=white)](https://claude.ai/new?q=Write%20a%20walk-forward%20optimisation%20in%20Python%20for%20a%20moving-average%20crossover%20strategy%3A%20train%20window%203%20years%2C%20test%20window%201%20year%2C%20rolling%20forward%3B%20at%20each%20step%20choose%20the%20fast%2Fslow%20lengths%20that%20maximised%20Sharpe%20in%20the%20train%20window%2C%20then%20apply%20them%20to%20the%20next%20test%20window%20only.%20Stitch%20all%20test%20windows%20into%20one%20equity%20curve%20and%20compare%20it%20with%20the%20in-sample%20optimised%20curve.%20Explain%20the%20gap)

🧰 /walkforward

## 5. Skeptic review

A separate, hostile reviewer, ideally a fresh Claude session that didn't write the code.

[![Ask Claude](https://img.shields.io/badge/Ask_Claude-→-D97757?style=for-the-badge&logo=claude&logoColor=white)](https://claude.ai/new?q=You%20are%20a%20skeptical%20PM%20at%20a%20quant%20fund.%20I%20will%20paste%20a%20strategy%20spec%2C%20code%20and%20results.%20Hunt%20for%20look-ahead%2C%20survivorship%2C%20missing%20costs%2C%20impossible%20fills%2C%20overfitting%2C%20regime%20dependence%20and%20hidden%20beta.%20Output%3A%20verdict%20%28pass%20%2F%20fix%20%2F%20reject%29%2C%20the%20top%205%20issues%20ranked%20by%20severity%2C%20and%20the%20exact%20tests%20to%20run.%20Do%20not%20be%20polite.%20Wait%20for%20me%20to%20paste)

🧰 backtest-skeptic agent

## 6. Paper trading

Wire the strategy to a paper account with idempotent orders, a daily-loss kill switch and logs.

[![Ask Claude](https://img.shields.io/badge/Ask_Claude-→-D97757?style=for-the-badge&logo=claude&logoColor=white)](https://claude.ai/new?q=Design%20a%20paper-trading%20setup%20for%20my%20daily-rebalanced%20strategy%20using%20a%20broker%27s%20paper%20account%20API%20%28e.g.%20Alpaca%29.%20Include%3A%20a%20daily%20scheduler%2C%20computing%20target%20weights%2C%20diffing%20against%20current%20positions%2C%20idempotent%20order%20submission%2C%20a%20daily-loss%20kill%20switch%2C%20logging%20every%20order%20and%20fill%20to%20a%20CSV%2C%20and%20an%20end-of-day%20report.%20Give%20me%20the%20Python%20skeleton%20with%20clear%20TODOs%20and%20explain%20the%20failure%20modes)

🧰 paper-trading-runbook skill · Alpaca tools · Safe-start stack · read [guardrails](guardrails.md) first

## 7. Review & journal

Compare live/paper fills with the backtest, track slippage and mistakes, and write one lesson a day.

[![Ask Claude](https://img.shields.io/badge/Ask_Claude-→-D97757?style=for-the-badge&logo=claude&logoColor=white)](https://claude.ai/new?q=Create%20a%20trade-journal%20template%20%28CSV%20columns%20%2B%20a%20markdown%20daily%20review%29%20for%20a%20systematic%20trader%3A%20planned%20vs%20actual%20entry%2C%20slippage%20in%20bps%2C%20R-multiple%2C%20rule%20followed%20yes%2Fno%2C%20mistake%20category%2C%20emotion%2C%20and%20one%20lesson.%20Then%20write%20the%20Python%20that%20summarises%20win%20rate%2C%20expectancy%2C%20average%20slippage%20and%20my%203%20most%20costly%20mistakes%20from%20that%20CSV)

🧰 /trade-journal · post-trade-reviewer agent

---

## Graduation rule (write yours before you start)

> I go live only after **≥ 30 paper trades** (or 2 months), with paper Sharpe within half of the backtest, average slippage below my cost assumption, zero rule-breaks in the last 2 weeks, and with size small enough that a full kill-switch loss is less than 2% of my net worth.


