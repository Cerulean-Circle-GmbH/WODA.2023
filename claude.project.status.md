# WODA.2023 – Project Status

Status of work done with Claude. How to use WODA.2023: see `README.md`.
Related status files: MIMS `claude.project.status.md` (CI, builds `donges/once`), once.sh `claude.project.status.md` (oosh, runs inside the container).

## Status check 2026-12-01

### Problem
WODA.2023 no longer installed: Bitbucket refuses Git over SSH on `bitbucket.org` since 2026-11, so the EAMD.ucp clone inside `donges/once` failed.

### Done
- [x] Local working copy renamed to `WODA.2023.old`, fresh clone in `WODA.2023` (2026-12-01).
- [x] oosh fix (`once.sh` `main` `4e4592c`): Bitbucket via `ssh.bitbucket.org`. Verified 2026-12-01 20:54 on the Mac: EAMD.ucp cloned into `_var_dev/EAMD.ucp`, container reached "ONCE installed" — even with the old `donges/once:latest` (2023), because oosh updates itself from `main` at start.
- [x] MIMS published `donges/once:0.19-dev` (CI/dev #73, 2026-12-01 20:22) with the oosh fix built in. (A `next` tag was pushed too — not wanted, WODA.2023 always uses `latest`; delete it on Docker Hub.)
- [x] PR #3: README section *Docker image* (`latest`, testing a specific build in a separate config, built by MIMS); `woda`: `DOCKER_IMAGE` preset from the environment.
- [x] PR #3: EAMD.ucp branch configurable — `ONCE_BRANCH` (default `dev/WODA245`), asked by `./up`, stored in `_config.<name>/.env`, passed into the container. Needs `once.sh` PR #19.
- [x] `once.sh` PR #19 merged (`main` `f3b57dc`, `dev` `ed2b020`): oosh reads `ONCE_BRANCH` (default `dev/WODA245`) and installs Node.js 26.
- [x] MIMS PR #87 merged: **`donges/once:latest` = 0.20** (`sha256:31418f39…`, 2026-12-01 21:09 UTC): Node.js 26, oosh `f3b57dc` (Bitbucket via `ssh.bitbucket.org`, `ONCE_BRANCH`).
- [x] PR #3 merged: docs, `DOCKER_IMAGE` / `ONCE_BRANCH` in `./up`.

### Open
- [ ] TRON: `./down` + `./up` (pulls the new `latest`); in the container `node -v` → v26, `once start`.
- [ ] TRON: delete the unwanted `next` tag on Docker Hub (`donges/once` → Tags).
- [ ] TRON: push the EAMD.ucp `.once` fix to Bitbucket (commits prepared in `_var_dev/EAMD.ucp` as `fix-dotonce/*`): `.once` removed in `dev/WODA245-v2`, `dev/WODA`, `test/WODA`; `/.once` ignored also in `dev/WODA245`. Until then `once start` fails in fresh clones of those branches.
- [ ] `dev/WODA245` (2026-01-12) and `dev/WODA245-v2` (2026-10-21) have diverged; WODA.test runs `test/WODA245` = merge of `-v2`.
