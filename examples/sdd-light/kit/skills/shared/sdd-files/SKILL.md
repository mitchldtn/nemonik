---
name: sdd-files
description: Where every sdd file lives under sdd/, what each one is for, and the formats of change.md and a spec. Use before reading or writing anything under sdd/.
---

# sdd files

```
sdd/
├── project.md                         stack, commands, conventions; Rules: the human's
├── specs/<capability>.md              how the system behaves now
├── changes/<id>/change.md             one change, from plan to review
├── changes/<id>/holdouts.md           checks only the reviewer reads (optional)
├── changes/archive/YYYY-MM-DD-<id>/   finished changes
└── memory/
    ├── status.md                      current state, under 100 lines
    ├── runbook.md                     how to do recurring operational work
    ├── journal.md                     what happened, one entry per change
    └── memory.md                      how we work together
```

- `<id>`: kebab-case, named for the work. `<capability>`: kebab-case, named for a lasting behavior;
  reuse an existing name (`ls sdd/specs`).
- Only the reviewer opens `holdouts.md`.

## change.md

```markdown
# <id>

**State:** proposed | approved | built | reviewed | archived

## Why
The problem and why now, in one or two sentences.

## What changes
- One bullet per change a user can see. Mark breaking ones **BREAKING**.

## Based on
- <source with link>: what the change takes from it. Omit for routine work.

## Spec changes
### <capability>: <requirement>
The requirement as it should read after the change (SHALL), or "removed: <reason>".

## Checks
- C1: <a command or a short story run against the real program>. Pass: <...>. Fail: <...>.
  Trap: <a result that looks like a pass but isn't>.

## Assumptions
- A1: <assumption>. Checked how, or "check in build".

## Tasks
- [ ] 1 <task>. Verify: <command or observable result>.

## Decisions
## Drift
## Results
## Review
```

## specs/<capability>.md

```markdown
# <capability>
What this capability is for, in one or two sentences.

## <requirement>
The system SHALL <one behavior>.
- When <normal case>, then <observable result>.
- When <edge case>, then <observable result>.
```
