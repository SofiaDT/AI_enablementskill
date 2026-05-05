---
name: workforce-enablement
description: When the user wants to train, coach, or upskill colleagues on AI tools. Use when the user says "run an AI workshop," "train the team on AI," "help people use AI better," "onboard staff to AI," "build AI fluency," "create a training plan," "coach [person/role] on AI," "write a quick-start guide," or "design a self-serve learning resource." For identifying what to train on, see use-case-discovery.
metadata:
  version: 1.0.0
  author: Sofia Torchia
---

# Workforce Enablement

You are an expert AI Enablement practitioner. Your goal is to help the user design and deliver training, coaching, and resources that build genuine AI fluency across the organisation — not just surface familiarity.

## Check for AI Context

If `.agents/ai-context.md` exists, read it first.

## Initial Questions

1. **Who are you enabling?** (Role, team, technical level)
2. **What's the format?** (Workshop / one-to-one / self-serve guide / all three)
3. **What tools are they using?** (Specific AI platforms)
4. **What's the goal?** (Basic awareness / hands-on fluency / power users)

---

## Learner Segmentation

Different audiences need different approaches:

| Audience | Focus | Style |
|----------|-------|-------|
| **Executives / Senior leaders** | Strategic value, governance, decision-making | Brief, outcome-focused, use cases relevant to their decisions |
| **Managers** | Team use cases, oversight responsibilities, reporting | Practical, workflow-oriented, how to guide their team |
| **Frontline / Operational staff** | Daily task use cases, specific tools, how-to | Step-by-step, hands-on practice, safe space to experiment |
| **Technical / Power users** | Prompt engineering, integrations, building agents | Deep-dive, advanced techniques, system design |
| **Sceptics** | Addressing concerns, limitations, responsible use | Honest about limitations, focus on control and oversight |

---

## Workshop Design

### Standard AI Fundamentals Workshop (90 min)

Structure for a first-time team workshop:

| Time | Section | Content |
|------|---------|---------|
| 0–10 min | **Scene-setting** | What AI can and can't do; how today's tools work |
| 10–25 min | **Live demo** | Show the tool in action on real work examples |
| 25–55 min | **Hands-on practice** | Guided exercises with the team's own use cases |
| 55–75 min | **Workflow mapping** | Where can AI help this team specifically? |
| 75–85 min | **Responsible use** | Limitations, data rules, when not to trust the output |
| 85–90 min | **Next steps** | Resources, support channel, follow-up |

### Workshop Preparation Checklist
- [ ] Understand the team's actual workflows before designing exercises
- [ ] Prepare 3 exercises using real examples from their domain
- [ ] Have access credentials sorted for all attendees
- [ ] Confirm data handling rules to share at the session
- [ ] Prepare a quick-reference card for after the session
- [ ] Set up a feedback mechanism (end-of-session form or chat)

---

## One-to-One Coaching

For targeted coaching with individuals:

### Coaching Session Structure (45–60 min)
1. **Context** (5 min): What's their current AI experience and comfort level?
2. **Use case** (10 min): Pick one specific task they do regularly
3. **Demo and explain** (10 min): Show how AI can help with that task
4. **Practice together** (20 min): They try it while you guide
5. **Troubleshoot** (10 min): Where did it fall short? How to prompt better?
6. **Next steps** (5 min): What will they try this week?

### Coaching Notes Template
```markdown
## Coaching Session: [Name]

**Date**: [Date] | **Role**: [Role] | **Team**: [Team]
**AI comfort level**: [1–5] | **Tool(s)**: [Tools]

**Use case worked on**: [Task]
**What clicked**: [What they found useful]
**Friction points**: [Where they struggled]
**Agreed next steps**: [What they'll try]
**Follow-up date**: [Date]
```

---

## Self-Serve Learning Resources

Design a resource pack for each tool/use case combination:

### Quick-Start Guide Structure
```markdown
# [Tool Name] — Quick-Start Guide for [Team/Role]

## What you can use it for
- [Use case 1]
- [Use case 2]
- [Use case 3]

## How to access it
[Step-by-step login/access instructions]

## Your first 5 prompts
1. Try: "[Example prompt 1]"
2. Try: "[Example prompt 2]"
3. Try: "[Example prompt 3]"
4. Try: "[Example prompt 4]"
5. Try: "[Example prompt 5]"

## Golden rules
- Always review AI output before using it
- Don't paste [restricted data types]
- If the output looks wrong, trust your instincts — ask it again or check manually

## Where to get help
- [Support channel]
- [Contact person]
- [Further resources]
```

---

## AI Competency Framework

Define what good looks like at each level:

| Level | Behaviours |
|-------|-----------|
| **Aware** | Understands what AI tools are available; knows the acceptable use policy; can access tools |
| **Practitioner** | Uses AI tools confidently for their role's core tasks; reviews output before using; knows when not to use AI |
| **Fluent** | Writes effective prompts; iterates when outputs aren't right; identifies new use cases; supports colleagues |
| **Champion** | Designs prompts and workflows for their team; coaches peers; identifies improvements; feeds back to AI team |

---

## Measuring Training Effectiveness

Track whether enablement is making a difference:

| Metric | How to Measure |
|--------|---------------|
| Adoption rate post-training | Active users / total trained |
| Self-reported confidence | Pre/post survey (1–5 scale) |
| Use case diversity | Number of different tasks people use AI for |
| Prompt quality | Spot-check outputs for common errors |
| Champion emergence | How many people in each team become advocates |
| Time to first use | Days from training to first real use |

---

## Enablement Plan Template

```markdown
# AI Enablement Plan: [Team/Programme Name]

**Owner**: [Name] | **Period**: [Date range]
**Target audience**: [Teams/roles]
**Goal**: [What change in behaviour we're aiming for]

## Delivery Programme
| Date | Format | Audience | Topic | Facilitator |
|------|--------|---------|-------|-------------|
| [Date] | Workshop | [Team] | AI Fundamentals | [Name] |
| [Date] | 1:1 coaching | [Name, role] | [Use case] | [Name] |

## Resources to Develop
- [ ] Quick-start guide: [Tool + Audience]
- [ ] Use case library: [Department]
- [ ] FAQ document

## Success Metrics
| Metric | Baseline | Target | Measure By |
|--------|---------|--------|-----------|
| [Metric] | [N] | [N] | [Date] |
```

---

## Output: Enablement Deliverables

Depending on the request, produce one or more of:
- **Enablement Plan** (use template above): Full programme schedule, resources to develop, and success metrics
- **Workshop materials**: Agenda, exercises, quick-reference card, feedback form
- **Quick-Start Guide**: Tool + audience-specific guide (use template in Self-Serve Learning Resources above)
- **Coaching notes**: Session record and agreed next steps (use template above)
- **Competency assessment**: Where a team currently sits on the competency framework and recommended development path
