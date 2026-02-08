# Apple Podcasts Parity Plan for `podrecaller`

## Goal
Transform the existing `podrecaller` app into a full-featured podcasts client with feature parity and visual parity with Apple Podcasts.
using react native paper components
---

## Product & Information Architecture
- Define top-level navigation with 4 tabs mirroring Apple Podcasts:
  - Listen Now (personal feed, Up Next queue, continue listening, recommendations)
  - Browse (editorial collections, charts, featured, categories, curated shelves)
  - Library (Shows, Episodes, Downloaded, Saved, Recently Added, Channels)
  - Search (global search, suggestions, recent searches)
- Content types/parity:
  - Shows, Episodes, Channels, Subscriptions, Collections, Categories.
- User account modes:
  - Anonymous (local library only), Signed-in (sync library/subscriptions across devices).
- Monetization model:
  - Support podcast Subscriptions (paid channels, subscriber-only episodes) via platform IAP (App Store) and private RSS auth tokens.

---

## Feature Parity Checklist

### Library & Organization
- Follow/Unfollow Shows and Channels.
- Up Next queue with manual reorder, automatic add-on play completion, and settings (auto-add new episodes from followed shows).
- Saved/Bookmarks for episodes.
- Downloaded management with storage quota, auto-delete after played, Wi‑Fi-only downloads.
- Smart filters: Unplayed, Newly Released, Recently Updated, Only Downloaded.
- OPML import/export for subscriptions.

### Playback Experience
- Now Playing screen with:
  - Large artwork, episode title, show title, channel badge.
  - Transport controls: play/pause, skip forward/back (customizable 10–60s), scrubber.
  - Chapters view with current chapter indicator and scrub-to-chapter.
  - Playback speed (0.5–3x), Silence skip, Volume boost/Loudness normalize.
  - Sleep timer presets and end-of-episode.
  - AirPlay/Cast/Bluetooth routing.
  - Share (deep links with episode timestamp).
- Background audio, remote controls (Lock Screen, Control Center, headset buttons, CarPlay/Android Auto).
- Smart resume from last position; cloud-synced progress.

### Discovery & Browse
- Editorial home (curated shelves, hero banners, featured channels, seasonal collections).
- Charts: Top Shows, Top Episodes (global and per category/region).
- Categories/Genres with localized naming.
- Personalized recommendations: because-you-listen-to, trending near you, new from followed shows.

### Search
- Typeahead suggestions (shows, episodes, channels, people).
- Search by title, author, description, transcripts if available.
- Recent searches and clear history.

### Subscriptions & Channels
- Channels pages: branding, description, included shows.
- Paid Subscriptions with benefits (ad-free, early access, bonus episodes) using platform IAP.
- Handle subscriber-only feed URLs (private RSS with auth headers/token).
- Subscription management: restore purchases, device transfer, renewal states.

### Notifications
- Push/local notifications for:
  - New episode releases (per show/channel settings).
  - Download completed, up-next changes.
- Digest option to batch alerts.

### Sync & Accounts
- Sign-in options: Apple ID/Sign in with Apple (iOS), Google, email.
- Cloud sync of: follows, library, up-next queue, play state, downloads metadata, settings.
- Conflict resolution strategy (last-write-wins + merge for additive lists like follows).

### Transcripts & Accessibility
- Time-synced Transcripts view with seek-on-tap.
- Search within transcript.
- Accessibility: VoiceOver/Screen Reader labels, Dynamic Type, high contrast, reduce motion.

### Sharing & Links
- Deep link schema for show, episode, channel, search.
- Universal links/App links; open from web links.

### Settings
- Playback defaults (skip intervals, speed, silence skip, loudness normalize).
- Download rules (Wi‑Fi only, auto-download followed shows, storage limit).
- Notifications per show/channel.
- Privacy controls (analytics opt-in, transcript usage, personalized recommendations toggle).
- Region selection for charts/categorization.

---

## Visual and Style Parity With Apple Podcasts

