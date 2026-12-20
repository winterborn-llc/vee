<!-- code-folder-rules:start -->
## Claude workspace rules

This repo's home checkout lives directly in the shared **Code folder**, next to a `_claude/` folder where all Claude work happens. Paths here are relative to the Code folder. From the home checkout the Code folder is `..`; from a worktree in `_claude/` it is `../..`.

- **Do all work in `_claude/`.** Treat the home checkout (`Winterborn-vee/`) as read-only. The one exception is landing: if this repo's rules say to merge finished work into `main` and push, do that merge in the home checkout, which stays on `main`.
- **Never create a worktree inside `Winterborn-vee/`.** Put worktrees under `_claude/`. From the Code folder: `git -C Winterborn-vee worktree add -b <branch> ../_claude/Winterborn-vee-<task>` (the path after `-C Winterborn-vee` is relative to `Winterborn-vee/`).
- **Never change the active branch of `Winterborn-vee/`.** The one exception: if it is not on `main`, switch it back to `main`.
- `git pull` and `git fetch` in `Winterborn-vee/` are fine.

### CRITICAL: before you finish

Before calling any task done, pull the latest into the home checkout. From the Code folder:

```bash
git -C Winterborn-vee checkout main   # only if it isn't already on main
git -C Winterborn-vee pull
```

Do not skip this. If the pull fails, tell the user why.
<!-- code-folder-rules:end -->
