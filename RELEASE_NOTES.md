# Wyrypa Ultra-Trekking Tracker - Release Notes

This document describes every published version of the Wyrypa Ultra-Trekking Tracker across the Web app and Android app.

## v2.2.20 - 2026-09-09 (Web)

### Fixes
- Restored the Keep Screen Awake toggle in settings.

## v2.2.19 - 2026-09-09 (Web)

### Fixes
- Set the Korona Gor Brennej challenge date to 2026-09-13 and removed the outdated fallback date.

## v2.2.18 - 2026-09-09 (Web)

### New
- Displayed peak elevation directly in the Data Table.

### Changes & Improvements
- Enabled the section detail overlay card while viewing the map in fullscreen mode.

## v2.2.17 - 2026-09-09 (Web)

### Fixes
- Accurately matched all 20 peaks along the Korona Gor Brennej route.

## v2.2.16 - 2026-09-09 (Web)

### Fixes
- Automatically refreshed stored route checkpoints so updated route waypoints appear without manual cache clearing.

## v2.2.14 - 2026-09-09 (Web)

### New
- Added the Korona Gor Brennej (54 km) route with waypoint-based checkpoints and automatic peak discovery across long waypoint gaps.

### Changes & Improvements
- Hid the Tests and Training tabs for Korona Gor Brennej when unused.

### Fixes
- Fixed schedule rendering and bypassed stale browser caching when loading route data.

## v2.2.13 - 2026-07-20 (Web & Android)

### New
- Added a direct Android APK download button in the web app header (hidden inside the installed Android app).

## v2.2.12 - 2026-07-16 (Web & Android)

### Fixes
- Eliminated blurry section elevation sparklines in the Data Table on high-DPI screens.

## v2.2.11 - 2026-07-16 (Web & Android)

### Fixes
- Eliminated blurry rendering in the main elevation profile chart on high-DPI screens.

## v2.2.10 - 2026-07-12 (Web & Android)

### Changes & Improvements
- Promoted the unified tracker to the main portal entry and archived legacy standalone trackers.

### Fixes
- Fixed Pace vs Plan calculations when a trek spans across midnight into the next day.

## v2.2.9 - 2026-07-10 (Web & Android)

### New
- Displayed estimated clock arrival time (ETA) for each checkpoint in the Data Table based on the route start time.

## v2.2.8 - 2026-07-10 (Web & Android)

### Changes & Improvements
- Made custom action notes conditionally editable inside the section detail modal to save vertical screen space.

## v2.2.7 - 2026-07-10 (Web & Android)

### New
- Added support for creating, editing, and removing custom inventory items per route, plus custom notes on route actions.

## v2.2.6 - 2026-07-10 (Android)

### Changes & Improvements
- Published an updated Android APK build.

## v2.2.5 - 2026-07-09 (Web & Android)

### Fixes
- Resolved tab bar scrollbar issues, a modal crash, and an elevation profile indicator bug.

## v2.2.4 - 2026-07-09 (Web & Android)

### New
- Saved layout preferences and fullscreen toggle state across sessions.

### Changes & Improvements
- Improved schedule presentation.

## v2.2.3 - 2026-07-09 (Web & Android)

### Fixes
- Corrected inaccurate trail descriptions in route action timelines across datasets.

## v2.2.2 - 2026-07-09 (Web & Android)

### New
- Made map track segments directly clickable to select route sections.

## v2.2.1 - 2026-07-08 (Web & Android)

### New
- Added a Balanced checkpoint algorithm option, an 85% font scale setting, a custom route selector dropdown, and a fullscreen shrink toggle.

### Changes & Improvements
- Improved mobile split-bar dragging, desktop hover behavior, and visual distinction between manually selected sections and the active GPS section.

### Fixes
- Enforced strict GPS update intervals when stationary, fixed missing distance ranges in action notes, fixed auto-open overlay behavior, and prevented elevation profile tooltip clipping.

## v2.2.0 - 2026-07-08 (Web & Android)

### New
- Added fullscreen modes for the map, Data Table, and GPS tracking card (with elevation profile), section action detail modals, and live GPS signal quality indicators.

### Fixes
- Fixed modals appearing behind fullscreen views and map tiles failing to redraw after resizing.

## v2.1.9 - 2026-07-07 (Web & Android)

### New
- Added a global Keep Screen Awake toggle that automatically activates during offline map downloads, plus per-route state persistence.

### Changes & Improvements
- Added conflict-free pausing and auto-resuming when switching routes mid-download, custom confirmation dialogs, and improved offline cache progress reporting.

### Fixes
- Corrected topography descriptions across all route datasets.

## v2.1.8 - 2026-07-06 (Web)

### Changes & Improvements
- Made start times route-specific, removed hardcoded clock times from route datasets, and improved desktop map overlay sizing.

## v2.1.7 - 2026-07-06 (Web)

### New
- Added topological checkpoint type badges.

### Fixes
- Restored checkpoint window settings and fixed challenge date persistence.

## v2.1.6 & v2.1.5 - 2026-07-06 (Web)

### Fixes
- Eliminated a race condition when switching routes rapidly, refreshed checkpoint caches, and assigned individual challenge dates per route.

## v2.1.4 - 2026-07-06 (Web)

### New
- Added an in-app route selector dropdown, migrated the Wyrypa 100 km and Wyrypa 75 km routes into the unified tracker, and added direct launch links.

## v2.1.3 - 2026-07-05 (Web & Android)

### New
- Launched the unified V2 tracker and Android app with live GPS tracking and automatic resume, a floating section detail card, section zoom-to-fit button, mobile touch-drag map resizer, custom Android launcher icons, GPS permission prompts, and visible app version display.

## v1.x - 2026-05-27 to 2026-06-26 (Legacy Standalone Web Apps)

### New
- Initial standalone offline web trackers for Wyrypa 100 km and Wyrypa 75 km featuring bilingual Polish and English interfaces, offline topographic map tile caching, live GPS tracking with route snapping, and manual checkpoint pinning.
