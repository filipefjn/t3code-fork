# Fork rules

This repository is a personal fork of [pingdotgg/t3code](https://github.com/pingdotgg/t3code). These rules come before anything in `AGENTS.md`. The goal is that pulling a new upstream release stays cheap, so every change here is judged by how much it will conflict with upstream later.

## Remotes and branches

| Name              | What it is                                                                                    |
| ----------------- | --------------------------------------------------------------------------------------------- |
| `upstream`        | `https://github.com/pingdotgg/t3code.git`, the source repository. Read only.                  |
| `origin`          | `https://github.com/filipefjn/t3code-fork.git`, this fork.                                    |
| `main`            | Exact mirror of `upstream/main`. Never commit to it. Only fast-forward it.                    |
| `fork`            | All fork changes, as a short stack of commits on top of the latest stable upstream release.   |
| `fork-<feature>`  | Short-lived branch for one improvement, created from `fork` and squash-merged back into it.   |

A stable release is an upstream tag like `v0.1.13`. Tags with a suffix (`-nightly.*`) and the `mobile-*` / `android-*` tags are not stable releases.

## Making a change

1. Branch from `fork`: `git switch -c fork-<feature> fork`.
2. Prefer new files over edits to upstream files. Put fork code in its own modules (a `fork/` folder inside the owning app or package, or a new package under `packages/`).
3. When an upstream file must change, keep the edit to the smallest possible hook: one import, one registration, one line.
4. Use existing extension points (settings, providers, themes, keybindings, MCP tools) before patching core code.
5. Never reformat, rename, move, or "clean up" upstream files. Every touched upstream line is a future conflict.
6. Squash-merge the feature into `fork` as one commit titled `fork: <what it does>`: `git switch fork && git merge --squash fork-<feature> && git commit`.
7. Delete the feature branch.

### Checklist before committing to `fork`

- [ ] The branch is `fork` (or a `fork-<feature>` branch), never `main`.
- [ ] The commit is one feature, titled `fork: <what it does>`.
- [ ] `git diff --stat <stable-tag>..` shows no upstream file touched beyond the hooks this feature needs.
- [ ] No formatting, renames, moves, or unrelated cleanups in upstream files.
- [ ] `pnpm-lock.yaml` changes only if the feature really adds or removes a dependency.
- [ ] `vp run check:changed` passes.

## Syncing with a new upstream release

1. Update the mirror:
   ```bash
   git fetch upstream --tags
   git switch main
   git merge --ff-only upstream/main
   ```
2. Find the latest stable release tag:
   ```bash
   git describe --tags --abbrev=0 --match 'v[0-9]*' --exclude '*-*' upstream/main
   ```
3. Rebase the stack onto it: `git switch fork && git rebase <stable-tag>`.
4. Resolve conflicts commit by commit (see below), then run `vp i` and `vp run check:changed`.
5. Push only when the user asks: `git push origin main` and `git push --force-with-lease origin fork`.

### Checklist for a sync

- [ ] `git merge --ff-only` succeeded. If it refused, `main` has local commits: stop and tell the user.
- [ ] The target is a stable tag, not a nightly or mobile tag.
- [ ] `git log --oneline <stable-tag>..fork` lists only `fork:` commits after the rebase.
- [ ] Every conflict was resolved with the rules below.
- [ ] Install and `vp run check:changed` pass.
- [ ] Any fork commit that upstream made redundant was dropped instead of kept as an empty or no-op commit.

## Resolving conflicts

- `rerere` is enabled (`git config rerere.enabled true`, `git config rerere.autoupdate true`), so a resolution recorded once is reapplied on later rebases. Check what it reapplied before continuing.
- Keep upstream's version of the surrounding code and re-apply the fork's small hook on top of it. Do not keep an old copy of upstream code.
- `pnpm-lock.yaml`: never merge by hand. Take the base version with `git checkout --ours pnpm-lock.yaml` (during a rebase, "ours" is the new base and "theirs" is the fork commit being replayed), then run `vp i` and stage the result.
- When a conflict is large, the fork commit is probably touching too much upstream code. Tell the user and suggest moving that logic into fork-owned files.

## Files that belong to upstream

`AGENTS.md`, `CLAUDE.md`, `README.md`, `CONTRIBUTING.md`, and everything under `docs/` are upstream files. Do not edit them, with one exception: the single pointer line to this file near the top of `AGENTS.md`. Fork-specific agent rules and docs go in this file.

## Going further

- Generic fixes that help every T3 Code user are better sent upstream (follow `CONTRIBUTING.md`) so they stop being fork commits.
- If builds of this fork are ever distributed, follow `TRADEMARK.md` and rebrand first.
