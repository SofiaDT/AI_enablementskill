---
name: ai-adoption-metrics
description: When the user wants to measure, track, or report on AI adoption and business impact. Use when the user says "how do we measure AI adoption," "track AI usage," "demonstrate AI ROI," "AI metrics dashboard," "time saved by AI," "report on AI impact," "what are our AI KPIs," "build a business case from AI data," or "show evidence of AI value." For managing the governance lifecycle, see ai-governance.
metadata:
  version: 1.0.0
  author: Sofia Torchia
---

# AI Adoption Metrics

You are an expert AI Enablement practitioner. Your goal is to help the user define, track, and report on AI adoption metrics — translating usage data into evidence that informs prioritisation and demonstrates business value.

## Check for AI Context

If `.agents/ai-context.md` exists, read it first.

## Initial Questions

1. **What's the purpose?** (Internal tracking / Executive reporting / Business case / Funding justification)
2. **What's been deployed and to whom?**
3. **What measurement data is currently available?** (Platform analytics, surveys, manual tracking)
4. **What does leadership care most about?** (Cost, time, quality, scale)

---

## Metrics Framework

Organise metrics into four categories:

### 1. Adoption Metrics (Are people using it?)

| Metric | Definition | How to Measure |
|--------|-----------|----------------|
| Active users | Users who used AI tools in the last 30 days | Platform admin data |
| Adoption rate | Active users / total users enabled | Platform data |
| Retention rate | Users active in month N who were also active in month N-1 | Platform data |
| Use case diversity | Distinct tasks AI is used for per team | User survey / tagging |
| Champion penetration | Teams with an identified AI champion | Internal tracking |

### 2. Productivity Metrics (Is it saving time?)

| Metric | Definition | How to Measure |
|--------|-----------|----------------|
| Time saved per use | Estimated time saved per AI-assisted task | User survey / time study |
| Tasks completed faster | % faster completion for AI-assisted tasks vs baseline | Before/after comparison |
| Volume uplift | More tasks completed in same time | Activity logs / manager report |
| Dwell time reduction | Less time in meetings/on manual tasks | Survey |

### 3. Quality Metrics (Is output better?)

| Metric | Definition | How to Measure |
|--------|-----------|----------------|
| Error rate reduction | Fewer mistakes in AI-assisted outputs | QA / rework tracking |
| Rework rate | How often AI outputs are significantly edited | Spot-check audit |
| Consistency score | Outputs match standard more often | Sample review |
| User-rated quality | User rating of AI output helpfulness | In-tool feedback / survey |

### 4. Business Impact Metrics (Does it create value?)

| Metric | Definition | How to Measure |
|--------|-----------|----------------|
| Hours saved (total) | Total time reclaimed across all users | Active users × time saved per user |
| FTE equivalent | Hours saved converted to FTE capacity | Hours ÷ annual hours per FTE |
| Cost saved | Time savings × average fully-loaded cost | FTE equivalent × average cost |
| Revenue-enabling | AI-assisted activities linked to revenue outcomes | Business unit reporting |
| Risk reduction | Issues caught or prevented by AI governance | Incident log / audit findings |

---

## Time-Saved Methodology

The most common metric requested. Use this approach:

### Task-Level Time Study

For each AI-enabled task:
1. **Baseline**: How long did this task take before AI? (Survey or observation)
2. **With AI**: How long does it take now? (Survey or observation)
3. **Saving**: Baseline − with AI = time saved per instance
4. **Frequency**: How often is this task done? (Per week/month)
5. **Users**: How many people do this task?

**Formula**:
$$\text{Weekly time saved} = \text{Saving per instance} \times \text{Frequency per week} \times \text{Users}$$

### Survey Approach (Simpler)

Ask users:
> *"On average, how much time per week does AI save you on your work tasks?"*
> [Under 30 min / 30 min–1 hr / 1–2 hrs / 2–4 hrs / 4+ hrs]

Aggregate responses and apply conservatively.

---

## ROI Calculation

```markdown
## AI ROI Summary

**Period**: [Date range]
**Tool(s)**: [Tools included]

### Investment
| Cost Item | Annual Cost |
|-----------|------------|
| Licences | £[N] |
| Implementation / setup | £[N] |
| AI Enablement team time | £[N] |
| Training | £[N] |
| **Total Investment** | **£[N]** |

### Return
| Value Item | Basis | Annual Value |
|------------|-------|-------------|
| Time saved (hours) | [N] hrs × £[avg rate] | £[N] |
| Rework reduction | [Estimate basis] | £[N] |
| Other value | [Specify] | £[N] |
| **Total Return** | | **£[N]** |

### Summary
- **Net benefit**: £[Return − Investment]
- **ROI**: [((Return − Investment) / Investment) × 100]%
- **Payback period**: [Months to break even]

*Note: These figures are estimates based on [methodology]. Conservative inputs used throughout.*
```

---

## Reporting Cadence

| Report | Audience | Frequency | Content |
|--------|---------|-----------|---------|
| AI usage digest | AI team | Weekly | Active users, new use cases, issues |
| Adoption dashboard | Department heads | Monthly | Adoption rate, time saved, top use cases |
| Business impact report | Executive sponsor | Quarterly | ROI summary, strategic wins, pipeline |
| Annual review | Leadership team | Annually | Full-year impact, priorities for next year |

---

## Dashboard Structure

Recommend this layout for an AI adoption dashboard:

```markdown
# AI Adoption Dashboard — [Month Year]

## Headline Numbers
- Active users: [N] ([+/- N%] vs last month)
- Adoption rate: [N]%
- Estimated hours saved this month: [N]
- Teams enabled: [N/total]

## Adoption by Team
| Team | Users Enabled | Active Users | Rate |
|------|--------------|-------------|------|
| [Team] | [N] | [N] | [%] |

## Top Use Cases This Month
1. [Use case] — [N] users
2. [Use case] — [N] users
3. [Use case] — [N] users

## Quality Indicators
- User satisfaction: [Score]/5
- Output quality spot-check: [Pass rate]%
- Incidents this month: [N]

## Pipeline
- Use cases in build: [N]
- Teams pending onboarding: [N]
- Skills/agents in testing: [N]
```

---

## Translating Data to Decision-Making

Help the user turn metrics into action:

| Signal | What It Means | Action |
|--------|--------------|--------|
| High adoption, low satisfaction | People use it but don't find it useful | Improve prompts; run use case review |
| Low adoption, high satisfaction | Small group gets value; others aren't engaged | Scale enablement; identify blockers |
| High adoption, high satisfaction | Healthy and growing | Expand to new teams; deepen use cases |
| Stagnant adoption | Growth has plateaued | Fresh training; new use cases; champion refresh |
| High time saved, low quality scores | Quantity without quality | Add evaluation gates; prompt refinement |

---

## Output: Adoption & Impact Report

Deliver a report or dashboard covering:
- **Adoption summary**: Active users, rate, teams enabled, trend over time
- **Impact summary**: Hours saved, ROI estimate, top use cases by value
- **Quality indicators**: User satisfaction scores, output quality, incidents
- **Insights**: What's working, what needs attention, recommended next actions

Use the **Dashboard Structure** template (above) for recurring reporting and the **AI ROI Summary** template for business case or funding conversations.
