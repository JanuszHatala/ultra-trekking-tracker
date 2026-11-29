# Engineering Changelog

For plain-language user release notes, see [RELEASE_NOTES.md](../../RELEASE_NOTES.md).

## [Unreleased]
- **CI & Governance (`#1` `e03c29b`, `#2` `d91d100`, `#3` `229ed50`):** Added `.github/workflows/ci.yml` (`web-check`, `android-check`), `.github/workflows/cleanup-storage.yml`, `.agents/rules/git-workflow.md`, and upgraded Actions + Node runtime to Node 24 (`ADR-005`).
- **Knowledge Base:** Initialized `docs/kb/`, root `RELEASE_NOTES.md`, and `.agents/rules/knowledge-base.md`.

## [2.2.20] - 2026-09-09 (Web; Android remains 2.2.13 Build 16)
- **Fixes (`d055bd8`):** Restored `handleKeepScreenOnToggle` identifier in `Overview.jsx`.

## [2.2.19] - 2026-09-09 (Web)
- **Fixes (`c5c87bf`):** Set Korona Gor Brennej challenge date to `2026-09-13` and removed hardcoded `2026-07-10` fallback.

## [2.2.18] - 2026-09-09 (Web)
- **Features (`56e86f5`):** Displayed peak elevation in `DataTable.jsx` and enabled section overlay card inside map fullscreen mode (`MapRenderer.jsx`).

## [2.2.17] - 2026-09-09 (Web)
- **Fixes (`3f1ac0c`):** Matched all 20 peaks along `korona-brennej-54k` route GPX/dataset.

## [2.2.16] - 2026-09-09 (Web)
- **Fixes (`ae4cd22`):** Bumped IndexedDB checkpoints cache prefix to `v13_` in `StorageEngine.js` to force recomputation with updated waypoints (note: `2.2.15` was skipped in `package.json`).

## [2.2.14] - 2026-09-09 (Web)
- **Features & Fixes (`fad4351`, `d069de1`, `bb5242a`, `9d2d730`):** Added `korona-brennej-54k` route, `<wpt>` waypoint parsing and gap auto-discovery in `GpsEngine.js`, conditional hiding of `Tests`/`Training` tabs in `App.jsx`, schedule rendering fix, and fetch cache busting.

## [2.2.13] - 2026-07-20 (Web & Android Build 16)
- **Features (`3f437bc`):** Added direct `/ultra-trekking-tracker/app-debug.apk` download button in `App.jsx` header (hidden on native Capacitor) and synced Android `versionCode 16` / `versionName "2.2.13"`.

## [2.2.12] - 2026-07-16 (Web & Android Build 15)
- **Fixes (`049526f`):** Scaled Section Profile sparkline canvas by `devicePixelRatio` in `DataTable.jsx` (`versionCode 15`).

## [2.2.11] - 2026-07-16 (Web & Android Build 14)
- **Fixes (`0fa1045`):** Scaled main elevation profile canvas by `devicePixelRatio` in `ElevationProfile.jsx` (`versionCode 14`).

## [2.2.10] - 2026-07-12 (Web & Android Build 13)
- **Architecture & Fixes (`32d2518`, `aae5cd6`, `466db26`, `5e687ee`):** Fixed multi-day midnight-crossing Pace vs Plan math; promoted `v2_unified` to `app_source/` and root, archived legacy code to `legacy_archive.zip`, and flattened `docs/` (`versionCode 13`).

## [2.2.9] - 2026-07-10 (Web & Android Build 12)
- **Features (`7d73a9c`):** Added clock ETA column values in `DataTable.jsx` derived from route start time (`versionCode 12`).

## [2.2.8] - 2026-07-10 (Web & Android Build 11)
- **UI (`d5a6119`):** Made custom action notes conditionally editable in `DataTable.jsx` modal (`versionCode 11`).

## [2.2.7] - 2026-07-10 (Web & Android Build 10)
- **Features (`6a72f3a`, `f33c421`, `c37b9d2`):** Added per-route custom inventory item CRUD in `RichTabRenderer.jsx` and custom action comments in `DataTable.jsx` (`versionCode 10`).

## [2.2.6] - 2026-07-10 (Android APK)
- **Build (`f2da00b`):** Pushed updated `app-debug.apk` (`package.json` remained `2.2.5`).

## [2.2.5] - 2026-07-09 (Web & Android Build 8)
- **Fixes (`a77ceb1`, `caa8f75`, `1764301`):** Fixed tab bar scrollbar, modal crash, and profile indicator (`versionCode 8`).

## [2.2.4] - 2026-07-09 (Web & Android Build 7)
- **Features (`6af822f`):** Persisted layout/fullscreen state in `localStorage` and improved schedule rendering (`versionCode 7`).

## [2.2.3] - 2026-07-09 (Web & Android Build 6)
- **Data (`1f53a77`, `f57d23b`, `34a4bb5`, `3f7b114`, `a428c58`):** Updated dataset `actionTimeline` entries to remove hallucinations and synced web/APK assets (`versionCode 6`).

## [2.2.2] - 2026-07-09 (Web & Android Build 5)
- **Features (`fa37270`):** Made map track polylines clickable in `MapRenderer.jsx` (`versionCode 5`).

## [2.2.1] - 2026-07-08 (Web & Android Build 4)
- **Features & Fixes (`461ab2a`..`ca65a97`):** Rewrote topological prominence (`TrueClimb`/`TrueDrop`), bumped cache key to `v7`, added `balanced` algorithm, `85%` font scale, `CustomSelect.jsx`, strict stationary GPS ticking, and fixed `kmRange`/tooltip clipping (`versionCode 4`).

## [2.2.0] - 2026-07-08 (Web & Android Build 3)
- **Features & Fixes (`f2b8caa`..`600a098`):** Added fullscreen modes, action detail modals, GPS signal indicator, portal z-index fixes, and `invalidateSize` on resize (`versionCode 3`).

## [2.1.9] - 2026-07-07 (Web & Android Build 2)
- **Features & Fixes (`d6c8583`..`dbfd018`):** Integrated `@capacitor-community/keep-awake`, per-route state persistence, pause/auto-resume offline tile downloads, and dataset topography fixes (`versionCode 2`).

## [2.1.4] - [2.1.8] - 2026-07-06 (Web)
- **Features & Fixes (`acbfc5b`..`37469a3`):** Added route selector dropdown, ported `wyrypa-100k` and `wyrypa-75k`, fixed route-switch race condition (`gpxRouteId`, cache `v5`/`v6`), restored `maxWindow` binding, and made start times route-specific.

## [2.1.3] - 2026-07-05 (Web & Android Build 1)
- **Initial V2 Release (`6d5f4f6`..`cd0219c`):** Launched unified React/Vite engine and Capacitor Android shell (`ADR-001`, `ADR-004`), `@capacitor/geolocation`, `localStorage` GPS resume, floating detail card, and mobile touch resizer (`versionCode 1`).

## [1.x] - 2026-05-27 to 2026-06-26 (Legacy Standalone PWAs)
- **Legacy (`0497db4`..`790b924`):** Standalone Python-generated 100 km and 75 km PWAs (`build_standalone.py`, `build_standalone_75km.py`) with bilingual UI, `ultra-tiles-v1`/`v2` caching, diagnostic SVG tile, and V2 scaffolding (`ADR-003`).
