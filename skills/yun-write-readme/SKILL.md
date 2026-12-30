---
name: yun-write-readme
description: Use when asked to write, update or revise a project's README — "escribí el README", "actualizá el README", "revisá el README", "write a README", "README para X". Reading or summarizing a README is not this skill.
---

# yun-write-readme

A README is the project's **front door**: it pitches the project, gets the reader to a first
result, and routes them to everything else. Each section sits in one
[Diátaxis](https://diataxis.fr/start-here/#the-diataxis-map) **cell**, and content that outgrows
its cell belongs in a doc of its own:

| Cell | What the README holds |
| ---- | --------------------- |
| Tutorial | at most a first-run snippet |
| How-to | the install, and the one task most readers come for |
| Reference | a feature list and one sample; past a handful of items, a link |
| Explanation | a minimal statement; any longer rationale, a link |

Where an existing doc holds that content, link it; where none does, the cell grows in the README
and the report flags it as **debt**. Length has no limit of its own: the cells are the control.

Every **claim** — each feature, command, link, badge, image, status fact, contribution
instruction and license line — is **backed** by a file you read or the owner's answer. A
first-result command is backed by its pass in step 2's run, or, when that run left it
unverified, by the file that defines it; any other command, by that file.

The skill writes `README.md` and a diagram's SVG; the license file, `CONTRIBUTING.md` and every
other file are the owner's.

## Steps

### 1. Survey the repo

Find, in the repo and its git remote:

- **A root README** — any `README*`, in any case.
- **A README under `.github/` or `docs/`.** One under `.github/` outranks the root one on
  GitHub's repo page; one under `docs/` shows only while the root has none
  ([About READMEs](https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/customizing-your-repository/about-readmes)).
  Where one of them is what GitHub shows, ask (**The grill**) whether to write or revise the root
  README anyway or stop, recommending the root one. "Stop" ends the run on a report of which README
  GitHub shows.
- **The license file**: a `LICENSE*` or `COPYING*` file, its SPDX id (`gh repo view <owner/repo>
  --json licenseInfo`, else the license text itself), and any license field in the manifest.
- **`CONTRIBUTING.md`**, at the root, in `.github/` or in `docs/`.
- **The repo's visibility**: `gh repo view <owner/repo> --json visibility`. A repo whose
  visibility cannot be read is treated as public.
- **The default branch** a reader clones: `gh repo view <owner/repo> --json defaultBranchRef`,
  else `git ls-remote --symref origin HEAD`. With no remote, or neither answering, the current
  branch stands in, and step 5 says so; with no remote, the install has no clone line.
- **Status evidence**: tags and releases, the manifest version, and each feature the code
  exposes, marked built, stubbed or absent.
- **The first-result commands**: install and run, from the manifest's scripts, a `Makefile`, the
  toolchain's own conventions, and a README already there — and, for each, whether the files it
  needs are on the default branch (`git ls-tree`, after `git fetch origin <default branch>` where
  a remote exists), only on the current one, landing with this README, or on neither.
- **What the other jobs link or show**: images (a logo, dark and light variants), CI workflows,
  whether and where the package is published, the agents, platforms or runtime it works with, a
  docs site or `docs/`, and where planning lives.

Done when every item above has an answer, "absent" included, every first-result command is
checked against the default branch or its stand-in, and the `.github/` or `docs/` question, where
asked, is answered.

### 2. Read the type

Infer the type from the evidence:

| Evidence | Type |
| -------- | ---- |
| `bin`, `cmd/`, binary releases | CLI |
| a publishable package with no `bin` | library |
| skills, plugins or conventions to adopt | system |
| a deployed app, routes, a DB, `.env.example` | SaaS |
| `apps/` + `packages/` workspaces | monorepo |
| a template repo (`isTemplate` in `gh repo view`), or a starter to copy | template or starter |
| docs and no functional code | docs repo |

The type names the reader, and so the one task the first result shows. Show it in one line
before writing — `Reading this repo as a CLI: bin/ in package.json, binary releases.` — as a
report, not a question. In a mixed repo, the reader of this README picks the primary type; the
secondary gets one routing line. Ask (**The grill**) only when signals tie, the main reader of a
mixed repo is unclear, or the repo gives no signal (a repo with no commits gives none),
recommending the type the most evidence names, else the one the repo's name and files suggest.
With no signal and nobody to answer, write nothing: step 5 reports the repo as too empty to back
a README. Then read the type's section of [`TYPES.md`](TYPES.md), the slots it earns, and run
the first-result commands for its reader through [`VERIFYING.md`](VERIFYING.md). Done when the
type line is shown, any question answered, that section read and every first-result command
passed, failed or unverified — or the run has ended.

### 3. Write the spine, grilling as you go

A README already there takes [`REVISING.md`](REVISING.md) in place of this step, until it
picks a rewrite. Write the root `README.md` on **The spine** below, jobs in its order with the
type's slots where `TYPES.md` places them, headings free, and put each job's questions
(**The grill**) as you reach it. Done when every job and slot is present, or absent for the
reason the spine, `TYPES.md` or **The grill** gives it, every section sits inside its cell or is
flagged as debt, and every question put is answered.

### 4. Check every claim

Walk the README — on a revision, only its edited passages — against **Backed claims** below, and
each diagram against `TYPES.md`'s **Diagrams**. Done when every claim walked is backed or gone,
and every link its reader cannot open is plain text or gone.

### 5. Report

Close with:

- the type line;
- the README GitHub shows, where `.github/` or `docs/` holds one;
- the default branch the commands were checked against, and why, where a stand-in served;
- each section flagged as debt, and each contributing gap;
- each monorepo package without a README;
- each first-result command — passed, failed with its error, or `unverified: <reason>` — with
  the branch it ran on, and each one missing from the default branch or landing with this README;
- a License section left out, and why; a manifest license that disagrees with the README's;
- a status left unanswered, with neither alert nor status badge;
- each link left as plain text, and why;
- each diagram, and whether it rendered clean or why it was not rendered;
- every decision taken alone, and the recommendation it took;
- on a revision, each fact the README lost with its destination (`REVISING.md`), and a replaced
  `README.rst` or `README.adoc` for the owner to delete.

Done when every item has its line, or the line says "none".

## The grill

Ask only what changes the README **and** the repo cannot answer — the owner's intent, their taste,
a file that does not exist; what the repo backs (the type, the commands, the features, the links)
you decide alone. One question at a time, each with your recommendation, drawn from the repo and
the type's reader. The questions, by job:

- **Identity**, with no logo: offer a logo or banner.
- **Status**, where the project is not stable and every core piece is built: whether it is fit for
  production and, if so, the status badge's words.
- **First result**, or a CLI's output-sample slot: offer an output sample cut from a command that
  passed, or a screenshot.
- A system's model or a monorepo's map, where `TYPES.md`'s **Diagrams** admits one: offer the
  diagram.
- A slot whose content the repo cannot back, such as a CLI's "when not to use it": ask for it.
- **Contributing**, with no `CONTRIBUTING.md` and nothing saying whether contributions are
  accepted: which case holds.
- **License**, with no license file or a manifest that disagrees with it: which case of the
  License job holds.

Make only what you can back: a Mermaid diagram from the code, an output sample from a command
that passed. A logo, banner or screenshot the owner supplies by a path in the repo, and you place
it (**Images**).

"Seguí solo", at any point, takes your recommendation for every question left; a run with nobody
to answer — dispatched, headless, or a subagent's — starts there, and on a revision edits
nothing (`REVISING.md`). With no owner to supply a file or state their intent, a recommendation
that needs one gives way to what claims least: no logo, banner or screenshot, no status resting
on the owner's word, no slot the repo cannot back, and Contributing or License left out with its
gap reported.

## The spine

1. **Identity** — the name, the logo where the repo has one (**Images** below), and the badge row
   where a badge qualifies (**Badges** below).
2. **Pitch** — what the project is and who it is for, in a sentence or two.
3. **Status** — only for a project that is not stable: a core piece unbuilt, or, for a CLI,
   library, system or monorepo, no release yet or a `0.x` version. A **core piece** is one the
   pitch or the first result needs; a first-result command whose files are on neither the default
   branch nor the current one is one unbuilt. Fitness for production picks the form:
   - **Not fit** — a core piece is unbuilt, or the owner says so: one alert right after the pitch,
     stating facts and the date they were written, with the "Not built yet" clause only where
     something is.

     ```markdown
     > [!IMPORTANT]
     > As of <YYYY-MM-DD>: <what works>. Not built yet: <the big missing pieces>. Not fit for production.
     ```

   - **Fit** — the owner says so: a status badge (**Badges**), in the owner's words for how it is
     used today, such as `in use`.
   - **Unanswered**, with every core piece built: neither.

   The alert is the README's only one — GitHub advises one or two per article
   ([Alerts](https://docs.github.com/en/get-started/writing-on-github/getting-started-with-writing-and-formatting-on-github/basic-writing-and-formatting-syntax#alerts)),
   and any other notice is a prose sentence.
4. **First result** — the happy path: the install, and the one task the type's reader comes for,
   with the commands from step 1. With no runnable entry point found, one line says so. An
   install that fetches from a private repo — `go install …@latest` on a private Go module —
   names the access it needs ([private modules](https://go.dev/ref/mod#private-modules)).
   Setup past the install — a secret, a config file, a label — is a step in order, naming what
   it needs and where that comes from, never a secret's value.
5. **Features** — the Reference cell: the features as a short list, and one sample.
6. **Routing** — links out to the docs, the API, the longer explanation; with nothing to route
   to, no section. A roadmap appears only as a link to where planning lives; with no tracker,
   there is no roadmap section.
7. **Contributing** — the repo state decides:
   - `CONTRIBUTING.md` exists: one line linking it.
   - No file, contributions accepted: inline if a few sentences cover it, else flag the gap.
   - Contributions not accepted: say so.
   - No file and nothing says which: **The grill** decides.
8. **License** — always last. It repeats only the license file: its SPDX id and a relative
   link. Where the grill asked, its answer decides:
   - No license file, kept unlicensed: "No license has been chosen yet; default copyright applies."
     The README claims no license — not from the manifest, not from the owner's other repos.
   - No license file, a license picked; or a disagreeing manifest named as right: the section is
     left out, and step 5 reports the file it waits on.
   - A disagreeing license file named as right: its SPDX id and link, and step 5 reports the
     manifest mismatch.

Only a debt README, standing in for the manual, gets a table of contents.

## Backed claims

- **Features** — each one built; what is not built goes in the status alert, or is left out.
- **Links** — the README links only what its reader can open, and the repo's visibility defines
  the reader. A public repo links nothing private; a private repo may link what lives in the
  same org. Check every linked GitHub repo with `gh repo view <owner/repo> --json visibility`;
  one whose visibility cannot be read is private. Treat any other target as private unless it is
  evidently public — a docs site, a published package. What the reader cannot open is named in
  plain text, or left out. Links within the repo are relative — except in a README a package
  registry publishes, where that registry's docs say it leaves relative links unresolved: there,
  an absolute URL on the default branch.
- **Badges** — a badge helps the reader decide or install. The row holds four at most, from
  two kinds:
  - **Live**, read from its source: CI status, the published version, packaging for a CLI shipped
    to many platforms.
  - **Fixed**, a fact that rarely changes: the status badge, the agents, platforms or runtime it
    works with.

  A version, a count or a test result changes too often to type: it is live or it is out. The
  license has its own section. A fixed badge has this form, and alt text that says its value:

  ```markdown
  ![Agents: Claude Code, Cursor](https://img.shields.io/badge/agents-Claude%20Code%20%C2%B7%20Cursor-20252B?style=flat-square)
  ```
- **Images** — repo images by path, as **Links** has it, with alt text. Dark and light variants,
  only when both exist, go in a `<picture>`: a `prefers-color-scheme: dark` `<source>` with the
  light image as the `<img>` fallback
  ([changelog](https://github.blog/changelog/2022-05-19-specify-theme-context-for-images-in-markdown-beta/)).
