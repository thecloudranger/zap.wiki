Coding agents also keep temp sessions and transcripts on your disk. `zap map` draws them to scale next to your worktrees.

```bash
zap map
```

<img src="images/map.png" width="1184" alt="zap map: a bar of worktrees, temp sessions and transcripts, then a breakdown by agent and project">

The top bar splits everything into four parts:

| Mark | What it is |
|---|---|
| `▒` | Merged or empty worktrees, which zap can remove |
| `█` | Worktrees in use |
| `▓` | Claude Code temp sessions in `/tmp/claude-<uid>` |
| `░` | Claude Code and Codex transcripts |

Below it, each kind is broken down by agent or project. `--top 5` lists more projects under each.

Newer Claude Code versions keep each session's scratchpad in `/tmp/claude-<uid>/s/<id>`, which says nothing about the project. zap names each of these folders by the session that used it: it reads the transcripts written since the folder appeared and picks the one that wrote files into it, or else mentions it most often. The row shows that session's title and project. A folder no transcript mentions shows as `session <id>`. The name is a best guess: a session that only talked about another session's folder can win when the owner's transcript is gone.

## zap leaves these alone

zap deletes worktrees and nothing else on this map. Claude Code and Codex need their transcripts to resume a session, and running agents use their temp sessions.

## The treemap

```bash
zap map --tree
```

`--tree` draws nested blocks sized by disk use, like a disk treemap. It's experimental, and `--height` sets how many rows it uses.
