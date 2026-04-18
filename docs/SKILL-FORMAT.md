# SKILL.md Format Specification

Every skill must have a `SKILL.md` file at the root of its folder. This file serves as both the manifest (machine-readable frontmatter) and the documentation (human-readable body).

## Frontmatter (Required)

YAML frontmatter between `---` delimiters:

```yaml
---
name: skill-name                    # kebab-case, matches folder name
description: Short one-line summary # What this skill does
version: 1.0.0                      # Semver
tags: [tag1, tag2]                  # Lowercase, for categorization
agents:                             # Compatible AI agents
  - claude-code
  - cursor
  - gpt
complexity: prompt-only             # prompt-only | prompt-with-code | full-package
author: your-name                   # Optional
---
```

### Field Reference

| Field | Required | Type | Description |
|---|---|---|---|
| `name` | Yes | string | Unique skill identifier in kebab-case |
| `description` | Yes | string | One-line summary (under 100 chars) |
| `version` | Yes | string | Semantic version (major.minor.patch) |
| `tags` | Yes | string[] | Categorization tags |
| `agents` | Yes | string[] | List of compatible AI agents |
| `complexity` | Yes | enum | `prompt-only`, `prompt-with-code`, `full-package` |
| `author` | No | string | Creator name or handle |
| `requires` | No | string[] | Other skill names this depends on |

### Agent Identifiers

Use these standard identifiers in the `agents` field:

- `claude-code` — Anthropic Claude Code CLI
- `cursor` — Cursor IDE
- `windsurf` — Windsurf IDE
- `gpt` — OpenAI ChatGPT / GPT API
- `gemini` — Google Gemini
- `copilot` — GitHub Copilot
- `universal` — Works with any agent that accepts text prompts

## Body Sections

After the frontmatter, include these markdown sections:

### Required Sections

```markdown
# Skill Name

## Overview
What this skill does and when to use it. 2-3 sentences.

## Prompt
The actual instructions/system prompt. This is what gets copied into the agent.

## Usage
How to install and use this skill with different agents.
```

### Optional Sections

```markdown
## Examples
Example interactions, inputs, or outputs.

## Configuration
Any settings or parameters the skill accepts.

## Files
Description of supporting files (templates, scripts, etc.) if any.
```

## Complete Example

```markdown
---
name: code-review
description: Structured code review with checklist and severity ratings
version: 1.0.0
tags: [code-quality, review, engineering]
agents:
  - claude-code
  - cursor
  - gpt
complexity: prompt-only
---

# Code Review

## Overview
Perform structured code reviews with a consistent checklist covering
correctness, security, performance, and maintainability.

## Prompt
Review the provided code changes using this checklist:
1. **Correctness** — Does the code do what it claims?
2. **Security** — Any injection, auth, or data exposure risks?
3. **Performance** — Unnecessary loops, allocations, or queries?
4. **Readability** — Clear naming, reasonable complexity?

Rate each finding as: Critical / Major / Minor / Nit

## Usage
**Claude Code:** Copy this folder to `~/.claude/skills/code-review/`
**Cursor:** Add the Prompt section to your Cursor rules
**GPT:** Paste the Prompt section as a system message
```

## Validation Rules

- `name` must match the folder name exactly
- `name` must be unique across all skills in the registry
- `description` must be under 100 characters
- `version` must follow semver (X.Y.Z)
- `complexity` must be one of the three allowed values
- `agents` must use standard agent identifiers
- SKILL.md must contain at least Overview, Prompt, and Usage sections
