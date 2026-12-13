# Plan: Base ScoreRehearsal on the MuseScore 5.0 release

Status: waiting for upstream tag `v5.0.0` (planned early February 2027). Part A is done.

## Context
The `musescore/` submodule (fork branch `rehearsal-app`, HEAD `49dcb9e9`) is based on upstream `main` from
2026-10-13 (merge-base `d61794caf5`), which is MuseScore 5.0.0-dev. The goal is to build on an official
release instead.

Findings from the research on 2026-12-13:
- **Latest release was `v4.7.8`** (`f40e0764`, 2026-12-02). Not suitable as a base:
  - Branch `4.7` split from `main` on 2026-02-05 (`389a5dc0`). Our base has ~3170 commits the tag lacks, and the tag has ~1519 backports our base lacks.
  - It lacks `rcommand`/`rcontrol`, the `interactive` module (`Muse.Interactive`) and tempo/fermata automation (`scoreautomationcontroller.cpp`).
  - The framework is in-tree there (`src/framework`), not the `muse` submodule.
  - Moving there would mean porting all fork patches by hand and rewriting the app's command layer.
  - Decision: **wait for 5.0**. It is the same line as our base, so the move is a cheap rebase.
- **Upstream conventions:**
  - Development happens on `main`; `master` was renamed `deprecated_master`.
  - Release branches are named `X.Y` (e.g. `4.7`) and receive backports.
  - Tags are lightweight `vX.Y.Z`.
  - On `main`, the framework is the submodule `muse` (→ `musescore/muse_framework`, which only has a `main` branch) plus `muse_deps`.
- **Fork commits to carry over:**
  - **MuseScore fork** (`rehearsal-app --not upstream/main`):
    - core: `14c61c86b7` (rehearsal page, +3.6k lines), `f5745d7294`, `4bc95009e2`, `15e818a7b6`, `9ef2537672`, `82d2926e2e`, `829c5a386e`, `cc176801ca`, `5e66b5be19`, `25647af7ea`, `8d87355e2b`, `df6d78d288` (tempo under mmrests, from branch `fix/mmrest-tempo`);
    - app-external hooks: `a93bd07092`, `a945ea99f4`;
    - submodule plumbing: `0e55c51441` (`.gitmodules` → fork), `31ba1a9932`, `3d3e185157` (muse bumps).
  - **muse_framework fork** (pinned at `8ab02ecb7c`, upstream base `fe7590c9cf`): `1d0ad157d` (ASIO include), `2364e7a44` (seek tolerance), `8ab02ecb7` (idle off-stream tracks).

## Part A: docs and process (done)
- `docs/DEVELOPMENT.md`:
  - update procedure uses `upstream/main`;
  - new section "Basing on a release";
  - the fork-contents list now names all three framework fixes.
- `AGENTS.md`: the update rule points to `upstream/main` and the future release base.
- `THIRD_PARTY_NOTICES.md`: base described as upstream `main`.

## Part B: when `v5.0.0` (or a 5.0 RC, if wanted earlier) is tagged
1. **Check upstream:**
   - `git -C musescore fetch upstream --tags`;
   - confirm tag `v5.0.0` and branch `5.0`;
   - `git -C musescore ls-tree v5.0.0 muse muse_deps` gives the framework pins.
2. **muse_framework fork** (`musescore/muse`):
   - create branch `rehearsal-5.0` from the pinned commit;
   - cherry-pick the three fixes above, dropping any already upstream (`git cherry`);
   - push to `coljacarls/muse_framework`.
3. **MuseScore fork:**
   - create `rehearsal-app-5.0` from `v5.0.0`;
   - `git rebase --onto v5.0.0 d61794caf5 rehearsal-app`, or cherry-pick the commits above;
   - replace the muse bump commits with one gitlink commit pointing at `rehearsal-5.0`;
   - keep `.gitmodules` pointing at the forks;
   - push to `coljacarls/MuseScore`, and point this repo's submodule at the new branch.
4. **This repo:**
   - bump the submodule;
   - re-check `src/cmake/Configure.cmake` against `musescore/SetupConfigure.cmake`, `musescore/CMakeLists.txt` and `musescore/muse/framework/cmake/MuseDeclareOptions.cmake`;
   - check the Qt version used by MuseScore 5.0 CI. If it is not 6.11.2, update `build.cmd`, `build.sh`, `.github/workflows/release.yml`, `.github/workflows/linux-build.yml` and `docs/DEVELOPMENT.md`.
5. **Docs:**
   - `THIRD_PARTY_NOTICES.md`: base becomes "MuseScore Studio 5.0.0 (tag `v5.0.0`)"; re-check bundled third-party versions;
   - `docs/DEVELOPMENT.md`: describe the release base as current;
   - `AGENTS.md`: update rule = rebase onto release tags.
6. **Later 5.0.x patch releases:** rebase onto the new tag, or take untagged fixes from branch `5.0`.

## Verification
- `build.cmd install Release` builds cleanly. Run `build\Release\install\bin\ScoreRehearsal.exe`.
- Open a test score and check:
  - playback, tempo under multimeasure rests and fermatas;
  - faders and fader groups, solo/mute and balance;
  - tap-to-seek, scrub and laser pointer;
  - session restore from `sessions.json`.
- Run the fork tests: `rehearsalmixtests`, `playbackcontrollertests`, notationviewinputcontroller tests.
- Run the Linux build workflow on the branch before releasing.

## Release
Release as a **minor** version (new MuseScore base; playback and engraving may change). Use the PR label
`release:minor` or a version in the PR title.
