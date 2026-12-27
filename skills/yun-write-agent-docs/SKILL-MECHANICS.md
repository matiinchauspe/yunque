# Skill mechanics

The skill-only branch of [`yun-write-agent-docs`](SKILL.md): what changes when the document is a skill — its naming and home, its frontmatter, the invocation choice, splitting by invocation, and router skills. Everything else about writing it is the reference in `SKILL.md`.

## Naming and home

The directory name must match the skill `name`. Where the skill lives decides the rest:

- **Yunque's own repo** → the `yun-<verb>-<noun>` convention in its `AGENTS.md`, in `skills/`.
- **Any other repo** → the naming it declares, else the one its skills share, else plain kebab-case; in the folder that holds its skills, else the one your agent loads a project's skills from.
- **No repo, a personal skill** → the naming its neighbours share, the `yun-` ones aside, else plain kebab-case; in the user-level folder your agent loads skills from.

## Invocation

Two choices, trading different costs:

- A **model-invoked** skill keeps a **description**, so the agent can fire it autonomously _and_ other skills can reach it (you can still type its name too). The description is the skill's top-level **context pointer**, kept loaded at all times, so it contributes to **context load** every turn. Mechanics: omit `disable-model-invocation`, and write a model-facing description with rich trigger phrasing ("Use when the user wants…, mentions…"); the pointer rules in `SKILL.md` apply to it in full.
- A **user-invoked** skill strips the description from the agent's reach: only you, typing its name, can invoke it — and no other skill can. Zero context load, but it spends **cognitive load**: _you_ are the index that must remember it exists. Mechanics: set `disable-model-invocation: true`; the `description` becomes human-facing — a one-line summary, trigger lists stripped.

Pick model-invocation only when the agent must reach the skill on its own, or another skill must. If it only ever fires by hand, make it user-invoked and pay no context load.

Shared reference that two user-invoked skills both need can live in neither: with no descriptions, neither can fire the other. Push it to a file outside the skill system — **external reference** any skill can point at. In Yunque's repo that home is `skills/_yun-shared/`.

## Splitting by invocation

Split off a **model-invoked** skill when you have a distinct **leading word** that should trigger it on its own — a trigger word you actually use in your prompts — or another skill must reach it. You pay **context load** for the new always-loaded **description**, so that independent reach has to be worth it.

## Router skills

When user-invoked skills multiply past what you can remember, that piled-up cognitive load is cured by a **router skill**: one user-invoked skill that names the others and when to reach for each. It can only hint, never fire them: user-invoked skills have no description, so nothing but the human can reach them.
