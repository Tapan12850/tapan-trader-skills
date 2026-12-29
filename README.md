# Tapan Trader Skills

Agent skills for analyzing Indian equities on the NSE and BSE.

## Install

From your project directory, run this command to install both skills for Codex and Claude Code. Requires Node.js 22.20 or later.

```sh
npx skills add Tapan12850/tapan-trader-skills --agent codex claude-code --skill '*' --copy --yes
```

For GitHub SSH, substitute `git@github.com:Tapan12850/tapan-trader-skills.git` for `Tapan12850/tapan-trader-skills` after [setting up SSH access](https://docs.github.com/en/authentication/connecting-to-github-with-ssh).

To use the grouped pack in a Codex project, extract the full repository into `.agents/skills/tapan-trader-skills-main/`, keeping `.claude-plugin/` alongside the two skill folders.

## Skills

| Skill | Use it for |
| --- | --- |
| [Institutional Key Levels](institutional-key-levels/SKILL.md) | Map prior-session high, low, close, VWAP and volume profile for the next session. |
| [Pullback Swing Strategy](pullback-swing-strategy/SKILL.md) | Check 52-week high pullbacks and calculate ATR stops, targets, EMA exits and position size. |

In Codex, search for the skill by name in the `$` picker. In Claude Code, use `/institutional-key-levels` or `/pullback-swing-strategy` for standalone installs.

For a current assessment, supply the exchange and ticker and give the agent access to recent market data. For position sizing, supply capital and risk percentage.
