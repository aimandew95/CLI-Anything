# Out-of-sample test, 2019–2026: which strategies still work on years they never saw

## Method

- **Data:** daily bars from Alpha Vantage. BTC and gold run from 2014 and ETH from 2015-08. The years before each test year are used only for warm-up and training.
- **Walk-forward:** for every test year from 2019 to 2026, each strategy's settings were picked from a small grid (4–21 combinations) by Sharpe on all earlier years only. The strategy then traded the unseen year with those settings. The eight test years are chained together.
- **Paper defaults:** the paper's own settings over the same years. It was published in August 2018, so 2019–2026 is unseen for its rules as well.
- **Costs:** 15 bps per unit of turnover for crypto and 5 bps for gold. Long only. Each signal is filled at the next close.
- **Keep rule, set before seeing results:** out-of-sample Sharpe above 0.5, CAGR above 0, and positive in at least 4 of the 8 test years, in **both** the walk-forward and the paper-defaults run.
- **Stricter mark (★):** also matches or beats buy-and-hold's Sharpe in both runs. Strategies that pass only the basic rule mostly ride the asset's own uptrend; the ★ ones add something on top of it.

## BTC

Buy and hold, 2019–2026: CAGR 36%, Sharpe 0.82, max drawdown -77%, 5 of 8 years positive.

| Verdict | Strategy | § | Walk-forward CAGR / Sharpe / Max DD / +yrs | Paper defaults CAGR / Sharpe / Max DD / +yrs |
|---|---|---|---|---|
| ★ Keep | Donchian channel breakout | 3.15 | 48% / 1.11 / -49% / 6/8 | 52% / 1.17 / -47% / 6/8 |
| ★ Keep | Single moving average | 3.11 | 39% / 0.99 / -69% / 7/8 | 58% / 1.29 / -59% / 7/8 |
| Keep | Multi-asset trend following | 4.6 | 36% / 0.91 / -62% / 6/8 | 30% / 0.80 / -60% / 6/8 |
| Keep | Momentum with MA filter | 4.1.1 | 26% / 0.77 / -53% / 4/8 | 37% / 0.96 / -60% / 4/8 |
| Keep | Volatility targeting | 6.5 | 12% / 0.83 / -26% / 5/8 | 11% / 0.77 / -26% / 5/8 |
| Keep | Trend following, volatility-scaled | 10.4 | 9% / 0.73 / -24% / 5/8 | 12% / 0.98 / -18% / 5/8 |
| Keep | Dual-momentum rotation | 4.1.2 | 25% / 0.69 / -73% / 6/8 | 24% / 0.67 / -74% / 5/8 |
| Keep | Three moving averages | 3.13 | 18% / 0.63 / -56% / 4/8 | 19% / 0.67 / -69% / 5/8 |
| Keep | Two moving averages with stop | 3.12 | 26% / 0.74 / -72% / 6/8 | 9% / 0.56 / -28% / 5/8 |
| Keep | 12-minus-1 month momentum | 3.1 | 15% / 0.53 / -64% / 4/8 | 25% / 0.69 / -66% / 4/8 |
| Drop | Pivot support and resistance | 3.14 | -4% / 0.18 / -75% / 4/8 | -4% / 0.18 / -75% / 4/8 |
| Drop | Mean reversion, z-score | 3.9 / 4.4 | -11% / -0.11 / -68% / 3/8 | -6% / 0.02 / -58% / 5/8 |
| Drop | Donchian channel fade | 3.15 | -14% / -0.17 / -73% / 4/8 | -8% / -0.03 / -64% / 4/8 |
| Drop | Pairs trading | 3.8 | -12% / -0.59 / -69% / 2/8 | -16% / -0.69 / -75% / 0/8 |
| Drop | Cross-sectional contrarian | 10.3 | -18% / -1.06 / -79% / 2/8 | -17% / -1.00 / -79% / 2/8 |

## ETH

