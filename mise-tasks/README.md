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
mise run wl harvest --refs default            # count only commits on default branches
mise run wl harvest --since 2025-12-03 --dry-run   # backfill preview
mise run wl harvest --since 2025-12-03 --yes       # backfill
mise run wl repos                             # local hash -> repo name map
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
| `WORKLOG_SOURCE_FORMAT` | `hashed` | `repo+sha` publishes names; `sha` drops repo identity |
| `WORKLOG_SOURCE_REFS` | `all` | `all` / `heads` / `default` — which branches count |
| `WORKLOG_STATE_DIR` | `~/.local/state/worklog` | Holds the unpushed hash→repo map |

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

- commit (09:15)
- commit (10:15)
- commit (16:45)
```

Commit subjects read `2026-12-02: commit (10:15)`, with the provenance in a
trailer: `Source: 8cf3aa61843e@db5fe9707f85…` — a hashed repo name plus the
commit SHA. The mapping back to real repo names stays local:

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

### Backfill

`--since YYYY-MM-DD` harvests a range instead of a single day, still one worklog
commit per source commit, each stamped with its own source date and time:

```bash
mise run wl harvest --since 2025-12-03 --dry-run   # preview
mise run wl harvest --since 2025-12-03 --yes       # create
```

Bulk actions are guarded: more than `WORKLOG_BULK_LIMIT` (default 25) pending
commits aborts before writing anything, so `--yes` is required. Dedupe means a
later backfill over the same range is a no-op.

**Do not use `git`'s `--since` semantics here.** `harvest` filters on commit
timestamps in the shell rather than passing `--since` to `git log`, because
`git log --since` *prunes traversal*: it stops walking as soon as it meets an
older commit, so a backdated or rebased tip silently hides everything behind it.
That bug was present in the earlier daily path too.

### Which branches count

`--refs` (or `WORKLOG_SOURCE_REFS`) decides what is walked:

| Value | Range | Use when |
| --- | --- | --- |
| `all` (default) | `--all`: every local branch, remote-tracking ref, tag | Count everything you wrote, including unmerged branches |
| `heads` | `--branches`: local branches only | `origin/*` refs are stale and you only trust local work |
| `default` | each repo's default branch (`origin/HEAD`, else `main`/`master`/`develop`) | You want parity with GitHub's contribution graph |

`default` resolves per repository, so `plb-algoquant` (which has no `main`)
falls back to its real default rather than silently contributing nothing.

Two things to know about `all`:

- **The same commit is never counted twice.** `git log` deduplicates by SHA, so a
  commit reachable from four branches appears once.
- **Rewritten history can double-count.** Cherry-picking creates a new SHA, so the
  original and the copy both count. The same applies when a squash-merge lands
  while the source branch still exists. Unmerged branches you deleted are gone
  from refs and therefore uncounted — unless they still exist on `origin`.

```bash
mise run wl repos
# hash          repo
# 8cf3aa61843e  data-functions
# 4ebecc527d75  infra-templates
```

### What the repo hash does and does not do

Default `hashed` keeps repo names out of the public trailer while still telling
you (via the local map, or by re-hashing a candidate) which repo a commit came
from. Dedupe works across all three formats, so switching does not re-publish.

Be realistic about the guarantee: a repo name comes from a small, guessable
candidate set, so anyone who suspects the names can hash them and match. Treat
it as "not advertised", not "secret". `WORKLOG_SOURCE_FORMAT=sha` removes repo
identity entirely if you want that instead.

The commit SHA itself is safe to publish in any format: a hash cannot be
resolved without access to the private repository.

## Entry format

`worklog/YYYY-MM.md`, one section per day, commit subject `YYYY-MM-DD: <summary>`
with the bullets in the body.
