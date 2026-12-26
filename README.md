# MT5 Dual-Phase EMA Crossover Expert Advisor & Multi-Asset Validation — Engineering Case Study

> **PUBLIC SHOWCASE · SANITIZED · PORTFOLIO-SAFE**  
> **OSYSTIC · Completed Native MQL5 Algorithmic Trading Delivery (`v1.3.0`)**

An executive engineering case study detailing the design, native MQL5 implementation, independent code audit, 29-scenario runtime verification, and multi-asset MetaTrader 5 Strategy Tester validation of a **zero-repainting, dual-phase EMA crossover Expert Advisor** with automated monetary-risk position sizing.

![MT5 Dual-Phase EMA Crossover Architecture](assets/architecture.svg)

---

## Problem Statement

Discretionary multi-stage price-action and moving-average crossover setups frequently fail when translated naively into automated MetaTrader 5 Expert Advisors due to common engineering pitfalls:

- **Phase & Extreme Tracking Corruption:** Naive implementations lose track of historical reference extremes across multi-wave crossovers, fail to isolate BUY and SELL cycles independently, or silently stitch corrupted state across terminal restarts and connectivity gaps.
- **EMA Equality & Floating-Point Drift:** Simple `prev >= slow && curr < slow` checks fire false crossovers when EMAs touch equality and resume the prior trend, while fixed absolute epsilons break down on high-priced instruments (indices and crypto) due to IEEE-754 double ULP limits.
- **Buffer Desynchronization & Stale Signals:** Mismatched `CopyRates` / `CopyBuffer` indexing during bar transitions can introduce silent off-by-one shifts or trigger stale historical trades upon chart attachment.
- **Inconsistent Risk Exposure:** Fixed lot sizing causes dollar risk per trade to fluctuate drastically whenever candle volatility and Stop Loss distances vary across sessions and instruments.

OSYSTIC engineered a clean, self-contained native MQL5 Expert Advisor (`0` external DLLs, `0` unrequested filters) verified end-to-end across **20 Strategy Tester runs**, **2,096 programmatically audited trades**, and a **29-scenario MQL5 runtime test suite**.

---

## Key Engineering Architecture

- **Strict Closed-Candle Causal Pipeline:** Evaluates confirmed closed candles exclusively (`shift >= 1`) with timestamp-range-locked `CopyBuffer` synchronization so bar OHLC data and indicator buffers remain strictly 1-to-1 aligned.
- **Equality-Safe Crossover Detection:** Tracks strict prior EMA side with a scale-aware epsilon (`ScaledEps`) so equal EMA touches never generate spurious crossovers on 5-digit FX, 3-digit metals, or 6-digit indices/crypto.
- **Dual Independent Finite-State Machines:** Runs symmetric, completely isolated 4-state machines for BUY and SELL sequences, supporting crossover-candle eligibility, untraded-phase reference promotion, single-entry-per-sequence enforcement, and zero cross-contamination.
- **Exact Monetary-Risk Position Sizing (`OrderCalcProfit`):** Dynamically computes exact risk-per-lot from live entry price to spread-adjusted Stop Loss using MT5's native `OrderCalcProfit` (with tick-value fallback), flooring strictly to broker volume steps so actual trade risk never exceeds the configured dollar risk limit.
- **Account-Scoped Restart Recovery & Broker Hardening:** Persists executed signal and phase identifiers via FNV-1a hashed Terminal GlobalVariables scoped by account login, symbol, timeframe, magic number, and EMA periods—including phase-parity protection so restarting mid-cycle never causes duplicate or misclassified entries.

![Verification and Quality Gates](assets/validation.svg)

---

## Verified `v1.3.0` Strategy Tester Validation Matrix

All final validation runs were executed natively in MetaTrader 5 (`Build 6296`, `$10,000` initial deposit, `1:100` leverage, fixed `$50.00` dollar risk per trade, default `v1.3.0` parameters). The primary engineering objective was **100% functional, geometric, and risk-math correctness** rather than curve-fitted optimization:

| Symbol | Timeframe & Date Range | Modeling | History Quality | Total Trades | BUY Trades (Won %) | SELL Trades (Won %) | Profit Factor | Max Equity DD |
| --- | --- | --- | :---: | ---: | --- | --- | ---: | --- |
| `XAUUSDm` | M15 (`2025.06–2025.12`) | Every tick | 99% | **62** | 30 (83.33%) | 32 (81.25%) | **1.78** | 174.26 (1.67%) |
| `XAUUSDm` | M5 (`2025.09–2025.12`) | 1 min OHLC | 99% | **91** | 53 (73.58%) | 38 (65.79%) | 0.72 | 618.25 (6.07%) |
| `XAUUSDm` | H1 (`2025.01–2025.12`) | 1 min OHLC | 99% | **18** | 8 (87.50%) | 10 (80.00%) | **1.47** | 69.72 (0.69%) |
| `EURUSDm` | M15 (`2025.06–2025.12`) | Every tick | 100% | **57** | 32 (75.00%) | 25 (72.00%) | 0.80 | 440.97 (4.33%) |
| `EURUSDm` | H1 (`2025.01–2025.12`) | 1 min OHLC | 100% | **29** | 12 (83.33%) | 17 (52.94%) | 0.62 | 223.55 (2.23%) |

*Across all four iterative releases (`v1.0.0` → `v1.3.0`), `20` full MT5 Strategy Tester runs and `2,096` executed trades were programmatically audited from native agent logs with **0** SL/TP formula errors, **0** wick/body geometry violations, and **0** monetary risk-cap violations.*

---

## Verification & Hardening Gates Passed

- **Zero-Warning Compilation:** Native 64-bit `MetaEditor64` build (`0 errors, 0 warnings`, `#property strict`, zero external DLLs).
- **29/29 Deterministic MQL5 Runtime Unit Tests:** Executed directly inside MetaTrader 5 against the verbatim production strategy classes—covering crossover sequences, level freezing, wick/body ratios, whole-body sweep rejection, SL/TP + spread math, dollar-risk lot flooring & below-minimum skip, EMA equality, terminal restart phase-parity recovery, broker stops-level checks, market gaps, non-repainting invariance, and independent BUY/SELL tracking.
- **Independent Pre-Release Deep Code Audit:** Identified and resolved **10** production hardening items (timestamp-locked `CopyBuffer` sync, restart phase-parity tracking, account-scoped persistence keys, cold-start vs. runtime directional volume-limit separation, scale-aware epsilon, long-disconnect state rebuild, netting-account exposure protection, local pre-send retcode classification, and dynamic price/lot log formatting).

---

## Public vs. Private Repository Boundary

| Artifact Category | Private Archive (`MT5-EMA-Crossover-Trading-EA`) | Public Case Study (This Repo) |
| --- | :---: | :---: |
| Proprietary `.mq5` source & compiled `.ex5` binaries | Included | Excluded |
| Client release `.zip` archives & PDF manuals | Included | Excluded |
| Raw MT5 Strategy Tester `.htm` reports & MQL5 test suite | Included | Excluded |
| Sanitized architecture, audit summary, SVG visuals & verified metrics | Included | Included |

---

## Disclaimer

This case study documents software engineering, finite-state machine design, and historical Strategy Tester validation only. It is **not** financial advice, does not solicit investment, and historical backtest performance does not guarantee future live trading results. See [case-study.md](case-study.md) for the full sanitized technical writeup.
