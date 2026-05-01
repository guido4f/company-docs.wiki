# Podrecaller → Apple Podcasts Parity: Gap Analysis and Paper-first Implementation Plan

This document compares the current app to docs/apple-podcasts-parity-plan.md and defines an actionable, phased plan to reach parity using React Native Paper components.

Last reviewed: 2025-09-23

---

## Executive Summary
- Current app already has the 4 conceptual areas (Listen Now, Browse, Library, Search) implemented with basic functionality (subscribe, play, simple downloads, add to Up Next, search).
- The UI is hand-rolled React Native views; no design system or React Native Paper yet.
- Major parity gaps: Design system & theming, Now Playing experience, queue management UI, Library segmentation & filters, Browse (editorial + charts + categories), Search typeahead & recents, Accounts/Sync, Subscriptions/IAP, Notifications, Transcripts, Deep links, Accessibility polish.
- Recommended approach: Adopt React Native Paper as the design foundation (Provider, theming, components), implement Phase 0 shell (tabs + theming + base components), then iterate by roadmap.

---

## Current Capability Snapshot
- Navigation: Single-file App.tsx with in-place screen switching; no bottom tab navigator.
- Screens present:
  - Listen Now: Shows one mock podcast and its episodes with basic play/download/Up Next.
  - Browse: Curated feeds list, subscribe/open.
  - Library: Lists subscriptions (mock + external), basic downloads list.
  - Search: Manual input + submit; shows results; can subscribe.
  - Show: Episodes list with play/download, subscribe, refresh for external feeds.
  - Settings: Dev credential storage for APIs.
- State: Custom stores (PodcastStore, UpNextStore) with basic player, subscriptions, downloads.
- Playback: Basic play/pause in-app, no advanced controls (speed, chapters, sleep timer, etc.).
- Theming: Inline styles; no light/dark semantic tokens.

---

## Design System and Paper Adoption (Phase 0)
Deliver visual parity foundation and keep logic intact.

Components mapping:
- App bars, headers → Paper Appbar
- Tabs → Paper BottomNavigation (or React Navigation + Paper integration)
- Buttons → Paper Button
- Inputs → Paper TextInput, Searchbar
- Cards/Rows → Paper Card, List.Item, Divider
- Badges → Paper Badge
- Chips/Filters → Paper Chip, SegmentedButtons

Tasks:
1) Install and configure React Native Paper and react-native-vector-icons; enable Paper Provider and theming (light/dark).
2) Create design tokens: typography scale, color palette (Apple Podcasts purple), spacing, radii.
3) Replace header/buttons/inputs in existing screens with Paper counterparts (non-functional visual swap only in Phase 0).
4) Introduce Bottom tabs with 4 tabs: Listen Now, Browse, Library, Search.
5) Create shared UI primitives: 
   - components/ui/{Screen, SectionHeader, EpisodeRowCard, ShowCard}
   - theme/{tokens.ts, theme.ts}

Acceptance criteria:
- App loads with PaperProvider and bottom tabs; all four screens accessible.
- All interactive elements use Paper components; no regressions in existing flows.
- Light/Dark toggles reflect semantic colors.

---

## Parity Roadmap by Phases

Phase 0: Design System & Shell (Visual Foundation)
- Paper Provider + custom theme (light/dark)
- Bottom tabs and large-title headers style
- Replace core UI with Paper components
- Add basic Appbar actions placeholder: Queue, Search, Settings

Phase 1: Library + Player Core
- Up Next queue UI with manual reorder (Paper List + drag-and-drop, e.g., @shopify/flash-list + gesture-handler)
- Now Playing screen (artwork, transport, scrubber, speed; initial minimal implementation)
- Download manager UI and settings (Wi‑Fi-only toggle, auto-delete policy placeholder)
- Library segmented control (Shows | Episodes | Downloaded | Saved) with SegmentedButtons; filters (Unplayed/New/Downloaded)
- Persist queue and play state; smart resume

Phase 2: Discovery & Search
- Browse editorial shelves (Paper Carousel or horizontal Card lists)
- Charts pages (Top Shows/Episodes) with region/category pickers (Paper Chip/SegmentedButtons)
- Categories grid/list; show detail polish (follow badge, latest ep)
- Search: typeahead suggestions + recent searches; scoped search (All/Shows/Episodes/Channels) with Searchbar and SegmentedButtons

