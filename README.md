# Trading the gap between Bitcoin and Ether

BTC and ETH often move together. When they drift apart, does the gap close fast enough to trade? I tested that idea on one-second Binance prices. The strategy lost money even before fees.

The clearest picture is the last chart in [trading.ipynb](trading.ipynb). Read it from top to bottom. The first panel shows how far ETH is from the price implied by BTC, the second marks entries and exits, and the third tracks the position. The bottom panel shows what those trades earned after costs.

## How the trade works

I fit a rolling regression of log ETH prices on log BTC prices. If ETH looks expensive relative to that fit, the strategy shorts ETH and buys BTC as a hedge. It takes the other side when ETH looks cheap. The signal has to move farther from zero to open a trade than it does to close one, which cuts down on switching around the threshold.

The backtest delays execution by one bar, scales exposure with residual volatility and charges for turnover on both legs. A stop and a time limit can close the trade early.

The notebook ranks settings by average Sharpe across three consecutive blocks of the same day. It then plots the best settings on that day again. Even the highest average Sharpe was negative. The chart shows how the rule behaved on the sample used to select it.

## Recreate the example

1. Download the April 16, 2025 one-second spot candles for [BTCUSDT](https://data.binance.vision/?prefix=data/spot/daily/klines/BTCUSDT/1s/) and [ETHUSDT](https://data.binance.vision/?prefix=data/spot/daily/klines/ETHUSDT/1s/). Extract both CSVs into one directory. [downloadFile.ipynb](downloadFile.ipynb) shows the URL pattern for BTC on other dates.
2. Install Jupyter, pandas, NumPy, Matplotlib and scikit-learn. Change the directory in `load_symbol_data` to match your files.
3. Run the first code cell in [trading.ipynb](trading.ipynb). The second version expects `df_BTC` and `df_ETH` to exist in the kernel already.

[modelling.ipynb](modelling.ipynb) contains the earlier five-minute return plots and a single regression for comparison. I worked on the project from September 2024 through April 2025.
