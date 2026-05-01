# Podrecaller – GCP Architecture and Design (Google Auth + Go Cloud Functions + Transcripts + Search)

Last updated: 2025-09-26
Owner: Platform Architecture
Status: Proposed (RFC)


## 1. Objectives and Non-Goals

Objectives
- Add Google Authentication to the mobile/web app.
- Move recording and processing of user podcast activity (listen, download, subscribe) to a Go-based backend on Google Cloud Functions.
- Transcribe all listened and downloaded episodes (and optionally all episodes of subscribed shows) with metadata capture, episode notes, and ad extraction into a separate section.
- Persist transcripts and episode artifacts in Cloud Storage using content-addressed layout keyed by a stable Episode ID and a media hash to maximize reuse.
- Index transcripts for full-text search. Primary choice: Elastic (Elastic Cloud on GCP) with an optional GCP-native path.
- Provide user search across: a) listened episodes b) downloaded episodes c) subscribed series.
- Ensure privacy, security, and cost-efficiency at scale.

Non-Goals (for this phase)
- Building a social graph or multi-tenant editorial CMS.
- Real-time diarization/speaker ID beyond what the selected STT provides.
- Perfect ad detection. We start with pragmatic heuristics + markers.


## 2. High-Level Architecture

Key components
- Podrecaller App (React Native 0.76+ via Expo 54+)
  - Google Sign-In using Expo AuthSession or Firebase Auth (Google provider) with secure token storage.
  - ActivityTracker emits events (listen, download, subscribe) to backend.
  - Search UI queries backend Search API.
- API/Processing (GCP)
  - Google Cloud Functions (2nd gen) written in Go.
  - Pub/Sub for asynchronous processing pipeline.
  - Cloud Storage (GCS) for master artifacts: metadata JSON, raw/proxy media hash manifests, transcripts.
  - Cloud Tasks optional for idempotent HTTP jobs.
  - Speech-to-Text v2 (GCP) for transcription; fallback: Whisper on Cloud Run (optional).
  - Elasticsearch/OpenSearch (Elastic Cloud on GCP) for indexing and search.
  - Firestore (Native mode) or Cloud SQL for per-user activity and episode catalogs.
- Observability
  - Cloud Logging + Error Reporting + Cloud Trace.


## 3. Identity and Authentication

Frontend
- Use Expo AuthSession with Google Identity or Firebase Auth SDK for Google provider.
- Store short-lived access tokens in memory and refresh tokens in SecureStore (mobile) / memory (web) with rotating refresh.

Backend
- Accept OAuth Bearer tokens from the app. Verify via Google token introspection or Firebase Admin SDK.
- Map external subject (sub) to internal user ID stored in Firestore.

Authorization
- Row-level security on user-owned resources. Episode artifacts in GCS are stored under content-addressed paths and are world-inaccessible; access is mediated by backend.


## 4. Data Model (Logical)

User
- id: string (uid from Firebase/Google mapped)
- email: string | null
- createdAt, updatedAt

Podcast
- id: string (stable hash of feed URL) 
- title, image, publisher, feedUrl, itunesId? 

Episode
- id: string (stable from RSS GUID or enclosure URL hash)
- podcastId: string
- title, pubDate, duration, enclosureUrl, episodeNotes (raw HTML/MD), metadata (authors, season/episode numbers), md5Hash (of canonical media payload)

Activity
- userId, episodeId, type: 'listen' | 'download' | 'subscribe' (subscribe links to podcastId)
- timestamp, deviceInfo
- listenPosition?: number, completed?: boolean

Transcript
- episodeId, mediaHash, language, segments[], confidence, words[] (if enabled)
- ads: [{ start, end, confidence, rationale }]
- createdAt, engine: 'stt-v2' | 'whisper', version

IndexDocument
- id: `${episodeId}:${mediaHash}`
- fields: text (full), title, podcast, speakers?, topics?, timestamps
- facets: podcastId, date, language
- permissions: userId scope or global if shareable


