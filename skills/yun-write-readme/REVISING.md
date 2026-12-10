# Revising a README

A root README already there is revised, never rewritten unasked. After step 2 of
[`SKILL.md`](SKILL.md), this path replaces step 3. A README in another markup — `README.rst`,
`README.adoc` — keeps its markup: write each rule's fact in it, a Markdown-only form (the alert,
`<picture>`) becoming a prose sentence and a plain image. A rewrite of it writes `README.md`.

1. **Audit.** Walk every passage against **The spine**, the type's slots and **Backed claims**,
   and each diagram against `TYPES.md`'s **Diagrams**. An ask that names a change — a feature
   landed, a command renamed — scopes the walk to the passages that change touches and the jobs
   it bears on. Then stop on a report: the type line; each finding with its passage and the rule
   it fails, marked **structural** (a job missing, out of the spine's order or outside its cell)
   or **claim** (a claim unbacked or stale, a backed fact missing from its job, a link, a badge,
   an image); what went unwalked, on a scoped audit; and your recommendation — the findings to
   fix, or a **rewrite** when the owner asked for one or most findings are structural. The stop
   holds even on an asked rewrite, so the owner sees what passes before it goes. `README.md` is
   untouched. Done when every passage in scope is walked and the report is shown, "none"
   included.
2. **Edit what the owner names.** Edit those findings only, keeping every other passage verbatim,
   and put **The grill**'s question for each named finding whose job has one; "seguí solo" names
   what you recommended. A rewrite the owner picks runs `SKILL.md`'s step 3 instead, carrying over
   every passage that passed — verbatim, or converted from another markup. Done when each named
   finding is edited or reported as left with its reason, or the rewrite is written.

Every fact the README loses gets a destination in step 5's report:

- **moved** — with the link, added in the same edit, to the doc that holds it;
- **stale** — false or out of date, with the evidence: the file, commit, failed run, or `git` or
  `gh` output that contradicts it;
- **unbacked** — no file backs it, with where you looked;
- **duplicate** — said twice in the README, with the anchor of the passage kept.

A backed fact with no doc to move to stays in the README, reported as a structural finding.

Then steps 4 and 5 close the run — step 4 over the whole README after a rewrite. A run with
nobody to answer, unlike an owner's "seguí solo", edits nothing: step 4 walks no passage, and
step 5 closes on the audit.
