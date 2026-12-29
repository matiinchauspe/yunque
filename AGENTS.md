# Yunque

Yunque is an agent harness: skills, shared contracts and usage rules for working on any repo, for
**Claude Code** and **Cursor** alike. This repo is where it is developed; people use it installed on
their user by `fragua install`, with the agent open in each project's own folder.

**An edit to a skill here may not be what your session runs**: Claude Code prefers an installed skill
over this checkout's. There, the edit is live only when `~/.claude/skills/yun-tdd` is a link into this
checkout, or is not there at all. Otherwise, run `./fragua install --dev <a checkout's absolute path>`
from the folder where the README's Install built `fragua`.

- That link replaces the current install or link, for every project on the machine: ask the person first.
- Link a checkout outside `$YUN_HOME/worktrees/`: `/yun-clean-worktree` can remove one that is there, and
  every project loses its skills. Before removing a linked checkout, run `./fragua install`.
- The usage rules are copied, not linked. Run it again after editing the usage region, or after adding or
  removing a skill.

## Skills

Harness skills live **once**, in `skills/yun-*/SKILL.md`.

**The harness text is tool-agnostic.** A skill declares its intent, and a contract in
`skills/_yun-shared/` resolves it to what the session has. Describe a tool by what it does. Name a
product only where the reader cannot act without the name, and keep the paths and setup of one
person's machine out.

Index of the current harness (name — when to reach for it):

| Skill | When | Invocation |
| ----- | ---- | ---------- |
| `yun-spawn-worktree` | Spawn an isolated worktree so parallel work never collides | auto |
| `yun-clean-worktree` | Sweep the worktrees — remove the merged ones, ask about the rest | user |
| `yun-write-agent-docs` | Author or edit a skill, a contract or AGENTS.md — the quality bar | auto |
| `yun-chart-course` | Chart work too big for one session as a live map of decision tickets, cleared one at a time | user |
| `yun-grill-plan` | Stress-test a plan/decision into airtight, settled decisions | auto |
| `yun-write-spec` | Synthesize a settled conversation into one durable spec document | auto |
| `yun-slice-plan` | Break an approved plan/spec into tracer-bullet tickets | auto |
| `yun-build-plan` | Build a sliced plan to completion, leaving one branch to review | user |
| `yun-implement` | When the next step is writing code — from a spec, tickets, or a described task | auto |
| `yun-tdd` | When building test-first — the red → green loop at a pre-agreed seam | auto |
| `yun-design-modules` | Design a module's interface and seam in the deep-module vocabulary | auto |
| `yun-diagnose-bug` | When an ordinary pass left a bug open, or something got slower — a red loop before any theory | auto |
| `yun-research` | Delegate reading legwork; get back a cited Markdown file | auto |
| `yun-build-prototype` | Answer a design question by building it — a hand-driven state model, or rival UI variants | auto |
| `yun-model-domain` | Pin down a project's ubiquitous language and record the ADRs behind its shape | auto |
| `yun-write-handoff` | Compact a session into a baton for the next agent | user |
| `yun-review-work` | Review a decision/plan/spec/design/skill/code with two blind adversarial reviewers | auto |
| `yun-show-me` | Re-pitch what did not land — plain words, the domain's language, the smallest view | user |
| `yun-write-pr` | Write a PR title and body that show the change: its ticket, shape, evidence, and merge danger | user |
| `yun-retro` | Retrospective on a session — candidate improvements to the harness and the target repo, by severity | user |
| `yun-scan-architecture` | Scan a codebase's hot spots for deepening opportunities — an HTML report, then grill the pick | user |
| `yun-design-factory` | Design a software factory — the tasks it runs and the services it plugs into — alongside a grill | user |
| `yun-write-wizard` | Hit a step only a human can do — credentials, CI secrets, an unfamiliar dashboard, a one-off migration | auto |
| `yun-write-readme` | Write or revise a README by project type — the front door, claiming only what the repo backs | auto |

*Invocation* maps across tools: **auto** = model-invoked (Claude) / agent-requested (Cursor);
**user** = typed by name (Claude) / slash-command menu (Cursor).

The region between the two markers is also all that a session in a project's own folder loads of this
file, so every line in it must hold there too. `scripts/usage-rules` renders it and makes one path
absolute, `skills/_yun-shared/`.

<!-- yunque:usage -->
## Using the Yunque skills

**Adversarial review.** While the `judgment-day` skill is installed, it owns the judge phrasing:
`judgment day`, `judgment-day`, `review adversarial`, `dual review`, `doble review`, `juzgar`,
`juzgá`, `que lo juzguen`. Where it is not installed, those phrases are `yun-review-work`'s.

**Bug diagnosis.** While `superpowers:systematic-debugging` is installed, it takes the first report
of an ordinary bug, and `yun-diagnose-bug` takes what a first pass leaves open: a bug that resisted
the obvious fix, a repro that will not hold still, any performance regression. Where it is not
installed, every bug is `yun-diagnose-bug`'s. The phrases `diagnosticá`, `no entiendo por qué falla`,
`está lento` and `diagnose this bug` always fire `yun-diagnose-bug` directly.

**Only the person can start these skills**, by typing the name, and your skill list may not show
them. In a session with a person, suggest the one that fits, once, and carry on. When it does the very
thing they asked for, suggest it first and wait; if they decline, do the work without it.