## 5. Storage Strategy (Reuse First)

Content addressing and reuse
- Compute mediaHash = md5(enclosure bytes) or stronger SHA256 for integrity. Prefer SHA256; keep md5 for compatibility with the request.
- If two episodes reference the same media content (mirrors or duplicates), transcripts are reused by keying on mediaHash.
- Path conventions in GCS (single regional multi-region bucket per environment):
  - gs://podrecaller-{env}/episodes/{episodeId}/manifest.json
  - gs://podrecaller-{env}/media/{mediaHash}/audio.mp3 (optional proxy) 
  - gs://podrecaller-{env}/media/{mediaHash}/transcripts/{engine}/{version}/transcript.json
  - gs://podrecaller-{env}/media/{mediaHash}/ads/{engine}/{version}/ads.json
  - gs://podrecaller-{env}/episodes/{episodeId}/metadata.json (episode notes, normalized metadata)

Deduplication flow
- On activity, backend resolves episode, downloads headers or content to compute hash.
- Checks GCS for existing transcript by mediaHash.
- If exists, link episodeId -> mediaHash in manifest; skip re-transcription.
- If absent, enqueue a transcription job; store outputs under mediaHash path.


## 6. Processing Pipeline

Synchronous APIs (HTTP, Go Cloud Functions)
- POST /v1/activity: { type, episodeId, podcastId?, position? }
- POST /v1/download: { episodeId }
- POST /v1/subscribe: { podcastId }
- GET /v1/search?q=..&scope=listened|downloaded|subscribed
- GET /v1/episodes/:id/transcript (authorized access)

Asynchronous (Pub/Sub topics and subscribers)
- topic: media.hash.compute → sub: hasher
- topic: transcript.request → sub: transcribe-stt-v2
- topic: transcript.postprocess → sub: ads-extractor
- topic: index.upsert → sub: indexer-elastic

Ad extraction
- Phase 1 heuristic: detect music/jingle gaps + RSS/ID3 ad markers + loudness/energy spikes + sponsor keyword list.
- Store detected ad segments separately.

Indexing
- Build a flattened text field combining title, metadata, episode notes, and transcript text with position anchors.
- Store doc id as `${episodeId}:${mediaHash}`.
- Map userId to document permissions if private; or use per-user index alias.


## 7. Search Scopes

- Listened: filter by Activity.type = 'listen' and userId.
- Downloaded: filter by Activity.type = 'download' and userId.
- Subscribed: filter episodes where podcastId is in user subscriptions.
- Combine with full-text query; return snippets with timestamps to allow jump-to.


## 8. Proposed GCP Services and Justification

- Compute: Cloud Functions (2nd gen, Go) for simplicity and scale-to-zero. Optionally move long-running STT wrappers to Cloud Run with concurrency controls.
- Data: Firestore Native for user/activity/episode catalogs; GCS for heavy blobs.
- Queueing: Pub/Sub for asynchronous jobs.
- Transcription: Speech-to-Text v2 (GCP). Whisper large-v3 on Cloud Run as fallback for unsupported languages or cost/perf tuning.
- Search: Elastic Cloud on GCP (managed Elasticsearch) as primary. Alternatives in GCP: 
  - Vertex AI Search (managed, but opinionated and paid per query; may be overkill). 
  - OpenSearch self-managed on GKE (ops heavy). 
  - Typesense on Cloud Run (fast, but fewer features). 
  Choice: Elastic Cloud for mature full-text relevance, highlighting, and analyzers.


## 9. Security, Privacy, and Compliance

- AuthN: Verify Google/Firebase tokens on every request.
- AuthZ: Enforce userId scoping in Firestore queries and search index reads (per-user indices or filtered alias).
- Storage Security: 
  - Buckets private. Service Accounts with least privilege (SA-per-service).
  - Signed URLs for controlled client downloads when needed.
