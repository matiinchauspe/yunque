# Verifying the first result

Step 2 of [`SKILL.md`](SKILL.md) runs the first-result commands here, install first, in order,
in one copy. Each ends **passed**, **failed**, or **unverified: <reason>**.

**Where it runs** — never in the checkout or the global env:

- **The ref.** The default branch step 1 found, or its stand-in, where the command's files are
  there; else the current branch's commit, and step 5 names that branch. Files only uncommitted,
  landing with this README, are `unverified: not committed`; files on neither branch,
  `unverified: not built`.
- **The copy.** Note the checkout's `git status --porcelain` first. Then
  `git clone --no-local <repo> <temp dir>` under `mktemp -d` and `git -C <temp dir> checkout
  --detach <ref>`; a clone, not a worktree, so a `prepare` script that sets git config or hooks
  writes to the copy. Delete the temp dir once the runs end. A copy that cannot be made leaves
  every command `unverified: no copy`; none runs in the checkout instead.
- **The env.** Package caches and global installs go inside the temp dir — `npm_config_cache` and
  `npm_config_prefix`; `GOMODCACHE`, `GOCACHE` and `GOBIN`; `CARGO_HOME` with `cargo install
  --root`; `PIP_CACHE_DIR` and a venv — and the run calls the binary from there. An install with
  no prefix to redirect (`brew`, `apt`, `sudo`, a `curl | sh` into system paths) is `unverified:
  installs globally`.

**What is not run**, each `unverified: <reason>`:

- it needs a secret: a token, a login, a key or env var with no committed value, a private
  registry or module;
- it writes to prod or an external service: a deploy, a publish, a migration against a
  non-local database, a request that changes remote state;
- it starts containers (`docker`, `docker compose`);
- it targets another platform: an OS, an architecture or a package manager this machine lacks;
- its tool is not installed here;
- the install before it failed or went unverified.

**How a run ends.** Start each command in the background and keep its PID. Exit 0 passes; a
server passes once it answers a first request on the port its script or config names. Past two
minutes, `kill` the PID: the command is `unverified: timed out`, since slow is not broken. A
failure keeps the last lines of its error for step 5 and stays out of the First result; where a
README already there gives the command, it is a **stale** claim ([`REVISING.md`](REVISING.md)).
A pass keeps its output: the output sample **The grill** offers is cut from it.

Done when every first-result command is passed, failed or unverified with its reason, the temp
dir is gone, and the checkout's `git status --porcelain` reads as it did before.
