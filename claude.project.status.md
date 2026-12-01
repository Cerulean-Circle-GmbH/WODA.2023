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

### Open
- [ ] Merge `once.sh` PR #19 (oosh reads `ONCE_BRANCH`; default changes from `dev/WODA245-v2` to `dev/WODA245`).
- [ ] MIMS PR #87 (Node 26, `donges/once` 0.20): after merge CI/dev updates `donges/once:latest` → `./up` here, check `node -v` (v26) and `once start`; then merge PR #3.
- [ ] `once start` / `once restart` fail in the container: EAMD.ucp `dev/WODA245-v2` contains a Mac-local `.once` (commit `6219cf54e`) that points to `/Users/Shared/...`. Remove it in EAMD.ucp (Bitbucket). `dev/WODA245` does not contain it.
- [ ] Node.js 16 in the container: oosh installs `setup_16.x` (and the 2023 image has 16). Fix in oosh → new `donges/once`.
- [ ] `dev/WODA245` (2026-01-12) and `dev/WODA245-v2` (2026-10-21) have diverged; WODA.test runs `test/WODA245` = merge of `-v2`.
