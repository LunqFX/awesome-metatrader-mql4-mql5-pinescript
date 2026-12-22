# Awesome MetaTrader (MT4/MT5), MQL4/MQL5 & TradingView Pine Script

[![Awesome](https://awesome.re/badge.svg)](https://awesome.re)
[![License: MIT](https://img.shields.io/badge/License-MIT-0F8A5F.svg)](LICENSE)
[![Maintained by LunqFX](https://img.shields.io/badge/Curated%20by-LunqFX-0D0F12.svg)](https://lunqfx.com?utm_source=github&utm_medium=readme&utm_campaign=awesome-metatrader)

A curated, vendor-neutral engineering directory of open-source repositories, official references, verification utilities, prop-firm risk tools, Python bridges, and non-repainting Pine Script resources for **MetaTrader 4**, **MetaTrader 5**, and **TradingView**.

---

## Contents

- [Official Language Documentation](#official-language-documentation)
- [Non-Repainting Verification & Code Auditing](#non-repainting-verification--code-auditing)
- [Prop Firm Risk, Position Sizing & Drawdown Tools](#prop-firm-risk-position-sizing--drawdown-tools)
- [Backtest Analysis, Journaling & Spread Logging](#backtest-analysis-journaling--spread-logging)
- [Open-Source MQL4 / MQL5 Frameworks & Libraries](#open-source-mql4--mql5-frameworks--libraries)
- [Python & Algorithmic Backtesting Bridges](#python--algorithmic-backtesting-bridges)
- [TradingView Pine Script v6 Resources & Scripts](#tradingview-pine-script-v6-resources--scripts)
- [Closed-Candle Engineering Standards](#closed-candle-engineering-standards)

---

## Official Language Documentation

- [MQL5 Reference Manual](https://www.mql5.com/en/docs) — Official MetaQuotes API documentation for indicators, Expert Advisors, `CopyBuffer`, `CTrade`, and Strategy Tester.
- [MQL4 Reference Manual](https://docs.mql4.com/) — Official reference for MetaTrader 4 (`#property strict`, `OrderSend`, `iCustom`).
- [TradingView Pine Script v6 User Manual](https://www.tradingview.com/pine-script-docs/) — Official documentation covering `barstate.isconfirmed`, `request.security`, tables, and execution model.
- [MetaTrader 5 Python Package (PyPI)](https://pypi.org/project/MetaTrader5/) — Official MetaQuotes Python integration for tick retrieval, OHLC history, and order routing.

---

## Non-Repainting Verification & Code Auditing

- [LunqFX / mt4-mt5-non-repainting-tester](https://github.com/LunqFX/mt4-mt5-non-repainting-tester) — MIT-licensed MT4 & MT5 Strategy Tester EA that snapshots bar `[1]` buffer values on close and re-checks them 20 bars later (`VANISHED` / `APPEARED_RETROACTIVELY` / `VALUE_SHIFTED`), plus Pine v6 reference patterns and a zero-dependency Node.js static code scanner.
- [How to Test Any MT4 or MT5 Indicator for Repainting (Guide)](https://lunqfx.com/blog/how-to-test-mt4-mt5-indicator-for-repainting?utm_source=github&utm_medium=readme&utm_campaign=awesome-metatrader) — Step-by-step walkthrough covering bar-0 flicker, HTF lookahead bias, and Strategy Tester verification.

---

## Prop Firm Risk, Position Sizing & Drawdown Tools

- [LunqFX / xauusd-gold-trading-toolkit-mt4-mt5](https://github.com/LunqFX/xauusd-gold-trading-toolkit-mt4-mt5) — MIT-licensed MT4/MT5 XAUUSD ATR & Risk HUD, Node.js CLI, and [live browser Gold lot size, pip value (2-digit/3-digit), and 24h GMT session volatility calculator](https://lunqfx.github.io/xauusd-gold-trading-toolkit-mt4-mt5/).
- [LunqFX / ftmo-prop-firm-risk-calculator-mt4-mt5](https://github.com/LunqFX/ftmo-prop-firm-risk-calculator-mt4-mt5) — MIT-licensed read-only MT4/MT5 drawdown & lot HUD plus a [live browser FTMO / XAUUSD lot calculator & 1,000-run Monte Carlo breach simulator](https://lunqfx.github.io/ftmo-prop-firm-risk-calculator-mt4-mt5/).
- [EarnForex / PositionSizer](https://github.com/EarnForex/PositionSizer) — Widely used open-source MT4/MT5 position sizing panel supporting visual entry/SL lines and risk percentage execution.
- [Prop Firm Risk Math & EA Rules Guides](https://lunqfx.com/blog/pass-prop-firm-challenge-guide?utm_source=github&utm_medium=readme&utm_campaign=awesome-metatrader) — Practical guides on static vs trailing drawdown, daily loss buffers, and fixed-SL rules.

---

## Backtest Analysis, Journaling & Spread Logging

- [LunqFX / mt4-mt5-backtest-report-analyzer](https://github.com/LunqFX/mt4-mt5-backtest-report-analyzer) — 1-click MT4/MT5 CSV trade history exporters (`.mq4`/`.mq5`), Node.js CLI analyzer, and a [100% client-side browser report analyzer & martingale detector](https://lunqfx.github.io/mt4-mt5-backtest-report-analyzer/).
- [LunqFX / mt4-mt5-broker-spread-slippage-logger](https://github.com/LunqFX/mt4-mt5-broker-spread-slippage-logger) — Lightweight MIT-licensed MT4/MT5 spread CSV recorder and 24-hour GMT spread profile analyzer to expose broker rollover spikes.
- [QuantStats](https://github.com/ranaroussi/quantstats) — Open-source Python portfolio analytics library for Sharpe, Sortino, drawdown tearsheets, and monthly return heatmaps.

---

## Open-Source MQL4 / MQL5 Frameworks & Libraries

- [EA31337 / EA31337](https://github.com/EA31337/EA31337) — Modular multi-strategy MT4/MT5 Expert Advisor framework with class libraries for indicators, orders, and risk filters.
- [geraked / metatrader5](https://github.com/geraked/metatrader5) — Collection of open-source MQL5 algorithmic strategy templates and indicators.

---

## Python & Algorithmic Backtesting Bridges

- [NautilusTrader](https://github.com/nautechsystems/nautilustrader) — High-performance Rust/Python event-driven algorithmic trading and backtesting engine.
- [Backtrader](https://github.com/mementum/backtrader) — Classic Python backtesting library for prototyping multi-timeframe rule-based strategies before porting to MQL5.
- [VectorBT](https://github.com/polakowo/vectorbt) — Fast NumPy/Numba vectorized portfolio research framework in Python.

---

## TradingView Pine Script v6 Resources & Scripts

- [LunqFX / tradingview-pinescript-non-repainting-suite](https://github.com/LunqFX/tradingview-pinescript-non-repainting-suite) — Indexed directory of `26+` public TradingView indicators by LunqFX (`3.3K+` followers, `50+` public scripts covering ICT/SMC, Order Flow CVD, Volume Profile, and Risk Management) plus 4 MIT Pine Script v6 starter templates.
- [LunqFX on TradingView](https://www.tradingview.com/u/LunqFX/) — Direct profile featuring `50+` free public Pine Script indicators.
- [xozxro / pine-strategies-backtested](https://github.com/xozxro/pine-strategies-backtested) â€” Ten Pine Script v6 strategies with measured 10-year SPY results (costs on, buy-and-hold shown beside them) plus five open-source Pine v6 indicators that keep score of their own signals. MIT strategies; indicators carry the MPL-2.0 header.

---

## Closed-Candle Engineering Standards

When evaluating any MetaTrader or TradingView tool (open-source or commercial), apply this 4-point technical audit before risking capital:

| Audit Check | Pass Standard | Red Flag |
|---|---|---|
| **Signal Timing** | Evaluates strictly on closed bar `[1]` / `barstate.isconfirmed` | Triggers on forming bar `[0]` or uses `lookahead_on` |
| **Stop Loss Architecture** | Hard structural SL placed before entry | Martingale lot doubling, recovery grids, or hidden averaging |
| **Spread & Rollover Handling** | Live spread cap + midnight rollover awareness | Backtests on fixed 0-spread history without execution filter |
| **Verification Access** | Strategy Tester verifiable & open-source / demo testable | Screenshots only, zero live history, no tester verification |

Looking for ready-made free MT4/MT5 tools (`Gold Levels` + 10-page Playbook PDF, `Quiet Hours`, `NeuroLunq FX Free`, `Arc Scalper`) or verified fixed-SL commercial systems (`AURUM`, `KINETIC`, `NIGHT OWL EA`, `SIESTA EA`)? Browse [lunqfx.com/free-indicators](https://lunqfx.com/free-indicators?utm_source=github&utm_medium=readme&utm_campaign=awesome-metatrader) and [lunqfx.com](https://lunqfx.com?utm_source=github&utm_medium=readme&utm_campaign=awesome-metatrader).

---

## Contributing

Pull requests adding genuinely useful, actively maintained, MIT/Apache/BSD open-source MT4, MT5, or Pine Script repositories are welcome. Open an issue or PR with a concise technical description.
