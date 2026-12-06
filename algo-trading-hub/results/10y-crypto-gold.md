# 10-year backtests: BTC, ETH and gold

All 15 strategies from *151 Trading Strategies* were run with the Algo Trading Hub engine (`../index.html`), using each strategy's default settings.

- **Period:** 2016-12-05 to 2026-12-05, daily bars.
- **Data:** Alpha Vantage. BTC and ETH have full open/high/low/close bars (`DIGITAL_CURRENCY_DAILY`, USD). Gold is the XAUUSD daily spot price only (`GOLD_SILVER_HISTORY`), with weekends included.
- **Fills:** each signal is taken at the close and filled at the next close. There's no intraday or tick data.
- **Costs:** charged on every unit of turnover, 15 bps for crypto (0.10% taker fee plus about 0.05% slippage) and 5 bps for gold. Funding, borrow fees and taxes aren't included.
- **Basket strategies** (dual momentum, multi-asset trend, contrarian) trade BTC, ETH and gold together. Pairs trading uses BTC/ETH; gold is paired with BTC.

Sharpe is annualised from daily returns with no risk-free rate. *Trades* counts entries, or rebalances for basket strategies. *In mkt* is the share of days with a position.

## BTC, long only

Buy and hold: total 5,685%, CAGR 50%, Sharpe 0.94, max drawdown -83%. Cost 15 bps.

| Rank | Strategy | § | Traded | Total | CAGR | Sharpe | Max DD | Trades | In mkt |
|---|---|---|---|---|---|---|---|---|---|
| 1 | Single moving average | 3.11 | BTC | 17,202% | 67% | 1.32 | -64% | 95 | 54% |
| 2 | Donchian channel breakout | 3.15 | BTC | 7,125% | 53% | 1.12 | -69% | 38 | 57% |
| 3 | Trend following, volatility-scaled | 10.4 | BTC | 222% | 12% | 1.01 | -24% | 85 | 56% |
| 4 | Three moving averages | 3.13 | BTC | 2,445% | 38% | 1.01 | -69% | 151 | 38% |
| 5 | Momentum with MA filter | 4.1.1 | BTC | 2,539% | 39% | 0.91 | -70% | 34 | 49% |
| 6 | Dual-momentum rotation | 4.1.2 | BTC/ETH/GOLD | 3,570% | 43% | 0.87 | -91% | 50 | 84% |
| 7 | Volatility targeting | 6.5 | BTC | 220% | 12% | 0.84 | -26% | 1 | 99% |
| 8 | Multi-asset trend following | 4.6 | BTC/ETH/GOLD | 1,554% | 32% | 0.80 | -65% | 117 | 76% |
| 9 | Two moving averages with stop | 3.12 | BTC | 126% | 9% | 0.53 | -34% | 64 | 11% |
| 10 | 12-minus-1 month momentum | 3.1 | BTC | 292% | 15% | 0.53 | -91% | 4 | 57% |
| 11 | Pivot support and resistance | 3.14 | BTC | -36% | -4% | 0.19 | -78% | 540 | 60% |
| 12 | Donchian channel fade | 3.15 | BTC | -59% | -8% | 0.01 | -84% | 67 | 29% |
| 13 | Mean reversion, z-score | 3.9 / 4.4 | BTC | -67% | -10% | -0.06 | -80% | 55 | 23% |
| 14 | Pairs trading | 3.8 | BTC/ETH | -89% | -20% | -0.69 | -89% | 79 | 40% |
| 15 | Cross-sectional contrarian | 10.3 | BTC/ETH/GOLD | -89% | -20% | -1.19 | -89% | 718 | 98% |

## BTC, long and short

Buy and hold: total 5,685%, CAGR 50%, Sharpe 0.94, max drawdown -83%. Cost 15 bps.

