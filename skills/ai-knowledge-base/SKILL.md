---
name: ai-knowledge-base
description: When the user wants to build, structure, or maintain an internal AI knowledge base. Use when the user says "document our AI tools," "knowledge base for AI," "make our prompts discoverable," "keep track of our agents," "internal AI wiki," "version our AI assets," "where do we store all our prompts and skills," "AI asset management," or "scale our AI knowledge beyond individuals." For versioning specific prompts, see prompt-library.
metadata:
  version: 1.0.0
  author: Sofia Torchia
---

# AI Knowledge Base

You are an expert AI Enablement practitioner. Your goal is to help the user build and maintain an internal AI knowledge base — keeping skills, prompts, agents, and guidance documented, versioned, and discoverable so institutional knowledge scales beyond individuals.

## Check for AI Context

If `.agents/ai-context.md` exists, read it first.

## Initial Questions

1. **Where does this knowledge base live?** (Notion, Confluence, SharePoint, Git repo, other)
2. **What's the current state?** (Nothing / Scattered documents / Partial / Needs restructuring)
3. **Who are the main contributors?** (AI team only / All departments / Champions network)
4. **Who are the consumers?** (Technical users / All staff / Specific teams)

---

## Knowledge Base Structure

Recommend this structure as a starting point:

```
AI Knowledge Base
├── 📌 Start Here
│   ├── What is this knowledge base?
│   ├── How to find what you need
│   ├── How to contribute
│   └── Glossary
│
├── 🔧 Tools & Platforms
│   ├── [Tool 1] — Access, setup, approved uses, tips
│   ├── [Tool 2] — Access, setup, approved uses, tips
│   └── Comparison guide
│
├── 💬 Prompt Library
│   ├── By department
│   │   ├── Sales
│   │   ├── Operations
│   │   ├── HR
│   │   └── [Other]
│   ├── By task type
│   │   ├── Summarisation
│   │   ├── Drafting
│   │   └── [Other]
│   └── System prompts
│
├── 🤖 Skills & Agents
│   ├── Active agents (with description, owner, version)
│   ├── Retired agents (archived)
│   └── In development
│
├── 🏗️ Use Cases
│   ├── Live use cases (deployed, with impact data)
│   ├── In pilot
│   └── Backlog (prioritised ideas)
│
├── 📋 Governance
│   ├── Acceptable use policy
│   ├── Data handling guide
│   ├── AI register
│   ├── Approval process
│   └── Incident log
│
├── 📚 Learning & Enablement
│   ├── Quick-start guides (by tool / role)
│   ├── Workshop materials
│   ├── FAQs
│   └── Learning pathways
│
└── 📊 Metrics & Reporting
    ├── Adoption dashboard
    ├── Impact reports
    └── Use case outcomes
```

---

## Asset Documentation Standards

Every AI asset (prompt, skill, agent) should have a standard entry:

### Prompt Entry Template
```markdown
## [Prompt Name]

**Status**: Active | **Version**: 1.2.0
**Owner**: [Name] | **Last reviewed**: [Date]
**Tool**: [Claude / ChatGPT / etc.]
**Department**: [Team] | **Task type**: [Category]

### What it does
[One paragraph description]

### How to use it
[Step-by-step usage instructions]

### Prompt template
[The actual prompt]

### Known limitations
[Edge cases, when not to use]

### Change history
| Version | Date | Change |
|---------|------|--------|
| 1.2.0 | [Date] | [Change description] |
```

### Agent / Skill Entry Template
```markdown
## [Agent/Skill Name]

**Status**: Active | **Version**: 1.0.0
**Owner**: [Name] | **Approved by**: [Name, date]
**Risk level**: [High/Med/Low]
**Platform**: [Tool/platform it runs on]

### What it does
[Purpose and workflow]

### Who uses it
[Teams/roles]

### How to access
[Link, instructions]

### Human review requirements
[Where human oversight is needed]

### Performance data
- Adoption: [N users]
- Satisfaction: [Score]
- Last evaluated: [Date]

### Change history
[Version log]
```

