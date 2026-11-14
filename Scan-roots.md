`zap scan --all`, `zap clean --all`, `zap check` and `zap map` search your scan roots for repositories.

```bash
zap roots
```

<img src="images/roots.png" width="940" alt="zap roots lists the default folders and marks the ones that don&#x27;t exist">

The defaults are `~/dev`, `~/code`, `~/src` and `~/projects`, plus the folders agents keep worktrees in outside your repositories: `~/.codex/worktrees`, `~/.cursor/worktrees`, `~/conductor/workspaces` and `~/.t3/worktrees`. zap skips folders that don't exist.

```bash
zap roots add ~/work ~/clients     # search these too
zap roots remove ~/src             # stop searching here
zap roots reset                    # back to the defaults
```

Inside a repository, `zap scan` and `zap clean` without `--all` only look at that repository, whatever your roots are.