| Rank | Strategy | § | Traded | Total | CAGR | Sharpe | Max DD | Trades | In mkt |
|---|---|---|---|---|---|---|---|---|---|
| 1 | Single moving average | 3.11 | BTC | 6,247% | 51% | 0.95 | -68% | 190 | 99% |
| 2 | Dual-momentum rotation | 4.1.2 | BTC/ETH/GOLD | 3,570% | 43% | 0.87 | -91% | 50 | 84% |
| 3 | Volatility targeting | 6.5 | BTC | 220% | 12% | 0.84 | -26% | 1 | 99% |
| 4 | Multi-asset trend following | 4.6 | BTC/ETH/GOLD | 1,554% | 32% | 0.80 | -65% | 117 | 76% |
| 5 | Trend following, volatility-scaled | 10.4 | BTC | 195% | 11% | 0.74 | -32% | 170 | 98% |
| 6 | Donchian channel breakout | 3.15 | BTC | 1,123% | 28% | 0.71 | -78% | 76 | 99% |
| 7 | Momentum with MA filter | 4.1.1 | BTC | 883% | 26% | 0.67 | -85% | 81 | 87% |
| 8 | Three moving averages | 3.13 | BTC | 772% | 24% | 0.66 | -88% | 282 | 68% |
| 9 | Two moving averages with stop | 3.12 | BTC | 214% | 12% | 0.55 | -33% | 123 | 21% |
| 10 | 12-minus-1 month momentum | 3.1 | BTC | 27% | 2% | 0.35 | -97% | 8 | 90% |
| 11 | Pivot support and resistance | 3.14 | BTC | -100% | -41% | -0.65 | -100% | 616 | 74% |
| 12 | Pairs trading | 3.8 | BTC/ETH | -89% | -20% | -0.69 | -89% | 79 | 40% |
| 13 | Mean reversion, z-score | 3.9 / 4.4 | BTC | -100% | -45% | -0.80 | -100% | 126 | 55% |
| 14 | Donchian channel fade | 3.15 | BTC | -100% | -50% | -0.88 | -100% | 148 | 68% |
| 15 | Cross-sectional contrarian | 10.3 | BTC/ETH/GOLD | -89% | -20% | -1.19 | -89% | 718 | 98% |

## ETH, long only

Buy and hold: total 19,983%, CAGR 70%, Sharpe 1.04, max drawdown -94%. Cost 15 bps.

| Rank | Strategy | § | Traded | Total | CAGR | Sharpe | Max DD | Trades | In mkt |
|---|---|---|---|---|---|---|---|---|---|
| 1 | Single moving average | 3.11 | ETH | 176,384% | 111% | 1.45 | -62% | 89 | 52% |
| 2 | Three moving averages | 3.13 | ETH | 41,774% | 83% | 1.32 | -58% | 145 | 36% |
| 3 | Trend following, volatility-scaled | 10.4 | ETH | 369% | 17% | 1.29 | -14% | 67 | 56% |
| 4 | Donchian channel breakout | 3.15 | ETH | 55,142% | 88% | 1.26 | -69% | 36 | 54% |
| 5 | Two moving averages with stop | 3.12 | ETH | 562% | 21% | 1.02 | -30% | 46 | 7% |
| 6 | Volatility targeting | 6.5 | ETH | 234% | 13% | 0.89 | -31% | 1 | 99% |
| 7 | Dual-momentum rotation | 4.1.2 | BTC/ETH/GOLD | 3,570% | 43% | 0.87 | -91% | 50 | 84% |
| 8 | Multi-asset trend following | 4.6 | BTC/ETH/GOLD | 1,554% | 32% | 0.80 | -65% | 117 | 76% |
| 9 | Momentum with MA filter | 4.1.1 | ETH | 1,734% | 34% | 0.78 | -78% | 36 | 47% |
| 10 | Pivot support and resistance | 3.14 | ETH | 240% | 13% | 0.53 | -85% | 519 | 61% |
| 11 | 12-minus-1 month momentum | 3.1 | ETH | 227% | 13% | 0.51 | -91% | 8 | 54% |
| 12 | Mean reversion, z-score | 3.9 / 4.4 | ETH | -69% | -11% | -0.01 | -83% | 57 | 27% |
| 13 | Donchian channel fade | 3.15 | ETH | -90% | -20% | -0.16 | -94% | 65 | 33% |
| 14 | Cross-sectional contrarian | 10.3 | BTC/ETH/GOLD | -89% | -20% | -1.19 | -89% | 718 | 98% |
| 15 | Pairs trading | 3.8 | ETH/BTC | -98% | -31% | -1.43 | -98% | 78 | 44% |

