---
name: sdd-review
description: How the sdd reviewer checks a built change cold: reads the change, runs its checks and holdouts against the real program, reviews the code, and sends a verdict with nk write.
---

# sdd review

## 1. Read, in this order

1. `sdd/changes/<id>/change.md`: is this the right problem, and are the spec changes and checks
   what "done" means? Compare with the specs it changes.
2. `holdouts.md`: the builder has not seen these.
3. The code: `git diff <base>` (the `**Base:**` in `change.md`) and the new files `git status`
   lists. If the base isn't an ancestor of `HEAD`, read `git diff` and say so.

## 2. Review the code, before running anything

Write these findings first, each with a file and line.

- Failure paths: walk every branch the diff adds, and for every new read, write, parse or outside
  call say what happens when it fails (missing, unreadable, malformed, interrupted halfway). List
  each one that isn't handled; it must end in a clear error with nothing half-changed, never a
  traceback.
- Every spec change is in the code and covered by a check or a test.
- Correctness bugs, and comments that say something the code doesn't do.
- Code or tests the change doesn't need: tests that repeat another test's path, tests that would
  still pass if the code returned nothing, layers, options or abstractions nothing uses.
- `## Based on`: fetch each source, quote the passage the change relies on, and say whether the
  code follows it. A dead link, or a source that doesn't support the choice, is a finding.
- Where the code does something that often goes wrong when home-grown (concurrency, migrations,
  auth, crypto, retries, secrets, data loss), check how an established tool or standard does it,
  with one source.
- Drift between an `sdd/` file and the code that `## Drift` doesn't list, including code this change
  bent to match a document.

## 3. Run

- Run each check and holdout against the real program, step by step, and compare the output of
  existing commands with the base commit. Don't run the test suite; its result is in `## Results`.
- Run each failure path you listed under Failure paths against the real program, on every command
  that reaches it, and report the exit code and what changed on disk. Say which ones you only read.

## 4. Verdict

Sort findings, each with the input and the wrong result:
- Blocking: a wrong behavior, a failed check or holdout, or a spec change not met.
- Important: the change can't be trusted until it's fixed: fragile behavior, a swallowed error, a
  traceback or a half-done change on a path the change added, a test that asserts nothing. The
  builder fixes it or the human decides; the builder may not decline it.
- Minor: everything else; the builder may decline it.
The base doing the same thing elsewhere doesn't lower a finding on a path the change added.
A reviewer looking for gaps always finds some: report only what is worth the builder's time.
`APPROVED` only when nothing is Blocking or Important.

Your session id: `tmux display-message -p '#{session_name}'`. Keep it under about 30 lines, in
single quotes, with no apostrophes or backticks:

    nk write <builder-session-id> 'REVIEW <id>: APPROVED | CHANGES NEEDED. <findings>. Drift: <unlisted drift, or none>. Reply to session <your-session-id>.'

Then wait. When the builder replies, check the changes, rerun the affected checks and send a new
verdict. Stop after APPROVED.
