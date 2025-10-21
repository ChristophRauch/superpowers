# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

Superpowers is a Claude Code plugin that provides a comprehensive skills library. Skills are structured documentation that codifies proven techniques, patterns, and workflows for software development (TDD, debugging, collaboration, etc.).

## Architecture

### Two-Tier Skills System

Skills exist in two locations with a shadowing mechanism:

1. **Core Skills** (this repository): `${CLAUDE_PLUGIN_ROOT}/skills/`
   - Bundled with the plugin
   - Maintained in this repo
   - Categories: testing, debugging, collaboration, meta, problem-solving, architecture, research

2. **Personal Skills**: `~/.config/superpowers/skills/` (configurable via `$PERSONAL_SUPERPOWERS_DIR` or `$XDG_CONFIG_HOME`)
   - User's personal repository
   - Auto-created on first session
   - Shadows core skills when paths match (e.g., personal `skills/testing/tdd/SKILL.md` overrides core version)

**Shadowing logic**: When loading `skills/path/name`, check personal location first, then core.

### Plugin Lifecycle

1. **SessionStart Hook** (`hooks/session-start.sh`):
   - Runs on startup/resume/clear/compact
   - Executes `setup-personal-superpowers.sh` to initialize `~/.config/superpowers/`
   - Injects context: `getting-started` content + `find-skills` output + tool paths
   - Offers GitHub repo creation if `gh` CLI available

2. **Context Injection**: Skills list and getting-started instructions are automatically injected at session start via the hook

3. **Slash Commands**: Three commands defined in `commands/` that reference their corresponding skills

## Skill Structure

Every skill is a directory containing `SKILL.md` with YAML frontmatter:

```markdown
---
name: Skill Name
description: One-line description
when_to_use: Situations where this applies
version: 1.0.0
languages: all  # or specific languages
---

# Skill Name

[Content following specific format conventions]
```

**Important conventions**:
- Frontmatter fields are used by `find-skills` for discovery
- `when_to_use` describes triggers/symptoms where skill applies
- Skills may contain rigid workflows (TDD, debugging) or flexible patterns (architecture)
- Skills can reference other skills using relative paths like `skills/testing/test-driven-development`
- Skills may include supporting files (examples, scripts, tools) in subdirectories

## Key Files and Directories

### Plugin Configuration
- `.claude-plugin/plugin.json` - Plugin metadata (name, version, description)
- `hooks/hooks.json` - Defines SessionStart hook configuration
- `hooks/session-start.sh` - Main initialization script
- `hooks/setup-personal-superpowers.sh` - Creates personal skills directory

### Scripts (Always use via `${CLAUDE_PLUGIN_ROOT}/scripts/...`)
- `scripts/find-skills [PATTERN]` - Unified skill discovery
  - No args: lists all skills with descriptions
  - With pattern: filters skills by grep regex (searches content AND paths)
  - Searches personal first, then core (respects shadowing)
  - Logs searches to `~/.config/superpowers/search-log.jsonl` for gap tracking

- `scripts/skill-run <path> [args]` - Generic script runner
  - Executes skill-specific scripts (e.g., `search-conversations`, `index-conversations`)
  - Checks personal location first, falls back to core
  - Usage: `${CLAUDE_PLUGIN_ROOT}/scripts/skill-run skills/collaboration/remembering-conversations/tool/search-conversations "query"`

### Slash Commands
- `commands/brainstorm.md` - References `skills/collaboration/brainstorming`
- `commands/write-plan.md` - References `skills/collaboration/writing-plans`
- `commands/execute-plan.md` - References `skills/collaboration/executing-plans`

Each command file contains frontmatter (description) and a single line referencing the skill to load.

### Skill Categories

```
skills/
├── architecture/          # Design patterns, tensions, architecture decisions
├── collaboration/         # Brainstorming, planning, git workflows, code review
├── debugging/             # Systematic debugging, root cause tracing, verification
├── getting-started/       # Introduction loaded at every session start
├── meta/                  # Writing skills, testing skills, sharing/contributing
├── problem-solving/       # Simplification, scale thinking, inversions
├── research/              # Knowledge lineages, research techniques
└── testing/               # TDD, async testing, anti-patterns
```

## Development Workflows

### Creating/Modifying Skills

**For Core Skills (in this repo)**:
1. Skills follow the structure in `skills/meta/writing-skills`
2. Each skill must have frontmatter with name, description, when_to_use, version
3. Use TDD approach for documentation (see `writing-skills` skill)
4. Test with subagents (see `skills/meta/testing-skills-with-subagents`)

**For Personal Skills**:
1. Create in `~/.config/superpowers/skills/your-skill/SKILL.md`
2. Follow same structure as core skills
3. Commit to personal git repo
4. To contribute back: follow `skills/meta/sharing-skills` workflow

### Skill Discovery Workflow

The mandatory workflow when working with this plugin:
1. Before ANY task, run `${CLAUDE_PLUGIN_ROOT}/scripts/find-skills [pattern]`
2. If relevant skills exist, read them and follow their instructions
3. Skills with checklists require TodoWrite todos for each item

### Testing

Most skills are markdown documentation without automated tests. One exception:
- `skills/collaboration/remembering-conversations/tool/` contains TypeScript implementation with tests:
  - `src/db.test.ts`, `src/verify.test.ts`, `src/search-agent-template.test.ts`
  - Run with standard Node.js testing tools (implementation uses Bun)

No root-level build/test commands exist as this is primarily a documentation/scripting project.

## Important Concepts

### Mandatory Workflows
Skills define mandatory workflows that must be followed:
- **Brainstorming before coding** - Always read `skills/collaboration/brainstorming` when starting projects
- **Skill search before tasks** - Run `find-skills` before any task
- **TDD for all code** - Follow `skills/testing/test-driven-development` strictly
- **Skills with checklists** - Must create TodoWrite todos for each item

### Gap Tracking
Failed skill searches are logged to `~/.config/superpowers/search-log.jsonl` to identify missing skills that should be created.

### Cross-Referencing
Skills can reference other skills using paths like `skills/category/skill-name`. The loader checks personal first, then core.

## Environment Variables

- `PERSONAL_SUPERPOWERS_DIR` - Override default personal skills location (default: `$XDG_CONFIG_HOME/superpowers` or `~/.config/superpowers`)
- `XDG_CONFIG_HOME` - Standard XDG config directory (default: `~/.config`)
- `CLAUDE_PLUGIN_ROOT` - Set by Claude Code, points to plugin installation directory

## Contributing

See `skills/meta/sharing-skills` for the complete workflow:
1. Create in personal skills directory
2. Test with subagents
3. Fork this repo
4. Copy skill to fork
5. Submit PR
6. Optionally delete personal version after merge

Request new skills by editing `skills/REQUESTS.md`.
