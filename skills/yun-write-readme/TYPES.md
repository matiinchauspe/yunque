# Slots by type

Read the section for the type step 2 named, the primary one in a mixed repo. Each **slot** joins
a job of **The spine** at the place it names. A slot is here only because a source prescribes it
or at least two exemplar READMEs of the type carry it, cited after it.

## CLI

- **Output sample** — an output sample or screenshot right after the pitch and any status alert.
  [makeareadme](https://www.makeareadme.com/#suggestions-for-a-good-readme);
  [ripgrep](https://github.com/BurntSushi/ripgrep), [gh](https://github.com/cli/cli),
  [bat](https://github.com/sharkdp/bat).
- **When not to use it** — a few lines right after the first result. ripgrep, bat.
- **Install per platform** — in the first result; when the platforms outgrow a few lines, one
  line per platform linking its page. gh, bat.

## Library

- **Snippet as pitch** — a short runnable snippet carries the pitch.
  [Write the Docs](https://www.writethedocs.org/guide/writing/beginners-guide-to-docs/#readme-template);
  [requests](https://github.com/psf/requests), [zod](https://github.com/colinhacks/zod).
- **API out** — the API is a link in routing. requests,
  [httpx](https://github.com/encode/httpx), zod.

## System

- **The model** — ask: **can the first result be read without the model?** Yes: no slot. No: name
  each concept the first result uses in a line or two, before the install, then link the
  explanation; a model that will not fit in a few lines goes out whole, as that link.
  [Diátaxis](https://diataxis.fr/start-here/#explanation);
  [Rails](https://github.com/rails/rails), [Terraform](https://github.com/hashicorp/terraform).

## SaaS

The reader is whoever runs the code: contributors and operators where the product can be
self-hosted, contributors only for a closed one
([Write the Docs](https://www.writethedocs.org/guide/writing/beginners-guide-to-docs/#what-to-include-in-software-documentation)).
So the pitch is the product in one line, linking its site where one exists, and the first result is the local
base case: the install, the dev command, and each env var it needs with where its value comes
from, never the value. Deploy, integrations and per-provider credentials are links to repo docs,
or debt.

- **Scope** — the pitch's next sentence, as prose, says which edition or part of the product this
  repo is.
  [Cal.diy](https://github.com/calcom/cal.diy), [Excalidraw](https://github.com/excalidraw/excalidraw).
- **Stack** — the stack or components, ahead of the first result. Cal.diy,
  [Supabase](https://github.com/supabase/supabase).

## Monorepo

The root README holds only the identity and pitch of the whole, the map, and the jobs the
packages share (status, contributing, license) — a monorepo root is a front door and a map
([Google](https://google.github.io/styleguide/docguide/READMEs.html#where-to-put-your-readme)).

- **Map** — the routing: a table with each package, what it does in one line, and a relative
  link to its README. [Astro](https://github.com/withastro/astro),
  [Babel](https://github.com/babel/babel), [next-forge](https://github.com/vercel/next-forge).

A run writes this one README. A package with no README gets a row naming it as missing, and
step 5 lists it; its README is a run of its own, on its own type, with the package directory
as the root.

## Template or starter

No slots: only [next-forge](https://github.com/vercel/next-forge) carries one. The spine alone.

## Docs repo

The first result and Features jobs are absent: a repo without functional code drops the install
([standard-readme](https://github.com/RichardLitt/standard-readme/blob/master/spec.md#definitions)).

## Diagrams

A diagram goes only in a system's model or a monorepo's map, and only where a relationship
cannot be told in a few lines of prose. Every node and edge traces to the code. Mermaid by
default; a README published to a package registry, which will not render Mermaid, gets an SVG in
the repo. Render the diagram with a Mermaid renderer (such as `mmdc`) into a scratch directory
outside the repo: it is checked when it renders without error and shows every node and edge you
wrote. The registry case then copies that SVG into the repo and links it as **Backed claims** says. With
no renderer, a Mermaid diagram ships unrendered and step 5 says so; the registry case, with no
SVG to copy, leaves the diagram out.
