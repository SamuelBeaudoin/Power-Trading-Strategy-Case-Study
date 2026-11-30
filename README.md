# Weather-Based Virtual Power Trading Strategy

**[Read the full strategy report (PDF)](strategy.pdf)**

This independent research project uses wind and temperature forecasts to trade spreads between day-ahead and real-time locational marginal prices (LMPs). It was inspired by [Yes Energy’s analysis of transmission congestion on the Charlie Creek–Watford line](https://blog.yesenergy.com/yeblog/crypto-mining-power-consumption-atlas-power).

A regression tree selects the trade direction. Similar historical weather conditions set the base position size, and the strategy adds exposure when the skew of historical spreads in extreme weather supports the trade.

## Backtest results

Over an 18-month walk-forward backtest from April 2023 through September 2024, the strategy generated **$426,943 in gross simulated P&L**, **70% above** the benchmark with the same average MW exposure. Maximum drawdown was **$53,933** for the strategy and **$34,114** for the benchmark.

The report covers the data, strategy design, benchmark comparisons, and backtest limitations.
