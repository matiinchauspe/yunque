<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/yunque-dark.svg">
  <img src="assets/yunque-light.svg" alt="Yunque" width="200">
</picture>

# Yunque

**The harness rules. Projects are interchangeable work material.**

</div>

A **project-agnostic workspace**: an umbrella directory, with its own repo, that hosts
your agent harness (skills, rules, flows) decoupled from any single project. You bring
whatever repo you want inside and work it with YOUR harness — not the other way around.

> [!IMPORTANT]
> As of 2026-12-10: 25 skills over seven shared contracts work, and the planning-to-build chain
> closes end to end. Not built yet: an unattended path for `yun-review-work`, so a dispatched run
> is reviewed before the next one is chained onto it. Fit for daily use on real projects.

## Core idea

This is dependency inversion: the project depends on the workspace, never the workspace on a
project. Projects come and go; the harness stays.

## Install

Yunque is not a package you add to a project. It's a workspace you clone, and open your
agent *inside of*.

```bash
git clone https://github.com/matiinchauspe/yunque.git
cd yunque
```

That's the whole install. The skill-discovery paths are **committed relative symlinks**, so a
clone reproduces a working harness anywhere on disk — nothing to build, register or configure:

| Path | points to | read by |
| ---- | --------- | ------- |
| `.claude/skills` | `../skills` | Claude Code |
| `.cursor/skills` | `../skills` | Cursor |
| `CLAUDE.md` | `AGENTS.md` | Claude Code |

**On Windows**, git materializes symlinks only with `core.symlinks=true` (needs Developer Mode
or an elevated shell). Without it you get plain text files containing the target path, and no
skill loads at all. Clone with `git clone -c core.symlinks=true …`.

Then the rule the whole thing rests on:

> **Open your agent from the root of this workspace** — never from inside a repo you're working on.

Open it in `repos/<project>/` and the agent loads *that project's* skills; the harness never
loads. You don't go into the repo — you bring the repo into the workspace.

To verify it took, your agent should list 25 skills prefixed `yun-`.

If you will edit the harness itself, turn on its pre-commit hook, which runs the `lenses/` suite
over the staged tree:

```bash
git config core.hooksPath .githooks
```

## How to use it (the flow)

1. Open your agent from the **root** of this workspace → the harness loads and rules.
2. **Bring a repo in:** `yun-sync-repo <url|name>` → clones into `repos/<name>/`
   (gitignored, its own `.git`).
3. **Work it with the harness.** Small and settled → `yun-implement` builds it test-first
   (`yun-tdd`), then `yun-review-work` stress-tests it. Large or foggy → plan first:
   `yun-grill-plan` → `yun-write-spec` → `yun-slice-plan`, then `yun-build-plan` walks the sliced
   tickets to done and leaves one branch to review. Too big to hold in one
   session → `yun-chart-course` charts it as a map of decisions first, then hands off to that
   planning chain.
4. **Parallelize** when you need to: `yun-spawn-worktree <repo> <task>` → an isolated agent
   in `$YUN_HOME/worktrees/<project>/<task>/` on its own branch. When done, `/yun-clean-worktree`.
5. **Hand it over.** `/yun-write-pr` writes the PR for the branch — a title led by its ticket, its
   shape, the evidence it works, how dangerous it is to merge. Ending a session mid-work → `/yun-write-handoff`
   leaves a baton for the next one.

Along the way: a bug that resisted the obvious fix → `yun-diagnose-bug`; an explanation that did
not land → `/yun-show-me`.

### Skills you type

Ten skills run only when you type them; the other fifteen fire on their own when the work
calls for them.

| Skill | When |
| ----- | ---- |
| `/yun-sync-repo` | Bring an external repo into the workspace |
| `/yun-chart-course` | Chart work too big for one session as a map of decisions |
| `/yun-build-plan` | Build a sliced plan to completion, leaving one branch to review |
| `/yun-write-handoff` | Compact a session into a baton for the next agent |
| `/yun-show-me` | Re-pitch what did not land, with the smallest view that shows it |
| `/yun-write-pr` | Write a PR title and body that show the change |
| `/yun-retro` | Run a retrospective on a session: what to improve in the harness and the repo |
| `/yun-scan-architecture` | Scan the codebase for deepening opportunities, then grill the one you pick |
| `/yun-design-factory` | Design a software factory: the tasks it runs and the services it plugs into |
| `/yun-clean-worktree` | Sweep the worktrees: remove the merged ones, ask about the rest |

## What it does

- **Plan to build, end to end** — charted → specced → sliced → built, each run cut from the
  branch the last one produced, leaving one branch for a human to review and merge.
- **Parallel work that never collides** — one worktree per task under `$YUN_HOME/worktrees/`.
- **Two blind reviewers** — `yun-review-work` stress-tests a plan, a spec or a diff before it
  lands.
- **Memory and tickets that outlive the session** — shared contracts under `skills/_yun-shared/`,
  falling back to files under `$YUN_HOME`, one folder for every checkout.
- **One harness, two agents** — Claude Code and Cursor read the same `SKILL.md` files.
- **A harness that checks itself** — `lenses/` lints its text; `evals/` measures whether each
  skill fires when it should.

## Where to go next

- [`AGENTS.md`](AGENTS.md) — the harness brain: the workspace rules and every shared contract.
- [`skills/README.md`](skills/README.md) — every skill, what it does and where it came from.
- [Next stage](skills/README.md#next-stage) — what comes next.

## Credits

The skills here are original writing, but several of them adapt patterns worked out in public by
other people. The lineage is recorded per skill in [`skills/README.md`](skills/README.md) — each
adapted skill names the work it learned from.

- **[mattpocock/skills](https://github.com/mattpocock/skills)** (MIT) — the writing bar for skills and every other agent-read document,
  and the patterns behind charting, grilling, spec-writing, slicing, implementing, TDD, diagnosing, research,
  prototyping, domain modeling, handoff, re-pitching and PR writing.
- **[humanlayer/skills](https://github.com/humanlayer/skills)** (MIT) — Dex Horthy's `show-me`,
  the visual vocabulary behind `yun-show-me` and `yun-write-pr`, and his `visual-pr`, behind the
  PR body's links, its one-sentence why and the contract view.
- **[mattpocock/sandcastle](https://github.com/mattpocock/sandcastle)** (MIT) — the frontier walk
  and isolated per-ticket execution behind `yun-build-plan` and `execution-convention`.

## License

MIT — see [LICENSE](LICENSE). Copyright (c) 2026 Matias Inchauspe.
