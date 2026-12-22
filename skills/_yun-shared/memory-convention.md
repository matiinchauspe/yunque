# Memory convention

Shared contract for every `yun-*` skill that needs to remember or recall across
sessions. A skill declares **intent** — `persist` or `recall` — and this file
maps that intent to whatever mechanism the running agent actually has.

## Rules

1. **A skill NEVER names a memory tool.** Not in its prose, not in an example. Skills say
   *"persist this digest"* / *"recall prior work on X"* — nothing more. Only this file knows the
   files are Buril's.
2. **Memory is ALWAYS scoped to a project.** Never global, never cross-repo. One
   rule, whatever the backend implements it with.
3. **Graceful degradation.** No memory available is not an error — the skill still
   does its job, it just skips the remember/recall step.
4. **Project knowledge goes to the repo.** A rule, a term or a decision the repo should carry is
   written there; memory keeps at most an entry whose `see` names the path.

## Mechanism

The agent resolves intent to the first mechanism it has, in order:

```
persist(digest, topic, project):
  1. ~/memory/<project>/ exists → the files.
  2. A persistent-memory capability is available in the session AND can scope to
     `project` → use it, scoped to `project`.
  3. Else → the files, creating the folder.
  4. Else → skip.

recall(query, project):  ~/memory/<project>/ exists → the files; else capability; else none.
```

- **`~/memory` stands for Buril's root**: the `root` in `${BURIL_HOME:-~/.buril}/config.toml`. No such
  file → literally `~/memory`.
- **The folder is the switch**, so a project that has one stays on the files even with a capability
  loaded. An explicit choice by the person overrides the ladder and splits that project's memory:
  tell them a normal recall will not see that note.
- **Capability** = any persistent-memory tool the agent has loaded (an MCP memory
  server, a native store, whatever). Use its project field, and **confirm the scope it lands on is
  `project`** — one that infers its scope from the working directory resolves to the *workspace*,
  since AGENTS.md rule 1 keeps every session at the root. A scope you cannot set to `project` is a
  **failed step 2**: fall through to the files, which scope by path.
- **An empty `recall` is not proof of absence.** A long, specific query returns nothing where one
  short distinctive term returns the answer. Retry with the shortest distinctive term before
  concluding nothing is stored.

## The files

`~/memory` is one folder for every checkout and every agent, in
[Buril's entry format](https://github.com/matiinchauspe/buril/blob/main/docs/entry-format.md).
Each digest is an immutable **entry** under `<project>/entries/`; each topic has a **page**,
`<project>/<topic>.md`, compiled from its entries to say what holds today. A folder name starts with
a letter or digit, so `_workspace` files as `workspace`.

| | `buril` on the PATH and its config exists | otherwise |
|---|---|---|
| **persist** | `buril save`, the digest on stdin; it rebuilds the page in the background | write the entry file from the format document, then rewrite the topic's page and add the entry's id to the page's `sources:` |
| **recall** | `buril search <query> --project <project>`, then read the files it prints | read the topic's page; no page matches → search `entries/` |

`buril --help` lists the flags. Give every entry its Spanish search words (`keywords_es`): the
person asks in Spanish and entries are in English.

**A session summary is not an entry**: save it with `--summary` (by hand, under
`<project>/sessions/`). It is found by search and never reaches a page.

**A correction is a new entry** that names the older one by relation: `extends` when the older still
holds, `corrects` when one claim changed, `supersedes` when this replaces it, `retracts` when it was
wrong. On recall, an entry another one supersedes or retracts is history.

**A document kept under one topic** — the `friction` index, the `repo-practice` digest — is written
back whole as a new entry that `supersedes` the one you recalled. Its newest entry is the document;
the page only paraphrases it, and search does not rank by date. Read it with:

```
rg -l '^topic: <topic>$' ~/memory/<project>/entries | sort | tail -1
```

## Project resolution

```
project = the synced repo the work targets   →  repos/<name>  ⇒  <name>
          the harness itself                  →  the workspace repo's own name
          tied to no repo at all              →  _workspace
```

**The subject decides the project, not the session.** A note about the harness itself — a skill
that misfired, a contract that missed the case, a step done by hand — resolves to the harness even
when you noticed it mid-project. File it in the harness's `friction` running list and carry on: raising
it spends the user's turn on a problem they did not come to work, and filing it under their project
buries it.

`friction` is a **running list**: each entry is its own topic, `friction-<n>`, and `friction` is
the index — one line per entry, `- #<n> <title> · <state>`, and a last line `next: <n>`. A new
note claims its number first — recall the index, add its line, advance `next:` and write the index
back whole — and only then writes `friction-<n>`; a `friction-<n>` that already holds something was
taken meanwhile, so put that entry's own title back on its line and claim again from the
index's current `next:`. A sighting or a change rewrites
that entry, and its line only when its title or state moved. A fully closed entry's line leaves the
index; the entry stays and its number is never reused, so a cited number still resolves. Recall
reads the `friction` index, then only the entries the work touches. A capability may REPLACE what is
under a topic, so **recall what you write — the index, the entry — and write it back whole with
yours added or changed**, never yours alone. An index you cannot recall is never started over: retry
with the shortest distinctive term; if it is still missing and no `friction-<n>` exists, start it at
`next: 1`, else say so and file nothing.

## What a skill persists

The **digest**, not the artifact. A skill that produces a full document (e.g.
`yun-research` writes `research.md` into the repo) keeps that file in the repo and
persists only a short, searchable digest through this convention, its `see` naming the
file — so downstream skills can recall the gist without re-reading the whole file.
