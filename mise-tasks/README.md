# mise-tasks

The `worklog` command, published here so it can be consumed by mise over git:

```toml
[task_config]
includes = ["git::https://github.com/kennysliding/worklog.git//mise-tasks?ref=main"]
```

That registers a single task, `worklog` (alias `wl`), backed by the executable
`mise-tasks/worklog` file. Subsequent words are passed as arguments:

```bash
mise run worklog                              # opens $EDITOR for today's entry
mise run wl status                            # pending commits + recent entries
mise run wl push                              # retry a failed push
mise run wl init                              # bootstrap the repo elsewhere
mise run wl add --title "…" "bullet"          # non-interactive
mise run wl add --date 2026-11-14 "backfilled" # backfill a missed day
mise run wl harvest --dry-run                 # preview today's harvested commits
mise run wl harvest                           # one commit per work commit, counts only
```

Anyone with the repo cloned can also run `./mise-tasks/worklog` directly — mise
is not required.

## Configuration

| Variable | Default | Notes |
| --- | --- | --- |
| `WORKLOG_OWNER` | `kennysliding` | Account that owns the repo |
| `WORKLOG_REPO_NAME` | `worklog` | Repo name |
| `WORKLOG_REPO_DIR` | `~/Untitled/kennysliding/worklog` | Local clone entries are written to |
| `WORKLOG_SSH_KEY` | `~/.ssh/kennysliding` | Key that authenticates as the owner |
| `WORKLOG_GH_CONFIG_DIR` | `~/.config/gh-kennysliding` | Used only by `init` |
| `WORKLOG_NAME` / `WORKLOG_EMAIL` | account noreply address | Commit identity |
| `WORKLOG_SIGN` | `0` | `1` signs commits with the account key |
| `WORKLOG_ROOT` | `$HOME/Code` | Where `harvest` looks for source repos |
| `WORKLOG_SOURCE_EMAIL` | your git `user.email` | Whose commits `harvest` counts |
| `WORKLOG_SOURCE_FORMAT` | `repo+sha` | `sha` keeps repo names out of the trailer |

`WORKLOG_REPO_DIR` is intentionally a stable path and not derived from the
script location: when mise runs the task from its clone cache, a derived default
would commit into the cache instead of your working copy.

## Notes

- **Remote includes are cached.** With `?ref=main`, mise reuses its clone until
  you run `mise cache clear` (or `mise run --no-cache`). Pin a tag or commit in
  the `git::` URL if you need reproducible behaviour; use `main` during
  development and clear the cache after pushing a change.
- **Never inherits `GH_CONFIG_DIR`.** `init` sets it explicitly, so the repo lands
  under `WORKLOG_OWNER` even when the calling workspace pins a different account.
- **Never inherits the global git identity.** Commits use `-c user.email=<noreply>`,
  so no personal address leaks into commits unnecessarily.
- **`assert_remote` before every push** — refuses if `origin` is not
  `github.com/$WORKLOG_OWNER/$WORKLOG_REPO_NAME`.
- **Signing is off by default**, because this machine sets `commit.gpgsign=true`
  globally without `user.signingkey`.
- **Backfills carry their own date** so the square lands on the right day, and
  duplicate bullets are skipped.

## harvest

`worklog harvest` walks `WORKLOG_ROOT` for repos, finds commits authored by
`WORKLOG_SOURCE_EMAIL` on a given day, and creates **one worklog commit per
source commit**. Nothing about the work itself is published — the entry is just
an index and a time:

```markdown
## 2026-12-02

- commit 1 (09:15)
- commit 2 (10:15)
- commit 3 (16:45)
```

Commit subjects read `2026-12-02: commit 2 (10:15)`, with the provenance in a
trailer: `Source: <repo>@<sha>`.

Details that matter:

- **Copilot checkpoint commits are skipped** — anything starting with
  `Agent host session` is noise, not work. In one real 8-day window that was 50
  of 65 commits.
- **Dedupe is by trailer, not a local ledger**, so re-running is a no-op and a
  second machine will not double-publish. Switching `WORKLOG_SOURCE_FORMAT` does
  not re-publish either.
- **Commits carry the source timestamp**, so entries land at the hours you
  actually worked rather than all at once.
- **Run `--dry-run` first.** It prints exactly what would be created and writes
  nothing.
- Fetch your source repos before harvesting; commits that exist only on another
  machine will not be seen.

### The `repo+sha` decision

`Source: infra-templates@de4feb6…` publishes your internal repository names.
That reveals platform shape even though it contains no client names, code, or
commit messages. Set `WORKLOG_SOURCE_FORMAT=sha` to publish the hash alone.
Either way the hash is a hash — it cannot be resolved without access to the
private repo.

## Entry format

`worklog/YYYY-MM.md`, one section per day, commit subject `YYYY-MM-DD: <summary>`
with the bullets in the body.
