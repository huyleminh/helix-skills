# Contributing a Skill

## Adding a New Skill

### 1. Create the folder

```bash
mkdir -p skills/your-skill-name
```

Use kebab-case for the folder name.

### 2. Create SKILL.md

Every skill needs a `SKILL.md` with YAML frontmatter and markdown body.
See [SKILL-FORMAT.md](SKILL-FORMAT.md) for the full specification.

Minimal template:

```markdown
---
name: your-skill-name
description: What this skill does in one line
version: 1.0.0
tags: [relevant, tags]
agents:
  - claude-code
  - universal
complexity: prompt-only
---

# Your Skill Name

## Overview
What this skill does and when to use it.

## Prompt
The actual instructions that get injected into the AI agent.

## Usage
How to install/use this skill.
```

### 3. Add supporting files (optional)

```
skills/your-skill-name/
├── SKILL.md          # Required
├── templates/        # Template files the skill references
├── examples/         # Example inputs/outputs
├── scripts/          # Supporting scripts or code
└── hooks/            # Git hooks or agent hooks
```

### 4. Update the registry

Add your skill to `registry.json` at the repo root.

### 5. Test it

- Copy the skill to your agent's config directory
- Verify the prompt works as expected
- Test with at least one of the listed compatible agents

## Skill Quality Checklist

- [ ] `name` matches folder name
- [ ] `description` is under 100 characters
- [ ] Prompt section contains clear, actionable instructions
- [ ] Usage section explains how to install for each listed agent
- [ ] Tested with at least one compatible agent
- [ ] No secrets, API keys, or personal data in any files

## Modifying an Existing Skill

- Bump the `version` in frontmatter when making changes
- Patch (0.0.x): typo fixes, minor wording tweaks
- Minor (0.x.0): new features, added sections
- Major (x.0.0): breaking changes to the prompt or structure
