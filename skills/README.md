# Skills — The harness

This is where the workspace harness lives. These skills are **always active** when you
open your agent from the workspace root, and they rule over any repo you bring in.

## Naming convention

Every harness skill follows `yun-<verb>-<noun>` (kebab-case). The `yun-` prefix marks it
as part of the workspace harness. See `AGENTS.md` for the full rule.

## Skills

- `yun-sync-repo/` — brings a repo into the workspace (clones into `repos/<name>/`).
- `yun-spawn-worktree/` — spawns an ephemeral git worktree of the project's repo on its own branch
  (`$YUN_HOME/worktrees/<project>/<task>/`), so parallel agents never collide. The light isolation rung —
  creates only; the caller tears it down.
- `yun-clean-worktree/` — the teardown half of `yun-spawn-worktree`, run by hand: removes every
  worktree whose work is merged (its PR reads MERGED, or its own commits are in the
  mainline) and asks about each one that is not. Removes workspaces, never branches.
- `yun-write-agent-docs/` — the quality bar for any document an agent reads here: a skill, a
  `_yun-shared/` contract, `AGENTS.md`, `skills/README.md` (context pointers, information hierarchy,
  pruning and the cache rule, failure modes), opening on a recall of the `friction` topic and
  closing on the index sync. `SKILL-MECHANICS.md` holds the skill-only part: naming and home,
  invocation, splitting by invocation, router skills. Adapted from Matt Pocock's `writing-for-agents`.
- `yun-chart-course/` — charts an effort too big for one session as a live map of decision
  tickets, cleared one at a time until the way to the destination is clear. Adapted from Matt
  Pocock's `wayfinder`.
- `yun-grill-plan/` — relentless one-question-at-a-time interview that front-loads the open
  decisions into an airtight spec, recalling prior decisions before asking; in a domain plan it
  runs `yun-model-domain`'s reflexes alongside, sharpening and capturing the ubiquitous
  language as terms resolve. Adapted from Matt Pocock's `grilling` + `grill-with-docs`.
- `yun-write-spec/` — synthesizes a large task's settled decisions into one durable spec
  document (no interview), published through the artifact convention. Adapted from Matt
  Pocock's `to-spec`.
- `yun-slice-plan/` — breaks an approved plan or spec into tracer-bullet vertical slices —
  tickets that each cut a complete path through every layer and declare their blocking edges,
  published through the artifact convention. Adapted from Matt Pocock's `to-tickets`.
- `yun-build-plan/` — the orchestrator: walks a sliced plan's implementation frontier, dispatches
  each ticket to an isolated run behind a whole-tree gate, and leaves ONE branch for a human to
  review. Serial, so it cuts each run from the branch the last one produced: the chain integrates
  by construction, the final branch already holds every ticket, and **the walk writes to git only
  to commit a run a human approved** in an attended walk — unattended, every git command it runs is
  a read. It also **keeps no state of its own**: each pass
  re-derives the chain's tip and its skip set from the `aw/<slug>/` branch namespace and the ticket
  statuses, so every pass is a resume, and deleting a failed run's branch is how a human retries it.
  `LIMITS.md` declares what the mechanism does not guarantee. Adapted from Matt Pocock's
  `parallel-planner` sandcastle template, minus its merge phase, which only exists because that
  template fans out — its frontier counts file overlap as a blocking edge where ours counts only
  declared dependencies.
- `yun-implement/` — the execution tail: builds a small task in code, or the last step of the
  heavy flow, test-first at the agreed seams, then review and commit. A magnitude guard routes
  large or unsettled work back to planning. Adapted from Matt Pocock's `implement`.
- `yun-tdd/` — the red → green loop: a failing test at a pre-agreed seam, then only enough
  code to pass it, refactor once green. Adapted from Matt Pocock's `tdd`.
- `yun-design-modules/` — the deep-module vocabulary (module, interface, depth, seam, adapter,
  leverage, locality) and its principles, a reference other skills consult. `DEEPENING.md` holds
  the dependency categories and replace-don't-layer testing; `DESIGN-IT-TWICE.md` the parallel
  sub-agent pattern for rival interfaces. Adapted from Matt Pocock's `codebase-design`.
- `yun-diagnose-bug/` — the repair path: build a tight loop that goes red on the bug before
  theorising, minimise the repro, rank falsifiable hypotheses, instrument, then fix through
  `yun-tdd` and persist the cause. `LOOPS.md` holds the eleven routes to a red loop. Adapted
  from Matt Pocock's `diagnosing-bugs`.
