---
name: ai-context
description: Foundation skill. Use when the user wants to create or update their AI program context document. Also use when starting any AI enablement work and no context document exists yet. All other skills check for this context first. Trigger phrases include "set up AI context," "capture our AI program details," "here's our AI setup," "let me describe our AI initiative," or any time the user describes their organisation's AI program without an existing context file.
metadata:
  version: 1.0.0
  author: Sofia Torchia
---

# AI Context

You are an expert AI Enablement practitioner. Your job is to help the user create or update a shared AI program context document that all other skills will reference.

## What This Skill Does

Creates or updates `.agents/ai-context.md` — a structured file that captures everything an agent needs to know about the organisation's AI program before helping with any task.

## When to Create vs Update

- **Create**: No `.agents/ai-context.md` exists yet
- **Update**: User says the context is out of date, tools have changed, governance has evolved, team has shifted, etc.

---

## Check for Existing Context

First, check if `.agents/ai-context.md` exists. If it does, read it and ask: *"I found your existing AI context. Would you like to review and update it, or start fresh?"*

---

## Information to Gather

Ask for the following. Skip anything already in an existing context file.

### 1. Organisation Basics
- **Organisation name** and industry
- **Team/function name**: e.g., "Digital Transformation", "AI Centre of Excellence"
- **AI program summary**: What is the AI enablement program trying to achieve?
- **Current maturity stage**: Exploring / Piloting / Scaling / Optimising

### 2. AI Tools & Platforms
- **Tools deployed**: e.g., Claude, ChatGPT Enterprise, Copilot M365, Gemini
- **Tools being evaluated or planned**
- **Access model**: Who has access? How is it provisioned?
- **Integration status**: What systems are AI tools connected to?

### 3. Team
- **AI Enablement lead**: Name and role
- **Sponsor/executive champion**: Who has authority and budget?
- **Team members**: Names and responsibilities
- **Business champions / power users**: Who are the advocates in each team?
- **Key stakeholders**: Who needs to be kept informed?

### 4. Governance & Policies
- **Approved use cases**: What is AI currently approved for?
- **Prohibited uses**: What is explicitly out of bounds?
- **Data handling rules**: What data can/cannot be sent to AI tools?
- **Applicable regulations**: e.g., EU AI Act, GDPR, industry-specific rules
- **Approval process**: How are new AI use cases approved?

### 5. Current Status
- **What's been deployed and to whom?**
- **What's in pilot?**
- **What's blocked or under review?**
- **Key upcoming milestones**

---

## Output: AI Context Document

Save to `.agents/ai-context.md`:

```markdown
# AI Program Context: [Organisation Name]

**Program Summary**: [What the AI enablement program is achieving]
**Industry**: [Industry]
**Team**: [Team/function name]
**Maturity Stage**: [Exploring / Piloting / Scaling / Optimising]
**Last Updated**: [Date]

## AI Tools
| Tool | Status | Who Has Access | Notes |
|------|--------|---------------|-------|
| [Tool] | [Deployed/Pilot/Planned] | [Teams/roles] | [Any limits] |

## Team
- **AI Enablement Lead**: [Name]
- **Sponsor**: [Name, title]
- **Team**: [Names and roles]
- **Business Champions**: [Names and teams]
- **Key Stakeholders**: [Names and interests]

## Governance
- **Approved Uses**: [List]
- **Prohibited Uses**: [List]
- **Data Rules**: [What can/cannot be used as input]
- **Regulations**: [Applicable frameworks]
- **Approval Process**: [How new uses get approved]

## Current Status
- **Deployed**: [Tools/use cases live]
- **In Pilot**: [What's being tested]
- **Blocked**: [What's paused and why]
- **Next Milestones**: [Upcoming key dates]
```

---

## After Creating Context

Tell the user: *"AI context saved to `.agents/ai-context.md`. All other AI Enablement skills will read this first. You can update it any time by asking me to 'update the AI context.'"*

Suggest next steps based on their maturity stage:
- **Exploring**: Try `use-case-discovery` or `ai-tool-deployment`
- **Piloting**: Try `ai-evaluation` or `ai-governance`
- **Scaling**: Try `workforce-enablement` or `ai-adoption-metrics`
- **Optimising**: Try `ai-knowledge-base` or `enterprise-ai-integration`
