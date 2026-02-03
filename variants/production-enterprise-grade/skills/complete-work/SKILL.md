---
name: complete-work
description: Complete implementation block. Creates PR, waits for CI, merges autonomously, cleans up.
argument-hint: <issue-number>
---

# Complete Work Skill

Autonomous PR creation and unattended merge.

## Usage

```
/complete-work <issue-number>
```

## Arguments

- `<issue-number>` - GitHub issue number being resolved

## Authentication

Uses `GITHUB_PERSONAL_ACCESS_TOKEN` environment variable.

## Preconditions

- On feature branch `issue-<N>-*`
- Changes committed to branch
- Tests passing locally

## Operations

Execute in order. Autonomous unless escalation triggered.

### Step 1: Verify Branch State

Confirm on correct feature branch with commits ahead of main.

### Step 2: Push Branch

```
git push -u origin <branch>
```

### Step 3: Create Pull Request

Create PR with:
- Base: main
- Title: "Fixes #<N>: <issue-title>"
- Body: Implementation summary

Capture PR number.

### Step 4: Wait for CI (Autonomous)

Monitor CI checks. If checks:
- **Pass**: Proceed to merge
- **Fail**: Log details, comment on PR, **HALT** for review

### Step 5: Merge Pull Request

```
gh pr merge <PR> --merge --delete-branch
```

Autonomous merge - no manual approval required.

### Step 6: Validate Merge

Confirm PR state is MERGED. If not, halt with error.

### Step 7: Close Issue (Defensive)

If issue not auto-closed by PR, close explicitly.

### Step 8: Return to Main

```
git checkout main
git pull origin main
```

### Step 9: Clean Local Branch

Remove local feature branch.

### Step 10: Output

```
Issue #<N> resolved via PR #<PR>.
Branch merged and cleaned. Main is current.
```

## Escalation Points

### CI Failure (Step 4)
- PR exists with failure details
- Issue commented with blocker
- User must: fix CI issues, push, re-run `/complete-work`

## Error Handling

- Wrong branch: Halt, advise correct branch
- No commits: Halt, nothing to PR
- Push failure: Halt, report error
- Merge conflict: Halt, advise manual resolution

## Unattended Merge Pattern

This skill implements autonomous merge:
- No approval wait
- CI pass = auto-merge
- CI fail = halt only

Suitable for:
- Solo development
- Trusted CI pipelines
- Feature branches with test coverage

## Workflow Position

```
/create-issue → /start-work → [implement] → /complete-work
                                    ^              |
                                    +-- [if fail] -+
```
