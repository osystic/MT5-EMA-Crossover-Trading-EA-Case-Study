# Engineering Case Study: MT5 Dual-Phase EMA Crossover Expert Advisor

> **Sanitized Technical Writeup · OSYSTIC**  
> **Domain:** Algorithmic Trading Systems · MetaTrader 5 (MQL5) · Verification & QA Engineering

---

## 1. Engagement Overview

OSYSTIC was commissioned to architect, implement, audit, and package a production-grade MetaTrader 5 Expert Advisor automating a dual-phase moving-average crossover and liquidity-sweep candle reversal strategy across both long (BUY) and short (SELL) directions.

Strict engineering constraints governed delivery:
- **100% Native MQL5:** Self-contained single-file deliverable using only standard MT5 libraries (`Trade/Trade.mqh` and native `iMA`), with zero external DLLs or third-party dependencies.
- **Zero Scope Creep:** Faithful mechanical execution of the client's exact sequence rules without unrequested indicators, martingale, grid, trailing stops, or opaque filters.
- **Strict Non-Repainting & Causality:** Confirmed closed candles exclusively (`shift >= 1`), zero look-ahead bias, and zero stale historical trade triggers on attachment or terminal restart.

---

## 2. Finite-State Machine & Core Engineering Design

### 2.1 Equality-Safe Crossover Detection
Standard moving-average crossover checks (`prevFast >= prevSlow && currFast < currSlow`) fail on exact EMA touches: a bearish trend that touches equality and resumes downward fires a false second bearish crossover. OSYSTIC implemented a stateful `CEmaCrossDetector` tracking the last strict EMA side (`ABOVE` / `BELOW`) with a scale-aware epsilon (`ScaledEps = max(1e-12, |ref| × 1e-11)`), guaranteeing IEEE-754 stability from 5-digit FX (`1.10000`) through 6-figure instruments (`100,000+`).

### 2.2 Independent BUY & SELL Finite-State Machines
Two symmetrical, isolated 4-state machines run concurrently on each confirmed closed bar:
1. **Wait for First Phase Crossover:** Detects initial directional cross and initializes the first-phase extreme.
2. **Track First Phase Extreme:** Continuously records the extreme across the entire first wave.
3. **Counter-Crossover & Reference Freeze:** Freezes the historical reference extreme until the second wave begins.
4. **Second Phase Tracking & Entry Validation:** Evaluates the crossover candle itself and every subsequent candle in the active second wave against simultaneous breakout, body-placement, wick-dominance, wick-to-body ratio, and running second-phase extreme criteria.

If a second phase terminates without a valid execution, the completed phase is cleanly promoted as the reference level for the next cycle; if a trade executed, the state machine resets cleanly upon phase termination to await a fresh cycle.

### 2.3 Monetary-Risk Position Sizing & Execution Guards
To stabilize dollar risk across varying volatility regimes and symbols, `v1.2.0` introduced native `OrderCalcProfit`-based lot sizing:
- Computes exact account-currency loss per `1.0` lot from live execution price (`Ask`/`Bid`) to the spread-adjusted Stop Loss.
- Floors lot size strictly to `SYMBOL_VOLUME_STEP` (never rounding upward) so estimated SL loss never exceeds the configured dollar risk.
- Safely skips trades when the required lot falls below `SYMBOL_VOLUME_MIN` rather than silently multiplying the trader's risk.
- Enforces broker stops-level validation, tick-size normalization, free margin checks, filling-mode auto-detection (`FOK` / `IOC` / `RETURN`), and Netting/Exchange open-exposure protection.

---

## 3. Independent Deep Audit & Hardening Findings

Prior to final handover, an independent line-by-line MQL5 code audit uncovered and resolved **10** subtle production edge cases:

1. **Timestamp-Locked Buffer Alignment:** Replaced count-based `CopyBuffer` calls with exact bar-timestamp range alignment (`rates[count-1].time .. rates[0].time`) and pre-validated `shift == 1` EMA values before advancing the closed-bar cursor.
2. **MT5 Strategy Tester Cache-Size Handling:** Verified `BarsCalculated >= count` alongside timestamp-range `CopyBuffer` to prevent Strategy Tester history-cache stalls while maintaining strict 1-to-1 sync.
3. **Terminal Restart Phase-Parity Recovery:** Added `m_firstPhaseWasTraded` tracking so a previously traded second phase landing first inside a restart reconstruction window resets cleanly rather than inverting phase parity.
4. **Account-Scoped Persistence Keys:** Included `ACCOUNT_LOGIN` and EMA periods inside FNV-1a hashed Terminal GlobalVariable keys to eliminate Demo-to-Live cross-account leakage.
5. **Cold-Start & Directional Volume Limit Separation:** Decoupled static `OnInit` input validation from runtime directional `SYMBOL_VOLUME_LIMIT` checks (including pending orders) to prevent permanent EA unload on cold start.
6. **Scale-Aware Floating-Point Tolerance:** Prevented ULP-induced equality failures on high-priced symbols.
7. **Long-Disconnect Gap Rebuild:** Triggered full historical state reconstruction whenever a connectivity gap exceeds the catch-up window.
8. **Netting Account Integrity:** Protected existing positions on Netting/Exchange accounts from SL/TP overwrites or unintended net-closes.
9. **Local Pre-Send Retcode Classification:** Classified local pre-send failures cleanly without locking out subsequent candles in the active phase, while blocking retries on uncertain broker responses (`PLACED` / `TIMEOUT`).
10. **Dynamic Precision Logging:** Replaced hardcoded decimal formats with symbol `_Digits` and broker volume-step precision.

---

## 4. Iterative Validation Results (`v1.0.0` → `v1.3.0`)

Every release iteration was recompiled via headless `MetaEditor64` (`0 errors, 0 warnings`), verified via an automated MQL5 runtime unit test suite (`29/29 PASS` in final `v1.3.0`), and validated across five MT5 Strategy Tester runs spanning `EURUSDm` (`100%` history quality) and `XAUUSDm` (`99%` history quality) on `M5`, `M15`, and `H1`:

| Release | Core Capability Added | Strategy Tester Trades Audited | Math / Risk Violations | Runtime Unit Tests |
| --- | --- | ---: | ---: | :---: |
| `v1.0.0` | Core dual-phase EMA FSM + 10 audit hardening fixes | 663 | 0 | 28 / 28 PASS |
| `v1.1.0` | Whole-body sweep filter + live spread added to SL | 593 | 0 | 28 / 28 PASS |
| `v1.2.0` | `OrderCalcProfit` fixed dollar-risk automatic lot sizing | 583 | 0 (`Max EstRisk ≤ $50.00`) | 29 / 29 PASS |
| `v1.3.0` | Configurable `4.0×` dominant wick-to-body ratio | 257 | 0 (`Max EstRisk ≤ $50.00`) | 29 / 29 PASS |

On the final `v1.3.0` release, enforcing the `4.0×` dominant wick-to-body filter selectively refined signal quality (e.g., `XAUUSDm M15` Every Tick: `62` trades, `83.33%` BUY / `81.25%` SELL win rate, Profit Factor `1.78`, `1.67%` max equity drawdown; `XAUUSDm H1`: `18` trades, Profit Factor `1.47`, `0.69%` max equity drawdown).

---

## 5. Governance & Sanitization Note

All proprietary MQL5 source files, compiled `.ex5` executables, raw Strategy Tester HTML dumps, client release packages, and internal test harnesses reside exclusively in the private OSYSTIC archive (`osystic/MT5-EMA-Crossover-Trading-EA`). No confidential client data, credentials, or licensed source artifacts are published in this public case study.
