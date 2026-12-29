# Tapan Trade Skills

Agent skills for analyzing Indian equities on the NSE and BSE.

| Skill | Use it for |
| --- | --- |
| [Institutional Key Levels](skills/institutional-key-levels/SKILL.md) | Map prior-session high, low, close, VWAP and volume profile for the next session. |
| [Pullback Swing Strategy](skills/pullback-swing-strategy/SKILL.md) | Check 52-week high pullbacks and calculate ATR stops, targets, EMA exits and position size. |

## Use in Codex

Clone this repository. Copy each desired folder from `skills/` into the `.agents/skills/` directory of your Codex project. Keep the folder's `SKILL.md` and `agents/` directory together.

Example prompts:

- `Use $institutional-key-levels to map the previous session's levels for RELIANCE on NSE.`
- `Use $pullback-swing-strategy to check the setup for INFY on NSE and calculate the position size for ₹50,000 capital at 1% risk.`

Supply the exchange and symbol. For a current assessment, the agent needs recent market data. For position sizing, supply capital and the risk percentage. The skills can guide PMS integration when requested.
