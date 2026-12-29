---
name: institutional-key-levels
description: Analyze NSE/BSE equities for the next session using previous-day high, low, close, VWAP and volume profile. Use when asked for institutional key levels, prior-session prices, settlement, or point of control.
---

# Institutional Key Levels

Analyze Indian equities using the prior-session levels, settlement or VWAP, and volume profile. This framework is inspired by Topstep coach Vince.

## Previous session data

Fetch the latest completed exchange session and show the date, exchange, source, and these levels in a table:

- Prior close (close immediately before the session being analyzed)
- Open, previous-day high (PDH), and previous-day low (PDL)
- Previous-day close (PDC) or official settlement where applicable
- Full-session VWAP or average traded price
- Total volume

Report the official close and full-session VWAP separately. Label any estimates and indicate unavailable data.

## Levels for the next session

1. **PDL (support or breakdown zone).** Sustained trade below PDL suggests continued selling pressure. A hold or reclaim can point to a mean-reversion setup.
2. **VWAP and settlement (fair-value zone).** Watch this area as an intraday pivot. It can act as resistance after a close below it or support after a close above it.
3. **PDH (resistance or breakout zone).** A sustained break above PDH suggests buyer strength and potential continuation or reversal.
4. **Volume profile (point of control).** Plot a Fixed Range Volume Profile on the prior session in TradingView or Dhan. Identify the price level with the highest traded volume. Above POC, use a bullish bias. Below POC, use a bearish bias. If volume-at-price data is unavailable, show how to plot it and mark the value as unavailable.

## Execution and catalysts

- Use lower-timeframe break of structure (BOS) and change of character (CHoCH) only when aligned with PDH, PDL, VWAP, settlement, or POC.
- Present behavior around each level as a scenario. Price and volume levels alone cannot identify who traded.
- Check upcoming earnings, F&O inclusion, and corporate actions for volatility catalysts. Close with a brief educational disclaimer.

## Example prompts

- Analyze [STOCK] using previous day's prices and institutional key levels for the next session.
- [STOCK]-ന്റെ ഇന്നലത്തെ വിലകൾ വെച്ച് നാളത്തേക്കുള്ള institutional key levels പറയാമോ?
- Run institutional-key-levels on [STOCK].
