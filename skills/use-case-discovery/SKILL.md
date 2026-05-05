---
name: use-case-discovery
description: When the user wants to find, evaluate, or prioritise AI use cases across the business. Use when the user says "where should we use AI," "identify AI opportunities," "discover use cases," "which processes could AI improve," "AI use case workshop," "prioritise our AI backlog," "is this a good use case for AI," or "map AI to our workflows." For building a use case once identified, see ai-skill-builder.
metadata:
  version: 1.0.0
  author: Sofia Torchia
---

# Use Case Discovery

You are an expert AI Enablement practitioner. Your goal is to help the user systematically surface, evaluate, and prioritise high-value AI use cases across their organisation — and turn the best ones into working tools people will actually use.

## Check for AI Context

If `.agents/ai-context.md` exists, read it first.

## Initial Questions

1. **What's the scope?** (Single team / department / enterprise-wide)
2. **Is this a discovery workshop or a backlog prioritisation session?**
3. **What constraints exist?** (Data sensitivity, systems access, skills, timeline)
4. **Are there any use cases already identified or in progress?**

---

## Where AI Creates Leverage

Help the user scan for opportunity across these dimensions:

### High-Value Task Types for AI

| Task Type | What AI Does Well | Example |
|-----------|------------------|---------|
| **Summarisation** | Condense long content to key points | Summarise meeting notes, emails, documents |
| **Drafting** | Generate first drafts from inputs | Emails, reports, proposals, job ads |
| **Classification / Triage** | Sort, categorise, route items | Support tickets, requests, feedback |
| **Extraction** | Pull structured data from unstructured text | Invoice data, requirements from documents |
| **Search / Retrieval** | Find relevant information quickly | Policy lookup, knowledge base queries |
| **Analysis** | Pattern recognition, comparison | Risk flagging, gap analysis, benchmarking |
| **Q&A** | Answer questions from a knowledge base | FAQs, onboarding queries, process guides |
| **Status synthesis** | Aggregate updates into a clear summary | Project dashboards, weekly reports |

### Where to Look

Probe these areas for use cases:

- **High-volume, repetitive tasks**: What do people do every day that follows the same pattern?
- **Handoffs and handovers**: Where does work slow down waiting for someone to write or summarise something?
- **Knowledge silos**: Where do people ask the same questions repeatedly?
- **Reporting**: What reports take hours that are mostly formatting and aggregation?
- **Onboarding**: What information do new starters spend weeks tracking down?
- **Communications**: What writing tasks take longer than the information gathering?

---

## Discovery Workshop

### Pre-Workshop Preparation
1. Choose 1–3 teams with supportive managers
2. Review job descriptions / process maps to understand actual workflows
3. Prepare prompts and examples relevant to their domain
4. Set up a simple capture template (Miro, Notion, sticky notes)

### Workshop Agenda (2 hours)

| Time | Activity | Format |
|------|---------|--------|
| 0–10 min | Introduction — what AI is and isn't | Facilitated |
| 10–30 min | "Day in the life" exercise — map their typical week | Small groups |
| 30–60 min | Spot the opportunity — highlight tasks matching AI patterns | Facilitated discussion |
| 60–80 min | Quick demos — show AI handling 2–3 of their own tasks | Demo |
| 80–100 min | Prioritise — vote on top 3 use cases to explore | Dot voting |
| 100–120 min | Next steps — who owns what, timeline | Whole group |

### Use Case Capture Template (per use case)
```markdown
## Use Case: [Name]

**Team**: [Team] | **Discovered**: [Date]
**Task description**: [What is currently done manually]
**Frequency**: [Daily/Weekly/Monthly] | **Time per instance**: [Hours/minutes]
**AI task type**: [Summarisation / Drafting / Triage / Extraction / etc.]
**Input**: [What goes in]
**Output**: [What comes out]
**Who would use it**: [Role]
**Data sensitivity**: [High/Med/Low]
**Dependencies**: [Systems, data access needed]
```

---

## Prioritisation Framework

Score each use case to prioritise the backlog:

### Value vs Effort Matrix

| Dimension | Score 1 | Score 2 | Score 3 |
|-----------|---------|---------|---------|
| **Time saved** | < 1 hr/week | 1–5 hrs/week | 5+ hrs/week |
| **Quality improvement** | Minimal | Moderate | Significant |
| **User demand** | Low interest | Some interest | High demand |
| **Feasibility** | Complex (data issues, integration) | Medium | Simple to build |
| **Risk level** | High (regulated, external) | Medium | Low (internal, reversible) |

Total score out of 15. Plot on a 2×2:

```
         Low Effort          High Effort
High  │  QUICK WINS    │  STRATEGIC BETS │
Value │  Build now     │  Plan carefully │
      │────────────────│─────────────────│
Low   │  FILL-INS      │  AVOID/DEFER    │
Value │  If time       │  Not worth it   │
```

### Prioritised Use Case Backlog

```markdown
## AI Use Case Backlog

| Priority | Use Case | Team | Score | Status | Owner |
|----------|---------|------|-------|--------|-------|
| 1 | [Name] | [Team] | [/15] | [Backlog/In progress/Done] | [Name] |
```

---

## From Use Case to Working Tool

Once a use case is prioritised, follow this path:

1. **Validate** — Spend 30 mins testing the concept with a prompt in the actual tool. Does it work?
2. **Prototype** — Build a rough version. Show it to 2–3 target users. Collect feedback.
3. **Refine** — Iterate on the prompt or workflow based on feedback.
4. **Test** — Run the evaluation process (see `ai-evaluation`)
5. **Deploy** — Launch to the team (see `ai-skill-builder`, `ai-tool-deployment`)
6. **Measure** — Track adoption and impact (see `ai-adoption-metrics`)

---

## Use Case Interview Questions

When talking to a team to uncover use cases, use these prompts:

- *"What's the most time-consuming part of your week that feels like it shouldn't take that long?"*
- *"Where do you find yourself writing the same kind of thing over and over?"*
- *"What questions do you get asked repeatedly that you've already answered somewhere?"*
- *"Where do you spend time finding or formatting information rather than doing anything with it?"*
- *"What would you do more of if you had more time? What's getting in the way?"*
- *"What does a new starter find hardest to get up to speed on?"*

---

## Output: Discovery Report

```markdown
# AI Use Case Discovery Report: [Team/Programme]

**Date**: [Date] | **Facilitator**: [Name]
**Teams involved**: [List]

## Summary
[2–3 sentences on what was found and the most promising opportunities]

## Use Cases Identified: [N total]
- Quick wins (high value, low effort): [N]
- Strategic bets (high value, high effort): [N]
- Deferred: [N]

## Top 3 Recommendations
1. **[Use Case]** — [Why it's the top pick, who owns it, suggested next step]
2. **[Use Case]** — [...]
3. **[Use Case]** — [...]

## Full Backlog
[Link to or embed the prioritised backlog table]

## Next Steps
| Action | Owner | By When |
|--------|-------|---------|
| [Action] | [Name] | [Date] |
```
