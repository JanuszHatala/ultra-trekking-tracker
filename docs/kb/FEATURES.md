# Implemented Features

## 1. Multi-Route Catalog & Dynamic Loading
- **What it does:** Loads a catalog of trekking routes and dynamically fetches each route's `dataset.json` and `route.gpx` without rebuilding the app.
- **Key files:** [routes.json](../../routes.json), [App.jsx](../../app_source/src/App.jsx), [CustomSelect.jsx](../../app_source/src/components/CustomSelect.jsx), [app_source/public/routes.json](../../app_source/public/routes.json)
- **Behavior / Edge cases:**
  - Active catalog routes: `msb-134k` (Mały Szlak Beskidzki), `wyrypa-100k`, `wyrypa-75k`, and `korona-brennej-54k` (Korona Gor Brennej).
  - Route selection resolves from URL `?route=` query parameter, then `localStorage` (`ultra_last_route_id`), defaulting to `msb-134k`.
  - Uses cache-busting fetch behavior and `gpxRouteId` tracking to prevent race conditions during rapid route switches.

## 2. Topological GPX Engine & Checkpoint Caching
- **What it does:** Parses GPX tracks and waypoints, computes cumulative Haversine distances, and splits routes into logical sections with elevation gain/loss and ETA math.
- **Key files:** [GpsEngine.js](../../app_source/src/services/GpsEngine.js), [StorageEngine.js](../../app_source/src/services/StorageEngine.js)
- **Behavior / Edge cases:**
  - When a GPX file contains explicit `<wpt>` waypoints (such as `korona-brennej-54k`), checkpoints snap to those waypoints in strictly increasing track order and auto-discover intermediate peak checkpoints whenever a waypoint gap exceeds `1.5 * maxWindowKm`.
  - When no `<wpt>` waypoints are present, runs an anchored sliding window supporting `strict` and `balanced` (distance-penalty) algorithms using TrueClimb/TrueDrop prominence metrics.
  - Caches computed checkpoints in IndexedDB (`WyrypaV2` / `route_cache`) under `v13_<routeId>_<minWindow>_<maxWindow>_<algorithm>_wpt<count>` and clears stale entries on write.

## 3. Interactive Map & Offline Tile Caching
- **What it does:** Renders the GPX track, numbered checkpoints, live GPS position, and floating section overlay on Leaflet, with full offline OpenTopoMap tile pre-caching.
- **Key files:** [MapRenderer.jsx](../../app_source/src/components/MapRenderer.jsx), [MapOfflineService.js](../../app_source/src/services/MapOfflineService.js), [sw.js](../../sw.js)
- **Behavior / Edge cases:**
  - Renders the route trace in red (`#ef4444`), start marker as `S`, and subsequent checkpoints as numbered green-bordered circles; track segments and markers are clickable to select sections.
  - Supports fullscreen map mode with a portal-mounted section overlay card and `invalidateSize` handling on pane/resizer changes.
  - `sw.js` normalizes `a/b/c.tile.opentopomap.org` requests to `a.tile.opentopomap.org` and matches `ultra-tiles-v2` with `ignoreVary` and `ignoreSearch`; returns a diagnostic SVG tile with `z/x/y.png` when offline and uncached.
  - `MapOfflineService.js` pre-fetches track-aligned tiles with zoom buffering, exponential-backoff retries, conflict-free pause/auto-resume across route switches, and automatic `KeepAwake` activation during active downloads.

