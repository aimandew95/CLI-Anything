# Survivors on SPY, QQQ and NVDA: weekly out-of-sample test, 2019–2026

This is the same test as `out-of-sample-2019-2026.md`, applied to the 10 strategies that survived on BTC, ETH and gold.

- **Data:** Alpha Vantage `TIME_SERIES_WEEKLY_ADJUSTED`, with prices adjusted for splits and dividends. Training data starts in 2003. The free key gives only 100 days of daily stock history, so these are **weekly** bars. Every daily setting was converted to weeks (days ÷ 5); for example, the 50-day MA becomes a 10-week MA. Signals are taken at the weekly close and filled at the next weekly close.
- **Walk-forward:** for each test year from 2019 to 2026, settings were chosen by Sharpe on earlier years only, then applied to the unseen year. The **paper's default** settings were also run over the same years.
- **Costs:** 2 bps per unit of turnover for SPY and QQQ, 5 bps for NVDA. Long only.
- **Keep rule, unchanged:** Sharpe above 0.5, CAGR above 0, and at least 4 of 8 positive years, in both runs. **★** = also matched or beat buy-and-hold's Sharpe in both runs. Basket strategies are compared with an equal-weight buy-and-hold of SPY, QQQ and NVDA (CAGR 33%, Sharpe 1.19, max drawdown −44%), not with a single asset.

## SPY

Buy and hold, 2019–2026: CAGR 16%, Sharpe 0.91, max drawdown -32%, 7 of 8 years positive.

| Verdict | Strategy | § | Walk-forward CAGR / Sharpe / Max DD / +yrs | Paper defaults CAGR / Sharpe / Max DD / +yrs |
|---|---|---|---|---|
| Keep | Multi-asset trend following | 4.6 | 30% / 1.12 / -42% / 6/8 | 30% / 1.18 / -40% / 6/8 |
| Keep | Dual-momentum rotation | 4.1.2 | 26% / 0.99 / -41% / 6/8 | 47% / 1.22 / -46% / 6/8 |
| Keep | Volatility targeting | 6.5 | 13% / 0.85 / -20% / 7/8 | 14% / 0.92 / -18% / 6/8 |
| Keep | Momentum with MA filter | 4.1.1 | 10% / 0.87 / -16% / 7/8 | 9% / 0.78 / -16% / 6/8 |
| Keep | Single moving average | 3.11 | 9% / 0.72 / -25% / 6/8 | 9% / 0.79 / -23% / 7/8 |
| Keep | 12-minus-1 month momentum | 3.1 | 10% / 0.66 / -32% / 6/8 | 14% / 0.87 / -32% / 7/8 |
| Keep | Trend following, volatility-scaled | 10.4 | 8% / 0.60 / -23% / 6/8 | 9% / 0.81 / -19% / 7/8 |
| Drop | Donchian channel breakout | 3.15 | 5% / 0.48 / -22% / 5/8 | 8% / 0.68 / -22% / 7/8 |
| Drop | Two moving averages with stop | 3.12 | 10% / 0.77 / -25% / 5/8 | 4% / 0.48 / -15% / 4/8 |
| Drop | Three moving averages | 3.13 | 4% / 0.47 / -16% / 7/8 | 4% / 0.58 / -7% / 7/8 |

## QQQ

Buy and hold, 2019–2026: CAGR 21%, Sharpe 0.97, max drawdown -35%, 7 of 8 years positive.

| Verdict | Strategy | § | Walk-forward CAGR / Sharpe / Max DD / +yrs | Paper defaults CAGR / Sharpe / Max DD / +yrs |
|---|---|---|---|---|
| Keep | Multi-asset trend following | 4.6 | 30% / 1.12 / -42% / 6/8 | 30% / 1.18 / -40% / 6/8 |
| ★ Keep | Momentum with MA filter | 4.1.1 | 17% / 1.04 / -18% / 7/8 | 17% / 1.04 / -18% / 7/8 |
| Keep | Dual-momentum rotation | 4.1.2 | 26% / 0.99 / -41% / 6/8 | 47% / 1.22 / -46% / 6/8 |
| ★ Keep | Volatility targeting | 6.5 | 19% / 0.98 / -25% / 6/8 | 16% / 0.99 / -23% / 6/8 |
| Keep | Single moving average | 3.11 | 18% / 1.07 / -18% / 7/8 | 13% / 0.91 / -19% / 7/8 |
| Keep | Two moving averages with stop | 3.12 | 11% / 0.88 / -21% / 7/8 | 13% / 0.95 / -18% / 6/8 |
| Keep | 12-minus-1 month momentum | 3.1 | 15% / 0.82 / -27% / 7/8 | 19% / 0.96 / -28% / 7/8 |
| Keep | Trend following, volatility-scaled | 10.4 | 9% / 0.86 / -15% / 7/8 | 7% / 0.63 / -18% / 6/8 |
| Keep | Three moving averages | 3.13 | 6% / 0.55 / -20% / 5/8 | 8% / 0.79 / -13% / 6/8 |
| Keep | Donchian channel breakout | 3.15 | 8% / 0.52 / -28% / 6/8 | 12% / 0.83 / -20% / 7/8 |

