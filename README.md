<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/yunque-dark.svg">
  <img src="assets/yunque-light.svg" alt="Yunque" width="200">
</picture>

# Yunque

**The harness rules. Projects are interchangeable work material.**

</div>

An **agent harness for any repo**: skills, shared contracts and usage rules, installed once on your
user. You open your agent in the project you are working on, and it works that repo with YOUR
harness, not the other way around.

> [!IMPORTANT]
> As of 2026-12-28: 24 skills over eight shared contracts work, and the planning-to-build chain
> closes end to end. Not built yet: an unattended path for `yun-review-work`, so a dispatched run
> is reviewed before the next one is chained onto it. Fit for daily use on real projects.

## Core idea

This is dependency inversion: the harness knows no project, and nothing about it is committed to
yours. Projects come and go; the harness stays.

## Install

[`fragua`](https://github.com/matiinchauspe/fragua) installs it, on macOS or Linux. It has no release yet,
so build it from source, with Go 1.24:

```bash
git clone https://github.com/matiinchauspe/fragua.git
cd fragua && go build -o fragua ./cmd/fragua
./fragua install
```

With no `--version`, that installs the latest published version of Yunque:

| What | Where | Read by |
| ---- | ----- | ------- |
| the skills | `~/.claude/skills` | Claude Code and Cursor |
| the usage rules | a marked block in `~/.claude/CLAUDE.md` | Claude Code |
| the usage rules | `~/.cursor/rules/yunque.mdc`, if you have a `~/.cursor` | Cursor |

To verify it took, your agent should list 24 skills prefixed `yun-`. Claude Code may name only the
fifteen it can start by itself; the other nine show up when you type `/yun-`.

Run `./fragua install` again to update, and `./fragua uninstall` to take it all off. Keep the binary:
it is what uninstalls.

## Develop Yunque

In a folder of its own, outside `fragua`'s:

```bash
git clone https://github.com/matiinchauspe/yunque.git
cd yunque
git config core.hooksPath .githooks
```

The last line turns on the pre-commit hook: when a commit touches the harness text or its scripts, it
runs the `lenses/` suite and the scripts' tests over the staged tree. It needs `rg`, and passes in
silence without it.

With Yunque installed, Claude Code runs the installed skills even inside this clone. To run your
edits instead, link the install to it with the `fragua` you built:
`./fragua install --dev <absolute path to the clone>`. Run it again after you add or remove a skill or
change the usage rules, and run `./fragua install` before you delete the clone.

**On Windows**, clone with `git clone -c core.symlinks=true …`: `CLAUDE.md`, `.claude/skills` and
`.cursor/skills` are symlinks, and without that setting (which needs Developer Mode or an elevated
shell) git writes plain text files in their place.

## How to use it (the flow)

1. **Open your agent in your project's folder.** A full clone, not a `--depth` one: worktrees need the
   whole history.
2. **Work it with the harness.** Small and settled → `yun-implement` builds it test-first
   (`yun-tdd`), then `yun-review-work` stress-tests it. Large or foggy → plan first:
   `yun-grill-plan` → `yun-write-spec` → `yun-slice-plan`, then `yun-build-plan` walks the sliced
   tickets to done and leaves one branch to review. Too big to hold in one
   session → `yun-chart-course` charts it as a map of decisions first, then hands off to that
   planning chain.
3. **Parallelize** when you need to: `yun-spawn-worktree` → a worktree of the project on its own
   branch, in `$YUN_HOME/worktrees/<project>/<task>/`. `$YUN_HOME` is the folder of Yunque's working
   state, `~/.yun` unless you set it. When done, `/yun-clean-worktree`.
4. **Hand it over.** `/yun-write-pr` writes the PR for the branch — a title led by its ticket, its
   shape, the evidence it works, how dangerous it is to merge. Ending a session mid-work → `/yun-write-handoff`
   leaves a baton for the next one.

Along the way: a bug that resisted the obvious fix → `yun-diagnose-bug`; an explanation that did
not land → `/yun-show-me`.

### Skills you type

Nine skills run only when you type them; the other fifteen fire on their own when the work
calls for them.

| Skill | When |
| ----- | ---- |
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

- [`AGENTS.md`](AGENTS.md) — the harness brain: the usage rules, every shared contract and how the repo is laid out.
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
