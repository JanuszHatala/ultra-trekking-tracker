# Wyrypa Ultra-Trekking Tracker Knowledge Base

- **Current Version:** `2.2.20` (Web `app_source/package.json`); Android `2.2.13` (Build `16`, `app_source/android/app/build.gradle`)
- **Platform / Stack:** React 19, Vite 8, Tailwind CSS 4, Leaflet / react-leaflet 5, gpxparser, localforage, lucide-react, Capacitor 8 (Android minSdk 24, target/compileSdk 36, JDK 21), GitHub Pages + GitHub Actions CI (Node 24)
- **Repository Rules:** [.agents/rules/git-workflow.md](../../.agents/rules/git-workflow.md), [.agents/rules/knowledge-base.md](../../.agents/rules/knowledge-base.md)

## Document Map & Ownership

- [FEATURES.md](./FEATURES.md) - Canonical specification of current implemented capabilities.
- [BACKLOG.md](./BACKLOG.md) - Deferred features, future enhancements, and tech debt.
- [DECISIONS.md](./DECISIONS.md) - Architectural Decision Records (ADR-001+).
- [CHANGELOG.md](./CHANGELOG.md) - Technical release index linking to [../../RELEASE_NOTES.md](../../RELEASE_NOTES.md).
- [RELEASE_NOTES.md](../../RELEASE_NOTES.md) - Plain-language user release notes for every published version.

### Deep Reference Docs
- Active specs: [v2_prd.md](../v2_prd.md), [route_analysis_prompt.md](../route_analysis_prompt.md), [user_profile.md](../user_profile.md)
- Historical V1-to-V2 migration artifacts: [current_architecture.md](../current_architecture.md), [implementation_plan.md](../implementation_plan.md), [walkthrough.md](../walkthrough.md), [task.md](../task.md)

## High-Level Architecture

- **Application Source (`app_source/`):** Vite + React SPA (`app_source/src/`) bundled with Capacitor 8 into the native Android project (`app_source/android/`, appId `io.wyrypa.tracker`).
- **Static Distribution (Repo Root):** Built web assets (`index.html`, `assets/`, `sw.js`, `routes.json`, `data/routes/`, `app-debug.apk`) are served directly from repo root by GitHub Pages.
- **Core Services (`app_source/src/services/`):**
  - `GpsEngine.js` - GPX parsing, Haversine distance, and topological/waypoint checkpointing.
  - `StorageEngine.js` - IndexedDB checkpoint caching via `localforage` (`WyrypaV2` / `route_cache`).
  - `MapOfflineService.js` + `sw.js` - OpenTopoMap tile pre-fetching and Cache API offline interception (`ultra-tiles-v2`).
  - `GpsTrackingService.js` - Capacitor/Web geolocation watch, interval ticking, and GPX route snapping.
- **CI/CD & Governance (`.github/workflows/`):** `ci.yml` (`web-check` lint/build, `android-check` test/APK), `pages.yml` (Pages deploy on `main`), and `cleanup-storage.yml` (weekly artifact/cache pruning).
