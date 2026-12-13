# AGENTS.md — ScoreRehearsal

Read-only rehearsal player for MuseScore files, built on MuseScore Studio
components. GPL-3.0-only. No MuseScore name/logo in the app.

## Layout
- `src/appshell` app shell (C++/QML); `src/cmake/Configure.cmake` module switches
- `musescore/` git submodule = fork coljacarls/MuseScore, branch `rehearsal-app`
  (core rehearsal patches + generic `app-external` hooks); `musescore/muse/` = fork
  coljacarls/muse_framework

## Rules
- Never push to musescore/* (remotes `upstream` are read-only). Push only to the
  coljacarls forks and this repo.
- App-specific code belongs here, not in the fork. Keep fork hooks tiny/generic.
- Sessions (per score file: faders, fader groups, view mode, playhead measure) are stored per user in
  `sessions.json` (app data folder); see `rehearsalsessionstore.*`.
- The app never writes scores: no save, autosave, migration or save prompts.
- Build: `build.cmd install Release`; run `build\Release\install\bin\ScoreRehearsal.exe`.
- Update MuseScore: merge `upstream/main` into the fork branch (upstream has no
  `master`), bump the submodule, re-check `src/cmake/Configure.cmake`. Once MuseScore
  5.0 is released, base the fork on the release tag instead (see docs/DEVELOPMENT.md).
- Code, comments and docs in English.