- `yun-research/` — delegates reading legwork to a background agent; leaves a cited Markdown
  file in the repo and persists a digest. Adapted from Matt Pocock's `research`.
- `yun-build-prototype/` — answers a design question by building it: a hand-driven state model,
  or rival UI variants side by side, thrown away once it has ruled. Adapted from Matt Pocock's
  `prototype`.
- `yun-model-domain/` — builds and sharpens a project's domain model: a ubiquitous-language
  glossary (the repo's own, else `GLOSSARY.md`) and one-paragraph ADRs, captured through the
  domain convention. It
  also receives architectural decisions handed over by the skills that produce them —
  `yun-chart-course`, `yun-grill-plan`, `yun-build-prototype` and `yun-scan-architecture` — and owns whether each
  qualifies for an ADR. Adapted from Matt Pocock's `domain-modeling`.
- `yun-write-handoff/` — compacts a session into a disposable baton for the next agent:
  labelled pointers into durable memory plus the live delta. Adapted from Matt Pocock's `handoff`.
- `yun-review-work/` — runs two blind independent reviewers over a decision, plan, spec,
  design, skill, or code change, synthesizes their verdict and, on the user's go-ahead, fixes
  and re-reviews to convergence. Distilled from the global `judgment-day` skill.
- `yun-show-me/` — re-pitches what did not land: a little context, Simplified Technical English
  in the domain's own terms, and the smallest view that shows it, closing on the point in one
  refutable sentence. `VISUALS.md` holds the visual vocabulary `yun-write-pr` reads too. Adapted
  from Matt Pocock's `wait-what` and Dex Horthy's `show-me`.
- `yun-write-pr/` — writes a PR a reviewer can merge from: a title led by the tracker ID when
  there is one, the change's shape, evidence as a before and an after (saying so when nothing was
  run), and the merge danger as a door and a blast radius, inside the repo's own PR form. Adapted from Matt Pocock's `pr`.
- `yun-retro/` — a retrospective on a session: reads its transcript, weighs Matt's seven categories
  (navigation, automated checks, coding standards, AGENTS.md bloat, tool economy, no-ops,
  information access) over two layers, the harness and the target repo, and presents candidates by
  severity. Files only what the user accepts — harness candidates to `friction`, repo candidates
  handed to a person. Adapted from Matt Pocock's `retro`.
- `yun-scan-architecture/` — scans a codebase's hot spots for deepening opportunities in
  `yun-design-modules`' vocabulary, presents them as an HTML report outside the repo, then grills
  the candidate the user picks. `HTML-REPORT.md` holds the scaffold and diagram patterns. Adapted
  from Matt Pocock's `improve-codebase-architecture`.
- `yun-design-factory/` — the language for designing a software factory: tasks, triggers, runs
  and runners, the services they plug into, the three brakes, and five questions per task. Each
  example task names the harness skill that carries its body; the four slot surveys map the market.
  Adapted from Matt Pocock's `software-factory`.
- `yun-write-wizard/` — generates a bash wizard for a manual procedure only a human can do: it
  opens each URL, says what to click and copy, captures the value, and writes it to `.env` or
  the CI's secret store. Written to `$YUN_HOME/wizards/<project>/<slug>.sh`, ephemeral by default,
  committed to the repo's `scripts/` only when the user asks; a dispatched run with no human
  stops and reports the manual step instead of authoring one left waiting. `template.sh` holds
  the stage library. Adapted from Matt Pocock's `wizard`.
- `yun-write-readme/` — writes or revises a README as the project's front door: it reads the
  project type from repo evidence, fills a fixed spine of jobs (identity, pitch, status, first
  result, routing, contributing, license), keeps each section inside its Diátaxis cell, and
  claims only what the repo backs — no license without a license file, no link its reader cannot
  open, one dated status alert instead of a label. `TYPES.md` holds the slots each type earns,
  `REVISING.md` the audit-then-edit path for a README already there, and `VERIFYING.md` the run
  of the first-result commands in a temp copy, reporting what it cannot run as unverified.

## Shared contracts

- `_yun-shared/memory-convention.md` — how any skill remembers or recalls without naming a
  memory tool, and where a person's own request to remember goes: declare intent, degrade from an
  available capability **that can actually scope to the project** → per-project files under `~/memory/<project>/`, through `buril` or by hand
  (sticky once the folder exists) → skip. An empty recall is
  not proof of absence — retry with the shortest distinctive term. The subject
  decides the project, so harness friction found mid-project lands on the harness's `friction`
  running list instead of the project's.
