# Memory convention

Shared contract for every `yun-*` skill that needs to remember or recall across
sessions, and for a person's own request to remember something about a project. A skill
declares **intent** — `persist` or `recall` — and this file maps that intent to whatever
mechanism the running agent actually has.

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

`<root>` is Buril's: the `root` in `${BURIL_HOME:-~/.buril}/config.toml`. No such file → `~/memory`,
the name other files use for it.

The agent resolves intent to the first mechanism it has, in order:

```
persist(digest, topic, project):
  1. <root>/<project>/ exists → the files.
  2. A persistent-memory capability is available in the session AND can scope to
     `project` → use it, scoped to `project`.
  3. Else → the files, creating the folder.
  4. Else → skip.

recall(query, project):  <root>/<project>/ exists → the files; else capability; else none.
```

- **The folder is the switch**, so a project that has one stays on the files even with a capability
  loaded. An explicit choice by the person overrides the ladder and splits that project's memory:
  tell them a normal recall will not see that note.
- **Capability** = any persistent-memory tool the agent has loaded, such as an MCP memory server,
  **whose project field you can set to `project`**. One that takes its scope from the working
  directory, as the agent's own auto-memory does, is a **failed step 2**, even with the session open
  in the project's own folder: a session in another folder would never find the note. Fall through
  to the files, which scope by path.
- **An empty `recall` is not proof of absence.** A long, specific query returns nothing where one
  short distinctive term returns the answer. Retry with the shortest distinctive term before
  concluding nothing is stored.

## The files

`<root>` is one folder for every checkout and every agent, in
[Buril's entry format](https://github.com/matiinchauspe/buril/blob/main/docs/entry-format.md).
Each digest is an immutable **entry** under `<project>/entries/`; each topic has a **page**,
`<project>/<topic>.md`, compiled from its entries to say what holds today.

**Run the `buril` command you need, with no probe before it**: a denied `command -v buril` does not say
whether `buril` works. What it answers decides:

- `command not found` or `no config at …` → the right column.
- An error about its arguments → correct them and run it again.
- A `save` denied, or failed any other way → nothing was saved: tell the person why and show them the
  digest, in your report when nobody is there.
- A `search` denied, or failed any other way → read the files, as in the right column.

| | `buril` and its config exist | either one is missing |
|---|---|---|
| **persist** | `buril save`, the digest on stdin; it rebuilds the page in the background | write the entry file from the format document, its title in quotes since YAML drops what follows a bare `#`, then rewrite the topic's page and add the entry's id to the page's `sources:` |
| **recall** | `buril search <query> --project <project>`, then read the files it prints | read the topic's page; no page matches → search `entries/` |

`buril --help` lists the flags. Entries are in English; give each one its Spanish search words
(`keywords_es`), so a search in Spanish finds it.

**A session summary is not an entry**: save it with `--summary` (by hand, under
`<project>/sessions/`). It is found by search and never reaches a page.

**A correction is a new entry** that names the older one by relation: `extends` when the older still
holds, `corrects` when one claim changed, `supersedes` when this replaces it, `retracts` when it was
wrong. On recall, an entry another one supersedes or retracts is history.

**A document kept under one topic** — the `friction` index, the `repo-practice` digest — is written
back whole as a new entry that `supersedes` the one you recalled. Its newest entry is the document;
the page only paraphrases it, and search does not rank by date. Read it with:

```
rg -l '^topic: <topic>$' <root>/<project>/entries | sort | tail -1
```

## Project resolution

```
project = the repo the work targets   →  its key
          the harness itself          →  yunque
          tied to no repo at all      →  _workspace (`workspace` as a memory project)
```

**The key** is the repo's name in its `origin` remote, or the name of its main checkout's folder when
it has no `origin`, in the form every home accepts: lower case, starting with a letter or digit. Take
what this command prints: the folder the session is open in can carry another name, and in a worktree
it does.

```
common="$(git -C "<repo>" rev-parse --path-format=absolute --git-common-dir)" &&
  from="$(git -C "<repo>" remote get-url origin 2>/dev/null || dirname "$common")" &&
  name="$(basename "${from##*:}" .git)" &&
  key="$(printf '%s\n' "$name" | LC_ALL=C tr A-Z a-z |
    LC_ALL=C sed -E 's/[^a-z0-9._-]+/-/g; s/^[^a-z0-9]+//')" &&
  echo "${key:-repo-$(printf %s "$name" | cksum | cut -d' ' -f1)}"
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