Phase 3: Accounts & Sync
- Auth (Sign in with Apple/Google where applicable) – UI wiring
- Cloud sync models: follows, queue, progress, downloads metadata, settings
- Conflict resolution strategy (last-write-wins + merge for additive lists)

Phase 4: Subscriptions & Channels
- Channel pages (branding, included shows)
- Paid Subscriptions UI (entitlement state UI; restore purchases)
- Private RSS unlock flow (token input)

Phase 5: Transcripts & Accessibility
- Transcript view with time-synced cues; tap-to-seek
- Accessibility: labels, Dynamic Type, high-contrast, reduce motion

Phase 6: Notifications, Deep Links, Polish
- Local/push notification preferences per show
- Deep link routing (podrecaller://show/:id, episode/:id, search?q=)
- Animations, haptics, performance polish

---

## Detailed Task Breakdown (Initial Sprints)

Sprint A (Phase 0)
- Add dependencies and theming
- Create theme/tokens (colors: primary purple ~#B26CFF; neutrals; spacing 8-pt grid)
- Wrap App with PaperProvider; create BottomNavigation with 4 tabs
- Swap UI elements to Paper in Listen Now + Search first

Sprint B (Phase 1 start)
- Build NowPlayingScreen with: artwork, title/subtitle, play/pause, skip ±30s, slider, speed toggle
- Build UpNextScreen as a separate tab modal/sheet; enable add/reorder/remove
- Convert Library to segmented control; implement Saved list with local state

Sprint C (Phase 2 start)
- Implement Browse shelves (curated feeds → Cards); add Charts stub pages and Categories stub
- Implement Search suggestions + recent searches; scope bar

Each sprint should land behind feature flags where feasible.

---

## Acceptance Criteria (Per Parity Plan Sections)

Product & IA (Plan lines 8–21)
- 4 Tabs present with correct semantics
- Content types represented in UI: Shows, Episodes; Channels stubbed

Playback Experience (Plan lines 33–44)
- Phase 1 MVP: Now Playing with basic controls + resume position

Discovery & Browse (Plan lines 45–50)
- Editorial shelves from curated feeds; Charts/Categories stubs

Search (Plan lines 51–55)
- Searchbar with typeahead and recent history persisted locally

Subscriptions & Channels (Plan lines 56–61)
- Follow/Unfollow; Channels stub screen

Notifications (Plan lines 62–67)
- Local notification hooks (stub)

Sync & Accounts (Plan lines 68–72)
- Auth UI placeholders; data contracts defined

Transcripts & Accessibility (Plan lines 73–77)
- Transcript screen stub; VoiceOver labels on primary controls

Sharing & Links (Plan lines 78–81)
- Deep links schema documented and route stubs

Settings (Plan lines 82–88)
- Download rules toggles (UI only) and playback defaults (UI only)

---

## Engineering Foundations
- State management: keep current stores short-term; prepare for extraction to a single state layer (e.g., Zustand/Redux) as complexity grows.
- Networking: add fetch clients with retry/backoff for feeds and search; cache via ETag.
- Local DB: evaluate SQLite/WatermelonDB for library/queue/downloads persistence.

---

## Risk & Mitigation
- Introducing Paper may cause layout regressions → migrate screen-by-screen behind a feature flag.
- Playback engine gaps → scope Now Playing to existing capabilities first; add speed/scrubber later.
- Charts/Search services dependencies → start with mocked data and local indexing.

---

## Next Actions
1) Adopt React Native Paper (Provider + theme) and bottom tabs shell.
2) Replace Listen Now and Search UI with Paper components.
3) Land Now Playing MVP and Up Next screen in Phase 1.

# Podrecaller → Apple Podcasts Parity: Gap Analysis and Paper-first Implementation Plan

This document compares the current app to docs/apple-podcasts-parity-plan.md and defines an actionable, phased plan to reach parity using React Native Paper components.

Last reviewed: 2025-09-23

---

## Executive Summary
- Current app already has the 4 conceptual areas (Listen Now, Browse, Library, Search) implemented with basic functionality (subscribe, play, simple downloads, add to Up Next, search).
- The UI is hand-rolled React Native views; no design system or React Native Paper yet.
- Major parity gaps: Design system & theming, Now Playing experience, queue management UI, Library segmentation & filters, Browse (editorial + charts + categories), Search typeahead & recents, Accounts/Sync, Subscriptions/IAP, Notifications, Transcripts, Deep links, Accessibility polish.
- Recommended approach: Adopt React Native Paper as the design foundation (Provider, theming, components), implement Phase 0 shell (tabs + theming + base components), then iterate by roadmap.

