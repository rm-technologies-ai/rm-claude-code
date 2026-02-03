# CLAUDE.md - rm-claude-code Library

> Reuse library for CLAUDE.md configuration variants and agentic specifications.

## Purpose

This is the **rm-claude-code** reuse library - the source of truth for:
- CLAUDE.md configuration variants
- Agentic skill specifications
- Agent definitions
- Workflow templates
- DAG dependency catalogs

## Library-First Pattern

Per REQ-021, this library is the **source of truth**:
- All CLAUDE.md variants live here first
- Skills, agents, workflows are defined here
- Descendant projects receive copies during provisioning
- Updates flow: library → projects (not reverse)

## Structure

```
rm-claude-code/
├── variants/                    # Configuration variants
│   └── production-enterprise-grade/
│       ├── CLAUDE.md           # Variant root config
│       ├── DAG.md              # Dependency catalog
│       ├── skills/             # Skill specifications
│       ├── agents/             # Agent definitions
│       ├── workflows/          # Workflow specs
│       └── templates/          # Document templates
└── shared/                     # Cross-variant components
```

## Available Variants

| Variant | Description |
|---------|-------------|
| `production-enterprise-grade` | Maximum rigor, enterprise standards |

## Working with This Library

### Adding a New Skill

1. Create skill folder: `variants/<variant>/skills/<skill-name>/`
2. Add `SKILL.md` with frontmatter and specification
3. Update `DAG.md` with new dependency
4. Test skill invocation

### Adding a New Variant

1. Create variant folder: `variants/<variant-name>/`
2. Compose CLAUDE.md from prompt segments
3. Create DAG.md dependency catalog
4. Copy or reference shared components

## Related Requirements

- REQ-018: rm-claude-code definition
- REQ-020: Production Enterprise Grade variant
- REQ-021: Library-First Asset Management
- REQ-022: Prompt Segments Database
- REQ-023: CLAUDE.md Deployment

## Feedback Loop Rules

- **Git:** Use `git` commands, not GUI
- **Skills:** Update DAG.md when adding/modifying skills
- **Variants:** Test composition before commit