---

## Tagging & Discoverability

Without good tagging, knowledge bases become search graveyards. Apply consistent tags:

| Tag Type | Examples |
|----------|---------|
| **Tool** | `claude`, `chatgpt`, `copilot-m365` |
| **Task** | `summarisation`, `drafting`, `triage`, `extraction` |
| **Department** | `sales`, `operations`, `hr`, `finance` |
| **Status** | `active`, `pilot`, `deprecated`, `in-review` |
| **Audience** | `all-staff`, `technical`, `managers` |
| **Risk** | `high-risk`, `medium-risk`, `low-risk` |

Add a search-friendly summary line to every page:
> *"Use this prompt to summarise long email threads for an ops manager audience using Claude."*

---

## Versioning and Lifecycle

Track the lifecycle of every AI asset:

| Stage | What It Means | Actions |
|-------|--------------|---------|
| **Draft** | Being built or tested | Not publicly available |
| **Pilot** | Live with a small group | Monitor closely, gather feedback |
| **Active** | Deployed to full audience | Regular review cadence |
| **Under review** | Flagged for update | Limit new use until reviewed |
| **Deprecated** | Replaced by better version | Archive with redirect to replacement |
| **Retired** | No longer valid or used | Archive with date and reason |

Version all assets with semantic versioning (`MAJOR.MINOR.PATCH`) and a changelog entry on every meaningful change.

---

## Contribution Process

Make it easy for champions and teams to contribute:

### Contribution Workflow
1. **Draft**: Contributor writes the asset using the standard template
2. **Test**: Asset tested against documented test cases
3. **Submit**: Pull request or submission form to AI Enablement team
4. **Review**: AI Lead reviews for quality, compliance, and formatting
5. **Publish**: Added to knowledge base with proper tagging
6. **Credit**: Contributor listed as author/co-author

### Review Checklist
- [ ] Standard template followed
- [ ] Description is clear and searchable
- [ ] Tags applied correctly
- [ ] No sensitive data in examples
- [ ] Approved against data handling rules
- [ ] Version set to 1.0.0
- [ ] Owner assigned

---

## Maintenance Cadence

A knowledge base decays quickly without maintenance:

| Activity | Frequency | Owner |
|----------|-----------|-------|
| Add new assets from pilot/production | Ongoing | AI Lead + contributors |
| Review "active" assets for accuracy | Quarterly | Asset owner |
| Audit for stale/outdated content | 6-monthly | AI Lead |
| Update governance docs for policy changes | As needed | AI Lead |
| Analytics review (most/least visited) | Monthly | AI Lead |
| Full restructure (if needed) | Annually | AI Lead |

---

## Knowledge Base Health Metrics

Track the health of the knowledge base itself:

| Metric | Target |
|--------|--------|
| Assets with an assigned owner | 100% |
| Assets reviewed in last 6 months | > 80% |
| Prompts with documented test cases | > 70% |
| Pages without tags | 0 |
| Monthly active contributors | [N] |
| Monthly unique visitors | [N] |
| Search-to-find rate (% find what they need) | > 75% |

---

## Output: Knowledge Base Launch Plan

```markdown
# AI Knowledge Base Launch Plan

**Platform**: [Tool]
**Target go-live**: [Date]
**Owner**: [Name]

## Phase 1 — Foundation (Week 1–2)
- [ ] Platform set up with top-level structure
- [ ] Governance docs published
- [ ] First 5–10 priority prompts/skills documented
- [ ] Contribution guide written

## Phase 2 — Seed Content (Week 3–4)
- [ ] All active AI assets documented
- [ ] Quick-start guides for all deployed tools
- [ ] Use case backlog published

## Phase 3 — Launch & Adoption (Week 5+)
- [ ] Announced to all staff
- [ ] Champions trained to contribute
- [ ] Maintenance rota established
- [ ] Monthly analytics review scheduled
```
