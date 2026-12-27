---
name: yun-clean-worktree
description: Sweep every project's worktrees — remove the ones whose work is merged, and ask about each one that is not.
disable-model-invocation: true
---

# yun-clean-worktree

The teardown half of `yun-spawn-worktree`. What is **merged** goes without asking; what is not stays
unless the human says otherwise. It removes **workspaces, never refs**: every branch stands.

It covers every project's worktrees, from whichever folder the session is open in, and only those
under `<root>`: `$YUN_HOME/worktrees`, written out as an absolute path
(`../_yun-shared/state-convention.md`). A worktree anywhere else, even one of the same repo, gets no
row and no mention.

## Merged

A worktree is **merged** when either proof holds for its branch. Anything else is unmerged.

- **A — the forge.** The branch's PR reads MERGED:
  `gh pr list --head <branch> --state merged` run from the worktree. This proof covers squash and
  rebase merges, whose commits never reach the mainline.
- **B — git.** The branch has at least one commit of its own, and every one of them is in the
  repo's **mainline**, resolved by the rule in `../_yun-shared/execution-convention.md`, without
  fetching. Its own commits start where the branch was created: the oldest entry of
  `git reflog show <branch>` ("Created from …"). A tip still at that commit has none — that is a
  worktree whose work is all uncommitted, and it is unmerged. Without that "Created from" entry,
  B cannot be shown, and the worktree is unmerged.

A stale mainline ref or an unreachable forge can only turn a merged worktree into an
unmerged one, which gets asked about.

Three worktrees count as unmerged even with a proof: the one this session is open in, one that is
**in use**, and one with another worktree inside it, which the removal would delete too.

A worktree is **in use** when any of these holds:

- A file in it changed within the last hour.
- A running process has a path inside it: as its working directory or an open file
  (`lsof +D <path>` prints it; its exit code says nothing), or in its command (`ps -axww`), your
  own check aside.
- It is a **chained link** — a walk's branch (step 1) whose ticket is resolved — and another
  implementation ticket of its feature is open: the walk may still work from it with no process
  there. A walk's branch recorded as "no ticket" counts too, since nothing shows its walk ended.

## Steps

1. **Inventory.** List the worktrees:

   ```
   find "<root>" -name node_modules -prune -o -type f -name .git -print
   ```

   Each hit is a worktree's root, `<path>`. A hit inside another hit is only a fact about the outer
   one, never a row or a question of its own: when the path in its `.git` file ends in
   `worktrees/<name>`, a worktree, of any repo, that makes the outer one unmerged; else a submodule.

   The owning `<repo>` is what `git -C <path> rev-parse --path-format=absolute --git-common-dir`
   prints. When that says `not a git repository`, the worktree is an **orphan**: record it with the
   repo its `.git` file names, and leave it alone. Leave alone one that
   `git -C <repo> worktree list --porcelain` marks `locked` too, and record the lock's reason.

   For each of the others, record: path, branch, the PR state (MERGED, OPEN, CLOSED or none), whether
   proof A or B holds, the uncommitted files (`git status --porcelain`), its size, and its **age**.
   Age is the time since the later of two dates: the tip commit, and the newest mtime among its
   uncommitted files. Record too:
   - **Its ticket.** A branch a walk cut (`<prefix>/<feature>/<NN>-<nonce>`) names its feature and
     ticket number, and the folder under `<root>` names its project: `fetch` that implementation
     ticket through `../_yun-shared/artifact-convention.md`. A branch carrying the tracker's own id
     instead (`<user>/<id>-<slug>`) is looked up by that id through the same tracker capability.
     Record the ticket's state and, when it is a child, its parent's; for a walk's branch, also
     whether `list` shows another implementation ticket of its feature open. A ticket the contract
     reports unreachable, or a branch naming none, is recorded as "no ticket": that `fetch` stop ends
     this one lookup, never the sweep.
   - **Whether it is in use**, and by what.
   - **Whether its commits exist only here**, for a row with no proof. No remote branch contains
     its tip (`git branch -r --contains <tip>` is empty).

   Done when every hit is a row, an orphan, locked or inside another worktree. No hit, or no
   `<root>` → report that there is nothing to sweep, and end.

2. **Remove the merged ones.** In one command: `git -C <repo> worktree remove --force <path>` for
   each merged row. Uncommitted and ignored files go with it, because its work is already merged.
   Then delete the directories under `<root>` this left empty — a directory holding only `.DS_Store`
   counts as empty. A removal the environment holds for the human is theirs to release: hand back that
   one command, or the id its refusal names, and go on to step 3. Done when no merged row is still
   registered, or the human holds the one action that removes them all.

3. **Ask about the unmerged ones, oldest first, one at a time.** Show the path, branch, age, PR
   state, the proof when one holds, size, its ticket's state, and the uncommitted files, listed when
   there are any. Warn when it is in use, saying by what, when another worktree is inside it, naming
   that one and its uncommitted files, and when its commits exist only here — the branch survives the
   removal, but a lost disk takes it.
   Recommend delete or keep, with the reason: a worktree in use, or whose uncommitted files are the
   only copy of its work, is a keep. Once no implementation ticket of the feature is open, the
   newest chained link, whose branch holds the other resolved ones, is a keep too while no proof
   holds: a human runs the finished work there before merging it. An older one is then a delete,
   since the newest contains it, unless a reason above keeps it.
   Then ask: delete it or keep it. On delete, remove it as in step 2. When another worktree is
   inside it, end that same command with `&& git -C <its repo> worktree prune` for that one: its
   registration outlives its folder and keeps its branch from being checked out again.
   Done when every unmerged row has the human's answer.

4. **Report.** Four lists: removed as merged (with the proof and any uncommitted files
   discarded), held for the human (merged, or deleted on their answer), removed by the human's
   answer, and kept. Add the orphans, the locked ones, the space freed, and every branch recorded as
   existing only here. Done when every row from step 1 sits on exactly one list.
