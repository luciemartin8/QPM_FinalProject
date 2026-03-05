# VMQM Strategy — QPM Final Project
### Group 44: Lucie Martin, Fuzhen Duan, Yixiao Yang, Ethan Watts

## Overview
This notebook implements the Volatility-Managed Quality-Momentum (VMQM) long-short equity strategy, combining three cross-sectionally standardized signals into a composite score with a volatility-management overlay following Moreira & Muir (2017).

## Strategy Description
The composite signal is defined as:

**Composite(i,t) = z(Mom) + z(Prof) − z(AG)**

where each component is winsorized to ±3 standard deviations before combining.

- **Momentum (12-1):** Cumulative log return from t-12 to t-2, skipping the most recent month to avoid short-term reversal
- **Profitability:** Gross profit scaled by total assets (Novy-Marx 2013) — long high-profitability firms, short low-profitability firms
- **Asset Growth:** Year-over-year change in total assets — long low-growth firms, short high-growth firms

Each month stocks are sorted into 10 decile portfolios. The strategy goes long P10 (highest composite score) and short P1 (lowest), value-weighted within each decile using lagged market cap.

## Volatility-Management Overlay
Position size is scaled each month by:

**w(t) = min( σ* / σ̂(t-1), 2.0 )**

where σ* = 10% annualized target volatility and σ̂(t-1) is trailing 6-month realized volatility of the long-short return.

## Key Results
| Strategy | Ann. Return | Sharpe | Max Drawdown | Skewness |
|---|---|---|---|---|
| VMQM Unscaled | 4.69% | 0.27 | -42.07% | -0.64 |
| VMQM Vol-Managed | 4.72% | 0.36 | -32.05% | +0.26 |

FF6 annualized alpha: 3.1% (t = 1.34, unscaled) — positive but statistically insignificant.

## Notebook Structure
- **Step 1** — Load data and construct signals (momentum, profitability, asset growth, composite)
- **Step 2** — Portfolio construction via `qpm.create_portfolios`
- **Step 3** — Portfolio analytics — correlation heatmap, decile returns, factor regressions
- **Step 4** — Volatility-management overlay — scaling weight, performance table, cumulative returns
- **Step 5** — Signal decomposition — individual signal performance in isolation
- **Step 6** — Robustness checks — sub-period analysis, micro-cap filter, vol target sensitivity, sort frequency

## Data Requirements
Place the following files in `_DATA_DIR` before running:
- `MasterData.parquet` — CRSP/Compustat stock-level panel data
- `FFData.parquet` — Fama-French factor returns (auto-saved by `qpm.load_data`)

## Settings
All strategy parameters are defined at the top of the notebook in the settings cell:
```python
_SORT_FREQUENCY   = 'Monthly'
_REMOVE_MICRO_CAPS = True
_SAMPLE_START     = '2001-01-01'
_SAMPLE_END       = '2025-08-31'
_NUM_PORT         = 10
_VOL_WINDOW       = 6
_VOL_TARGET       = 0.10 / np.sqrt(12)
_MAX_LEVERAGE     = 2.0
```

## References
- Jegadeesh & Titman (1993) — Momentum
- Novy-Marx (2013) — Profitability
- Cooper, Gulen & Schill (2008) — Asset Growth
- Moreira & Muir (2017) — Volatility-Managed Portfolios
- Fama & French (2015) — Five-Factor Model