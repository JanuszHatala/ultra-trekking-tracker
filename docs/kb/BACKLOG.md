# Feature Backlog & Postponed Scope

## Planned / Postponed Features

### BKL-001: Synchronize Android Version Metadata & Root APK with Web 2.2.20
- **Priority:** High
- **Origin:** Audit during KB initialization (2026-11-29)
- **Goal:** Bring Android `versionName`/`versionCode` and published root `app-debug.apk` up to parity with web `2.2.20`, and make the `deploy` script cross-platform.
- **Existing Groundwork:** `app_source/package.json` is at `2.2.20`, while `app_source/android/app/build.gradle` is at `versionName "2.2.13"` / `versionCode 16` (last Android bump was `3f437bc` on 2026-07-20). `app_source/package.json` `deploy` script still uses Windows `powershell`.
- **Remaining Work:**
  - Bump `versionName` and `versionCode` in `app_source/android/app/build.gradle` to match web version on next Android release.
  - Run `npm run build && npx cap sync android`, assemble debug APK, and update root `app-debug.apk`.
  - Replace the PowerShell `deploy` script in `app_source/package.json` with a cross-platform Node script.

### BKL-002: Update Root `README.md` to Reflect Current `app_source/` Layout and Active Routes
- **Priority:** Medium
- **Origin:** Audit during KB initialization (2026-11-29)
- **Goal:** Align root `README.md` documentation with the promoted root SPA (`app_source/`) and all 4 active routes (`msb-134k`, `wyrypa-100k`, `wyrypa-75k`, `korona-brennej-54k`).
- **Existing Groundwork:** KB links are wired in `README.md`, while older sections still reference `build_standalone.py`, `build_standalone_75km.py`, and `v2_unified/`.
- **Remaining Work:** Rewrite the File Structure and Build sections of `README.md` to document `app_source/` and the archived `legacy_archive.zip` cleanly.

### BKL-003: Eliminate Manual Asset Duplication Between `app_source/public`, `app_source/dist`, and Repository Root
- **Priority:** Medium
- **Origin:** Audit during KB initialization (2026-11-29)
- **Goal:** Remove drift risk where `routes.json`, `sw.js`, and `data/routes/` exist in both `app_source/public/` and repo root.
- **Existing Groundwork:** `.github/workflows/pages.yml` currently uploads `.` directly; `app_source/vite.config.js` builds to `app_source/dist/`.
- **Remaining Work:** Either build `app_source/` inside `pages.yml` and upload `app_source/dist/` as the Pages artifact, or add a single-command release sync script verified by CI.

### BKL-004: Add Automated JS Unit Tests for `GpsEngine` and Multi-Day Pacing/ETA Math
- **Priority:** Low
- **Origin:** Audit during KB initialization (2026-11-29)
- **Goal:** Guard core Haversine, waypoint auto-discovery, topological windowing, and midnight-crossing Pace vs Plan math against regressions in `web-check`.
- **Existing Groundwork:** `.github/workflows/ci.yml` runs `npm run lint` and `npm run build` for web, and `./gradlew test` for Android.
- **Remaining Work:** Add lightweight unit tests (e.g., `node --test` or Vitest) for `GpsEngine.js` and ETA helpers and invoke them in `ci.yml`.
