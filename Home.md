<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="images/lockup-dark.svg">
    <img src="images/lockup-light.svg" width="220" alt="zap">
  </picture>
</p>

**zap deletes the git worktrees your coding agents leave behind once you've merged their work. You can undo it.**

[Website](https://getzap.dev) · [Releases](https://github.com/thecloudranger/zap/releases) · [Source](https://github.com/thecloudranger/zap)

Claude Code, Codex, Cursor and other agents work in git worktrees: a second checkout of your repository in its own folder, with its own copy of your dependencies and build output: `node_modules`, `.venv`, `target`, `Pods` and so on. When you merge the work, the folder stays on your disk. After a few weeks of agent work, those folders can add up to several gigabytes.

zap lists those worktrees, tells you which ones are merged or never got a commit, and removes them when you say so. It backs up every branch first. `zap map` shows what else your agents keep on disk, and `zap check` warns you before it fills up.

<p align="center"><img src="images/how-it-works.svg" width="680" alt="How zap works, in five steps: agents work in worktrees, you merge, zap scan marks them, zap clean backs up and removes the merged and empty ones, zap undo brings them back."></p>

```bash
brew install thecloudranger/tap/zap
zap scan --all
```

If you're new to zap, read the six **Getting started** pages in order. They take about ten minutes, and you can follow along on your own machine. zap deletes nothing until the fifth page, and only after you confirm.

## Contents

**Getting started**
1. [Install](Install)
2. [Your first scan](Your-first-scan)
3. [Why zap chose that status](Why-zap-chose-that-status)
4. [Opt a repository in](Opt-a-repository-in)
5. [Your first clean](Your-first-clean)
6. [Undo](Undo)

**Using zap**
- [The picker](The-picker)
- [How zap decides](How-zap-decides)
- [Safety checks](Safety-checks)
- [The .zap file](The-zap-file)
- [Scan roots](Scan-roots)
- [Disk alerts](Disk-alerts)
- [What agents keep on disk](What-agents-keep-on-disk)

**With coding agents**
- [Agent skill and JSON output](Agent-skill-and-JSON-output)

**Reference**
- [Commands](Commands)
- [Troubleshooting](Troubleshooting)
- [Bugs and security](Bugs-and-security)

The screenshots in this wiki come from a made-up home folder with two repositories, `~/dev/my-app` and `~/dev/api`. Your paths and sizes will differ.