## ETH, long and short

Buy and hold: total 19,983%, CAGR 70%, Sharpe 1.04, max drawdown -94%. Cost 15 bps.

| Rank | Strategy | § | Traded | Total | CAGR | Sharpe | Max DD | Trades | In mkt |
|---|---|---|---|---|---|---|---|---|---|
| 1 | Trend following, volatility-scaled | 10.4 | ETH | 466% | 19% | 1.15 | -25% | 134 | 98% |
| 2 | Single moving average | 3.11 | ETH | 56,170% | 88% | 1.15 | -79% | 178 | 99% |
| 3 | Three moving averages | 3.13 | ETH | 26,162% | 75% | 1.10 | -84% | 280 | 68% |
| 4 | Donchian channel breakout | 3.15 | ETH | 6,165% | 51% | 0.91 | -89% | 72 | 99% |
| 5 | Volatility targeting | 6.5 | ETH | 234% | 13% | 0.89 | -31% | 1 | 99% |
| 6 | Dual-momentum rotation | 4.1.2 | BTC/ETH/GOLD | 3,570% | 43% | 0.87 | -91% | 50 | 84% |
| 7 | Multi-asset trend following | 4.6 | BTC/ETH/GOLD | 1,554% | 32% | 0.80 | -65% | 117 | 76% |
| 8 | Two moving averages with stop | 3.12 | ETH | 270% | 14% | 0.59 | -57% | 92 | 13% |
| 9 | Momentum with MA filter | 4.1.1 | ETH | 289% | 15% | 0.58 | -89% | 66 | 86% |
| 10 | 12-minus-1 month momentum | 3.1 | ETH | -58% | -8% | 0.30 | -95% | 16 | 90% |
| 11 | Pivot support and resistance | 3.14 | ETH | -100% | -47% | -0.45 | -100% | 607 | 75% |
| 12 | Mean reversion, z-score | 3.9 / 4.4 | ETH | -100% | -68% | -1.14 | -100% | 119 | 60% |
| 13 | Donchian channel fade | 3.15 | ETH | -100% | -72% | -1.18 | -100% | 136 | 70% |
| 14 | Cross-sectional contrarian | 10.3 | BTC/ETH/GOLD | -89% | -20% | -1.19 | -89% | 718 | 98% |
| 15 | Pairs trading | 3.8 | ETH/BTC | -98% | -31% | -1.43 | -98% | 78 | 44% |

## GOLD, long only

Buy and hold: total 224%, CAGR 12%, Sharpe 0.78, max drawdown -36%. Cost 5 bps.

| Rank | Strategy | § | Traded | Total | CAGR | Sharpe | Max DD | Trades | In mkt |
|---|---|---|---|---|---|---|---|---|---|
| 1 | Volatility targeting | 6.5 | GOLD | 269% | 14% | 1.02 | -22% | 1 | 99% |
| 2 | Trend following, volatility-scaled | 10.4 | GOLD | 196% | 11% | 0.89 | -26% | 88 | 60% |
| 3 | Dual-momentum rotation | 4.1.2 | BTC/ETH/GOLD | 3,888% | 45% | 0.88 | -91% | 50 | 84% |
| 4 | Two moving averages with stop | 3.12 | GOLD | 134% | 9% | 0.87 | -17% | 66 | 50% |
| 5 | Multi-asset trend following | 4.6 | BTC/ETH/GOLD | 1,666% | 33% | 0.82 | -64% | 117 | 76% |
| 6 | Momentum with MA filter | 4.1.1 | GOLD | 133% | 9% | 0.68 | -25% | 63 | 63% |
| 7 | Three moving averages | 3.13 | GOLD | 89% | 7% | 0.64 | -21% | 145 | 39% |
| 8 | Donchian channel breakout | 3.15 | GOLD | 85% | 6% | 0.55 | -24% | 53 | 56% |
| 9 | Single moving average | 3.11 | GOLD | 82% | 6% | 0.52 | -24% | 111 | 56% |
| 10 | 12-minus-1 month momentum | 3.1 | GOLD | 96% | 7% | 0.51 | -36% | 7 | 71% |
| 11 | Donchian channel fade | 3.15 | GOLD | 42% | 4% | 0.43 | -15% | 84 | 31% |
| 12 | Mean reversion, z-score | 3.9 / 4.4 | GOLD | 26% | 2% | 0.35 | -10% | 50 | 18% |
| 13 | Pairs trading | 3.8 | GOLD/BTC | -38% | -5% | -0.39 | -47% | 73 | 38% |
| 14 | Cross-sectional contrarian | 10.3 | BTC/ETH/GOLD | -75% | -13% | -0.71 | -75% | 718 | 98% |

