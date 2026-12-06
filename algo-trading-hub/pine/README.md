# 151 Trading Strategies: TradingView scripts

**Out-of-sample filter:** only the 10 strategies that still worked on 2019–2026 data they were never tuned on are kept in this folder. The five that failed on BTC, ETH and gold are in `rejected/`. See `../results/out-of-sample-2019-2026.md`.

These are 15 Pine Script v5 strategies from Kakushadze & Serur, *151 Trading Strategies* (SSRN 3247865, 2018). They follow the same rules as `../index.html`, and each script names its section of the paper.

Every script shares these settings:
- **10-year window.** The *Start* input defaults to 2016-12-01.
- **No look-ahead.** Orders are decided at the daily close and fill at the next bar's open.
- **Bar Magnifier on** (`use_bar_magnifier=true`). On Premium and higher plans, fills are checked against lower-timeframe bars inside each day. TradingView has no true tick-by-tick backtest; Bar Magnifier is the closest it offers.
- **Costs.** The defaults are 0.05% commission per side plus 2 ticks of slippage. Change them to your broker's figures in the table below.

## Running a 10-year backtest

1. Open a **daily** chart of the symbol, such as `AMEX:SPY`, `COMEX:GC1!`, `OANDA:XAUUSD`, `BITSTAMP:BTCUSD` or `NASDAQ:NVDA`.
2. Open the Pine Editor, paste a `.pine` file, choose **Save**, then **Add to chart**.
3. Under **Settings → Properties**, set Commission and Slippage from the table below.
4. Under **Settings → Inputs**, keep Start at 2016-12-01, or set it to 10 years before today.
5. In the **Strategy Tester**, read **Overview** and **Performance Summary**. You need at least 2,520 daily bars. Every plan loads that much daily history, but coins younger than 10 years (SOL, for example) don't have it.

### Basket strategies (12–15)

A TradingView strategy can trade only the symbol on its chart. So:
- **12, 13, 14.** Add the script to the chart of every basket member, listing the other members under *Inputs*. Each copy trades its own symbol at its portfolio weight. Add up the copies' net profit to get the portfolio result.
- **15 (pairs).** Run one copy on leg A's chart with role *Leg A* and one on leg B's chart with role *Leg B*. Point each copy at the other leg.

## Real costs (verify with your broker)

These are typical retail figures at the time of writing; enter your own.

| Market | Example symbol | Commission (Properties) | Slippage |
|---|---|---|---|
| US stocks / ETFs (e.g. IBKR fixed) | `AMEX:SPY`, `NASDAQ:AAPL` | Cash per contract: 0.005 per share (min $1/order) | 1–2 ticks ($0.01) |
| Index futures | `CME_MINI:ES1!` / `MES1!` | Cash per contract: ≈ 2.25 (ES) / 0.62 (MES) per side | 1 tick |
| Gold futures | `COMEX:GC1!` / `MGC1!` | Cash per contract: ≈ 2.50 (GC) / 0.75 (MGC) per side | 1 tick |
| Spot gold / CFD | `OANDA:XAUUSD` | 0 (cost is the spread) | ≈ spread ÷ 2 in ticks (e.g. 20–35 ticks of 0.01) |
| Crypto spot (taker) | `BINANCE:BTCUSDT` | Percent: 0.10 (Binance) · 0.40–0.60 (Coinbase low tier) | 1–3 ticks |
| Crypto perpetuals | `BINANCE:BTCUSDT.P` | Percent: 0.05 | 1–3 ticks; funding **not** modelled |

None of the scripts model borrow fees on shorts, financing on leveraged positions (scripts 7 and 11 can lever up to 2× and 1.5×), futures roll costs on continuous `1!` contracts, or taxes.

## Results log

Fill this in from the Strategy Tester. One row per strategy per symbol.

| # | Strategy | § | Symbol | Period | Net profit % | Max DD % | Profit factor | Trades | Win % | Commission | Slippage |
|---|---|---|---|---|---|---|---|---|---|---|---|
| 01 | Single MA | 3.11 | | | | | | | | | |
| 02 | Two MA + stop | 3.12 | | | | | | | | | |
| 03 | Three MA | 3.13 | | | | | | | | | |
| 04 | Pivot S/R | 3.14 | | | | | | | | | |
| 05 | Donchian breakout | 3.15 | | | | | | | | | |
| 06 | Donchian fade | 3.15 | | | | | | | | | |
| 07 | Vol-scaled trend | 10.4 | | | | | | | | | |
| 08 | 12-1 momentum | 3.1 | | | | | | | | | |
| 09 | Z-score mean reversion | 3.9/4.4 | | | | | | | | | |
| 10 | Momentum + MA filter | 4.1.1 | | | | | | | | | |
| 11 | Volatility targeting | 6.5 | | | | | | | | | |
| 12 | Dual-momentum rotation | 4.1.2 | | | | | | | | | |
| 13 | Multi-asset trend | 4.6 | | | | | | | | | |
| 14 | Cross-sectional contrarian | 10.3 | | | | | | | | | |
| 15 | Pairs trading | 3.8 | | | | | | | | | |

The scripts were syntax-checked with a Pine parser but not compiled inside TradingView. If the editor reports an error, the message names the line. This is research code, not investment advice.
