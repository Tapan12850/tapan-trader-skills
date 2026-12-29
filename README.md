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

## Install from PowerShell using GitHub SSH

Use Git and Windows OpenSSH. If GitHub SSH is already set up, start with the connection test. Otherwise, [set up an SSH key and add its public key to GitHub](https://docs.github.com/en/authentication/connecting-to-github-with-ssh).

```powershell
ssh -T git@github.com
```

On first connection, compare the host fingerprint with [GitHub’s published fingerprints](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/githubs-ssh-key-fingerprints) before accepting it. A greeting with your GitHub username confirms authentication. If port 22 is blocked, [test SSH over port 443](https://docs.github.com/en/authentication/troubleshooting-ssh/using-ssh-over-the-https-port).

Open PowerShell in your PMS project. Clone the source to a new path outside the project and copy both skills into the project:

```powershell
$source = Join-Path $env:TEMP 'tapan-trade-skills'
git clone git@github.com:Tapan12850/tapan-trade-skills.git $source
if ($LASTEXITCODE -ne 0) { throw 'Git clone failed. Use a new source path for the first install.' }
New-Item -ItemType Directory -Force .agents/skills | Out-Null
Copy-Item -Recurse -Path (Join-Path $source 'skills/*') -Destination .agents/skills
```

For updates, run `git -C $source pull --ff-only` and copy the skill folders again. Use `/skills` in Codex to check that both skills appear.
