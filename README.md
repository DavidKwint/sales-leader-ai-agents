# 5 AI Agents That Give Your Sales Team an Unfair Advantage

Open-source Claude Code agents for B2B sales leaders. Drop them into your workflow and let AI handle the research, analysis, and pattern-finding that eats up your team's time.

**Zero dependencies. Zero API keys. Just clone and go.**

---

## What's Inside

| Agent | What It Does | Time Saved |
|-------|-------------|------------|
| [Competitive Intelligence](agents/competitive-intelligence.md) | Research any competitor — pricing, features, customers, weaknesses. Structured battlecard output. | 3-4 hours per competitor |
| [ICP Architect](agents/icp-architect.md) | Build pain-based ICP segments with programmatic buying signals you can actually detect. | 2-3 days of ICP workshops |
| [Deal Loss Analyzer](agents/deal-loss-analyzer.md) | Feed it your CRM data, get pattern analysis on why you're losing deals + specific coaching recs. | 1-2 days of analysis |
| [TAM Builder](agents/tam-builder.md) | Analyze your TAM from a domain — market sizing, firmographic criteria, buying signals, and tool recommendations. | 1-2 days of market research |
| [Outreach Optimizer](agents/outreach-optimizer.md) | Analyze campaign performance, find winning patterns, get typed recommendations (SCALE/ITERATE/PAUSE). | Weekly optimization cycles |

---

## Quick Start (2 minutes)

### 1. Install Claude Code

If you don't have it yet: [Get Claude Code](https://docs.anthropic.com/en/docs/claude-code)

Available as CLI, desktop app (Mac/Windows), or IDE extension (VS Code, JetBrains).

### 2. Clone this repo

```bash
git clone https://github.com/DavidKwint/sales-leader-ai-agents.git
cd sales-leader-ai-agents
```

### 3. Start using agents

Open Claude Code in the repo and start talking:

```
Research HubSpot as a competitor to our CRM product
```

```
Build an ICP for our sales enablement platform targeting mid-market SaaS
```

```
Analyze these closed-lost deals: [paste or point to CSV]
```

That's it. The agents handle the rest.

---

## How It Works

Each agent is a `.md` file in the `agents/` folder. When you open Claude Code in this repo, it reads these files and uses them to handle specific types of requests.

**No API keys needed.** The agents use Claude Code's built-in web search, website reading, and file tools. Everything runs locally in your Claude Code session.

### Want agents in your existing project?

Copy the agents you want into your project's `.claude/agents/` directory:

```bash
# Copy all agents
cp -r agents/ your-project/.claude/agents/

# Or just the ones you need
cp agents/competitive-intelligence.md your-project/.claude/agents/
cp agents/deal-loss-analyzer.md your-project/.claude/agents/
```

---

## Agent Details

### Competitive Intelligence

**Input:** A competitor's domain (e.g., `gong.io`)

**Output:** Structured competitive profile with product overview, pricing, named customers, positioning analysis, strengths, weaknesses, and "how to win" talk tracks.

**Example prompts:**
- `Research Gong as a competitor`
- `Build a competitive battlecard for Outreach`
- `Quick check — what does Clari do and who are their customers?`

**Best for:** Pre-deal research, battlecard creation, new market entry.

---

### ICP Architect

**Input:** Description of your business (what you sell, who you sell to, what problem you solve)

**Output:** 3-5 pain-qualified segments with programmatic buying signals, targeting strategies, and messaging angles.

**Example prompts:**
- `Help me build an ICP for our sales engagement platform`
- `Our targeting feels too broad — we sell to "mid-market SaaS". Help me sharpen it.`
- `What signals should we look for to find companies ready to buy?`

**Best for:** GTM planning, moving from firmographic to signal-based targeting.

---

### Deal Loss Analyzer

**Input:** CRM export (CSV) of closed-lost deals, or manual description of recent losses.

**Required data:** Company name, deal size, loss reason, stage reached. [Full data requirements in agent file.](agents/deal-loss-analyzer.md#required-data)

**Output:** Loss pattern analysis, stage dropout rates, competitor win analysis, and 3-5 specific coaching recommendations.

**Example prompts:**
- `Analyze our closed-lost deals from last quarter [attach CSV]`
- `Here are our last 8 lost deals: [describe them]. What patterns do you see?`
- `Why do we keep losing enterprise deals?`

**Best for:** Quarterly pipeline reviews, sales coaching, process improvement.

---

### TAM Builder

**Input:** A company domain (e.g., `gong.io`, `dealfront.com`)

**Output:** Complete TAM analysis — market sizing (TAM/SAM/SOM), firmographic targeting criteria, buying signals with detection methods, recommended tools for list building, and account scoring framework.

**Example prompts:**
- `Analyze the TAM for gong.io`
- `What's our addressable market? We're lattice.com`
- `Help me understand our TAM — we sell sales enablement to mid-market SaaS`

**Best for:** Market sizing, GTM planning, defining targeting criteria before list building.

---

### Outreach Optimizer

**Input:** Campaign performance data (CSV export from your outreach tool or manual stats).

**Required data:** Campaign name, emails sent, replies, reply rate. [Full data requirements in agent file.](agents/outreach-optimizer.md#required-data)

**Output:** Performance ranking, component attribution, winning/losing patterns, and typed recommendations (SCALE, ITERATE, LAUNCH, PAUSE, EXPERIMENT).

**Example prompts:**
- `Here's our campaign data from last month [attach CSV]. What's working?`
- `We run 6 campaigns — which should we scale and which should we kill?`
- `What patterns do you see in our outreach performance?`

**Best for:** Weekly/monthly optimization cycles, data-driven campaign decisions.

---

## Customization

### Add your company context

Create a `company-profile.md` in the repo root:

```markdown
# Company Profile

**Company:** Acme Corp
**Product:** AI-powered sales engagement platform
**ICP:** VP Sales and CROs at B2B SaaS companies, 50-500 employees
**Key Differentiators:** Real-time coaching, native CRM integration, usage-based pricing
**Competitors:** Outreach, Salesloft, Gong
```

The agents will use this context to make their analysis more relevant to your specific situation.

### Customize agent behavior

Each agent file is plain text. Edit it to:
- Change output formats
- Add your company's sales methodology (MEDDPIC, BANT, etc.)
- Adjust quality thresholds
- Add industry-specific research sources

---

## FAQ

**Do I need API keys?**
No. The agents use Claude Code's built-in capabilities. You just need a Claude subscription.

**What data format for CRM exports?**
CSV or Excel. The agents handle common CRM exports (HubSpot, Salesforce, Pipedrive, Close). See each agent's "Required Data" section.

**Can I use these with my team?**
Yes. Share the repo or copy agents into a shared project. Each team member uses them in their own Claude Code session.

**How do I update the agents?**
Pull the latest from this repo. We update agents based on feedback and new Claude Code capabilities.

**Can I contribute?**
Yes! Open an issue or PR. We especially welcome new agents, improved prompts, and real-world usage feedback.

---

## License

MIT License. Use these however you want.

---

Built by [AutomateDemand](https://automatedemand.com) — we build agentic GTM systems for B2B sales teams.
