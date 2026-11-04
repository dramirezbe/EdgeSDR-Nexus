# .agents/ — Project Agent Configuration

This directory contains project-specific AI agent resources for EdgeSDR-Nexus.

## Structure

```
.agents/
├── skills/          # Project-specific skills (local to this repo)
├── context.md       # Project context summary for agents
└── README.md        # This file
```

## Global vs Project Skills

| Scope | Location | Use for |
|-------|----------|---------|
| Global | `~/.agents/skills/` | Skills reused across repos |
| Project | `.agents/skills/` | Skills specific to EdgeSDR-Nexus |

## Current Project Skills

| Skill | Trigger | Purpose |
|-------|---------|---------|
| *(none yet)* | — | Add project-specific skills here |

See `~/.agents/skills/project-scaffold/` for the cross-repo scaffold skill.
