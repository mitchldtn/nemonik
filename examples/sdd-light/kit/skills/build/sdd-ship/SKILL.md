---
name: sdd-ship
description: How sdd's builder gets a built change reviewed, folds it into the specs, debriefs, and pushes and opens the PR on the human's go. sdd never deploys.
---

# sdd ship

## 1. Review

1. Your session id: `tmux display-message -p '#{session_name}'`. From the folder that holds
   `nemonik.json`, launch the reviewer in the background (`--agent codex` if you are Codex):

       nk run sdd:review --no-attach --yolo -- Review change <id>. Reply to session <your-session-id>.

2. Wait for its verdict; `nk read <reviewer-session-id>` shows how far it has got.
3. Record the round under `## Review`: findings, what you changed, what the human declined.
4. Findings: change nothing yet. Give the human each one with whether it is real (the input that
   gives a wrong result) or polish, the smallest fix, and your recommendation. Fix only what they
   approve, run the checks `sdd-testing` gives for it, and reply to the reviewer with
   `nk write <reviewer-session-id> '<what changed, what was declined>'` (single quotes, no
   apostrophes or backticks). A declined finding is settled.
5. After APPROVED, close the reviewer: `tmux kill-session -t <reviewer-session-id>`. Set State to
   `reviewed`.

## 2. Fold

1. Apply each spec change to `sdd/specs/<capability>.md`: add the requirement, replace the one with
   the same name, or delete it. A new capability gets a new file in the `sdd-files` format.
2. Move `sdd/changes/<id>/` to `sdd/changes/archive/YYYY-MM-DD-<id>/` and set State to `archived`.

## 3. Debrief

Read the archived change (not `holdouts.md`) and `git log`, then make every line true:

- `status.md`: one Recently shipped line for this change; fix every untrue line; drop Recently
  shipped lines older than two weeks; keep its sections and keep it under 100 lines.
- Bugs: for each bug found in build or review, say why it happened and which check would have
  caught it, and add that check to the living spec as a When/then line.
- Repeated corrections: a correction that came up before (in `memory.md`, `journal.md` or an earlier
  review) goes to the human as a Waiting on the human line proposing a lint rule, type or test that
  catches it, instead of another `memory.md` line.
- Decisions: is each one in `## Decisions` still right? One that should become a standing rule goes
  to the human as a Waiting on the human line.
- Specs: read each spec this change touched next to the code; fix the spec where it drifted.
- `runbook.md`: correct what this change made wrong; add a recipe if this change taught one.
- `memory.md`: a how-we-work lesson from this change (a mistake caught, an approach that worked);
  write none when nothing taught one.
- Drift from `## Drift` and the review: fix it in `status.md`, `runbook.md`, `memory.md` and the
  descriptive lines of `project.md`, in place, and list what you changed in your summary. A change
  to `## Rules` or a spec requirement goes to the human as a Waiting on the human line with the fix.
- Waiting on the human: update the line already there for the same item instead of adding another.
- `journal.md`: add `### YYYY-MM-DD: <id>`: what happened, what was learned, and one line on pace:
  can the next change move faster, the same, or slower, and why.
- README, docs or comments outside `sdd/` that are now wrong: list them for the human.

Commit the `sdd/` files on the change branch (`holdouts.md` by path, unopened).

## 4. Push

Ask the human before you push and open the PR, and wait for their go. sdd never deploys: deploying
and testing a deployed build are the human's or their team's. End with the PR link and the two or
three findings that change what happens next.