- PII: Minimize; store only required identifiers. Make transcripts private to users by default.
- Encryption: GCS CMEK optional; all data encrypted at rest and TLS in transit.
- Auditing: Cloud Audit Logs; access logs enabled on buckets.
- Data Retention: Configurable policies per user; GDPR delete with a single command removing Firestore docs, index docs, and GCS objects by mediaHash and episodeId.


## 10. Deployment and Releases

Environments
- dev, staging, prod GCP projects with isolated resources.

Infrastructure as Code
- Terraform modules for: 
  - Buckets (GCS), Pub/Sub topics/subscriptions, Firestore indexes.
  - Elastic Cloud deployment (via provider) or documented manual provisioning.
  - Service Accounts and IAM roles.

CI/CD
- GitHub Actions (or Cloud Build) workflows:
  - Lint + Test (frontend and Go functions).
  - Build and deploy Cloud Functions (go1.22) to target env on tagged release.
  - Run Terraform plan/apply with approvals.
  - Smoke tests: call /healthz of deployed functions.

Versioning
- Conventional commits → semantic release. 
- Mobile: app.json version bump; store release notes.
- Backend: function version labels and traffic splitting for canaries.

Rollback
- Keep N previous function revisions; instant rollback via traffic shift.


## 11. PlantUML Diagrams

Component Architecture

```plantuml
@startuml
skinparam componentStyle rectangle
rectangle "Podrecaller App" as App {
  [ActivityTracker]
  [Player]
  [Search UI]
}
node "GCP" {
  component "Cloud Functions (Go)" as CF
  queue "Pub/Sub" as PS
  database "Firestore" as FS
  storage "GCS" as GCS
  component "STT v2" as STT
}
cloud "Elastic Cloud (GCP)" as ES

App --> CF : HTTPS (OAuth Bearer)
CF --> FS : user/activity/episode
CF --> PS : enqueue jobs
PS --> CF : subscribers
CF --> GCS : store artifacts
CF --> STT : transcribe
CF --> ES : index/search
App --> ES : (no) [all via CF]
@enduml
```

Listen → Transcribe → Index Flow

```plantuml
@startuml
actor User
participant App
participant CF as "Cloud Functions"
queue PS as "Pub/Sub"
participant GCS
participant STT as "Speech-to-Text v2"
participant ES as "Elastic"

User -> App : Plays episode
App -> CF : POST /v1/activity {listen}
CF -> PS : publish media.hash.compute
PS -> CF : hasher subscriber
CF -> GCS : lookup mediaHash transcript
alt not found
  CF -> PS : publish transcript.request {mediaHash}
  PS -> CF : transcribe subscriber
  CF -> STT : transcribe(media)
  CF -> GCS : save transcript.json
  CF -> PS : publish index.upsert
else found
  CF -> PS : publish index.upsert
end
PS -> CF : indexer subscriber
CF -> ES : upsert index document
App -> CF : GET /v1/episodes/:id/transcript
CF -> GCS : read transcript
CF --> App : transcript JSON
@enduml
```

Search Flow (Listened scope)

```plantuml
@startuml
actor User
participant App
participant CF as "Search API"
participant ES as "Elastic"
participant FS as "Firestore"

User -> App : Search "battery life"
App -> CF : GET /v1/search?q=battery+life&scope=listened
CF -> FS : get user listened episodeIds
CF -> ES : query full-text + filter episodes
ES --> CF : hits with highlights
CF --> App : results + snippets + timestamps
@enduml
```


## 12. API Surface (Draft)

Headers
- Authorization: Bearer <token>
- X-Client: podrecaller/<version>

Endpoints
- POST /v1/activity
  - body: { episodeId: string, type: 'listen' | 'progress' | 'complete', position?: number }
  - 200 { ok: true }
