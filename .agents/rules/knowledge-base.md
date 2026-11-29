# Project Knowledge Base Enforcement Rule

`docs/kb/` is the canonical engineering memory of this repository, and root `RELEASE_NOTES.md` is the canonical user-facing release log. Keep both accurate on every task.

## Mandatory Lifecycle

1. **Before Planning or Designing:**
   - Read `docs/kb/INDEX.md` and relevant sections of `FEATURES.md`, `DECISIONS.md`, and `BACKLOG.md`.
   - Do not re-propose rejected approaches or duplicate already-built groundwork (e.g., existing services, cache keys, or backlog items).

2. **During Implementation (Every Feature, Fix, or Release Branch):**
   - Update `docs/kb/FEATURES.md` in place when user-facing behavior, UI flows, or data contracts change.
   - Record non-obvious architectural, schema, or dependency choices as a new `ADR-NNN` entry in `docs/kb/DECISIONS.md`.
   - When work is deferred for later, add or update an entry in `docs/kb/BACKLOG.md` immediately; prune items once shipped.

3. **Release & Version Bump Gate (Every Released Version):**
   - Every released/published version (any version bump in `app_source/package.json`, `app_source/android/app/build.gradle`, or published web/APK release) **MUST** be accompanied in the same branch/PR by:
     - A new version section in root `RELEASE_NOTES.md` written in plain user language (grouped under `New`, `Changes & Improvements`, `Fixes`; zero code symbols, file names, class/method/variable names, or backticked identifiers).
     - Updated `Current Version` in `docs/kb/INDEX.md`.
     - A corresponding technical entry in `docs/kb/CHANGELOG.md` (with date, platform/build info, touched modules, and `ADR-NNN` links).
   - When shipping an Android APK release, align `app_source/android/app/build.gradle` (`versionName` and incremented `versionCode`) with `app_source/package.json` (`version`). If a release is web-only, state the web vs. Android version difference explicitly in `docs/kb/INDEX.md` and `docs/kb/CHANGELOG.md`.

4. **Before Committing / Opening a PR:**
   - Verify `RELEASE_NOTES.md` and `docs/kb/` updates are included in the same branch/PR as the code changes.
   - Verify file paths, version numbers, and symbol names cited in `docs/kb/` match the repository state.
   - Keep `docs/kb/INDEX.md` concise (`<= 80` lines).
   - Do not use em-dashes in KB or release notes files; use hyphens (`-`) or colons (`:`).
