---
name: save-state
description: Persist session state to BMAD artifacts. Updates workflow status, completed activities, and session recovery info. Deprecates .claude/context/ files.
argument-hint: [--verbose]
---

# Save State Skill

Persist session state to BMAD workflow artifacts.

## Usage

```
/save-state [options]
```

## Options

- `--verbose` - Show detailed output of all updates made

## How It Works

Instead of creating timestamped context files, this skill updates BMAD state management artifacts directly.

### Target Artifacts

| Artifact | Path | Purpose |
|----------|------|---------|
| Project State | `_bmad-output/project-state-*.md` | Workflow status, recovery info |
| PRD | `_bmad-output/prd-*.md` | Requirements (if new ones captured) |
| CLAUDE.md | `CLAUDE.md` | Feedback loop rules (if new patterns) |

## Operations

Execute in order.

### Step 1: Identify Unsaved State

Scan current session for:
- New requirements discussed but not documented
- Errors encountered and their resolutions
- Memory patterns discovered
- Workflow transitions
- Files created/modified/deleted

### Step 2: Update Project State File

**Location**: `_bmad-output/project-state-<project-name>.md`

#### Update BMAD Workflow Status

```yaml
current_phase: <current phase>
current_step: <what was just completed>
next_step: <what comes next>
blockers: [<any blockers identified>]
operational_mode: <current mode>
```

#### Add to Completed Activities

Append checkbox items for today's date:

```markdown
### YYYY-MM-DD

- [x] <activity 1 description>
- [x] <activity 2 description>
- [x] <activity N description>
```

#### Update Session Recovery Information

```yaml
last_agent: <agent name if applicable>
last_activity: <brief activity identifier>
last_artifact: <last artifact modified>
recovery_point: <where to resume>
operational_mode: <current mode>
context_files:
  - <list of relevant context files>
```

#### Update Next Actions

Replace or update the Next Actions section:

```markdown
## Next Actions

1. <next action 1>
2. <next action 2>
...
```

### Step 3: Persist Requirements (If Any)

If new requirements were discussed:
1. Add to PRD with proper REQ-XXX ID
2. Include acceptance criteria
3. Include TDD test criteria
4. Log in requirement_changes table (if database available)

### Step 4: Persist Feedback Rules (If Any)

If new patterns/corrections discovered:
1. Add to CLAUDE.md Feedback Loop Rules section
2. Add to memory via memory_add() if MCP available

### Step 5: Update Version

Increment project state version in footer:

```yaml
version: X.Y.Z  # Increment patch for saves
last_updated: YYYY-MM-DD
```

### Step 6: Output Summary

```markdown
## State Saved

**Project State**: _bmad-output/project-state-<name>.md (v1.2.3)

### Updates Made
- Workflow status: <phase> → <step>
- Activities added: <N> items
- Next actions: <N> items
- Requirements: <N> new (REQ-XXX to REQ-YYY)
- Feedback rules: <N> new

### Recovery Point
```yaml
recovery_point: <identifier>
next_step: <what to do next>
```

Ready to resume with `/load-state`
```

## What Gets Captured

| Category | Captured In | Notes |
|----------|-------------|-------|
| Workflow status | Project State YAML | Phase, step, blockers |
| Completed work | Completed Activities | Checkbox items |
| Next steps | Next Actions | Numbered list |
| Recovery info | Session Recovery YAML | Agent, artifact, point |
| Requirements | PRD | Only if new REQ discussed |
| Patterns | CLAUDE.md | Only if new feedback rules |
| Errors | Completed Activities | As resolved items |

## Deprecation Notice

**Deprecated**: `.claude/context/` timestamped files

The following are no longer used:
- `.claude/context/*.md` files
- `.claude/templates/context-template.md`

All state now lives in BMAD artifacts which provide:
- Single source of truth
- Structured workflow tracking
- Better recovery semantics
- Integration with BMAD method

## Migration

If legacy `.claude/context/` files exist:
1. Review for any unrecorded information
2. Transfer relevant items to BMAD artifacts
3. Archive or delete `.claude/context/` directory

## Integration

### With /load-state
```
/save-state → Updates _bmad-output/project-state-*.md
(exit)

/load-state → Reads from _bmad-output/project-state-*.md
```

### With Database (Optional)
If SQLite database available (`.data/factory.db`):
- Log state changes to project_state table
- Track requirement changes

## References

@_bmad-output/project-state-*.md
@_bmad-output/prd-*.md
@CLAUDE.md
@.claude/skills/load-state/SKILL.md