Buy and hold, 2019–2026: CAGR 34%, Sharpe 0.77, max drawdown -79%, 4 of 8 years positive.

| Verdict | Strategy | § | Walk-forward CAGR / Sharpe / Max DD / +yrs | Paper defaults CAGR / Sharpe / Max DD / +yrs |
|---|---|---|---|---|
| ★ Keep | Single moving average | 3.11 | 50% / 1.01 / -50% / 5/8 | 58% / 1.10 / -54% / 7/8 |
| ★ Keep | Two moving averages with stop | 3.12 | 45% / 0.94 / -56% / 5/8 | 19% / 0.98 / -30% / 5/8 |
| ★ Keep | Donchian channel breakout | 3.15 | 38% / 0.86 / -64% / 5/8 | 46% / 0.95 / -61% / 6/8 |
| ★ Keep | Multi-asset trend following | 4.6 | 36% / 0.91 / -62% / 6/8 | 30% / 0.80 / -60% / 6/8 |
| ★ Keep | Three moving averages | 3.13 | 37% / 0.87 / -54% / 5/8 | 30% / 0.80 / -58% / 5/8 |
| Keep | Momentum with MA filter | 4.1.1 | 26% / 0.71 / -71% / 4/8 | 35% / 0.81 / -73% / 5/8 |
| Keep | Volatility targeting | 6.5 | 7% / 0.69 / -19% / 6/8 | 10% / 0.74 / -24% / 5/8 |
| Keep | Dual-momentum rotation | 4.1.2 | 25% / 0.69 / -73% / 6/8 | 24% / 0.67 / -74% / 5/8 |
| Keep | Trend following, volatility-scaled | 10.4 | 7% / 0.58 / -18% / 4/8 | 13% / 1.03 / -14% / 6/8 |
| Drop | 12-minus-1 month momentum | 3.1 | 10% / 0.47 / -79% / 4/8 | 22% / 0.63 / -79% / 5/8 |
| Drop | Pivot support and resistance | 3.14 | -1% / 0.32 / -85% / 4/8 | -1% / 0.32 / -85% / 4/8 |
| Drop | Donchian channel fade | 3.15 | -7% / 0.09 / -87% / 5/8 | -16% / -0.10 / -82% / 4/8 |
| Drop | Mean reversion, z-score | 3.9 / 4.4 | -15% / -0.12 / -89% / 4/8 | -3% / 0.15 / -74% / 4/8 |
| Drop | Pairs trading | 3.8 | -10% / -0.49 / -61% / 1/8 | -16% / -0.91 / -76% / 2/8 |
| Drop | Cross-sectional contrarian | 10.3 | -18% / -1.06 / -79% / 2/8 | -17% / -1.00 / -79% / 2/8 |

## GOLD

Buy and hold, 2019–2026: CAGR 15%, Sharpe 0.85, max drawdown -36%, 5 of 8 years positive.

