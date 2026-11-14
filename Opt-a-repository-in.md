zap only removes worktrees in repositories that have a `.zap` file at their root. Everywhere else, `zap clean` shows what it would do and changes nothing.

```bash
cd ~/dev/new-app
zap init
```

<img src="images/init.png" width="829" alt="zap init writes ~/dev/new-app/.zap and suggests a dry run">

The file starts with the defaults, so you don't need to edit it. Commit it:

```bash
git add .zap && git commit -m "Let zap clean merged worktrees"
```

Everyone on the repository then gets the same rules. To change them (which statuses count, how old a worktree must be, which branches are protected), see [The .zap file](The-zap-file).

You can also opt a repository in from the picker by pressing `i`.

Next: [Your first clean](Your-first-clean)
