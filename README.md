# AI Enablement Skills for AI Agents

A collection of AI agent skills focused on enterprise AI enablement. Built for AI leads, enablement practitioners, and digital transformation teams who want AI coding agents to help with deploying tools, building prompts and agents, governing AI, enabling the workforce, and demonstrating business impact. Works with Claude Code, OpenAI Codex, Cursor, Windsurf, and any agent that supports the [Agent Skills spec](https://agentskills.io).

Built by [Sofia Torchia](https://github.com/SofiaDT).

**Contributions welcome!** Found a way to improve a skill or have a new one to add? [Open a PR](#contributing).

Run into a problem or have a question? [Open an issue](https://github.com/SofiaDT/projectmanagerskills/issues) — happy to help.

## What are Skills?

Skills are markdown files that give AI agents specialised knowledge and workflows for specific tasks. When you add these to your project, your agent can recognise when you're working on an AI enablement task and apply the right frameworks and best practices.

## How Skills Work Together

Skills reference each other and build on shared context. The `ai-context` skill is the foundation — every other skill checks it first to understand your organisation's AI program, tools, and governance before doing anything.

```
                            ┌──────────────────────────────────────┐
                            │              ai-context              │
                            │    (read by all other skills first)  │
                            └──────────────────┬───────────────────┘
                                               │
    ┌──────────────┬─────────────┬─────────────┼─────────────┬──────────────┐
    ▼              ▼             ▼             ▼             ▼              ▼
┌──────────┐ ┌──────────┐ ┌──────────┐ ┌────────────┐ ┌──────────┐ ┌─────────────┐
│ Deploy & │ │  Build   │ │ Govern & │ │  Workforce │ │ Discover │ │  Measure &  │
│  Manage  │ │          │ │  Quality │ │  & Culture │ │          │ │  Document   │
│          │ │          │ │          │ │            │ │          │ │             │
├──────────┤ ├──────────┤ ├──────────┤ ├────────────┤ ├──────────┤ ├─────────────┤
│ai-tool-  │ │prompt-   │ │ai-       │ │workforce-  │ │use-case- │ │ai-adoption- │
│deployment│ │library   │ │governance│ │enablement  │ │discovery │ │metrics      │
│enterprise│ │ai-skill- │ │ai-       │ │responsible-│ │          │ │ai-knowledge-│
│-ai-integ │ │builder   │ │evaluation│ │ai          │ │          │ │base         │
└──────────┘ └──────────┘ └──────────┘ └────────────┘ └──────────┘ └─────────────┘
```

## Available Skills

<!-- SKILLS:START -->
| Skill | Description |
|-------|-------------|
| [ai-adoption-metrics](skills/ai-adoption-metrics/) | When the user wants to measure, track, or report on AI adoption and business impact. Use when the user says "how do we... |
| [ai-context](skills/ai-context/) | Foundation skill. Use when the user wants to create or update their AI program context document. Also use when starting... |
| [ai-evaluation](skills/ai-evaluation/) | When the user wants to evaluate AI output quality, test for hallucinations, run accuracy checks, establish testing... |
| [ai-governance](skills/ai-governance/) | When the user wants to govern AI deployment, register AI tools or use cases, manage the AI lifecycle, ensure... |
| [ai-knowledge-base](skills/ai-knowledge-base/) | When the user wants to build, structure, or maintain an internal AI knowledge base. Use when the user says "document... |
| [ai-skill-builder](skills/ai-skill-builder/) | When the user wants to build a custom AI skill, custom GPT, lightweight agent, or embed AI into a specific workflow.... |
| [ai-tool-deployment](skills/ai-tool-deployment/) | When the user wants to deploy, manage, or govern AI tools across the organisation. Use when the user says "roll out AI... |
| [enterprise-ai-integration](skills/enterprise-ai-integration/) | When the user wants to connect AI tools to enterprise systems via APIs or MCP (Model Context Protocol). Use when the... |
| [prompt-library](skills/prompt-library/) | When the user wants to design, write, test, version, or organise prompt templates and system instructions. Use when the... |
| [responsible-ai](skills/responsible-ai/) | When the user wants to build a culture of responsible AI use, help colleagues critically evaluate AI outputs,... |
| [use-case-discovery](skills/use-case-discovery/) | When the user wants to find, evaluate, or prioritise AI use cases across the business. Use when the user says "where... |
| [workforce-enablement](skills/workforce-enablement/) | When the user wants to train, coach, or upskill colleagues on AI tools. Use when the user says "run an AI workshop,"... |
<!-- SKILLS:END -->

## Installation

### Option 1: CLI Install (Recommended)

```bash
# Install all skills
npx skills add SofiaDT/projectmanagerskills

# Install specific skills
npx skills add SofiaDT/projectmanagerskills --skill ai-governance ai-evaluation

# List available skills
npx skills add SofiaDT/projectmanagerskills --list
```

### Option 2: Clone and Copy

```bash
git clone https://github.com/SofiaDT/projectmanagerskills.git
cp -r projectmanagerskills/skills/* .agents/skills/
```

### Option 3: Git Submodule

```bash
git submodule add https://github.com/SofiaDT/projectmanagerskills.git .agents/projectmanagerskills
```

## Usage

Once installed, just ask your agent to help with AI enablement tasks:

```
"Set up our AI program context"
→ Uses ai-context skill

"Build a prompt library for the sales team"
→ Uses prompt-library skill

"How do we govern our AI deployments?"
→ Uses ai-governance skill

"Run a use case discovery session with the ops team"
→ Uses use-case-discovery skill

"What metrics should we track for AI adoption?"
→ Uses ai-adoption-metrics skill

"Connect our AI tools to Salesforce via MCP"
→ Uses enterprise-ai-integration skill
```

## Skill Categories

### Foundation
- `ai-context` — Shared AI program context all other skills read first

### Deploy & Manage
- `ai-tool-deployment` — Licence management, access controls, phased rollout
- `enterprise-ai-integration` — API and MCP connections to business systems

### Build
- `prompt-library` — Prompt design, testing, versioning, and organisation
- `ai-skill-builder` — Custom skills, agents, and AI-embedded workflows

### Govern & Ensure Quality
- `ai-governance` — AI register, lifecycle management, compliance (EU AI Act)
- `ai-evaluation` — Output quality, hallucination controls, human-in-the-loop review

### Workforce & Culture
- `workforce-enablement` — Training, workshops, coaching, fluency building
- `responsible-ai` — Critical AI use, understanding limitations, human oversight

### Discover & Prioritise
- `use-case-discovery` — Identifying and prioritising high-value AI use cases

### Measure & Document
- `ai-adoption-metrics` — Usage tracking, time saved, ROI, impact reporting
- `ai-knowledge-base` — Documenting, versioning, and scaling institutional AI knowledge

## Contributing

Found a way to improve a skill? Have a new skill to suggest? PRs and issues welcome!

See [CONTRIBUTING.md](CONTRIBUTING.md) for guidelines.

## License

[MIT](LICENSE)
