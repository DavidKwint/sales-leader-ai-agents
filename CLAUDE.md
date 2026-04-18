# Sales Leader AI Agents

This repo contains 5 AI agents for B2B sales teams, designed to run in [Claude Code](https://docs.anthropic.com/en/docs/claude-code).

## Agents

| Agent | File | What It Does |
|-------|------|-------------|
| Competitive Intelligence | `agents/competitive-intelligence.md` | Research any competitor — positioning, pricing, features, customers, weaknesses |
| ICP Architect | `agents/icp-architect.md` | Build pain-based ICP segments with programmatic buying signals |
| Deal Loss Analyzer | `agents/deal-loss-analyzer.md` | Find patterns in why you're losing deals + coaching recommendations |
| TAM Builder | `agents/tam-builder.md` | Analyze your TAM from a domain — market sizing, targeting criteria, buying signals, tool recs |
| Outreach Optimizer | `agents/outreach-optimizer.md` | Analyze campaign data, find winners/losers, generate optimization recommendations |

## How to Use

### Option 1: Copy to your project (recommended)

Copy the `agents/` folder into your project's `.claude/agents/` directory. Claude Code will auto-discover them:

```bash
cp -r agents/ your-project/.claude/agents/
```

Then in Claude Code, the agents will appear automatically when relevant.

### Option 2: Run directly

From this repo, ask Claude Code to use a specific agent:

```
Research Gong as a competitor
```

Claude Code will pick up the competitive-intelligence agent automatically.

## Customization

These agents work out of the box. To make them even better for your team:

1. **Add your company context** — Create a `company-profile.md` in this repo describing what you sell, who you sell to, and what makes you different. The ICP Architect and Competitive Intelligence agents will use it.

2. **Add your CRM data** — Export closed-lost deals (CSV) for the Deal Loss Analyzer. Export campaign stats for the Outreach Optimizer.

3. **Customize output paths** — By default, agents save outputs to folders in the current directory. Edit the agent files to change output locations.

## Requirements

- [Claude Code](https://docs.anthropic.com/en/docs/claude-code) (CLI, desktop app, or IDE extension)
- A Claude subscription (Pro, Team, or Enterprise)
- No other dependencies — agents use Claude Code's built-in web search and file tools