## 4. Live GPS Tracking & Route Snapping
- **What it does:** Tracks user location in real time on web and Android, snaps position to the GPX track, detects off-route state, and highlights the active section.
- **Key files:** [GpsTrackingService.js](../../app_source/src/services/GpsTrackingService.js), [MapRenderer.jsx](../../app_source/src/components/MapRenderer.jsx), [Overview.jsx](../../app_source/src/components/Overview.jsx)
- **Behavior / Edge cases:**
  - Requests location permissions via `@capacitor/geolocation` and enforces strict timer interval ticks even when the device is stationary.
  - Uses a restricted track search window (`[lastMatchedIndex - 150, lastMatchedIndex + 600]`) with automatic fallback to global track search when nearest distance exceeds 200 m.
  - Persists `gps_last_matched_index` and tracking active state in `localStorage` for automatic resume.
  - Displays GPS signal quality indicator and distinguishes manual section pinning from the live GPS active section.

## 5. Overview, Settings & State Persistence
- **What it does:** Provides route settings, challenge parameters, live GPS tracker card ("My Position"), and per-route state persistence.
- **Key files:** [Overview.jsx](../../app_source/src/components/Overview.jsx), [App.jsx](../../app_source/src/App.jsx)
- **Behavior / Edge cases:**
  - Persists per-route preferences under `ultra_state_<routeId>` (active tab, map visibility, selected section, GPS interval, checkpoint windows, algorithm, font scale `85%`/`100%`/`115%`/`130%`, fullscreen intent) and global settings (`ultra_lang` PL/EN, `ultra_keep_screen_on`).
  - Keep Screen Awake uses `@capacitor-community/keep-awake` and automatically activates during offline map downloads.
  - GPS Tracker Card computes live Pace vs Plan delta and clock ETA across multi-day (midnight-crossing) durations and supports fullscreen mode with the elevation profile included.

## 6. Data Table, Elevation Profiles & Custom Action Notes
- **What it does:** Displays section-by-section metrics, clock ETAs, peak elevations, slope-colored elevation profiles, and editable per-section action notes.
- **Key files:** [DataTable.jsx](../../app_source/src/components/DataTable.jsx), [ElevationProfile.jsx](../../app_source/src/components/ElevationProfile.jsx)
- **Behavior / Edge cases:**
  - Data Table omits the `0 km` start row, renders cumulative/section distance, elapsed time and clock ETA, total/section pace and speed, elevation gain/loss with peak elevation, aggregated `actionTimeline` notes, and inline section sparklines.
  - Both main `ElevationProfile` and Data Table sparkline canvases scale by `window.devicePixelRatio` for sharp rendering on high-DPI displays and support hover sync with the map.
  - Action modal supports conditionally editable custom user notes per section and renders inside fullscreen containers via React portals.

## 7. Tactical Tabs, Custom Inventory & Conditional Tab Visibility
- **What it does:** Renders structured preparation and race-day content for Tactics, Inventory, Schedule, Tests, and Training.
- **Key files:** [RichTabRenderer.jsx](../../app_source/src/components/RichTabRenderer.jsx), [Tests.jsx](../../app_source/src/components/Tests.jsx), [Training.jsx](../../app_source/src/components/Training.jsx), [App.jsx](../../app_source/src/App.jsx)
- **Behavior / Edge cases:**
  - Inventory supports adding, editing, and deleting custom items per route, persisted in `localStorage` under `ultra_inventory_custom_<routeId>`.
  - `Tests` and `Training` tabs are hidden for `korona-brennej-54k` when `dataset.tests` or `dataset.training` are empty.

## 8. Android Capacitor App & Web Distribution
- **What it does:** Packages the web application into a native Android APK and distributes both the web app and APK from GitHub Pages.
- **Key files:** [build.gradle](../../app_source/android/app/build.gradle), [capacitor.config.json](../../app_source/capacitor.config.json), [App.jsx](../../app_source/src/App.jsx), [pages.yml](../../.github/workflows/pages.yml)
- **Behavior / Edge cases:**
  - Android app ID is `io.wyrypa.tracker` (`WyrypaTracker`), targeting SDK 36 (minSdk 24) with JDK 21.
  - Web header displays an `APK` download link pointing to `/ultra-trekking-tracker/app-debug.apk`, automatically hidden when `Capacitor.isNativePlatform()` is true.
