# Contributing

Thanks for your interest in contributing to AI Enablement Skills! This guide will help you add new skills or improve existing ones.

## Requesting a Skill

Suggest new skills by [opening a skill request](https://github.com/SofiaDT/projectmanagerskills/issues).

## Adding a New Skill

### 1. Create the skill directory

```bash
mkdir -p skills/your-skill-name
```

### 2. Create the SKILL.md file

Every skill needs a `SKILL.md` file with YAML frontmatter:

```yaml
---
name: your-skill-name
description: When to use this skill. Include trigger phrases and keywords that help agents identify relevant tasks.
---

# Your Skill Name

Instructions for the agent go here...
```

Optional frontmatter fields: `license` (default: MIT), `metadata` (author, version, etc.)

### 3. Follow the naming conventions

- **Directory name**: lowercase, hyphens only (e.g., `ai-governance`)
- **Name field**: must match directory name exactly
- **Description**: 1-1024 characters, include trigger phrases

### 4. Structure your skill

```
skills/your-skill-name/
├── SKILL.md           # Required - main instructions
├── references/        # Optional - additional documentation
│   └── guide.md
└── assets/            # Optional - templates, data files
    └── template.md
```

### 5. Write effective instructions

- Keep `SKILL.md` under 500 lines
- Move detailed reference material to `references/`
- Use second person: "You are an expert AI Enablement practitioner"
- Include step-by-step instructions
- Add tables for structured data (frameworks, checklists, registers)
- Cover the most common edge cases

### 6. Check for AI Context

Every skill should begin by checking for `.agents/ai-context.md`:

```markdown
## Check for AI Context

If `.agents/ai-context.md` exists, read it first.
```

## Improving Existing Skills

- Fix errors, outdated frameworks, or missing edge cases
- Improve examples and templates
- Add missing governance or responsible use considerations
- Update version in frontmatter (`metadata.version`) and add a changelog entry

## Pull Request Guidelines

- Branch name: `feature/skill-name` (new) or `fix/skill-name-description` (improvement)
- Commit style: `feat: add ai-governance skill` or `fix: prompt-library test protocol`
- One skill per PR where possible
- Include a brief description of what changed and why

## Skill Quality Bar

Before submitting, verify:
- [ ] YAML frontmatter is valid
- [ ] `name` matches directory name exactly
- [ ] `description` is clear, includes trigger phrases, under 1024 chars
- [ ] Instructions are actionable and use second person
- [ ] At least one output template or structured example included
- [ ] Checked against data handling / responsible use considerations
- [ ] `SKILL.md` is under 500 lines
