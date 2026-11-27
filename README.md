# worktree-sweep

If you keep every branch in its own worktree under `<repo>/.worktrees/` (the [Worktrunk](https://worktrunk.dev) layout), worktrees pile up and each new one starts with an out-of-date dependency install. `worktree-sweep` runs every two hours and does two things for each repo:

- It fast-forwards the main checkout to origin's default branch and reinstalls dependencies when the lockfile changed. A worktree hook can then clone current `node_modules` from the main checkout instead of installing from scratch.
- It removes worktrees that are finished: their PR merged or closed, or they sat idle with no PR. It never removes a worktree with uncommitted changes, unexpected ignored files, or a process running in it. Branches are always kept.

The rules for both are in the header of [`worktree-sweep`](worktree-sweep).

## Install

You need bash, git, `gh` (signed in), and `lsof`. Worktrunk's `wt` is optional: with it, removal runs the repo's `pre-remove` hook.

```sh
git clone https://github.com/aglowinthefield/worktree-sweep ~/code/worktree-sweep
ln -s ~/code/worktree-sweep/worktree-sweep ~/.local/bin/worktree-sweep
worktree-sweep                   # dry run: shows what it would refresh and remove
worktree-sweep --install-agent   # every 2 hours: launchd on macOS, systemd user timer on Linux
```

It looks for repos under `~/code`. To change that, set `WORKTREE_SWEEP_ROOTS` (colon separated) before `--install-agent`. To only sweep and leave main checkouts alone, pass `--no-refresh` to both commands.

If the clone lives under one of the roots, the refresh also keeps it up to date.

## Logs

- macOS: `~/Library/Logs/worktree-sweep.log`
- Linux: `journalctl --user -u worktree-sweep`

## Cloning dependencies into new worktrees

On APFS, a Worktrunk `pre-start` hook can reflink the main checkout's `node_modules`, which uses no extra disk:

```toml
# .config/wt.toml
pre-start = "wt step copy-ignored && npm install --prefer-offline --no-audit --no-fund --no-save"
```

```
# .worktreeinclude
node_modules/
```
