# A smaller sdd: plan, build and review kits that keep living specs in local files

sdd-light is a smaller version of the `sdd` example: three kits instead of four, one `change.md`
per change instead of a folder of documents, and no separate code review. Like `sdd`, it is adapted
from [michi](https://github.com/csepulv/michi) (assumptions, checks against the real program,
independent review, debrief and memory) and [OpenSpec](https://github.com/Fission-AI/OpenSpec)
(living capability specs, one folder per change). The kits run on Claude Code or Codex.

| Kit | Does | Writes |
|---|---|---|
| `sdd:plan` | Explores the code, asks about anything unclear, writes the change, stops for your approval, then launches build | `sdd/changes/<id>/` |
| `sdd:build` | Builds the change, checks it locally, gets it reviewed, folds it into the specs, debriefs, and opens the PR with your go | code, tests, `sdd/` |
| `sdd:review` | Checks the change cold in its own session: reads the code, then runs its checks, holdouts and failure paths against the real program | nothing (replies with `nk write`) |

The kits have the same names as `sdd`'s, so a repo uses one example or the other.

## Set up

```bash
nemonik example sdd-light
cp -R sdd-light/nemonik.json sdd-light/kit sdd-light/sdd /path/to/your/repo/
cd /path/to/your/repo
nk verify sdd:plan && nk verify sdd:build && nk verify sdd:review
```

Fill in `sdd/project.md`. Put your decisions under `## Rules`: agents follow those in new code.
Everything else in `sdd/` describes the code; when it disagrees with the code, agents follow the
code and record the drift, and debrief fixes it or asks you.

## Run a change

```bash
nk run sdd:plan -- add recurring tasks
```

1. Plan reads `sdd/`, explores the code, asks you questions one at a time and writes
   `sdd/changes/add-recurring-tasks/change.md`.
2. Reply `approved`. Plan launches build, then closes itself. In herdr or Orca, build opens in a new
   herdr tab or Orca terminal. Elsewhere it opens in a new window, which needs `new_window_command`
   ([window commands](https://docs.nemonik.io/config/#window-commands)); without it, build takes
   over your window.
3. Build works through the tasks, committing as it goes, runs the checks, then launches the review.
   It shows you each finding with a recommendation and fixes only what you approve.
4. Build updates `sdd/specs/`, archives the change and debriefs into `sdd/memory/`.
5. Build asks before it pushes and opens the PR. The kits never deploy; to add a step such as a
   deploy or a QA hand-off, edit `kit/build.md`.

Add `--agent codex` to the first command to run the chain on Codex.

## Files

| File | What it is |
|---|---|
| `nemonik.json` | The three kits. |
| `kit/*-prompt.md` | Each kit's system prompt: its role and limits (build's also how it writes code). |
| `kit/plan.md`, `build.md`, `review.md` | Each kit's workflow: the order of its steps. |
| `kit/skills/shared/` | `sdd-rules` (the rules every kit follows), `sdd-files` (the `sdd/` layout and formats), `sdd-testing` (which tests to write). |
| `kit/skills/plan/sdd-plan` | The planning steps. |
| `kit/skills/build/` | `sdd-build` (build and check locally), `sdd-ship` (review, fold, debrief, push and PR). |
| `kit/skills/review/sdd-review` | The reviewer's steps. |
| `sdd/` | Starting files to copy into your repo. |

To change the order of steps or add one, edit a kit's workflow.

## Limits

- Holdouts are written by plan. Add your own to `holdouts.md` before approving. Build is told not
  to open it but can.
- The review runs with `--yolo`, so it runs your program without permission prompts.

## Credits

Adapted from [michi](https://github.com/csepulv/michi) (Chris Sepulveda) and
[OpenSpec](https://github.com/Fission-AI/OpenSpec) (OpenSpec Contributors), both MIT. See
`NOTICE.md`.
