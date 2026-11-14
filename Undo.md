zap records each clean as a run.

```bash
zap history
```

<img src="images/history.png" width="1638" alt="zap history lists the three zapped worktrees, their run id and backup refs">

To bring back the latest run:

```bash
zap undo
```

<img src="images/undo.png" width="788" alt="zap undo re-adds three worktrees and recreates two branches">

zap recreates each branch from its backup under `refs/zap/backup/` and adds the worktree back at its old path.

- `zap undo <RUN>` restores an older run. The run id is in the RUN column of `zap history`.
- `zap undo --dry-run` shows what it would restore.
- Ignored files (`node_modules`, build output, caches) don't come back. Reinstall them.

For day-to-day cleaning, use [the picker](The-picker). To get a warning before your disk fills, set up [Disk alerts](Disk-alerts).
