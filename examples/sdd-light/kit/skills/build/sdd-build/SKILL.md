---
name: sdd-build
description: How sdd builds an approved change task by task, commits on the change branch, records decisions and drift, and runs the local checks before review.
---

# sdd build

## 1. Before you start

- Read `sdd/changes/<id>/change.md` (never `holdouts.md`), `sdd/project.md` and
  `sdd/memory/memory.md`. State must be `approved`; if it isn't, stop and say so.
- `git status` and `git branch`. Unrelated uncommitted changes: ask before mixing work into them.
- Add `**Base:** <git rev-parse HEAD>` under the title if it isn't there; the reviewer diffs from
  it.
- Run the full test suite once for the starting state.

## 2. Task by task

1. Decide with `sdd-testing` whether the task needs a test; if it does, write it first and see it
   fail.
2. Write the code, run the tests of the code you changed, fix what you broke, refactor on green.
3. Tick the task and commit (one-line message, explicit paths).

Record as you go, in `change.md`:

- `## Decisions`: one line per choice you made without the human, with why. A change to a public
  interface, file format or schema also goes to the human now.
- `## Drift`: one line per disagreement you found between an `sdd/` file and the code.
- Work the change didn't plan: ask before doing it.

## 3. Check locally

1. Read the whole diff against each spec change and check. Remove tests `sdd-testing` rules out and
   code beyond the change.
2. Run each check, step by step, against the real program.
3. Run the full suite once.
4. Write under `## Results`, and paste into your summary to the human:

       Local checks
       - C1: <command run>: <output>: pass | fail
       - Suite: <command>: <result>
       - Beyond the change: <nothing, or the decision that covers it>

Fix any failure before going on. Set State to `built` and commit. Nothing is pushed yet.