Pivot support/resistance isn't shown for gold because the gold series has no highs or lows, so the rule never triggers.

## GOLD, long and short

Buy and hold: total 224%, CAGR 12%, Sharpe 0.78, max drawdown -36%. Cost 5 bps.

| Rank | Strategy | § | Traded | Total | CAGR | Sharpe | Max DD | Trades | In mkt |
|---|---|---|---|---|---|---|---|---|---|
| 1 | Volatility targeting | 6.5 | GOLD | 269% | 14% | 1.02 | -22% | 1 | 99% |
| 2 | Dual-momentum rotation | 4.1.2 | BTC/ETH/GOLD | 3,888% | 45% | 0.88 | -91% | 50 | 84% |
| 3 | Multi-asset trend following | 4.6 | BTC/ETH/GOLD | 1,666% | 33% | 0.82 | -64% | 117 | 76% |
| 4 | Momentum with MA filter | 4.1.1 | GOLD | 116% | 8% | 0.56 | -36% | 101 | 87% |
| 5 | Two moving averages with stop | 3.12 | GOLD | 90% | 7% | 0.54 | -21% | 132 | 87% |
| 6 | Trend following, volatility-scaled | 10.4 | GOLD | 88% | 7% | 0.47 | -41% | 176 | 98% |
| 7 | 12-minus-1 month momentum | 3.1 | GOLD | 25% | 2% | 0.22 | -47% | 13 | 90% |
| 8 | Three moving averages | 3.13 | GOLD | 12% | 1% | 0.15 | -38% | 272 | 66% |
| 9 | Single moving average | 3.11 | GOLD | -5% | -1% | 0.05 | -42% | 222 | 99% |
| 10 | Donchian channel breakout | 3.15 | GOLD | -6% | -1% | 0.05 | -36% | 106 | 99% |
| 11 | Mean reversion, z-score | 3.9 / 4.4 | GOLD | -34% | -4% | -0.26 | -45% | 119 | 52% |
| 12 | Donchian channel fade | 3.15 | GOLD | -39% | -5% | -0.27 | -47% | 171 | 74% |
| 13 | Pairs trading | 3.8 | GOLD/BTC | -38% | -5% | -0.39 | -47% | 73 | 38% |
| 14 | Cross-sectional contrarian | 10.3 | BTC/ETH/GOLD | -75% | -13% | -0.71 | -75% | 718 | 98% |

Pivot support/resistance isn't shown for gold because the gold series has no highs or lows, so the rule never triggers.

## Caveats

- These results come from **one 10-year path with default parameters**. The crypto figures cover a period when BTC rose about 57× and ETH about 200×, so trend rules look good largely because the assets trended. Nothing here was tuned, and nothing here is evidence the edge will continue.
- Single runs at default settings say nothing about robustness. Before trading any strategy, test neighbouring parameter values and a walk-forward split.
- Long and short results assume you can short spot at the same cost. In practice that means perpetual futures, which charge funding the engine doesn't model.
- Indices and stocks are not included. Alpha Vantage's free key has no daily index data and only 100 days of stock history. Load 10 years of SPY, QQQ, NVDA and other names with the hub's *Load real prices* button (Tauric), or run the scripts in `../pine/`.
- This is research, not investment advice.
