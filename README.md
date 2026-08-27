# Tactical Cash-Reserve Strategies: A Five-Parameter Grid-Search Teaching Notebook

Graduate course material. This notebook reproduces, in full, every piece of code and every
statistical decision behind the paper *Finding Optimal Parameters for Tactical Cash-Reserve
Strategies: A Grid-Search Comparison Between Taiwan and U.S. Equity Markets*. The material is split
into teaching units that follow the research workflow: each unit first states the principle and the
formulas, then gives code you can run.

**Sister repository**: this study extends
[tactical-cash-reserve-backtest](https://github.com/jerome-maker/tactical-cash-reserve-backtest)
(the formal submitted manuscript, which follows industry convention by fixing most parameters ex
ante and running a sensitivity analysis on the cash allocation ratio alone). This repository does
the opposite: it grid-searches all five parameters, then validates the robustness of the result with
a boundary sensitivity check, a parameter leverage diagnostic, and out-of-sample testing.

> This is the English edition of
> [tactical-cash-reserve-grid-search-tutorial](https://github.com/jerome-maker/tactical-cash-reserve-grid-search-tutorial).
> The code, data and numerical results are identical; only the narrative, comments and figure labels
> are translated.

## Structure

| Section | Content |
|---|---|
| 0 | Motivation and methodological positioning |
| 1 | Data layer: real historical price and interest-rate data, cleaning, alignment |
| 2 | Strategy engine: state-machine logic and performance formulas (including a real formula bug we shipped) |
| 3 | The grid-search framework |
| 4 | Sample splitting and the selection criterion |
| 5 | Running the grid search: main results |
| 6 | Boundary sensitivity check |
| 7 | Parameter leverage diagnostic (one-at-a-time sensitivity) |
| 8 | Cross-validation: what happens under a different selection window |
| 9 | Summary and teaching takeaways |

## Usage

```bash
pip install -r requirements.txt
jupyter notebook grid_search_tutorial.ipynb
```

Or simply read the committed version, which is already executed and contains every output (tables,
heatmaps, tornado chart) — no need to re-run anything. A full re-run, including two 7,500-combination
grid searches, takes roughly 10 minutes.

## Data

The `data/` directory contains:

- `0050_total_return_daily.csv` — daily total-return (dividend-adjusted) prices for 0050.TW
- `spy_total_return_daily.csv` — daily total-return (dividend-adjusted) prices for SPY
- `twd_savings_rate.csv` — Bank of Taiwan posted demand-savings deposit rate (monthly)
- `usd_savings_rate.csv` — U.S. FDIC/FRED national savings deposit rate (weekly before March 2021,
  monthly thereafter)

## License

Code and teaching material are released under the MIT License; see `LICENSE`.
