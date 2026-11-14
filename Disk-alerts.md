`zap check` scans every repository under your [scan roots](Scan-roots) and prints a short summary. It never deletes anything.

```bash
zap check
```

<img src="images/check.png" width="809" alt="zap check: 4 merged or empty worktrees use 1.4 GB, and the disk has 15 GB free">

It exits with code `3` when either limit is passed:

- merged or empty worktrees use at least `--min-stale` (default `1GB`)
- free space drops under `--min-free` (default `10GB`)

```bash
zap check --min-stale 5GB --min-free 20GB
```

## Every day, automatically

```bash
zap schedule on
```

zap then runs `zap check --notify` once a day and shows a desktop notification when a limit is passed.

- **macOS:** a launchd agent
- **Linux:** a systemd user timer
- **Termux:** zap prints a cron line for you to add

```bash
zap schedule on --every 6h   # more often (at least 1h)
zap schedule status          # is it on?
zap schedule off             # remove it
```

## In a shell prompt or script

Because `zap check` exits with `3` past a limit, you can test it in a prompt or script:

```bash
zap check >/dev/null || echo "Time to run zap"
```
