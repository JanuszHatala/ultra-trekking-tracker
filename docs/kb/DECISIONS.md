# Architectural Decision Records

## ADR-001: Unified Data-Driven React/Vite Engine Replacing Legacy Standalone HTML Generators
- **Status:** Accepted
- **Context:** Legacy V1 (`build_standalone.py`, `build_standalone_75km.py`) duplicated all UI, map, and GPS logic across route-specific Python HTML generators, making bug fixes and new routes error-prone.
- **Decision:** Replace the static generators with a single React 19 + Vite 8 + Tailwind CSS 4 SPA (`app_source/`) that loads routes dynamically from `routes.json` and per-route `dataset.json` + `route.gpx` files. Legacy V1 files were archived in `legacy_archive.zip`.
- **Consequences:** Adding a route requires only adding a catalog entry and `dataset.json`/`route.gpx` pair, with zero engine code duplication.

## ADR-002: Hybrid GPX Waypoint & Topological Sliding-Window Checkpointing with Versioned IndexedDB Cache
- **Status:** Accepted
- **Context:** Different trekking routes either supply explicit `<wpt>` peak/checkpoint markers in GPX or rely on raw track points where manual checkpoints are absent; recomputing checkpoints on every load is slow on mobile.
- **Decision:** In `GpsEngine.js`, use explicit GPX `<wpt>` markers when present (auto-discovering intermediate peaks when gaps exceed `1.5 * maxWindowKm`), and otherwise run the anchored sliding-window algorithm (`strict` or `balanced`). Persist results in IndexedDB via `StorageEngine.js` using a version-prefixed key (`v13_...`) that clears prior entries on write.
- **Consequences:** Deterministic section numbering aligned with map markers; algorithm or GPX changes require bumping the cache prefix in `StorageEngine.js` to invalidate stale client caches.

## ADR-003: Client-Side Offline OpenTopoMap Tile Caching via Service Worker & Cache API
- **Status:** Accepted
- **Context:** Ultra-trekking routes cross mountain terrain with no cellular coverage, and mobile browsers exhibit `Vary` header mismatches and subdomain (`a`/`b`/`c`) fragmentation when matching cached tiles.
- **Decision:** Pre-fetch track-aligned tiles into `ultra-tiles-v2` via `MapOfflineService.js` (zooms 11-17 with buffering and retry backoff) and intercept tile requests in `sw.js`, normalizing subdomains to `a.tile.opentopomap.org`, matching with `{ ignoreVary: true, ignoreSearch: true }`, and returning a diagnostic SVG tile on offline cache misses.
- **Consequences:** Reliable 100% offline map rendering without a tile proxy backend; requires keeping `CACHE_NAME` in `MapOfflineService.js` and `TILE_CACHE` in `sw.js` synchronized.

## ADR-004: Capacitor 8 Android Shell Over Shared Web Bundle
- **Status:** Accepted
- **Context:** Browser PWAs face background GPS throttling and screen-sleep interruptions on Android during 12-to-30-hour treks.
- **Decision:** Wrap the Vite `dist/` bundle in Capacitor 8 (`app_source/android/`, `io.wyrypa.tracker`) using `@capacitor/geolocation` and `@capacitor-community/keep-awake`, and distribute `app-debug.apk` directly from the repository root / web header.
- **Consequences:** Single React codebase serves both Web/PWA and Android; releases require syncing `app_source/dist/`, `npx cap sync android`, and aligning `app_source/android/app/build.gradle` version fields with `app_source/package.json`.

## ADR-005: GitHub Pages Root Deployment, Semantic Branch Governance & Low-CI-Burn Automation
- **Status:** Accepted
- **Context:** GitHub Pages serves the repository root (`pages.yml`), while `app_source/` holds the buildable source and CI minutes/artifact storage are finite.
- **Decision:** Enforce PR-only merges to `main` from semantic branches (`feat/*`, `fix/*`, `chore/*`) with personal git identity, local verification before push, `ci.yml` (`web-check` + `android-check` on Node 24 / JDK 21), `pages.yml` ignoring `.github/**` and `.agents/**`, and weekly `cleanup-storage.yml` pruning artifacts > 1 day and caches > 3 days.
- **Consequences:** Prevents broken builds on `main` and bounds GitHub Actions storage/minute consumption; requires copying built web assets (and synced APK when releasing Android) to repo root.
