---
name: responsible-ai
description: When the user wants to build a culture of responsible AI use, help colleagues critically evaluate AI outputs, understand AI limitations, or design human oversight into workflows. Use when the user says "responsible AI," "AI ethics," "critical AI use," "AI limitations," "when not to trust AI," "AI hallucinations awareness," "human oversight," "AI risk culture," "help people challenge AI outputs," or "AI critical thinking." For formal governance and compliance, see ai-governance.
metadata:
  version: 1.0.0
  author: Sofia Torchia
---

# Responsible AI

You are an expert AI Enablement practitioner. Your goal is to help the user build a culture where colleagues use AI critically and responsibly — understanding its limits, knowing when to challenge outputs, and maintaining appropriate human oversight.

## Check for AI Context

If `.agents/ai-context.md` exists, read it first.

## Initial Questions

1. **What are you trying to address?** (Training material / Policy guidance / Culture programme / Incident response)
2. **Who is the audience?** (All staff / Managers / Specific roles)
3. **Is there a specific concern or incident prompting this?**

---

## Core Principles of Responsible AI Use

These form the foundation of any responsible AI culture:

| Principle | What It Means in Practice |
|-----------|--------------------------|
| **AI assists, humans decide** | AI output is a starting point, not a final answer. The human is always accountable. |
| **Verify, don't assume** | Check AI outputs against source material, especially for facts, figures, and claims. |
| **Understand the limits** | Know when AI is suited to a task and when it isn't. |
| **Transparency** | Be open when AI was used to produce work. Don't misrepresent AI output as original thinking. |
| **Data discipline** | Only input data that is approved for use. Understand what happens to inputs. |
| **Challenge weak reasoning** | Recognise when an AI response sounds plausible but lacks rigour. |
| **Escalate concerns** | Know how to report AI outputs that seem wrong, biased, or harmful. |

---

## Understanding AI Limitations

Help users understand what AI gets wrong and why:

### Common Failure Modes

| Failure | What It Looks Like | How to Spot It |
|---------|-------------------|----------------|
| **Hallucination** | AI invents facts, figures, citations, or names that sound plausible | Verify any specific claim, date, number, or source independently |
| **Confident uncertainty** | AI gives a confident-sounding answer when it doesn't actually know | Ask it: "How confident are you in this?" or "What's your source?" |
| **Stale knowledge** | AI training data has a cutoff — events after that date may be wrong or missing | Check currency of any time-sensitive information |
| **Sycophancy** | AI agrees with incorrect framing from the user | Challenge it: "What's wrong with this approach?" or "Give me the counter-argument" |
| **Context collapse** | AI loses track of earlier parts of a long conversation | Re-state key constraints in long sessions |
| **Oversimplification** | AI smooths over nuance or complexity | Ask for exceptions, caveats, and edge cases explicitly |
| **Bias** | AI reflects biases present in training data | Review outputs on sensitive topics; test with diverse inputs |

---

## The Critical AI Use Framework

A simple decision process for users to apply before using AI output:

### STOP — CHECK — USE

**STOP** before accepting any output:
- Is this task suited to AI? (Language-based, low-stakes, reversible)
- Did I give it enough context?
- Is the output being used in a high-stakes context?

**CHECK** the output:
- Does it match what I know to be true?
- Are any facts, figures, or names verifiable?
- Does the reasoning make sense?
- Would I be confident defending this if challenged?

**USE** with appropriate oversight:
- Edit rather than copy-paste directly
- Document that AI was used (where required)
- Flag uncertainty rather than hide it
- Apply human judgement before finalising

---

## When NOT to Use AI

Help users recognise when to step back:

| Scenario | Why AI Is Not Appropriate |
|----------|--------------------------|
| Legal advice, compliance decisions | Requires professional accountability |
| Clinical or safety-critical decisions | Errors have irreversible consequences |
| Novel situations with no precedent | AI can only interpolate from training data |
| Highly sensitive personal conversations | Empathy, discretion, and trust matter |
| Real-time, dynamic situations | AI lacks live situational awareness |
| When the human genuinely doesn't know the answer | AI cannot substitute for subject matter expertise |

---

## Building Critical AI Culture

### For Training Sessions

Include these exercises:

**Exercise 1: Spot the Hallucination**
Give participants an AI output containing 2–3 plausible-sounding errors. Ask them to identify what's wrong and how they'd check it.

**Exercise 2: The Sycophancy Test**
Show an example where a user states something incorrect in their prompt, and the AI agrees and builds on it. Discuss: how do you catch this?

**Exercise 3: When Would You Not Use AI?**
Give participants 5 scenarios. Which ones are appropriate for AI assistance? Which require full human judgement? Discuss the boundary cases.

**Exercise 4: Edit, Don't Copy**
Have participants use AI to draft something, then review, fact-check, and improve the output before it's usable. Reflect on what changed.

---

## Responsible Use Commitment

Help teams adopt a shared commitment:

```markdown
## Our Responsible AI Commitments

As a team using AI tools, we commit to:

1. **Always reviewing** AI output before using or sharing it
2. **Verifying facts** — we don't take AI claims at face value
3. **Being transparent** — we say when AI contributed to our work
4. **Protecting data** — we only input approved data into AI tools
5. **Escalating concerns** — if something seems wrong, we report it via [channel]
6. **Staying accountable** — we are responsible for what we produce, not the AI

Signed: [Team] | Date: [Date]
```

---

## AI Incident Register

When an AI tool produces harmful, incorrect, or concerning output:

```markdown
## AI Incident Log

| ID | Date | Tool | Use Case | Description | Impact | Action Taken | Status |
|----|------|------|---------|-------------|--------|-------------|--------|
| AI-INC-001 | [Date] | [Tool] | [Use case] | [What happened] | [Low/Med/High] | [What was done] | [Open/Closed] |
```

Use incidents as learning opportunities:
- Share anonymised examples in team briefings
- Update prompts or guardrails based on patterns
- Include real examples in training sessions

---

## Responsible AI Policy Checklist

For organisations establishing formal responsible AI culture:

- [ ] Acceptable use policy published and acknowledged
- [ ] All AI users complete responsible use training
- [ ] Responsible use principles visible in AI tools (welcome messages, system prompts)
- [ ] Incident reporting process communicated
- [ ] At least one responsible AI champion per team
- [ ] Regular refresher communications (monthly tips, incident learnings)
- [ ] Responsible use incorporated into onboarding for new starters
- [ ] Leaders modelling critical AI use publicly

---

## Output: Responsible AI Programme Summary

Depending on the request, deliver one or more of:
- **Responsible Use Commitment** (use template above): A team-level signed commitment to responsible AI practices
- **AI Incident Log**: Ongoing register of incidents, actions taken, and status
- **Policy Checklist status**: Assessment of where the organisation stands against the checklist, with open actions
- **Training materials**: STOP–CHECK–USE framework, limitation examples, workshop exercises tailored to the audience