- `_yun-shared/artifact-convention.md` — how any skill records tracked work in three kinds (the map
  an effort is charted onto, the spec a plan is written into, the tickets it is sliced into)
  without naming a tracker: declare intent, degrade from an available capability → per-project
  files under `$YUN_HOME/artifacts/<project>/<feature>/` (the floor — publishing never skips), and
  `resolve` moves one ticket to a terminal state, first appending the resolution that earned it.
  `list` takes a ticket **namespace** — decision or implementation — since the two are separate
  sets on independent counters, and the ticket **number** is the join key its blocking edges
  name. A ticket's **framing** is the original ask and its **log** is the current state, on its
  own ladder (a per-ticket channel → a `## Log` section), so `fetch` returns the two as distinct
  parts.
- `_yun-shared/state-convention.md` — which folder `$YUN_HOME` is: the one home of working state
  (artifacts, batons, wizards, worktrees, repo-less domain files), shared by every project and checkout.
- `_yun-shared/domain-convention.md` — how any skill captures or consults a project's domain
  model (glossary + ADRs) without naming a tool: committed in the target repo, with an
  `$YUN_HOME/domain/<project>/` fallback for repo-less work; capture never skips, consult degrades
  silently.
- `_yun-shared/flow-convention.md` — how any skill walks a charted map without naming a tracker:
  the frontier (takeable tickets), claim/release (concurrency), and the walk rules (cadence,
  autonomy, research auto-dispatch, push-right, empty-frontier). The plan in motion, over the store
  `artifact-convention` holds at rest; native tracker → single-writer file floor. Scoped to the
  decision walk — `yun-build-plan` computes its own frontier over implementation tickets.
- `_yun-shared/execution-convention.md` — how any skill runs one ticket to completion without naming a
  runtime: isolate (always a named branch, cut from an optional `base` a caller passes when it
  holds one, degrading a per-ticket sandbox → worktree → single-writer inline floor, every rung
  leaving that branch as a ref in the host repo) and converge
  (a bounded loop to the strongest done-signal the ticket offers, else it parks on a human's WHAT
  decision, checkpoints when told, or fail-fasts). The run of one — selection-agnostic, never
  counts (flow's) nor integrates the branch it leaves (`yun-build-plan`'s, which does that by
  cutting each run from the last one's branch). Grounded in Matt Pocock's `sandcastle`.
- `_yun-shared/practice-convention.md` — how any skill writes code the way the target repo already
  writes it: one intent, conform — the **declared** half (a conventions doc, the linter and
  formatter config, the repo's own agent instructions read as evidence about form) outranking the
  **inferred** half (naming, layering, error handling, test style, taken as a by-product of the
  files the work already opens). Practice governs form while the harness keeps discipline: the repo
  says what the work looks like, never whether the test gets written. Read-only on the repo — the
  digest is a mirror, never promoted into it, and re-reflected in place against the code each run
  opens — corrected where that code contradicts a facet, sharpened where it settles a missing one.
  No upstream counterpart: Matt's `implement` reads no repo conventions and his
  `codebase-design` is a portable vocabulary rather than reconnaissance, so this one is written from
  scratch.
- `_yun-shared/control-convention.md` — how any skill tells a session-observing capability who the
  running session is, without naming it: one intent, announce. A capability that declared an
  announce command to the session → run it, labeling the session that issues it; none declared →
  skip. A second, separate shape, checkpoint-signal, is its declaration that it will tell a run when
  to checkpoint and end. No file floor, since the capability is the record. No upstream counterpart.

## Next stage

- An unattended path for `yun-review-work` — bounded to one pass, so a dispatched run can be
  reviewed before the next run is chained onto it instead of only at the end.

**Evaluated and parked** — a merge-conflict skill. The exposure is real and stated in
`yun-build-plan/LIMITS.md`: nothing inside a serial walk can conflict, but the merge *out* of one
is an ordinary merge with none of those guarantees. Parked all the same. Its generic half is
behaviour the agent already has, and its harness-specific half — that resolving a conflict voids
the walk's green, since the walk never re-baselines — is two sentences belonging in that skill's
limits rather than a skill of its own. Letting the walk fan out instead would need the
planning-time disjointness our frontier does not give it. Revisit when a real merge lands badly.
