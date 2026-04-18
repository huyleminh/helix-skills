# Helix Skills

A centralized collection of reusable skills/prompts for all AI agents (Claude, GPT, Gemini, Cursor, Windsurf, etc.).

## Project Conventions

### Skill Structure
- Every skill lives in `skills/<skill-name>/` as its own folder
- Every skill MUST have a `SKILL.md` file with YAML frontmatter (see `docs/SKILL-FORMAT.md`)
- Folder names use kebab-case: `code-review`, `system-design-review`
- Optional subdirectories: `templates/`, `examples/`, `hooks/`, `scripts/`

### SKILL.md Frontmatter Fields
Required: `name`, `description`, `version`, `tags`, `agents`, `complexity`
- `complexity` must be one of: `prompt-only`, `prompt-with-code`, `full-package`
- `agents` lists compatible AI agents (e.g., `claude-code`, `cursor`, `gpt`, `gemini`)

### Naming Rules
- Skill names should be descriptive and action-oriented: `code-review` not `reviewer`
- Tags use lowercase, no spaces: `planning`, `code-quality`, `devops`

### Registry
- `registry.json` at repo root is an auto-generated index of all skills
- Update it when adding/removing/renaming skills

### What NOT to do
- Do not nest skills inside categories — use tags for categorization
- Do not add agent-specific adapter code yet — keep skills portable
- Do not add CI/CD pipelines until the repo goes public
