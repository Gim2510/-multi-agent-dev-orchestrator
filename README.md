# Multi-Agent Dev Orchestrator

A skill for opencode that orchestrates a multi-agent development workflow for analyzing, planning, and implementing feature requests.

## Overview

This skill coordinates 5 analysis sub-agents and a developer agent to provide comprehensive development planning before any code is written.

## Agents

| Agent | Role |
|-------|------|
| `functional-validator` | Validates that user-provided information is sufficient |
| `feasibility-analyzer` | Evaluates practical and architectural feasibility |
| `critical-reviewer` | Actively finds problems and reasons NOT to proceed |
| `strategy-planner` | Defines implementation approach and technical roadmap |
| `stress-tester` | Deconstructs proposals to find flaws and edge cases |
| `developer` | Executes the actual development work |

## Workflow

1. **Information Gathering** - Collect requirements from user
2. **Functional Validation** - Verify information completeness
3. **Parallel Analysis** - All 5 agents analyze simultaneously
4. **Cross-Agent Communication** - Agents share and critique each other's findings
5. **Orchestrator Synthesis** - Consolidate findings into recommendations
6. **Specs Document** - Generate detailed `dev-specs-[feature].md`
7. **Development** - Pass specs to developer agent for implementation

## Usage

Trigger with `/dev-start`, "avvia sviluppo", "sviluppa feature", "nuova feature", or "implementa richiesta".

## Installation

Copy the `SKILL.md` file to your opencode skills directory:

```bash
# For opencode
cp SKILL.md ~/.config/opencode/skills/dev-orchestrator/SKILL.md
```

## License

MIT
