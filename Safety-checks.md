A `merged` or `empty` status means the branch's work is safe. Before removing the folder, zap checks it for anything else a removal would lose. A worktree has to pass every check.

| Check | Passes when |
|---|---|
| `not-main` | It is a linked worktree, not the repository's main checkout |
| `unprotected` | Its branch isn't the target branch or listed in `protect` |
| `unlocked` | Nobody locked it with `git worktree lock` |
| `inspected` | zap could run every check. If one fails to run, zap keeps the worktree. |
| `clean` | No uncommitted or untracked changes |
| `no-hidden` | No files hidden from `git status` with `assume-unchanged` or `skip-worktree` |
| `keep-ignored` | No ignored files that match `keep_ignored`, such as `.env` or keys |
| `old-enough` | Nothing in it changed within `min_age` (1 day by default) |
| `not-cwd` | You aren't running zap from inside it |
| `not-in-use` | No shell, terminal editor or agent started inside it is still running. zap can't yet tell when a GUI editor like VS Code has the folder open, so close it before you clean |

zap runs the checks when it lists worktrees and again right before removing each one.

<img src="images/picker-kept.png" width="682" alt="Details for a kept worktree: keep-ignored fails because of an ignored .env">

## Branches

zap deletes a branch only when the target already holds its work or the branch has no commits. A `gone` or `missing` worktree with unmerged commits keeps its branch. Either way, zap saves the branch tip under `refs/zap/backup/` before deleting it, so [Undo](Undo) can bring it back.

## Ignored secrets

Files git ignores aren't in any commit, so removing the folder deletes them for good. For `node_modules`, `.venv` or `target` that costs you a reinstall or a rebuild. For a `.env` with API keys in it, you lose the keys. `keep_ignored` lists the files zap protects:

```toml
keep_ignored = [".env", ".env.*", ".envrc", "*.pem", "*.key", "*.p12", "*.pfx", "*.tfstate"]
```

Add your own patterns in [the .zap file](The-zap-file). To let zap remove the worktree, move the file somewhere safe first.

## Locks

Some tools lock a worktree while they use it. If the lock names a process that is no longer running, zap reports it as stale. `zap clean --unlock-stale` releases a stale lock, so the worktree can go if it passes the other checks. zap never releases a lock held by a running process, with one exception you have to ask for.

Claude Code locks a subagent's worktree while the agent works, and a helper process can keep holding the lock after the agent finished. zap releases such a lock only when you pass `--unlock-finished` to `zap clean`, or press `u` in the picker, and only when all of these hold:

- the lock names Claude and this worktree's agent
- Claude Code's own record of that agent (`~/.claude/projects/.../subagents/agent-<id>.meta.json`) says it finished
- every other check passes

zap reads the record again just before removing the worktree, and skips it if the agent is no longer marked finished.
