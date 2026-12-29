---
name: yun-spawn-worktree
description: Spawn an isolated git worktree of the project you are in so parallel work never collides. Use when the user wants to parallelize, work a task in isolation, or run one of several tickets on its own branch — or when another skill (e.g. yun-implement) needs an isolated worktree to build in. Creates $YUN_HOME/worktrees/<project>/<task>/ on its own branch.
---

# yun-spawn-worktree

Spawn an ephemeral **worktree** — a second working tree of the project's repo, on its own branch,
so parallel agents each get an isolated tree and branch instead of editing each other's. It only
creates the worktree; removing it is the caller's job once the work lands
(`git worktree remove`, or the `/yun-clean-worktree` sweep). This is the light isolation rung —
pure git, local, no sandbox — the seam a heavier execution substrate plugs in above.

## Inputs

- `<repo>` — the root of the checkout the session is open in, `git rev-parse --show-toplevel`: the
  project's clone or one of its worktrees. A repo the user or caller names wins. Neither → STOP and
  ask which repo.
- `<folder>` — `$YUN_HOME/worktrees/<project>`, written out as an absolute path. `<project>`
  resolves through `../_yun-shared/memory-convention.md` for the repo above, and `$YUN_HOME` through
  `../_yun-shared/state-convention.md`. It sits outside the repo on purpose: an agent can discover
  the rules and skills nested in the folder it has open, and would load a worktree there as a second copy.
- `<task>` — a kebab-case slug for the work; names both the worktree dir and its branch. It may
  carry slash-separated segments (`<prefix>/<ticket>-<nonce>`) so a caller spawning a whole set
  can group them under one branch namespace it can list and prune later; git takes the slashes in
  a branch name, and the worktree simply nests to match.
- `<base>` — the ref to branch from. A base the user or caller names is the base. Absent one,
  it is the repo's **mainline**, resolved by the rule in `../_yun-shared/execution-convention.md`
  (a live `develop`, else `main` or `master`, never `origin/HEAD`); none of them → STOP and ask
  for a base.

## Preconditions

Check both before creating anything:

- **`<repo>` is a full clone**, since worktrees need full history:
  `git -C <repo> rev-parse --is-shallow-repository` prints `false`. On `true`, STOP and offer
  `git -C <repo> fetch --unshallow`.
- **`<folder>` holds only this project's worktrees.** Two different repos can resolve to one
  `<project>`. Where the folder exists, list the worktrees in it, then read the `origin` of each with
  `git -C <path> remote get-url origin`:

  ```
  find "<folder>" -name node_modules -prune -o -type f -name .git -print
  ```

  Each hit is a worktree's root, except one nested under another hit: a submodule, which you skip.
  Any worktree that belongs to another project → STOP, show both remotes and ask, with no folder and no branch
  created. Compare each with `<repo>`:
  - Same host and path → the same project, whatever the protocol, the user or a `.git` ending. A
    second clone shares the folder on purpose.
  - Either one has no `origin` → the same project only when both print the same
    `git -C <path> rev-parse --path-format=absolute --git-common-dir`.
  - `not a git repository` → its repo is gone, so it proves nothing: go on, and name it in the report.

## Steps

1. **Check for collision.** If `<folder>/<task>` already exists or falls inside a worktree listed
   above, or a branch named `<task>` already exists in the repo, STOP and ask — never clobber another
   agent's worktree or branch. Done when the target path and branch name are both free.

2. **Spawn the worktree on a new branch:**
   ```
   git -C <repo> worktree add -b <task> "<folder>/<task>" <base>
   ```
   Done when `git -C <repo> worktree list` shows that path on branch `<task>`.

3. **Report.** Give the absolute path `<folder>/<task>`, its branch, and the base it was cut from.
   When the base was the mainline and `<repo>` has another branch checked out, name that branch too
   ("`<repo>` is on `<branch>`; cut from `<mainline>`"), so a human who meant to stack on it sees it
   now. Done when the caller has the path and branch.

## Cleanup

The caller's job once the work lands, not this skill's: `git -C <repo> worktree remove
"<folder>/<task>"`, or the `/yun-clean-worktree` sweep for every worktree whose work has
merged. Run `git worktree prune` BEFORE deleting a source repo, and
`git -C <repo> worktree repair <path>…` once the repo or `$YUN_HOME` moves.
