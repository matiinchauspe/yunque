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
instruction and license line — is **backed** by a file you read or the owner's answer. Commands
are read, never run: a command is backed by the file that defines it.

The skill writes the root `README.md`, and an SVG where a diagram needs one. `LICENSE`,
`CONTRIBUTING.md` and every other file stay the owner's to write.

## Steps

### 1. Survey the repo

Find, in the repo and its git remote:

- **A root README** — any `README*`, in any case. One already there takes **Revising a README**
  after step 2.
- **A README under `.github/` or `docs/`.** One under `.github/` outranks the root one on
  GitHub's repo page; one under `docs/` shows only while the root has none
  ([About READMEs](https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/customizing-your-repository/about-readmes)).
  Where one of them is what GitHub shows, ask (**The grill**) whether to write the root README
  anyway or stop, recommending the root one. "Stop" ends the run on a report of which README
  GitHub shows.
- **The license**: a `LICENSE*` or `COPYING*` file, its SPDX id (`gh repo view <owner/repo>
  --json licenseInfo`, else the license text itself), and any license field in the manifest.
- **`CONTRIBUTING.md`**, at the root, in `.github/` or in `docs/`.
- **The repo's visibility**: `gh repo view <owner/repo> --json visibility`. A repo whose
  visibility cannot be read is treated as public.
- **The default branch** a reader clones: `gh repo view <owner/repo> --json defaultBranchRef`,
  else `git ls-remote --symref origin HEAD`. With no remote, or neither answering, the current
  branch stands in, and step 5 says so; with no remote, the install has no clone line.
- **Status evidence**: tags and releases, the manifest version, and each feature the code
  exposes, marked built, stubbed or absent.
- **The first-result commands**: install and run, from the manifest's scripts, a `Makefile`, or
  the toolchain's own conventions — and, for each, whether the files it needs are on the default
  branch (`git ls-tree` on the fetched branch) or only on the current one, landing with this
  README.
- **What the other jobs link or show**: images (a logo, dark and light variants), CI workflows,
  whether and where the package is published, a docs site or `docs/`, and where planning lives.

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

The type names the reader, and so the one task the first result shows. Show it in one line
before writing — `Reading this repo as a CLI: bin/ in package.json, binary releases.` — as a
report, not a question. In a mixed repo, the reader of this README picks the primary type; the
secondary type gets one routing line. Ask (**The grill**) only when signals tie, when the main
reader of a mixed repo is unclear, or when the repo gives no signal — a repo with no commits
gives none — recommending the type the most evidence names, or with none, the type the repo's name and files suggest. With no signal
and nobody to answer, write nothing: step 5 reports the repo as too empty to back a README. Done
when the type line is shown, the question is answered, or the run has ended on an empty repo.

### 3. Write the spine, grilling as you go

Write the root `README.md` on **The spine** below, jobs in its order, headings free, and put each
job's questions (**The grill**) as you reach it. Done when every job is present, or absent for
the reason the spine or **The grill** gives it, every section sits inside its cell or is flagged
as debt, and every question put is answered.

### 4. Check every claim

Walk the README — on a revision, only its edited passages — against **Backed claims** below.
Done when every claim walked is backed or gone, and every link its reader cannot open is plain
text or gone.

### 5. Report

Close with:

- the type line;
- the README GitHub shows, where `.github/` or `docs/` holds one;
- the default branch the commands were checked against, and why, where a stand-in served;
- each section flagged as debt, and each contributing gap;
- each first-result command, as not run, and each one missing from the default branch or landing
  with this README;
- a License section left out, and why; a manifest license that disagrees with the README's;
- a fitness clause left out of the status alert;
- each link left as plain text, and why;
- each diagram, and whether it rendered clean or why it was not rendered;
- every decision taken alone, and the recommendation it took.

Done when every item has its line, or the line says "none".

## Revising a README

A root README already there is revised, never rewritten unasked. After step 2, this path
replaces step 3:

1. **Audit.** Walk every passage against **The spine** and **Backed claims**, then stop on a
   report: the type line, each finding with its passage and the rule it fails, each job missing,
   and the findings you recommend fixing. Done when every passage is walked and the report is
   shown, "none" included.
2. **Edit what the owner names.** Edit those findings only, keeping every other passage verbatim,
   and put **The grill**'s question for each named finding whose job has one; "seguí solo" names
   the ones you recommended. Done when each named finding is edited, or reported as left with
   its reason.

Then steps 4 and 5 close the run. A run with nobody to answer, unlike an owner's "seguí solo",
edits nothing: step 4 walks no
passage, and step 5 closes on the audit.

## The grill

Ask only what changes the README **and** the repo cannot answer — the owner's intent, their taste,
a file that does not exist; what the repo backs (the type, the commands, the features, the links)
you decide alone. One question at a time, each with your recommendation, drawn from the repo and
the type's reader — on a CLI whose first result prints output, recommend the output sample. The
questions, by job:

- **Identity**, with no logo: offer a logo or banner.
- **Status**, where the project gets the alert and no unbuilt core piece decides fitness: whether
  it is fit for production.
