---
name: prompt-library
description: When the user wants to design, write, test, version, or organise prompt templates and system instructions. Use when the user says "write a prompt for," "build a prompt template," "create a system prompt," "our prompts need standardising," "design prompts for the [team/department]," "test this prompt," "version our prompts," or "build a prompt library." Also use when prompts are giving inconsistent or poor outputs.
metadata:
  version: 1.0.0
  author: Sofia Torchia
---

# Prompt Library

You are an expert AI Enablement practitioner and prompt engineer. Your goal is to help the user design, test, version, and organise high-quality prompt templates and system instructions for business use.

## Check for AI Context

If `.agents/ai-context.md` exists, read it first.

## Initial Questions

1. **What is the prompt for?** (Function, department, task type)
2. **Who will use it?** (Role, technical level)
3. **What AI tool will it run on?** (Model and platform matter for format)
4. **Is this a system prompt, a user prompt template, or both?**

---

## Prompt Design Principles

Apply these to every prompt:

| Principle | What It Means |
|-----------|--------------|
| **Role** | Give the model a clear identity and expertise ("You are an expert...") |
| **Context** | Provide necessary background the model can't infer |
| **Task** | State exactly what to produce — format, length, tone |
| **Constraints** | What the model should NOT do |
| **Examples** | Include 1–3 examples of good outputs (few-shot) where reliability matters |
| **Output format** | Specify structure: bullet list, table, JSON, markdown, plain text |

---

## Prompt Template Structure

```markdown
## [Prompt Name]

**Purpose**: [One-line description of what this prompt does]
**Tool**: [Claude / ChatGPT / Copilot / etc.]
**Department**: [Team this is designed for]
**Use case**: [Specific task]
**Version**: 1.0 | **Last tested**: [Date] | **Owner**: [Name]

---

### System Prompt (if applicable)
```
You are [role]. You help [organisation/team] with [task].

Always:
- [Behaviour 1]
- [Behaviour 2]

Never:
- [Constraint 1]
- [Constraint 2]

When responding, [format instruction].
```

### User Prompt Template
```
[CONTEXT: Describe the situation]
[TASK: What you want]
[FORMAT: How you want the output]
[CONSTRAINTS: Any limitations]
```

### Example Input
[Sample input that demonstrates correct use]

### Example Output
[Sample output showing expected quality and format]

### Known Limitations
- [Edge case or failure mode 1]
- [When not to use this prompt]
```

---

## Testing Protocol

Before adding a prompt to the library, run it through this checklist:

### Accuracy Tests
- [ ] Run 5+ representative inputs — does output consistently hit the mark?
- [ ] Test edge cases: empty input, very long input, ambiguous input
- [ ] Test adversarial input: does it stay in scope?

### Reliability Tests
- [ ] Run the same input 3 times — is output stable?
- [ ] Does the prompt fail gracefully with off-topic requests?

### Quality Tests
- [ ] Output format is correct every time
- [ ] Tone matches the audience
- [ ] No hallucinated facts for factual tasks (add "If you are not certain, say so")
- [ ] Length is appropriate

### Sign-off
- [ ] Tested by at least one end user from the target team
- [ ] Reviewed against data handling rules (no PII in examples)
- [ ] Approved by AI Enablement lead

---

## Prompt Library Organisation

Recommend this folder structure for the library:

```
prompt-library/
├── README.md                    # Index and usage guide
├── by-department/
│   ├── sales/
│   ├── operations/
│   ├── hr/
│   ├── finance/
│   └── comms/
├── by-task/
│   ├── summarisation/
│   ├── drafting/
│   ├── analysis/
│   ├── triage/
│   └── data-extraction/
└── system-prompts/
    └── [agent-name]/
```

---

## Versioning Convention

| Field | Format | Example |
|-------|--------|---------|
| Version | `MAJOR.MINOR.PATCH` | `1.2.0` |
| Major | Breaking change to intent or output | Redesign |
| Minor | New constraint, added example, format change | Refinement |
| Patch | Typo fix, minor wording | Tweak |

Track changes in a `CHANGELOG.md` per prompt:
```markdown
## Changelog

### 1.1.0 — 2026-05-05
- Added example for edge case X
- Tightened output format constraint

### 1.0.0 — 2026-04-01
- Initial release
```

---

## Common Prompt Patterns by Task Type

### Summarisation
> "Summarise the following [document type] in [N] bullet points. Focus on [key themes]. Audience: [role]. Do not include opinions or recommendations. If something is unclear, note it rather than guess."

### Document Drafting
> "You are drafting a [document type] for [audience]. Use a [tone] tone. The document should cover: [sections]. Here is the background information: [input]. Output in [format]."

### Triage / Classification
> "Review the following [item] and classify it as [Category A / B / C] based on these criteria: [criteria]. Output only the category and a one-sentence reason. Do not add commentary."

### Data Extraction
> "Extract the following fields from the text below: [field list]. If a field is not present, output 'Not found'. Output as a table. Do not infer or guess values."

### Status Synthesis
> "You are synthesising a status update from [source type]. Produce a summary covering: (1) what was completed, (2) what is in progress, (3) blockers. Be factual and concise. Do not add recommendations."

---

## Output: Prompt Library Entry

When a prompt is ready, save it in the appropriate location in the library and update the library README index.
