# Binance Pair-Trading Side Project

September 2024 – April 2025. Data is 1-second BTC and ETH klines from [data.binance.vision](https://data.binance.vision/?prefix=data/spot/daily/klines/ETHUSDT/1s/).

The strategy does not generate positive returns, even pre-fees, so the value of the project is the pipeline: data download and processing, the statistical analysis, and the backtest mechanics.

## What was built

- A pair-trading strategy on Binance crypto data: rolling OLS hedge ratios (time-varying β), cointegration residuals, and z-score entry/exit logic with hysteresis, stop-loss, and max-hold.
- A Python downloader and the processing and analysis behind it: beta and spread between pairs, one-bar execution delay, per-leg transaction/spread costs, turnover accounting, volatility targeting on residual risk, and visualizations of residuals, thresholds, and cumulative PnL.
- scikit-learn linear predictive models for trading signals, with a walk-forward grid search over beta window, entry/exit bands, and volatility targets; Sharpe, hit rate, and turnover reported.