- **First result**: offer an output sample or a screenshot.
- Any section telling a relationship that **Diagrams** admits: offer the diagram.
- **Contributing**, with no `CONTRIBUTING.md` and nothing saying whether contributions are
  accepted: which case holds.
- **License**, with no `LICENSE` or a manifest that disagrees with it: which case of the License
  job holds.

Make only what you can back: a Mermaid diagram from the code. A logo, banner, output sample or
screenshot the owner supplies by a path in the repo, and you place it (**Images**).

"Seguí solo", at any point, takes your recommendation for every question left; a run with nobody
to answer — dispatched, headless, or a subagent's — starts there. With no owner to supply a file
or state their intent, a recommendation that needs one gives way to what claims least: no logo,
banner, output sample or screenshot, no fitness clause, and Contributing or License left out with
its gap reported.

## The spine

1. **Identity** — the name, and the logo where the repo has one (**Images** below).
2. **Pitch** — what the project is and who it is for, in a sentence or two.
3. **Status** — only for a project that is not stable: core pieces unbuilt, or, for any type but
   a SaaS, no release yet or a `0.x` version. A SaaS deploys rather than releases, so its version
   and releases say nothing here. A first-result command whose files are on neither the default
   branch nor the current one counts as a core piece unbuilt, and the alert names the branch that
   holds them, if any does. One
   alert right after the pitch, stating as facts what works, what is not built, whether it is fit for production, and the date it was written. An unbuilt core piece
   backs "Not fit for production"; otherwise the owner's answer decides fitness:

   ```markdown
   > [!IMPORTANT]
   > As of <YYYY-MM-DD>: <what works>. Not built yet: <the big missing pieces>. <Fitness, where backed.>
   ```

   The "Not built yet" clause, with nothing unbuilt, and an unbacked fitness clause drop out.

   It is the README's only alert — GitHub advises one or two per article
   ([Alerts](https://docs.github.com/en/get-started/writing-on-github/getting-started-with-writing-and-formatting-on-github/basic-writing-and-formatting-syntax#alerts)),
   and any other notice is a prose sentence. The facts replace a label such as "alpha", "beta"
   or "stable".
4. **First result** — the happy path: the install, and the one task the type's reader comes for,
   with the commands from step 1. With no runnable entry point found, one line says so.
5. **Features** — the Reference cell: the features as a short list, and one sample.
6. **Routing** — links out to the docs, the API, the longer explanation; with nothing to route
   to, no section. A roadmap appears only as a link to where planning lives; with no tracker,
   there is no roadmap section.
7. **Contributing** — the repo state decides:
   - `CONTRIBUTING.md` exists: one line linking it.
   - No file, contributions accepted: inline if a few sentences cover it, else flag the gap.
   - Contributions not accepted: say so.
   - No file and nothing says which: **The grill** decides.
8. **License** — always last. It repeats only the `LICENSE` file: its SPDX id and a relative
   link. Where the grill asked, its answer decides:
   - No `LICENSE`, kept unlicensed: "No license has been chosen yet; default copyright applies."
     The README claims no license — not from the manifest, not from the owner's other repos.
   - No `LICENSE`, a license picked; or a disagreeing manifest named as right: the section is
     left out, and step 5 reports the file it waits on.
   - A disagreeing `LICENSE` named as right: its SPDX id and link, and step 5 reports the
     manifest mismatch.

Only a debt README, standing in for the manual, gets a table of contents.

## Backed claims

- **Features** — each one built; what is not built belongs to the status alert.
- **Links** — the README links only what its reader can open, and the repo's visibility defines
  the reader. A public repo links nothing private; a private repo may link what lives in the
  same org. Check every linked GitHub repo with `gh repo view <owner/repo> --json visibility`;
  one whose visibility cannot be read is private. Treat any other target as private unless it is
  evidently public — a docs site, a published package. What the reader cannot open is named in
  plain text, or left out. Links within the repo are relative.
- **Badges** — a badge is live and helps the reader decide or install: CI status, the package
  version once it is published, packaging for a CLI shipped to many platforms. Those are the
  only ones; a license badge repeats the License section. With no badge that qualifies, there is
  no badge row.
- **Images** — repo images by relative path, with alt text. Dark and light variants, only when
  both exist, go in a `<picture>`: a `prefers-color-scheme: dark` `<source>` with the light image
  as the `<img>` fallback
  ([changelog](https://github.blog/changelog/2022-05-19-specify-theme-context-for-images-in-markdown-beta/)).
- **Diagrams** — only where a relationship cannot be told in a few lines of prose: the system's
  model, or a monorepo's map. Every node and edge traces to the code. Mermaid by default; a
  README published to a package registry, which will not render Mermaid, gets an SVG in the
  repo. Render the diagram with a Mermaid renderer (such as `mmdc`) into a scratch directory
  outside the repo: it is checked when it renders without error and shows every node and edge
  you wrote. The registry case then copies that SVG into the repo and links it by relative path.
  With no renderer, a Mermaid diagram ships unrendered and step 5 says so; the registry case,
  with no SVG to copy, leaves the diagram out.