## NVDA

Buy and hold, 2019–2026: CAGR 60%, Sharpe 1.24, max drawdown -66%, 6 of 8 years positive.

| Verdict | Strategy | § | Walk-forward CAGR / Sharpe / Max DD / +yrs | Paper defaults CAGR / Sharpe / Max DD / +yrs |
|---|---|---|---|---|
| Keep | Three moving averages | 3.13 | 35% / 1.23 / -38% / 6/8 | 48% / 1.62 / -21% / 7/8 |
| Keep | Momentum with MA filter | 4.1.1 | 43% / 1.17 / -42% / 6/8 | 49% / 1.27 / -39% / 6/8 |
| Keep | Single moving average | 3.11 | 56% / 1.38 / -39% / 6/8 | 39% / 1.13 / -32% / 6/8 |
| Keep | Multi-asset trend following | 4.6 | 30% / 1.12 / -42% / 6/8 | 30% / 1.18 / -40% / 6/8 |
| Keep | Donchian channel breakout | 3.15 | 38% / 1.10 / -47% / 6/8 | 38% / 1.10 / -47% / 6/8 |
| Keep | Two moving averages with stop | 3.12 | 54% / 1.35 / -44% / 6/8 | 25% / 1.05 / -27% / 4/8 |
| Keep | 12-minus-1 month momentum | 3.1 | 39% / 1.04 / -44% / 4/8 | 44% / 1.08 / -49% / 6/8 |
| Keep | Dual-momentum rotation | 4.1.2 | 29% / 1.03 / -41% / 6/8 | 46% / 1.22 / -46% / 6/8 |
| Keep | Trend following, volatility-scaled | 10.4 | 12% / 0.92 / -20% / 6/8 | 14% / 1.10 / -18% / 6/8 |
| Keep | Volatility targeting | 6.5 | 15% / 0.79 / -37% / 6/8 | 25% / 1.26 / -24% / 6/8 |

## All six assets

| Strategy | § | BTC | ETH | Gold | SPY | QQQ | NVDA | Passed |
|---|---|---|---|---|---|---|---|---|
| Single moving average | 3.11 | ★ | ★ | Keep | Keep | Keep | Keep | 6/6 |
| Two moving averages with stop | 3.12 | Keep | ★ | Keep | **Drop** | Keep | Keep | 5/6 |
| Three moving averages | 3.13 | Keep | ★ | Keep | **Drop** | Keep | Keep | 5/6 |
| Donchian channel breakout | 3.15 | ★ | ★ | **Drop** | **Drop** | Keep | Keep | 4/6 |
| Trend following, volatility-scaled | 10.4 | Keep | Keep | ★ | Keep | Keep | Keep | 6/6 |
| 12-minus-1 month momentum | 3.1 | Keep | **Drop** | Keep | Keep | Keep | Keep | 5/6 |
| Momentum with MA filter | 4.1.1 | Keep | Keep | Keep | Keep | ★ | Keep | 6/6 |
| Volatility targeting | 6.5 | Keep | Keep | ★ | Keep | ★ | Keep | 6/6 |
| Dual-momentum rotation | 4.1.2 | Keep | Keep | Keep | Keep | Keep | Keep | 6/6 |
| Multi-asset trend following | 4.6 | Keep | ★ | Keep | Keep | Keep | Keep | 6/6 |

## Caveats

- **Weekly bars aren't daily bars.** Converted settings react more slowly, and weekly fills hide intra-week moves. A daily run can give different verdicts. Use the hub's *Out-of-sample test* with 13 years of Tauric daily data to check.
- 2019–2026 was a strong period for US large caps, and NVDA rose about 60% a year. Most long-only rules clear the basic bar in a market like that; the ★ column is the stricter test.
- These years have now been used to choose survivors twice, so they're no longer fully unseen. Treat the survivors as candidates for live paper trading, not as proven.
- This is research, not investment advice.
