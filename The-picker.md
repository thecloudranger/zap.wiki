Run `zap` with no command to choose what to remove by hand. `zap --all` covers every repository under your [scan roots](Scan-roots).

<img src="images/picker.png" width="1278" alt="The picker: one kept worktree in ~/dev/api, three selected in ~/dev/my-app">

Worktrees zap would remove start selected (`[x]`). zap dims the ones it keeps and shows the reason at the end of the line. Active worktrees don't appear at all.

## Keys

| Key | Does |
|---|---|
| `↑` `↓` | Move |
| `space` | Select or unselect a worktree |
| `a` | Select or unselect a whole repository |
| `[` `]` | Jump to the previous or next repository |
| `e` | Show every safety check for the worktree under the cursor |
| `i` | Opt the repository in (writes `.zap`) |
| `enter` | Review the selection |
| `q` | Quit without changing anything |

## Details

Press `e` on any row to see its status, size, what zap would do, and every [safety check](Safety-checks):

<img src="images/picker-details.png" width="692" alt="Details for fix-login: merged, 386 MB, every safety check passes">

On a kept worktree, the failing check is marked `✗`:

<img src="images/picker-kept.png" width="682" alt="Details for the Cursor worktree: keep-ignored fails because it holds an ignored .env">

`esc` goes back to the list.

## Review and zap

`enter` shows what will happen to each selected worktree:

<img src="images/picker-review.png" width="871" alt="Review screen: zap 3 worktrees, about 1.2 GB, with what happens to each">

`y` zaps them and `n` takes you back to the list.

<img src="images/picker-done.png" width="1247" alt="The picker after zapping: three worktrees zapped, 1.2 GB freed">

## Idle worktrees

If a repository's `.zap` adds the `idle` rule, unmerged worktrees nobody has touched for a while (30 days by default) show up in the picker, unselected. Selecting one removes the worktree but keeps its branch. `zap clean` never removes idle worktrees.