| Verdict | Strategy | § | Walk-forward CAGR / Sharpe / Max DD / +yrs | Paper defaults CAGR / Sharpe / Max DD / +yrs |
|---|---|---|---|---|
| ★ Keep | Volatility targeting | 6.5 | 21% / 1.06 / -33% / 5/8 | 16% / 1.11 / -22% / 5/8 |
| ★ Keep | Trend following, volatility-scaled | 10.4 | 17% / 1.21 / -26% / 7/8 | 14% / 1.00 / -26% / 7/8 |
| Keep | Multi-asset trend following | 4.6 | 38% / 0.93 / -61% / 6/8 | 31% / 0.82 / -59% / 6/8 |
| Keep | Momentum with MA filter | 4.1.1 | 11% / 0.77 / -22% / 6/8 | 12% / 0.81 / -25% / 5/8 |
| Keep | Dual-momentum rotation | 4.1.2 | 26% / 0.71 / -72% / 6/8 | 25% / 0.68 / -74% / 5/8 |
| Keep | 12-minus-1 month momentum | 3.1 | 13% / 0.86 / -27% / 5/8 | 10% / 0.66 / -36% / 5/8 |
| Keep | Single moving average | 3.11 | 9% / 0.64 / -32% / 5/8 | 9% / 0.67 / -24% / 7/8 |
| Keep | Two moving averages with stop | 3.12 | 7% / 0.62 / -21% / 5/8 | 10% / 0.96 / -17% / 7/8 |
| Keep | Three moving averages | 3.13 | 6% / 0.53 / -21% / 5/8 | 8% / 0.68 / -21% / 6/8 |
| Drop | Donchian channel fade | 3.15 | 5% / 0.54 / -16% / 5/8 | 4% / 0.48 / -15% / 6/8 |
| Drop | Donchian channel breakout | 3.15 | 5% / 0.45 / -22% / 5/8 | 8% / 0.60 / -24% / 5/8 |
| Drop | Mean reversion, z-score | 3.9 / 4.4 | 3% / 0.40 / -15% / 7/8 | 3% / 0.41 / -10% / 5/8 |
| Drop | Pivot support and resistance | 3.14 | 0% / 0.00 / 0% / 0/8 | 0% / 0.00 / 0% / 0/8 |
| Drop | Pairs trading | 3.8 | -4% / -0.25 / -39% / 3/8 | -5% / -0.41 / -45% / 3/8 |
| Drop | Cross-sectional contrarian | 10.3 | -14% / -0.84 / -71% / 1/8 | -9% / -0.50 / -65% / 2/8 |

The basket strategies (dual momentum, multi-asset trend, contrarian) trade BTC, ETH and gold together, so their rows are the same portfolio in every table. Pairs trading pairs BTC with ETH; gold is paired with BTC. Pivot S/R can't run on gold because the series has closing prices only.

## Summary

| Strategy | § | BTC | ETH | Gold | Overall |
|---|---|---|---|---|---|
| Single moving average | 3.11 | ★ Keep | ★ Keep | Keep | Survivor |
| Two moving averages with stop | 3.12 | Keep | ★ Keep | Keep | Survivor |
| Three moving averages | 3.13 | Keep | ★ Keep | Keep | Survivor |
| Pivot support and resistance | 3.14 | Drop | Drop | Drop | Rejected |
| Donchian channel breakout | 3.15 | ★ Keep | ★ Keep | Drop | Survivor |
| Donchian channel fade | 3.15 | Drop | Drop | Drop | Rejected |
| Trend following, volatility-scaled | 10.4 | Keep | Keep | ★ Keep | Survivor |
| 12-minus-1 month momentum | 3.1 | Keep | Drop | Keep | Survivor |
| Mean reversion, z-score | 3.9 / 4.4 | Drop | Drop | Drop | Rejected |
| Momentum with MA filter | 4.1.1 | Keep | Keep | Keep | Survivor |
| Volatility targeting | 6.5 | Keep | Keep | ★ Keep | Survivor |
| Dual-momentum rotation | 4.1.2 | Keep | Keep | Keep | Survivor |
| Multi-asset trend following | 4.6 | Keep | ★ Keep | Keep | Survivor |
| Cross-sectional contrarian | 10.3 | Drop | Drop | Drop | Rejected |
| Pairs trading | 3.8 | Drop | Drop | Drop | Rejected |

## Caveats

- **This exercise is itself a selection.** Choosing survivors by their 2019–2026 results means those years now inform the choice. The next real test is live trading, or data after 2026-12.
- Three assets is a small sample. Stocks and indices weren't tested: the free Alpha Vantage key has no daily index data. Use the hub's *Load real prices* button (Tauric, 10 years) for SPY, QQQ and individual stocks.
- Walk-forward switches settings on 1 January each year without charging the cost of the switch, which slightly flatters it.
- Gold uses daily spot closes, weekends included, with no highs or lows.
- This is research, not investment advice.
