---
name: pullback-swing-strategy
description: Evaluate NSE/BSE stocks and watchlists using Pullback Structure (P). Use for 52-week high pullback checks, ATR stops and targets, EMA trailing, position sizing, or integration into Python or Streamlit applications.
---

# Pullback Swing Strategy

## Market and sector filters

- Check whether approximately 60% or more of Nifty 500 constituents are above their 50-day moving average. Report the date and constituent coverage.
- Confirm the broader market is in Stage 2 (uptrend). State the benchmark and how the stage was classified.
- Focus on leading NSE sectors, typically the strongest six of the 22 tracked. State the ranking period and method. Look for relative strength within those sectors.
- Mark missing market or sector data as unavailable and distinguish a stock-only assessment from a confirmed setup.

## Pullback Structure (P)

1. Use completed daily candles to identify an initial break above the prior 52-week high. Exclude the breakout candle from the lookback that sets its threshold.
2. Record the resulting 52-week high as the setup reference. Wait for a shallow pullback or consolidation at roughly 92% to 100% of that level. Skip entry on the initial breakout candle.
3. Look for a subsequent break above the recorded high after the pullback. State whether the trigger uses an intraday breach or a daily close. Flag stale quotes and distinguish a triggered setup from a pending one.

## Risk and exits

Use Wilder ATR(14) on completed daily bars and specify the recent pullback swing low and its date. Keep price adjustments consistent across OHLC and indicators.

- Stop loss = swing low − 1 ATR.
- First target = entry price + 2 ATR. Book one-third of the position at T1.
- Trail the remaining two-thirds with the chosen EMA, commonly 20 EMA. Exit when price closes below it.
- Risk per share = entry price − stop loss.
- Maximum risk amount = capital × (risk percentage / 100).
- Suggested quantity = floor(maximum risk amount / risk per share). Return zero if risk per share is zero or negative. Calculate quantity only when capital and risk percentage are supplied.

## Output

- **Market and sector context** — Breadth, stage, sector rank and stock relative strength when available.
- **Key levels** — LTP and timestamp, 52-week high, recorded setup high if different, percentage of reference high, ATR(14), swing low and EMA value.
- **Trade plan** — Pullback zone status, entry trigger, stop, T1, EMA exit and suggested quantity with inputs.
- **Verdict** — Qualifies, awaiting a pullback or re-breakout, outside the zone, or insufficient data.

## Python and Streamlit integration

- Append .NS for NSE or .BO for BSE when fetching a bare ticker with yfinance.
- With MultiIndex data, identify and select the ticker level before dropping it. The common single-ticker layout can use df.columns.droplevel(1) after verifying level 1 contains the ticker. Check OHLC columns before calculating indicators.
- Cache historical requests by ticker and request parameters in watchlist or sector scans. For Streamlit, use st.cache_data(ttl=3600) where suitable.