- `/yun-write-pr` — a PR is about to be opened, or its text rewritten.
- `/yun-write-handoff` — the session is ending with work left for another one.
- `/yun-chart-course` — work too big for one session, with its decisions still open.
- `/yun-build-plan` — the plan is sliced into tickets and ready to build. Declined → one ticket at a
  time through `yun-implement`.
- `/yun-show-me` — a second explanation did not land either.
- `/yun-clean-worktree` — merged worktrees are piling up under `$YUN_HOME/worktrees/`.
- `/yun-scan-architecture` — looking for what to refactor in a codebase.
- `/yun-design-factory` — designing agents that run a repo's tasks on their own.
- `/yun-retro` — a session is ending that showed how agents could work better.

**Contracts** sit in `skills/_yun-shared/`. Open the one that covers what you are about to do:

- `memory-convention.md` — remember or recall across sessions, also when a person asks you to
  remember something about a project → `~/memory/<project>/`. The **subject** decides the project,
  not the session: friction with a Yunque skill or contract files under `yunque`, in its `friction`
  list, whatever project you noticed it in.
- `artifact-convention.md` — publish, fetch, list or resolve tracked work: a map, a spec, a ticket →
  the session's issue tracker, else `$YUN_HOME/artifacts/<project>/<feature>/`.
- `state-convention.md` — which folder `$YUN_HOME` is. Resolve it there before the first read or
  write under it, and when someone names a relative `.yun/…` path.
- `domain-convention.md` — capture or consult a project's glossary and ADRs → the project's own
  repo, else `$YUN_HOME/domain/<project>/`.
- `flow-convention.md` — walk a map of decision tickets: which is takeable, who holds it, what runs
  unattended.
- `execution-convention.md` — run one ticket to completion, isolated, on its own named branch.
- `practice-convention.md` — write code the way the target repo already writes it.
- `control-convention.md` — tell a session observer which ticket and project this session is on.

**Worktrees** live in two zones:

- `$YUN_HOME/worktrees/<project>/<task>/`, outside the repo, is Yunque's. Spawn there through
  `yun-spawn-worktree`; `/yun-clean-worktree` sweeps it.
- An agent tool's own folder, inside the repo such as `.claude/worktrees/` or anywhere outside it, is
  that tool's. It creates and removes the worktrees there, so leave their cleanup to it unless the
  person asks you for it.

Take the project from `memory-convention.md`'s resolution, never from the folder's name: an agent tool
names its worktrees as it likes.
<!-- /yunque:usage -->

## Structure

```
yunque/
├─ AGENTS.md                 ← this file: the harness brain (cross-tool)
├─ CLAUDE.md                 → symlink to AGENTS.md (Claude Code reads this)
├─ README.md
├─ LICENSE                   ← MIT
├─ .github/CODEOWNERS        ← every path is the owner's; a collaborator's PR needs their approval
├─ assets/                   ← the Yunque mark (light/dark SVG for the README)
├─ skills/yun-*/SKILL.md      ← THE HARNESS. Canonical. Versioned.
├─ skills/_yun-shared/       ← cross-skill contracts (memory-, artifact-, state-, domain-, flow-, execution-, practice-, control-convention)
├─ lenses/                   ← a linter for the harness TEXT; `lenses/run` calibrates then measures
├─ scripts/usage-rules       ← prints the usage region of this file as plain text, or as a Cursor rule file with `--mdc`; `--skills <dir>` when the skills are installed elsewhere
├─ evals/                    ← measures BEHAVIOUR — does the skill that should fire, fire? On demand only
├─ .githooks/pre-commit      ← runs the suite and every `*-test` in `skills/` and `scripts/` over the staged tree, when it touches the harness text or scripts; without `rg` it passes in silence (`git config core.hooksPath .githooks`)
├─ .claude-plugin/plugin.json ← lets `claude --plugin-dir <this repo>` load the skills in any folder
├─ .claude/skills            → symlink to ../skills  (Claude Code discovery)
├─ .cursor/skills            → symlink to ../skills  (Cursor discovery)
└─ hooks/session-start       ← warns at session start when this checkout is behind origin/main

$YUN_HOME/                   ← working state, outside this repo
├─ artifacts/<project>/<feature>/ ← per-project ticket file fallback
├─ domain/<project>/         ← domain-model fallback when work isn't tied to a repo
├─ handoffs/                 ← session batons, retired when superseded
├─ wizards/<project>/        ← generated wizard scripts, ephemeral by default
└─ worktrees/<project>/<task>/ ← ephemeral worktrees, on demand
```

Memory has its own home, in `~/memory/<project>/`. Research notes about Yunque go in this repo's
`docs/`, which git ignores.

The domain model's real home is the target repo itself (the glossary and decision log it
already keeps, else `GLOSSARY.md` + `docs/adr/` at its root), committed with the code;
`$YUN_HOME/domain/` only catches work not tied to a repo.

## Skill naming convention

Every harness skill follows: **`yun-<verb>-<noun>`** — kebab-case, lowercase, and the
directory name must match the skill name (Agent Skills spec).

- `yun-` prefix → the skill belongs to Yunque (distinguishes it from a repo's own skills and
  from a person's other skills in autocomplete).
- After the prefix, **verb-noun** (imperative — reads like a command).
- **Leading-word exception:** a skill whose subject is a strong pretrained term may keep that
  term in place of strict verb-noun, when splitting it would cost invocation reliability —
  e.g. `yun-tdd` (the `TDD` leading word) or `yun-research`. Reach for this rarely; the default
  is verb-noun.
- Examples: `yun-spawn-worktree`, `yun-clean-worktree`, `yun-write-spec`.
