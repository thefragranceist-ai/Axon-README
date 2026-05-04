# Axon Intelligence

**Institutional-grade AI quantitative trading system built from scratch.**

Axon Intelligence is a fully automated, multi-model AI trading system designed to operate with institutional-level rigor. It combines multiple machine learning architectures into a unified ensemble, manages risk autonomously, and generates structured performance analytics — all without human intervention during market hours.

Live on paper trading since May 2025.

---

## Performance (Out-of-Sample Backtest, 2023–2024)

| Metric | Value |
|---|---|
| Annualized Return | +15.75% |
| Sharpe Ratio | 1.484 |
| Sortino Ratio | 2.342 |
| Calmar Ratio | 1.687 |
| Maximum Drawdown | 9.33% |
| Win Rate | 26.1% |
| Total Trades | 4,023 |

---

## What It Does

Axon ingests market data across 10 US equities, generates alpha signals through a proprietary ensemble of AI models, sizes positions according to a dynamic risk framework, and executes orders automatically via a brokerage API.

The system runs continuously during market hours and produces daily and weekly performance reports. A dedicated monitoring agent runs in parallel, alerting on anomalies, risk threshold breaches, and system health in real time.

---

## Architecture Overview

The core of Axon is a **multi-model ensemble** that combines several distinct AI architectures. Each model contributes to a final consensus signal with calibrated weights. The ensemble is designed so that no single model dominates — if one architecture underperforms in a given market regime, others compensate.

Risk management is not an afterthought. Axon has hardcoded circuit breakers that halt trading automatically if daily losses or drawdowns exceed defined thresholds. Position sizing is dynamic and portfolio-aware.

The system is structured across 15 operational phases and over 100 modules covering signal generation, portfolio construction, execution, risk control, compliance, and monitoring.

---

## Monitoring & Observability

- **Real-time monitoring agent** — separate process, runs independently of the trading engine. Watches for errors, model divergence, risk threshold breaches, and process health. Alerts via Telegram.
- **Daily HTML report** — auto-generated after market close.
- **Weekly PDF report** — investor-facing, 5-page structured document covering performance, risk, model analysis, and benchmark comparison.
- **Time-series database** — all metrics stored and queryable.
- **Grafana dashboards** — live visualization of portfolio state and model signals.
- **Obsidian journal** — automated daily and weekly trade journals.

---

## Universe

10 US equities across technology, financials, and broad market exposure.

---

## Status

| Component | Status |
|---|---|
| Paper Trading | Live |
| Monitoring Agent | Active |
| Weekly Reporting | Active |
| Real Capital | Planned — pending track record |
| Crypto Extension | Roadmap |
| EU Equities | Roadmap |

---

## Roadmap

- Explainability layer — per-trade reasoning and confidence scoring
- Autonomous regime detection — auto-adaptation to market conditions
- Macro overlay — integration of macroeconomic signals
- Prop trading evaluation (FTMO / FTUK)
- Multi-asset expansion

---

## About

Built independently by a student in Vienna, Austria. No team. No institutional backing. No existing codebase to build on.

All architecture decisions, model design, risk frameworks, and infrastructure were researched and implemented from scratch.

---

*For inquiries, contact via GitHub or LinkedIn.*
