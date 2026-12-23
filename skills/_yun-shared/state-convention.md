# State convention

Shared contract for every `yun-*` skill or contract that saves or reads the harness's **working
state**: artifacts, batons, wizards, and the domain model of work tied to no repo. Each writes its
paths as `$YUN_HOME/…`; this file says which folder that is. Memory has its own home, in
`memory-convention.md`.

## Resolving `$YUN_HOME`

It is one absolute folder, the same from every checkout and worktree of the workspace:

1. `printenv YUN_HOME` prints a path → that folder.
2. It prints nothing → `.yun/` in the workspace's **main checkout**, even when the session runs in a
   worktree of it and loads its skills from there. Ask git from the folder you read this file from,
   by its absolute path: from the shell's own folder, a project's repo answers with its own.

   ```
   common="$(git -C "<folder of this file>" rev-parse --path-format=absolute --git-common-dir)" &&
     echo "$(dirname "$common")/.yun"
   ```
3. Git fails → stop, and ask the person to set `YUN_HOME`.

Resolve it before the first read or write.

- **Use the absolute path** in every file operation and every command or path you hand to
  a person. The variable is normally unset, so a shell given `$YUN_HOME/handoffs` reads `/handoffs`.
- **A relative `.yun/…` path someone names**, in a message, a baton or a ticket, is a path under this
  folder.
