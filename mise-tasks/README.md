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

## Entry format

`worklog/YYYY-MM.md`, one section per day, commit subject `YYYY-MM-DD: <summary>`
with the bullets in the body.
