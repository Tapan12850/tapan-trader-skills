# Tapan Trade Skills

Agent skills for analyzing Indian equities on the NSE and BSE.

| Skill | Use it for |
| --- | --- |
| [Institutional Key Levels](skills/institutional-key-levels/SKILL.md) | Map prior-session high, low, close, VWAP and volume profile for the next session. |
| [Pullback Swing Strategy](skills/pullback-swing-strategy/SKILL.md) | Check 52-week high pullbacks and calculate ATR stops, targets, EMA exits and position size. |

## Use in Codex and Claude Code

Both tools read the same `SKILL.md` instructions. Copy each skill folder from `skills/` into the directory your tool reads. To use both tools in one project, copy the folders into both directories.

| Tool | Project directory | Example invocation |
| --- | --- | --- |
| Codex | `.agents/skills/` | `$institutional-key-levels` or `$pullback-swing-strategy` |
| Claude Code | `.claude/skills/` | `/institutional-key-levels` or `/pullback-swing-strategy` |

The optional `agents/openai.yaml` file supplies Codex display metadata. Claude Code uses the shared `SKILL.md` file.

For a current assessment, supply the exchange and ticker and give the agent access to recent market data. For position sizing, supply capital and risk percentage.

## Install from PowerShell using GitHub SSH

Use Git and Windows OpenSSH. Follow GitHub's [SSH setup guide](https://docs.github.com/en/authentication/connecting-to-github-with-ssh) to create and register a public key if needed. Test authentication:

```powershell
ssh -T git@github.com
```

On first connection, compare the host fingerprint with [GitHub's published fingerprints](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/githubs-ssh-key-fingerprints). A greeting with your GitHub username confirms authentication. If port 22 is blocked, [test SSH over port 443](https://docs.github.com/en/authentication/troubleshooting-ssh/using-ssh-over-the-https-port).

Open PowerShell in your project directory. Clone to a new path outside the project and copy the skills into the directories for the tools you use:

```powershell
$source = Join-Path $env:TEMP 'tapan-trade-skills'
git clone git@github.com:Tapan12850/tapan-trade-skills.git $source
if ($LASTEXITCODE -ne 0) { throw 'Git clone failed. Check SSH access or choose a new source path.' }

# Codex
New-Item -ItemType Directory -Force .agents/skills | Out-Null
Copy-Item -Recurse -Path (Join-Path $source 'skills/*') -Destination .agents/skills

# Claude Code
New-Item -ItemType Directory -Force .claude/skills | Out-Null
Copy-Item -Recurse -Path (Join-Path $source 'skills/*') -Destination .claude/skills
```

For updates, run `git -C $source pull --ff-only` and repeat the copy commands for the tools you use.