### Global Styling
- Typography: use SF Pro (Display/Text). Sizes per iOS HIG; Dynamic Type support.
- Color: primary purple similar to Apple Podcasts (#A65CF2 to #B26CFF range), neutrals from iOS system palette, semantic colors for light/dark.
- Icons: SF Symbols equivalents; weight and scale per control size.
- Layout: iOS large titles navigation bars, UITabBar/TabView style tabs, inset grouped lists, cards with 12–16pt corner radius.
- Spacing: 8pt base grid; 16–24pt for section paddings.
- Motion: subtle spring on play/pause, parallax on artwork, reduce motion respect.
- Haptics: light impact on key actions (follow, add to Up Next).

### Screen-by-Screen UI
- Listen Now:
  - Large hero card for currently playing/continue listening.
  - Up Next horizontal list with drag-to-reorder.
  - Personalized shelves (New Episodes, Recently Played, For You).
- Browse:
  - Editorial hero banner, section headers with See All.
  - Charts: numbered list with small artwork tiles.
- Library:
  - Segmented control for Shows | Episodes | Downloaded | Saved.
  - Show cells: square artwork, title, latest episode subtitle, unplayed badge.
  - Show detail: header with artwork, follow button, channel link, seasons, episodes list with filter.
- Search:
  - Search field with scope bar (All/Shows/Episodes/Channels).
  - Recent searches list; popular searches.
- Now Playing:
  - Dominant artwork, blurred background, gradient scrim.
  - Toolbar: AirPlay, Queue, Transcript, Share.
  - Bottom sheet for chapters and Up Next.

- Provide both Light and Dark Mode themes.

---

## Engineering Tasks (Client)

### Foundation
- Introduce feature flags for incremental rollout.
- Establish design system tokens and components:
  - Typography, Color, Spacing, Buttons, Chips, Cards, ListItem, Badge, Tabs, SegmentedControl, SearchBar.
- State management architecture (e.g., Redux/Zustand/MobX or SwiftUI @State/ObservableObject depending on stack).
- Networking layer with retry, backoff, caching (ETag, If-None-Match).

### Data & Playback
- RSS/Atom/JSON ingestion for podcasts (with iTunes extensions).
- Parser for chapters (MP3 ID3, M4A chapters) and linked JSON/Podcasting 2.0 chapters.
- Audio engine with:
  - Gapless playback, pitch-correct time stretching (speed), loudness normalization, silence trimming.
  - Background mode, remote command center integration.
  - Queue manager with persistence and reordering.
- Download manager:
  - Partial downloads, resume, checksum validation, disk quotas, auto-delete policies.
- Local database (e.g., SQLite/Room/Core Data/Realm) for library, progress, downloads.

### Discovery & Search
- Client-side search index for offline (optional) and server search API integration.
- Typeahead endpoint; debounce and caching of results.
- Charts endpoints with region and category filters.

### Accounts & Sync
- OAuth for Sign in with Apple/Google.
- Endpoints: follow, unfollow, upNext, progress, downloads, settings.
- Sync engine with delta updates and conflict resolution.

### Subscriptions & Payments
- In-app purchase integration (StoreKit 2 on iOS / Play Billing on Android / Web IAP).
- Receipt validation backend; entitlements cache; subscriber-only feed unlock.

### Notifications
- Push notification registration, topic subscriptions per show.
- In-app notification center; local notifications for downloads complete.

### Transcripts
- Display time-synced transcripts; support SRT/VTT/JSON formats.
- Search within transcript; tap-to-seek.

### Deep Linking
- Universal link handling for podrecaller://show/:id, .../episode/:id, .../channel/:id, .../search?q=.

---

## Backend and Infrastructure Tasks
- Podcast ingestion service:
  - Crawl and refresh feeds; normalize iTunes fields; detect updates.
  - Store shows, episodes, channels, categories; dedupe by GUID/enclosures.
- Assets pipeline:
  - Artwork proxy/resizer, WebP/HEIF variants, CDN caching, color extraction for theming.
- Search service:
  - Index on title, author, description, transcript, popularity; autocomplete.
- Charts computation:
  - Rankings by follows, velocity, downloads; per region/category.
- Recommendations system:
  - Collaborative + content-based filtering; cold-start using charts and categories.
- User service:
  - Accounts, follows, libraries, up-next queues, play states.
- Subscription service:
  - Products, pricing, entitlements; IAP receipt validation; subscriber-only asset access.
- Notifications service:
  - Topic fan-out for show releases; digest batching; APNs/FCM integration.
- Transcripts service (optional):
  - Store and serve transcripts, alignment, search index.
- Analytics/metrics pipeline:
  - Engagement events (play, complete, skip), retention, funnel; privacy-aware.

---

## Data Model Additions (Sketch)
```
User { id, region, settings, ... }
Show { id, title, author, artworkUrl, channelId, categoryIds[], rssUrl, explicit }
Episode { id, showId, title, description, pubDate, duration, enclosureUrl, guid, hasChapters, transcriptId }
Channel { id, title, description, artworkUrl, isPaid }
Follow { userId, showId, createdAt }
UpNextItem { userId, episodeId, position, addedAt }
Progress { userId, episodeId, positionSeconds, updatedAt }
Download { userId, episodeId, status, bytes, updatedAt }
Subscription { userId, channelId, entitlementState, expiry }
Transcript { id, format, cues[] }
ChartEntry { region, categoryId, rank, itemType, itemId, score }
```

---

## QA, Accessibility, and Compliance
- Automated tests:
  - Unit tests for parsers, audio engine, reducers.
  - Integration tests: queue behavior, download/resume, sync conflicts.
  - UI tests for critical flows (playback, follow, search, subscribe, download).
- Accessibility testing with screen readers; color contrast audits.
- Performance budgets: startup time, first contentful paint, audio start latency, memory.
- Privacy:
  - Clear privacy policy, data minimization, anonymous analytics by default or opt-in.
  - Comply with App Store guidelines for subscriptions and account deletion.

---

## Migration Plan
- Data migrations for existing podrecaller users (map follows, saved episodes, progress).
- Feature-flag rollouts: start with Library + Now Playing, then Search, Browse, Subscriptions.
- Backfill scripts to ingest top shows and build initial charts.

---

## Delivery Roadmap (High-Level)
- Phase 0: Design system, navigation shell, Now Playing MVP.
- Phase 1: Library (Follows, Downloads, Up Next), local DB, audio engine features.
- Phase 2: Search + Browse (charts, categories), feed ingestion pipeline.
- Phase 3: Accounts + Sync, notifications.
- Phase 4: Subscriptions & Channels, IAP.
- Phase 5: Transcripts, recommendations, editorial tools.
- Phase 6: Polish: haptics, animations, accessibility, performance.

---

## Style Implementation Notes (Per Platform)
- iOS:
  - Use UIKit/SwiftUI with Large Title UINavigationBarAppearance, UITabBarAppearance.
  - SF Pro and SF Symbols via system APIs; dynamic colors with semantic roles.
  - MPNowPlayingInfoCenter and AVAudioSession for background audio.
- Android:
  - Material 3 with custom theming to mimic Apple Podcasts look without violating platform norms; use TabLayout, BottomNavigationView, Media3 for playback, ExoPlayer features for speed/silence skip.
- Web/React:
  - Implement Design Tokens with CSS variables; use system-ui, -apple-system, Segoe UI, Roboto stack.
  - Respect prefers-color-scheme; use SF Symbol-like icon set or SVGs.

---

## Risks and Considerations
- Licensing for transcripts and editorial artwork.
- IAP review complexity; handling subscription entitlements correctly.
- Regional content and charts localization.
- Storage/bandwidth costs for downloads and artwork.

---

## Success Metrics
- Playback start success rate, crash-free sessions.
- 7-day retention, episodes completed per user.
- Search-to-play conversion rate.
- Follow and subscription conversion rates.

---

## How to Use This Document
- This file lives at docs/apple-podcasts-parity-plan.md.
- Convert to a task tracker by turning each subsection into epics and tickets.
- Use the phases in the Delivery Roadmap for milestone planning.

---

Last updated: 2025-09-14 09:33
