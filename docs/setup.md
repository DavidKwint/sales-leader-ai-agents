# Setup Guide

## Prerequisites

1. **Claude Code** — Install from [docs.anthropic.com](https://docs.anthropic.com/en/docs/claude-code)
   - Available as: CLI (`npm install -g @anthropic-ai/claude-code`), Desktop App (Mac/Windows), VS Code extension, or JetBrains plugin
2. **Claude Subscription** — Pro ($20/mo), Team, or Enterprise plan
3. **Git** — To clone this repo

That's it. No API keys, no Python, no databases.

## Installation

### Option A: Use this repo directly

```bash
git clone https://github.com/DavidKwint/sales-leader-ai-agents.git
cd sales-leader-ai-agents
```

Open Claude Code in this directory. The agents are automatically available.

### Option B: Add agents to your existing project

```bash
# Create the agents directory if it doesn't exist
mkdir -p .claude/agents

# Copy the agents you want
cp path/to/sales-leader-ai-agents/agents/competitive-intelligence.md .claude/agents/
cp path/to/sales-leader-ai-agents/agents/icp-architect.md .claude/agents/
cp path/to/sales-leader-ai-agents/agents/deal-loss-analyzer.md .claude/agents/
cp path/to/sales-leader-ai-agents/agents/tam-builder.md .claude/agents/
cp path/to/sales-leader-ai-agents/agents/outreach-optimizer.md .claude/agents/
```

When you open Claude Code in your project, it auto-discovers agents in `.claude/agents/`.

## Using the Agents

### Competitive Intelligence

```
Research [competitor] as a competitor
```

**What to prepare:** Just the competitor's name or domain. Optionally, describe your own product so the agent can highlight relevant differences.

**Output:** Structured competitive profile saved to `competitive-intel/{domain}/profile.md`

---

### ICP Architect

```
Help me build an ICP for [your product description]
```

**What to prepare:** A description of what you sell, who your best customers are, and what problem you solve. The more context, the sharper the segments.

**Tip:** Create a `company-profile.md` file in your repo with your company overview. The agent will use it automatically.

**Output:** 3-5 pain-qualified segments saved to `icp-segments/`

---

### Deal Loss Analyzer

```
Analyze these lost deals: [paste data or point to CSV]
```

**What to prepare:** Your closed-lost deal data. Options:

1. **CRM Export (best):** Export closed-lost deals from HubSpot, Salesforce, Pipedrive, or any CRM as CSV. Include at minimum: company name, deal size, loss reason, stage reached.

2. **Spreadsheet:** A simple Excel or CSV with your deal data.

3. **Manual description:** Describe your last 5-10 lost deals in plain text.

**Minimum data per deal:**
- Company name
- Deal value
- Why you lost (even if just "went dark" or "competitor")
- How far the deal got (discovery, demo, proposal, etc.)

**Better data (strongly recommended):**
- Sales rep who owned the deal
- Competitor who won (if applicable)
- Sales cycle length
- Deal source (inbound vs. outbound)
- Notes about what happened

**Output:** Analysis report saved to `analysis/deal-loss-report-{date}.md`

---

### TAM Builder

```
Find [number] [industry] companies in [geography] with [criteria]
```

**What to prepare:** Your targeting criteria:
- Industry or vertical
- Geography
- Company size (employees or revenue)
- Any specific signals (tech stack, funding stage, hiring patterns)

**Output:** Tiered account list saved to `tam/{segment}/accounts.md` + CSV

---

### Outreach Optimizer

```
Analyze our campaign performance: [paste data or point to CSV]
```

**What to prepare:** Campaign performance data. Options:

1. **Outreach tool export (best):** Export from Instantly, Smartlead, Lemlist, Apollo, Outreach, Salesloft, or HubSpot Sequences. Include: campaign name, emails sent, replies, positive/negative sentiment.

2. **Spreadsheet:** CSV with campaign stats.

3. **Manual description:** Describe each campaign's send volume and reply rates.

**Minimum data per campaign:**
- Campaign name
- Emails sent
- Total replies
- Reply rate

**Better data (strongly recommended):**
- Positive vs. negative reply breakdown
- Reply text snippets (for objection analysis)
- Component tags: what signal, offer, ICP, and CTA each campaign used
- Open rate and bounce rate
- Time period

**Output:** Optimization report saved to `analysis/outreach-report-{date}.md`

---

## Customization

### Add your company context

Create a `company-profile.md` in the repo root:

```markdown
# Company Profile

**Company:** [Your Company]
**Product:** [What you sell — 1-2 sentences]
**ICP:** [Who you sell to — titles, company types]
**Differentiators:** [What makes you different from alternatives]
**Competitors:** [Main competitors]
**Pricing:** [Rough pricing model — per seat, usage-based, etc.]
**Sales Process:** [Your typical sales stages]
**Team Size:** [How many reps/AEs]
```

The agents will use this to tailor their analysis and recommendations.

### Modify agent behavior

Each agent file is plain markdown. Common customizations:

- **Change output format:** Edit the "Output Format" section to match your reporting style
- **Add your sales methodology:** Add MEDDPIC, BANT, SPIN, or Challenger framework references to the Deal Loss Analyzer
- **Customize research sources:** Add industry-specific sources to the Competitive Intelligence agent
- **Adjust thresholds:** Change the SCALE/PAUSE thresholds in the Outreach Optimizer to match your volume

### Add more agents

Create a new `.md` file in `agents/` (or `.claude/agents/` in your project) following this template:

```markdown
---
name: your-agent-name
description: |
  What this agent does in 2-3 sentences.

  Use this agent when:
  - Scenario 1
  - Scenario 2
---

# Agent Name

Your agent instructions here...
```

## Troubleshooting

**"Agent not found" or agent doesn't trigger:**
- Make sure agents are in `agents/` (this repo) or `.claude/agents/` (your project)
- Restart Claude Code after adding new agent files

**Web search not working:**
- Claude Code needs internet access for the Competitive Intelligence and TAM Builder agents
- Check your network connection and any proxy/firewall settings

**CSV not reading correctly:**
- Ensure your CSV is UTF-8 encoded
- If exported from Excel, save as "CSV UTF-8" format
- Large files (>10K rows): the agent will sample — mention if you need full analysis

**Agent output is too generic:**
- Add more context: describe your specific situation, not just the task
- Create a `company-profile.md` so agents understand your business
- Be specific in your prompt: "Research Gong's pricing for mid-market" > "Research Gong"
