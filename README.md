# Fractional Brownian Motion — Market Memory & Regime Classification

**Research notebook | UCL Physics MSci**

---

## Research question

Standard Brownian motion assumes price increments are independent — no memory, no persistence. This is demonstrably wrong in financial markets. Volatility clusters. Funding rates mean revert. Trends persist.

Fractional Brownian motion (fBm) generalises standard Brownian motion by introducing a single parameter — the **Hurst exponent H** — that measures the degree of memory in a process:

- **H < 0.5** — anti-persistent, mean-reverting. Past increments tend to reverse. Empirical signature of funding rates, implied volatility.
- **H = 0.5** — standard Brownian motion. No memory, increments are independent.
- **H > 0.5** — persistent, trending. Past increments tend to continue. Empirical signature of momentum markets.

The research question: can the Hurst exponent be estimated reliably enough from market data to classify whether a market is currently in a mean-reverting or trending regime — and use that classification to select the appropriate strategy?

---

## What this notebook does

Implements the **Davies-Harte algorithm** from scratch for efficient fBm path generation, validated by recovering Hurst exponents to within 0.004 of theoretical values across three regimes.

**Key implementation details**

- Davies-Harte algorithm using the circulant embedding method
- FFT-based path generation: O(N log N) vs O(N²) naive approach
- Correct FFT scaling: √M factor and (T/N)^H time-scaling derived from first principles — not just applied
- Hurst exponent estimation via R/S (rescaled range) analysis
- Validated across H=0.3 (anti-persistent), H=0.5 (Brownian), H=0.7 (persistent)

**Validation result**

| Theoretical H | Estimated H | Error |
|--------------|-------------|-------|
| 0.3          | 0.296       | 0.004 |
| 0.5          | 0.503       | 0.003 |
| 0.7          | 0.697       | 0.003 |

---

## Connection to trading

This work provides the theoretical foundation for the regime detection work in the HMM and IV regime dashboards.

Empirically, Hyperliquid funding rates exhibit H < 0.5 — they are anti-persistent and mean-reverting. This is why the Hidden Markov Model's EXTREME regime produces a -0.815 reversion correlation. The fBm framework provides the theoretical justification: processes with H < 0.5 structurally tend to reverse, regardless of the specific mechanism.

In practice, estimating H from a rolling window of live market data provides a continuous regime signal:

- Rolling H drops below 0.5 → mean reversion regime → fade extremes
- Rolling H rises above 0.5 → trending regime → follow momentum

This is the natural extension of this research toward a live trading signal — currently in progress.

---

## Status

This notebook is part of an ongoing research project. I am currently in the process of writing this up as a paper, extending the analysis to live market data and testing the Hurst-based regime classifier as a trading signal on Hyperliquid funding rates and equity implied volatility.

---

## Requirements

```
numpy
matplotlib
scipy
jupyter
```

```bash
pip install numpy matplotlib scipy jupyter
jupyter notebook fbm.ipynb
```
