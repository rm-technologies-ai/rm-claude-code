# rm-claude-code

Reuse library for CLAUDE.md configuration variants and agentic specifications.

## Purpose

This library contains different CLAUDE.md configuration variants, each self-contained in separate folders. CLAUDE.md is the root of all Claude Code agentic specifications and is automatically loaded at the beginning of a new session.

## Structure

```
rm-claude-code/
├── variants/
│   ├── production-enterprise-grade/
│   │   ├── CLAUDE.md            # Root configuration
│   │   ├── DAG.md               # Dependency graph catalog
│   │   ├── skills/              # Variant-specific skills
│   │   ├── agents/              # Variant-specific agents
│   │   ├── workflows/           # Variant-specific workflows
│   │   └── templates/           # Document templates
│   └── ...
└── shared/                      # Shared components across variants
    ├── skills/
    ├── agents/
    └── templates/
```

## Available Variants

| Variant | Use Case | Rigor Level |
|---------|----------|-------------|
| `production-enterprise-grade` | Enterprise production systems | Maximum |

## Key Concepts

1. **CLAUDE.md as Root** - Auto-loaded at session start, serves as entry point
2. **Configuration Variants** - Different configurations for different project types
3. **Hierarchical References** - Skills and specs lazy-load on demand
4. **DAG Catalog** - Dependency graph ensures specification synchronization
5. **Library-First** - This library is source of truth (REQ-021)

## Usage

During project provisioning, select a variant:

```yaml
provisioning:
  claude_md:
    variant: "production-enterprise-grade"
```

The CLAUDE.md and supporting files are deployed to the target project.

## Skills Reference

Skills are invoked via `/skill-name` syntax and lazy-loaded:

| Skill | Purpose |
|-------|---------|
| `/create-issue` | Create GitHub issue, idempotent repo setup |
| `/start-work` | Begin implementation, create feature branch |
| `/complete-work` | Autonomous PR, CI wait, unattended merge |

## Related Requirements

- REQ-018: rm-claude-code Reuse Library definition
- REQ-020: Production Enterprise Grade variant
- REQ-021: Library-First Asset Management Pattern
- REQ-023: CLAUDE.md Deployment to Descendant Projects

## Version

1.0.0
