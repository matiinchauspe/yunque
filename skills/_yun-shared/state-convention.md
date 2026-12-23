# State convention

Shared contract for every `yun-*` skill or contract that saves or reads the harness's **working
state**: artifacts, batons, wizards, worktrees, and the domain model of work tied to no repo. Each
writes its paths as `$YUN_HOME/…`; this file says which folder that is. Memory has its own home, in
`memory-convention.md`.

## Resolving `$YUN_HOME`

It is one absolute folder, the same from every project, checkout and worktree:

1. `printenv YUN_HOME` prints a path → that folder.
2. It prints nothing → `~/.yun`.

Resolve it before the first read or write.

- **Use the absolute path**, `~` expanded, in every file operation and every command or path you hand to
  a person. The variable is normally unset, so a shell given `$YUN_HOME/handoffs` reads `/handoffs`.
- **A relative `.yun/…` path someone names**, in a message, a baton or a ticket, is a path under this
  folder.
