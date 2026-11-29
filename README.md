# Equity Research: Microsoft vs SPY

A reproducible educational benchmark for next-session MSFT returns using adjusted closing prices and SPY as a broad-market ETF proxy. The historical Bitcoin technical-analysis and ARIMA project is preserved in [legacy documentation](LEGACY_BTC_README.md).

## Quick start

Python 3.11+:

```bash
pip install -r requirements-equity.txt
python -m unittest test_equity_research
python equity_research.py --start 2015-01-01 --end 2026-01-01
```

For offline execution, supply `--csv prices.csv` with Date, MSFT and SPY columns containing aligned adjusted closes. See [methodology](EQUITY_RESEARCH.md).

## Method

The expanding historical mean uses only returns preceding each target session. A zero-return forecast is the baseline. Forecasts are evaluated by MAE on identical dates. The illustrative long/cash signal applies turnover costs before period returns. SPY is a benchmark proxy, not the exact index.

## Limitations

This is a research baseline, not a production trading system. Close-to-close signals do not establish executable fills; cash yield, terminal liquidation, taxes and market impact are omitted. A fixed final holdout, live data validation and fundamental analysis remain future work. No profitability or predictive superiority is claimed. The legacy BTC documentation is retained for historical reference, not as evidence of current model performance.

## Reproducibility

The unit suite uses synthetic prices, including future perturbation, invalid input, fee arithmetic and offline CLI checks. See the repository Actions tab for actual CI outcomes.
