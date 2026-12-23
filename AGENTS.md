# Yunque

An umbrella workspace to work on any repo under your own harness, decoupled from any
single project. Projects are interchangeable; the harness rules. Tool-agnostic: the same
harness drives **Claude Code** and **Cursor** (both consume the open `SKILL.md` standard).

## Workspace rules

1. **ALWAYS open your agent from the workspace root.**
   Don't enter a repo and open your agent there — *bring the repo into the workspace*.
   That's the only way the `skills/` harness stays loaded and rules. If you open from
   `repos/<repo>/`, the agent loads that project's skills and NOT the harness.
   You don't go into the repo: you bring the repo into the workspace.

2. **Repos enter through the `yun-sync-repo` skill.**
   Cloned into `repos/<name>/` (gitignored), each with its own `.git`.

3. **Parallelism goes through the `yun-spawn-worktree` skill.**
   Creates ephemeral worktrees in `.worktrees/<repo>/<task>/`. NEVER inside the repo
   (avoids recursive scanning and one agent editing another's branch).

4. **Worktree cleanup:** run `git worktree prune` BEFORE deleting the source repo.
   Git stores absolute paths in the gitdir; if you move the workspace, use
   `git worktree repair`.

## Skills

Harness skills live **once** in `skills/yun-*/SKILL.md` (canonical). Both agents discover
them through relative symlinks — no duplication, no per-tool translation:

- `.claude/skills` → `../skills`  (Claude Code discovery)
- `.cursor/skills` → `../skills`  (Cursor discovery)

Index of the current harness (name — when to reach for it):

| Skill | When | Invocation |
| ----- | ---- | ---------- |
| `yun-sync-repo` | Bring an external repo into the workspace | user |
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

**Adversarial review during coexistence.** While the global `judgment-day` skill is still
installed, it owns the judge phrasing — `judgment day`, `judgment-day`, `review adversarial`,
`dual review`, `doble review`, `juzgar`, `juzgá`, `que lo juzguen` — route all of it to the
global. `yun-review-work` fires via its `auto`/offer path and its own review phrases
(`review this work`, `revisá esto`, `revisá este trabajo`), which keeps it clear of the
global's judge phrases. When the global is retired, its phrases move to `yun-review-work`.

**Bug diagnosis during coexistence.** While the global `superpowers:systematic-debugging` is
still installed, the two split by **situation**, not by phrasing. The global's English scope —
"any bug, test failure, or unexpected behavior" — reaches the first report of an ordinary bug,
so it takes that one. `yun-diagnose-bug` fires on the situations a first pass leaves open: a
bug that resisted the obvious fix, a repro that will not hold still, and any performance
regression. Its trigger phrases are its own — the Spanish surface (`diagnosticá`, `no entiendo
por qué falla`, `está lento`) and the command phrase `diagnose this bug`, none of which the
global carries — and those fire it directly, at any point, through the `auto` path it is
registered for. When the global is retired, the whole surface moves to `yun-diagnose-bug`.

Skills lean on shared, tool-agnostic contracts under `skills/_yun-shared/`. A skill declares
intent and never binds a specific tool; each contract resolves that intent to a concrete home
and degrades by its own rules, spelled out below:

- `memory-convention.md` — remember/recall across sessions (persist/recall), also when a person asks
  you to remember something about a project →
  `~/memory/<project>/`, immutable entries plus a compiled page per topic, through `buril` or by
  hand → skip; a project whose folder exists stays on the files. A capability that cannot scope to
  the resolved project is a **failed** step, and an empty recall is not proof of absence — retry
  with the shortest distinctive term. The **subject** decides the project, not the session: harness friction
  noticed mid-project files in the harness's own `friction` running list.
- `artifact-convention.md` — record tracked work in three kinds: the map an effort is charted
  onto, the spec a plan is written into, and the tickets it breaks into (publish/fetch/resolve;
  list one ticket **namespace** — decision or implementation, never both, since they are separate
  sets on independent counters, joined by the ticket **number**) →
  `$YUN_HOME/artifacts/<project>/<feature>/` (`map.md` + `spec.md` + decision tickets under
  `decisions/` + numbered implementation ticket files; the floor — publishing is a deliverable,
  so it never skips). A ticket's **framing** is the original ask and its **log** is the current
  state — append-only, on its own ladder (a per-ticket channel → a `## Log` section in the
  ticket). `resolve` appends the resolution before setting the state; `fetch` returns the two as
  distinct parts. WHETHER there is a resolution is the walking skill's call.
- `state-convention.md` — which folder `$YUN_HOME` is: the one home of working state (artifacts,
  batons, wizards, worktrees, repo-less domain files), shared by every project, checkout and worktree.
  Resolve it there before the first read or write under it, and when someone names a relative `.yun/…` path.
- `domain-convention.md` — capture/consult a project's domain model: its ubiquitous-language
  glossary and the ADRs behind its shape (capture/consult) → committed in the target repo
  (the glossary and decision log it already keeps, else `GLOSSARY.md` + `docs/adr/`) →
  `$YUN_HOME/domain/<project>/` (default layout) when there is no repo. It
  is a project deliverable, so capture never skips; consulting an absent model proceeds silently.
- `flow-convention.md` — walk a charted map: which ticket is takeable now, who holds it, at what
  pace, what runs unattended (frontier/claim/release + cadence, autonomy, auto-dispatch,
  push-right, empty-frontier).
  The plan in motion, where `artifact-convention` holds it at rest — it computes the frontier over
  that store and keeps none of its own; native tracker → file floor (single-writer, so the walk
  degrades to serial and claiming goes mute). Scoped to the **decision** walk: its walk rules key
  off a `Type:` implementation tickets do not carry, so `yun-build-plan` computes its own frontier.
- `execution-convention.md` — run one ticket to completion, isolated: the workspace it runs in and
  the loop that drives it to done (isolate/converge). Isolation degrades sandbox → worktree
  (`yun-spawn-worktree`) → single-writer inline floor, cutting the branch from an optional `base`
  the caller passes when it holds one (else the mainline: a live `develop`, else `main` or `master`,
  never `origin/HEAD`); tier 1 is any sandbox — the agent's or one the
  target repo declares — qualifying only by SHAPE, a per-ticket entry point (a whole orchestrator
  answers a different verb). Converge is a bounded loop ending on the strongest done-signal the
  ticket offers, else it parks on a human's WHAT decision, checkpoints when told, or fail-fasts.
  The run of one — it never counts (flow's) nor integrates the branch it leaves
  (`yun-build-plan`'s, which does that by cutting each run from the last one's branch);
  selection-agnostic, a dispatching skill hands it the ticket.
- `practice-convention.md` — write code the way the target repo already writes it
  (conform). Two halves: **declared** (a conventions doc, the linter and formatter
  config, the repo's own agent instructions read as evidence about form) and **inferred** (naming,
  layering, error handling, test style — taken as a by-product of the files the work already opens,
  never a sweep of the repo). Declared beats inferred, and practice governs **form** while the
  harness keeps **discipline**: the repo says what the work looks like, never whether the test gets
  written. The inferred half is a mirror — it rides memory-convention's ladder under the fixed topic
  `repo-practice`, is never promoted into the repo, and is re-reflected in place against the code
  each run opens — correcting a facet that code contradicts, adding one it settles. Read-only on the
  repo: recording a practice there is a person's deliberate act, through `domain-convention`'s
  capture or the repo's own conventions doc.
- `control-convention.md` — tell a session-observing capability who the running session is
  (announce): its ticket, its project. A capability that declared an announce command to the
  session → run it, and it labels the session that issues it; none declared → skip. A separate
  shape, checkpoint-signal, is its declaration that it will tell a run when to checkpoint. Found
  by shape, never by name. There is no file floor: the capability is the record.

## Structure

```
yunque/
├─ AGENTS.md                 ← this file: the harness brain (cross-tool)
├─ CLAUDE.md                 → symlink to AGENTS.md (Claude Code reads this)
├─ README.md
├─ LICENSE                   ← MIT
├─ .github/CODEOWNERS        ← every path is the owner's; a collaborator's PR needs their approval
├─ assets/                   ← the Yunque mark (light/dark SVG for the README)
├─ .gitignore                ← ignores /repos, /.worktrees and .yun
├─ skills/yun-*/SKILL.md      ← THE HARNESS. Canonical. Versioned. Always active.
├─ skills/_yun-shared/       ← cross-skill contracts (memory-, artifact-, state-, domain-, flow-, execution-, practice-, control-convention)
├─ lenses/                   ← a linter for the harness TEXT; `lenses/run` calibrates then measures
├─ evals/                    ← measures BEHAVIOUR — does the skill that should fire, fire? On demand only
├─ .githooks/pre-commit      ← runs the suite and every skill's `*-test` over the staged tree (`git config core.hooksPath .githooks`)
├─ .claude-plugin/plugin.json ← lets `claude --plugin-dir <this repo>` load the skills in any folder
├─ .claude/skills            → symlink to ../skills  (Claude Code discovery)
├─ .cursor/skills            → symlink to ../skills  (Cursor discovery)
├─ hooks/session-start       ← warns at session start when this checkout is behind origin/main
├─ repos/                    ← cloned projects (gitignored)
└─ .worktrees/<repo>/<task>/ ← worktrees spawned before `$YUN_HOME/worktrees/` (gitignored)

$YUN_HOME/                   ← working state, outside this repo
├─ artifacts/<project>/<feature>/ ← per-project ticket file fallback
├─ domain/<project>/         ← domain-model fallback when work isn't tied to a repo
├─ handoffs/                 ← session batons, retired when superseded
├─ wizards/<project>/        ← generated wizard scripts, ephemeral by default
└─ worktrees/<project>/<task>/ ← ephemeral worktrees, on demand
```

Memory has its own home, in `~/memory/<project>/`.

The domain model's real home is the target repo itself (the glossary and decision log it
already keeps, else `GLOSSARY.md` + `docs/adr/` at its root), committed with the code;
`$YUN_HOME/domain/` only catches work not tied to a repo.

## Skill naming convention

Every harness skill follows: **`yun-<verb>-<noun>`** — kebab-case, lowercase, and the
directory name must match the skill name (Agent Skills spec).

- `yun-` prefix → the skill belongs to the workspace harness (distinguishes it from
  a repo's own skills or global skills in autocomplete).
- After the prefix, **verb-noun** (imperative — reads like a command).
- **Leading-word exception:** a skill whose subject is a strong pretrained term may keep that
  term in place of strict verb-noun, when splitting it would cost invocation reliability —
  e.g. `yun-tdd` (the `TDD` leading word) or `yun-research`. Reach for this rarely; the default
  is verb-noun.
- Examples: `yun-sync-repo`, `yun-spawn-worktree`, `yun-clean-worktree`, `yun-list-repos`.

## What this repo versions

Only the harness: `skills/` (including `skills/_yun-shared/`), `lenses/`, `evals/`, `.githooks/`,
`AGENTS.md`, the `CLAUDE.md` symlink, `.claude-plugin/`, the `.claude/skills` and `.cursor/skills` symlinks,
`hooks/` with `.claude/settings.json` and `.cursor/hooks.json`, `README.md`, `LICENSE`,
`assets/`, `.github/CODEOWNERS` and `.gitignore`. Research notes under `docs/` stay local and are gitignored.
The projects' code (`repos/`), the older worktrees (`.worktrees/`), and the per-project artifact,
domain-model, handoff and wizard files and worktrees (`$YUN_HOME`) are NOT versioned.
