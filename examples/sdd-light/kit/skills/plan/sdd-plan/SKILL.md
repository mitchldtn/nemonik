---
name: sdd-plan
description: How sdd turns a request into an approved sdd/changes/<id>/change.md: read, explore, ask, write the change and its checks, get the human's approval, launch build.
---

# sdd plan

## 1. Read

- `sdd/project.md`, `sdd/memory/status.md`, `sdd/memory/memory.md`, and `ls sdd/specs`. Read the
  `runbook.md` section a recipe the change needs (deploy, release, test setup).
- `sdd/project.md` still the empty template: ask the human for each part and fill it in.
- A change for this request already exists: ask whether to continue it or start a new one.

## 2. Understand and explore

- Vague request: ask what the human wants and why before anything else.
- Read the code the change touches, its tests and the patterns nearby. Read every spec it could
  change, in full. Read only: plan writes nothing outside `sdd/`.
- Check each `sdd/` line the change relies on against that code. A described line the code
  contradicts: record it under `## Drift`. A `## Rules` line the code doesn't follow: ask the
  human whether this change applies it.
- When the change isn't routine, look up how established tools or standards solve it, and write
  each source under `## Based on` with what the change takes from it.

## 3. Ask

- Ask about anything with two reasonable answers that changes scope, behavior or a check. Decide
  small details yourself and list them as assumptions.
- One question at a time, at the end of your turn.

## 4. Write `sdd/changes/<id>/change.md`

Use the format in `sdd-files`.

- Spec changes: only behavior a user or another system can see; no class names or libraries.
  Give each requirement a When/then line for the normal case and one for each edge a user can
  hit: nothing to act on, exactly one, missing or malformed input. For each file or input the
  change reads or writes, add a When/then line for when it is missing, unreadable or malformed:
  a clear error and nothing half-changed.
- Edges: walk the change through the moments it can meet: nothing, one and many; month and year
  ends, time zones and clock changes; a failed or interrupted write; two runs at once; data written
  by an older version. Each one that applies gets a When/then line or a check.
- A behavior a user would notice with two reasonable answers (what a month end does, whether a
  delete can be undone, what an old file becomes) is the human's: ask, one at a time; don't settle
  it as an assumption.
- Name the existing behavior the change must leave alone (other commands' output, the file format,
  error messages) and give it a check.
- Checks: each one runs against the real program and has a pass, a fail and the trap. Write it as
  the few commands a person would type, not a script. A change that only touches one part needs
  commands; a change that crosses parts gets one to three short stories (someone doing something
  for a reason), and the human co-designs them.
- Holdouts: at least one check in `holdouts.md` for every change, two for a change that crosses
  parts, aimed at the shortcuts a builder takes (tests that always pass, the easy half done, output
  that reads well and is wrong). Base each one on behavior you read in the code or saw by running
  the program; a holdout that expects behavior the code doesn't have checks nothing. Tell the
  human they can add their own.
- Tasks: small, in dependency order, each with a Verify that is a command or an observable result,
  never a test name. Leave which tests to write to build.
- Before asking for approval: every check can be run as the tasks leave the code; no placeholders.

## 5. Approval

Tell the human the id, what changes and any open question, and ask them to read `change.md` and
reply "approved" or with changes. Then stop.

## 6. On "approved"

1. Set State to `approved`.
2. Launch build from the folder that holds `nemonik.json`: `nk run sdd:build --new -- <id>`, with
   `--agent codex` if you are Codex. If `--new` fails for lack of `new_window_command`, run it
   without `--new`.
3. Once it started, end this session, unless the human asked to keep it:

       tmux kill-session -t "$TMUX_PANE"