- POST /v1/download { episodeId }
- POST /v1/subscribe { podcastId }
- GET /v1/search?q=..&scope=listened|downloaded|subscribed&limit=20&cursor=..
- GET /v1/episodes/:id/transcript
- GET /v1/healthz

Errors
- JSON problem+json with codes: unauthorized, forbidden, not_found, invalid_argument, rate_limited.


## 13. Mobile/Web App Changes

- Auth
  - Add Google Sign-In via Expo AuthSession or Firebase Auth (Google).
  - Store auth state in a Context with SecureStore persistence.
- Telemetry
  - Expand ActivityTracker to emit listen/download/subscribe with debounced progress events.
  - Ensure cleanup of listeners (AppState, playback events).
- Search UI
  - Add scopes toggle; show highlighted snippets and jump-to timestamps.
- Networking
  - API client with exponential backoff, auth token injection, and request tracing headers.
- Settings
  - Privacy controls: opt-in/out of transcription per podcast; data deletion request.


## 14. Transcription Details

- Engine: Speech-to-Text v2 with enhanced video model when available for conversational content; language auto-detect.
- Chunking: For long episodes, chunk by silence detection; stitch with timestamps.
- Normalization: Remove music-only segments; normalize punctuation; keep timestamps per sentence.
- Costs: Cache by mediaHash; reuse transcripts across users and feeds.


## 15. Ad Extraction (Phase 1)

- Heuristics: sponsor keyword dictionary, sudden loudness changes, music jingles; use RSS markers like <podcast:funding>, <podcast:chapters>, and IAB markers when present.
- Output: ads.json with segments and rationales. Mark confidence levels.
- Later: Train a simple classifier on labeled segments using Vertex AI.


## 16. Observability and SLOs

- SLOs: 
  - 99% of new listen events have transcripts ready within 30 minutes.
  - 99.9% API availability.
- Metrics: 
  - Transcription latency, cache hit rate (by mediaHash), index size growth, search latency.
- Alerts: On error rates, backlog depth in Pub/Sub, slow STT.


## 17. Cost Controls

- Reuse-first design drastically reduces STT spend.
- Tiered queues and concurrency limits for STT workers.
- Coldline/Archive tiers for old transcripts.
- Daily budget alerts via Billing export + Cloud Monitoring.


## 18. Deployment How-To (Summary)

- Provision infra with Terraform: buckets, topics, Firestore indexes, Elastic deployment.
- Deploy Go functions: `gcloud functions deploy api --gen2 --runtime go122 --region=...` (automated by CI).
- Configure App secrets via Expo for Google client IDs and API base URL.
- Smoke test and canary search traffic.


## 19. Open Questions / Next Steps

- Choose between Firebase Auth vs bare Google Identity for frontend simplicity. Proposal: Firebase Auth for SDK ergonomics and Admin verification.
- Decide on Elastic tier and region. Proposal: same region as main GCP project for latency.
- Data deletion automation and customer export tooling.


## 20. References

- Expo AuthSession
- Google Cloud Functions (2nd gen)
- Speech-to-Text v2
- Elastic Cloud on GCP
- Firestore best practices


## 12. Repository Locations for Backend and Infrastructure

The following directories contain the Go backend services (Cloud Functions) and Terraform infrastructure modules introduced in this RFC:

- backend/go
  - functions/activity_ingest — HTTP function to ingest user activity and publish to Pub/Sub
  - functions/transcribe_enqueue — CloudEvent (Pub/Sub) function to enqueue transcription tasks to GCS
  - functions/search_api — HTTP function (stub) for search
- infra/terraform
  - modules/pubsub — Pub/Sub topic + optional subscription module
  - modules/gcs_bucket — GCS bucket (versioning, lifecycle) module
  - modules/cloud_function — Cloud Function Gen2 deployment module (HTTP or Pub/Sub triggers)
  - environments/dev — Example composition to provision buckets, topics, and functions

See docs/backend-and-infra.md for details, environment variables, and deployment notes.