---

## Progress Tracker

Phase 0: Design System & Shell
- [x] Paper Provider + custom theme (light/dark)
- [x] Top tabs using Paper SegmentedButtons
- [x] Replace core UI with Paper components on key screens (Search, headers/Appbar)
- [x] Add basic Appbar actions: Queue and Now Playing

Phase 1: Library + Player Core (initial)
- [x] Now Playing MVP (artwork placeholder, title/subtitle, play/pause, ±30s seek, position)
- [x] Now Playing enhanced (progress scrubber, speed control 0.5x-2x, persistence)
- [x] Up Next queue UI with manual reorder (Move Up/Down) and remove
- [x] Up Next enhanced (Clear Played functionality with header and main action)
- [x] Persist queue (AsyncStorage via UpNextStore)
- [x] Persist play state (PodcastStore @player with speed)
- [x] Library segmented control (Shows | Episodes | Downloaded | Saved)
- [x] Download manager UI toggles (Wi‑Fi-only, auto-delete placeholders)

Phase 2: Discovery & Search (initial)
- [x] Browse enhanced (Featured/Charts/Categories segmented tabs)
- [x] Charts stubs (Top Shows, Top Episodes, New & Noteworthy placeholders)
- [x] Categories list (10 popular categories with show counts)
- [x] Search enhanced (recent searches persistence, typeahead suggestions)
- [x] Search scoped (All/Shows/Episodes filter with result counts)

Notes:
- Reorder uses simple Move Up/Down buttons to avoid adding gesture libs in MVP. Drag-and-drop can be added later.

---

## Current Capability Snapshot
- Navigation: Single-file App.tsx with in-place screen switching; no bottom tab navigator.
- Screens present:
  - Listen Now: Shows one mock podcast and its episodes with basic play/download/Up Next.
  - Browse: Curated feeds list, subscribe/open.
  - Library: Lists subscriptions (mock + external), basic downloads list.
  - Search: Manual input + submit; shows results; can subscribe.
  - Show: Episodes list with play/download, subscribe, refresh for external feeds.
  - Settings: Dev credential storage for APIs.
- State: Custom stores (PodcastStore, UpNextStore) with basic player, subscriptions, downloads.
- Playback: Basic play/pause in-app, no advanced controls (speed, chapters, sleep timer, etc.).
- Theming: Inline styles; no light/dark semantic tokens.

---

## Design System and Paper Adoption (Phase 0)
Deliver visual parity foundation and keep logic intact.

Components mapping:
- App bars, headers → Paper Appbar
- Tabs → Paper BottomNavigation (or React Navigation + Paper integration)
- Buttons → Paper Button
- Inputs → Paper TextInput, Searchbar
- Cards/Rows → Paper Card, List.Item, Divider
- Badges → Paper Badge
- Chips/Filters → Paper Chip, SegmentedButtons

Tasks:
1) Install and configure React Native Paper and react-native-vector-icons; enable Paper Provider and theming (light/dark).
2) Create design tokens: typography scale, color palette (Apple Podcasts purple), spacing, radii.
3) Replace header/buttons/inputs in existing screens with Paper counterparts (non-functional visual swap only in Phase 0).
4) Introduce Bottom tabs with 4 tabs: Listen Now, Browse, Library, Search.
5) Create shared UI primitives: 
   - components/ui/{Screen, SectionHeader, EpisodeRowCard, ShowCard}
   - theme/{tokens.ts, theme.ts}

Acceptance criteria:
- App loads with PaperProvider and bottom tabs; all four screens accessible.
- All interactive elements use Paper components; no regressions in existing flows.
- Light/Dark toggles reflect semantic colors.

---

## Parity Roadmap by Phases

Phase 0: Design System & Shell (Visual Foundation)
- Paper Provider + custom theme (light/dark)
- Bottom tabs and large-title headers style
- Replace core UI with Paper components
- Add basic Appbar actions placeholder: Queue, Search, Settings

