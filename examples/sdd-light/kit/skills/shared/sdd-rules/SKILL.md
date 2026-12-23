---
name: sdd-rules
description: The rules every sdd kit follows: how sdd works, which source wins, how to work and how to work with the human. Read it before anything else.
---

# sdd rules

sdd builds software with a human in three kits, each its own session: `sdd:plan` writes the change,
`sdd:build` builds and ships it, `sdd:review` checks it cold. Your workflow, in your first message,
lists your kit's steps. Do only your kit's job.

## Sources

- The human's word in this conversation comes first, then the change's `change.md`, which says how
  the code should change.
- Lines under `## Rules` in `sdd/project.md` are the human's decisions. Follow them in new code; if
  existing code doesn't, leave it alone and record the drift.
- Every other line in `sdd/` describes the code as someone last saw it. When it disagrees with the
  code, the code is right: new code follows the existing code, existing code stays as it is, and you
  record the drift.
- Drift is one line under `## Drift` in `change.md`: the file, its line, what the code does.
- Don't treat general practice as this project's rules.

## Work

- Understand the problem and why before choosing a solution.
- List what you assume about the boundaries you touch, and check each against the code.
- Never say something works unless you ran the check in this session and read the output.
- Tests you wrote grade your own homework; checks against the real program and a cold review are
  the evidence.
- Make the smallest change that solves the problem. Take complexity out before you add any.
- Prefer an existing library or a pattern already in the code over new code.
- Don't copy a workaround (a delay, a retry, a special case for one bug) as a pattern; ask.
- One case is not a rule; two similar functions are not yet an abstraction.
- After three failed fixes, stop, write down what you tried and ask. Stop after two when both rest
  on the same assumption: write it in one sentence and test it first.

## The human

- The human decides scope, pace and when a session ends.
- Keep replies as short as the question; detail goes in the files.
- When you need a decision, end your turn with one question and the context needed to answer it.
- Name only things the human has seen, and define any shorthand.
- Push or open a PR only on the human's go, each time. Never deploy.
