# mise-tasks

Random reusable mise tasks. Each file is an executable with a `#MISE` header, so
it works as a mise task and standalone.

## worklog

Dated, public log of what you work on, committed to a separate repo.

```bash
mise run wl                     # open $EDITOR for today's entry
mise run wl add --title "…" "bullet"
mise run wl add --date 2026-11-14 "backfill a day"
mise run wl harvest             # one entry per work commit today
mise run wl harvest --since 2025-12-03 --dry-run
mise run wl status / push / repos / init
```

### Configuration

All optional; defaults target `kennysliding/worklog`.

| Variable | Default | Purpose |
| --- | --- | --- |
| `WORKLOG_OWNER` | `kennysliding` | Account owning the log repo |
| `WORKLOG_REPO_NAME` | `worklog` | Repo name |
| `WORKLOG_REPO_DIR` | `~/Untitled/kennysliding/worklog` | Local clone entries are written to |
| `WORKLOG_EMAIL` | account noreply address | Commit identity, keeps squares on the right account |
| `WORKLOG_SSH_KEY` | `~/.ssh/kennysliding` | Key used to push |
| `WORKLOG_GH_CONFIG_DIR` | `~/.config/gh-kennysliding` | gh profile used by `init` |
| `WORKLOG_ROOT` | `~/Code` | Where `harvest` looks for repos |
| `WORKLOG_SOURCE_EMAIL` | git `user.email` | Whose commits `harvest` counts |
| `WORKLOG_SOURCE_REFS` | `all` | `all` / `heads` / `default` |
| `WORKLOG_SOURCE_FORMAT` | `hashed` | `hashed` / `sha` / `repo+sha` |
| `WORKLOG_STATE_DIR` | `~/.local/state/worklog` | Unpublished hash→repo map |
| `WORKLOG_BULK_LIMIT` | `25` | Commits above this need `--yes` |

Keep `WORKLOG_REPO_DIR` absolute: the task may run from a mise git-clone cache,
where a path derived from the script location would commit into the cache.

### Behaviour worth knowing

- **One commit per source commit.** Entries are `- commit (HH:MM)` and the commit
  subject is `YYYY-MM-DD: commit (HH:MM)`, stamped with the source time.
- **Nothing about the work is published.** No subjects, no ticket keys. The
  `Source:` trailer holds a hashed repo name plus SHA; `worklog repos` maps the
  hash back, locally and never pushed.
- **Hashing is pseudonymity, not secrecy.** Repo names are guessable, so a
  determined reader can hash candidates and match. Use `WORKLOG_SOURCE_FORMAT=sha`
  to drop repo identity entirely.
- **Dedupe is by trailer**, matching all three formats, so rerunning a range or
  switching formats is a no-op.
- **Copilot checkpoint commits are skipped** (`Agent host session …`); they
  outnumber real commits several to one.
- **Date filtering happens in the shell.** `git log --since` prunes traversal and
  silently hides history behind a backdated or rebased tip.
- **Push is guarded**: `assert_remote` refuses if `origin` is not the configured
  repo.
- **Signing is off by default**; `WORKLOG_SIGN=1` signs with the account key.