Phase 1: Library + Player Core
- Up Next queue UI with manual reorder (Paper List + drag-and-drop, e.g., @shopify/flash-list + gesture-handler)
- Now Playing screen (artwork, transport, scrubber, speed; initial minimal implementation)
- Download manager UI and settings (Wi‑Fi-only toggle, auto-delete policy placeholder)
- Library segmented control (Shows | Episodes | Downloaded | Saved) with SegmentedButtons; filters (Unplayed/New/Downloaded)
- Persist queue and play state; smart resume

Phase 2: Discovery & Search
- Browse editorial shelves (Paper Carousel or horizontal Card lists)
- Charts pages (Top Shows/Episodes) with region/category pickers (Paper Chip/SegmentedButtons)
- Categories grid/list; show detail polish (follow badge, latest ep)
- Search: typeahead suggestions + recent searches; scoped search (All/Shows/Episodes/Channels) with Searchbar and SegmentedButtons

Phase 3: Accounts & Sync
- Auth (Sign in with Apple/Google where applicable) – UI wiring
- Cloud sync models: follows, queue, progress, downloads metadata, settings
- Conflict resolution strategy (last-write-wins + merge for additive lists)

Phase 4: Subscriptions & Channels
- Channel pages (branding, included shows)
- Paid Subscriptions UI (entitlement state UI; restore purchases)
- Private RSS unlock flow (token input)

Phase 5: Transcripts & Accessibility
- Transcript view with time-synced cues; tap-to-seek
- Accessibility: labels, Dynamic Type, high-contrast, reduce motion

Phase 6: Notifications, Deep Links, Polish
- Local/push notification preferences per show
- Deep link routing (podrecaller://show/:id, episode/:id, search?q=)
- Animations, haptics, performance polish

---

## Detailed Task Breakdown (Initial Sprints)

Sprint A (Phase 0)
- Add dependencies and theming
- Create theme/tokens (colors: primary purple ~#B26CFF; neutrals; spacing 8-pt grid)
- Wrap App with PaperProvider; create BottomNavigation with 4 tabs
- Swap UI elements to Paper in Listen Now + Search first

Sprint B (Phase 1 start)
- Build NowPlayingScreen with: artwork, title/subtitle, play/pause, skip ±30s, slider, speed toggle
- Build UpNextScreen as a separate tab modal/sheet; enable add/reorder/remove
- Convert Library to segmented control; implement Saved list with local state

Sprint C (Phase 2 start)
- Implement Browse shelves (curated feeds → Cards); add Charts stub pages and Categories stub
- Implement Search suggestions + recent searches; scope bar

Each sprint should land behind feature flags where feasible.

---

## Acceptance Criteria (Per Parity Plan Sections)

Product & IA (Plan lines 8–21)
- 4 Tabs present with correct semantics
- Content types represented in UI: Shows, Episodes; Channels stubbed

Playback Experience (Plan lines 33–44)
- Phase 1 MVP: Now Playing with basic controls + resume position

Discovery & Browse (Plan lines 45–50)
- Editorial shelves from curated feeds; Charts/Categories stubs

Search (Plan lines 51–55)
- Searchbar with typeahead and recent history persisted locally

Subscriptions & Channels (Plan lines 56–61)
- Follow/Unfollow; Channels stub screen

Notifications (Plan lines 62–67)
- Local notification hooks (stub)

Sync & Accounts (Plan lines 68–72)
- Auth UI placeholders; data contracts defined

Transcripts & Accessibility (Plan lines 73–77)
- Transcript screen stub; VoiceOver labels on primary controls

Sharing & Links (Plan lines 78–81)
- Deep links schema documented and route stubs

Settings (Plan lines 82–88)
- Download rules toggles (UI only) and playback defaults (UI only)

---

## Engineering Foundations
- State management: keep current stores short-term; prepare for extraction to a single state layer (e.g., Zustand/Redux) as complexity grows.
- Networking: add fetch clients with retry/backoff for feeds and search; cache via ETag.
- Local DB: evaluate SQLite/WatermelonDB for library/queue/downloads persistence.

---

## Risk & Mitigation
- Introducing Paper may cause layout regressions → migrate screen-by-screen behind a feature flag.
- Playback engine gaps → scope Now Playing to existing capabilities first; add speed/scrubber later.
- Charts/Search services dependencies → start with mocked data and local indexing.

---

## Next Actions
1) Adopt React Native Paper (Provider + theme) and bottom tabs shell.
2) Replace Listen Now and Search UI with Paper components.
3) Land Now Playing MVP and Up Next screen in Phase 1.
