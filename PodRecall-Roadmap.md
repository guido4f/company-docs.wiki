# Podrecaller Backend Implementation Roadmap

**Last Updated:** 2025-10-09
**Status:** Planning → Implementation
**Owner:** Platform Team

---

## Executive Summary

This document provides a comprehensive, prioritized implementation plan for the Podrecaller backend system based on the GCP architecture defined in `podrecaller-gcp-architecture.md`. The plan integrates the existing infrastructure (Terraform, Cloud Functions, GitHub Actions) with the full feature set needed for activity tracking, transcription, and search.

### Current State (✅ Completed)

1. **Infrastructure as Code**
   - Terraform modules for Cloud Functions, Pub/Sub, GCS, Cloud SQL
   - VPC networking with private IP support for Cloud SQL
   - GitHub Actions CI/CD with Workload Identity Federation
   - Liquibase database migrations pipeline

2. **Core Services (Stubbed)**
   - `activity_ingest`: HTTP endpoint publishing to Pub/Sub ✅
   - `transcribe_enqueue`: Pub/Sub subscriber writing task files to GCS ✅
   - `search_api`: Stubbed search endpoint ✅

3. **Database**
   - Cloud SQL PostgreSQL 14 instance
   - Public + Private IP configuration
   - Initial schema_version table via Liquibase

### Target State

A fully functional podcast activity tracking and search system with:
- User authentication (Google OAuth)
- Activity tracking (listen, download, subscribe)
- Automated transcription with content addressing and deduplication
- Full-text search across user's podcast library
- Monitoring, alerting, and observability

---

## Implementation Phases

### Phase 1: Database Schema & Core Data Model (Week 1-2)

**Goal:** Establish the persistence layer for users, podcasts, episodes, and activity.

#### Tasks

1. **Database Schema Design**
   - Create tables: `users`, `podcasts`, `episodes`, `user_activity`, `transcripts`, `media_hashes`
   - Add indexes for common queries (user_id, episode_id, podcast_id, created_at)
   - Implement foreign key constraints and ON DELETE CASCADE rules

2. **Liquibase Changesets**
   - `0002-create-users-table.xml`
   - `0003-create-podcasts-table.xml`
   - `0004-create-episodes-table.xml`
   - `0005-create-user-activity-table.xml`
   - `0006-create-transcripts-table.xml`
   - `0007-create-media-hashes-table.xml`
   - `0008-add-indexes.xml`

3. **Database Connection Library**
   - Create `backend/go/pkg/db` package
   - Implement connection pooling with Cloud SQL connector
   - Add helper functions for common queries
   - Support both local dev (via proxy) and production (unix socket)

**Deliverables:**
- Complete database schema
- Liquibase changesets successfully applied via GitHub Actions
- Reusable Go database connection package

**Files to Create/Modify:**
- `db/changelog/0002-create-users-table.xml` through `0008-add-indexes.xml`
- `backend/go/pkg/db/connection.go`
- `backend/go/pkg/db/models.go`

---

### Phase 2: Enhanced Activity Ingestion (Week 2-3)

**Goal:** Store activity events in database, enrich with podcast/episode metadata.

#### Tasks

1. **Update `activity_ingest` Function**
   - Add database writes for activity events
   - Implement upsert logic for podcasts and episodes
   - Add transaction support for atomicity
   - Keep Pub/Sub publishing for async processing

2. **Metadata Enrichment**
   - Create separate function or add to activity_ingest: `enrich_metadata`
   - Fetch RSS feed for podcast if not in database
   - Extract episode details from feed
   - Store normalized metadata

3. **Error Handling & Retry**
   - Add exponential backoff for database operations
   - Implement dead-letter queue for failed activities
   - Add structured logging with request IDs

**Deliverables:**
- Activity events persisted to database
- Automatic podcast/episode discovery from RSS feeds
- Robust error handling and retry logic

**Files to Create/Modify:**
- `backend/go/functions/activity_ingest/main.go`
- `backend/go/pkg/rss/parser.go` (new)
- `backend/go/pkg/db/activity.go` (new)
- `backend/go/pkg/db/episodes.go` (new)

---

### Phase 3: Content-Addressed Storage & Transcription Pipeline (Week 3-5)

**Goal:** Implement media hash computation, deduplication, and transcription workflow.

#### Tasks

1. **Media Hash Worker**
   - Create new function: `media_hasher`
   - Subscribe to `media.hash.request` Pub/Sub topic
   - Download enclosure headers/partial content
   - Compute SHA256 hash
   - Store in `media_hashes` table
   - Publish to `transcript.request` if new hash

2. **GCS Bucket Structure**
   - Implement content-addressed paths:
     - `gs://podrecaller-{env}/episodes/{episodeId}/manifest.json`
     - `gs://podrecaller-{env}/media/{mediaHash}/audio.mp3`
     - `gs://podrecaller-{env}/media/{mediaHash}/transcripts/stt-v2/transcript.json`
   - Add lifecycle policies for cost optimization

3. **Transcription Worker**
   - Create new function: `transcriber_stt`
   - Subscribe to `transcript.request` topic
   - Use GCP Speech-to-Text v2 API
   - Store transcript JSON in content-addressed GCS path
   - Write transcript metadata to database
   - Publish to `transcript.postprocess` topic

4. **Deduplication Logic**
   - Check `media_hashes` table before hashing
   - Link episodes to existing transcripts via media hash
   - Update `transcripts` table with reuse count

**Deliverables:**
- Automated media hash computation
- Content-addressed storage in GCS
- Working transcription pipeline
- Transcript deduplication system

**Files to Create/Modify:**
- `backend/go/functions/media_hasher/main.go` (new)
- `backend/go/functions/transcriber_stt/main.go` (new)
- `backend/go/pkg/gcs/storage.go` (new)
- `backend/go/pkg/transcription/stt_client.go` (new)
- `infra/terraform/environments/dev/main.tf` (add new functions)

---

### Phase 4: Ad Detection & Post-Processing (Week 5-6)

**Goal:** Extract ad segments from transcripts using heuristics.

#### Tasks

1. **Ad Extractor Function**
   - Create new function: `ad_extractor`
   - Subscribe to `transcript.postprocess` topic
   - Implement heuristics:
     - Music/jingle detection (silence gaps)
     - Sponsor keyword matching
     - Episode marker detection (RSS/ID3)
   - Store ad segments in GCS and database

2. **Transcript Enhancement**
   - Add speaker labels if available from STT
   - Generate summary/topics using LLM (optional)
   - Extract chapters from episode notes

**Deliverables:**
- Ad detection system with configurable heuristics
- Enhanced transcript metadata

**Files to Create/Modify:**
- `backend/go/functions/ad_extractor/main.go` (new)
- `backend/go/pkg/audio/analysis.go` (new)
- `db/changelog/0009-add-ads-table.xml` (new)

---

### Phase 5: Search Infrastructure (Week 6-8)

**Goal:** Index transcripts and enable full-text search.

#### Tasks

1. **Elasticsearch/OpenSearch Setup**
   - Provision Elastic Cloud on GCP OR
   - Deploy OpenSearch on Cloud Run
   - Configure authentication and network access
   - Create index templates with field mappings

2. **Indexer Function**
   - Create new function: `search_indexer`
   - Subscribe to `index.upsert` topic
   - Build search documents from transcripts + metadata
   - Upsert to Elasticsearch
   - Handle failures with retry

3. **Search API Implementation**
   - Update `search_api` function
   - Implement query parsing
   - Add scope filters (listened/downloaded/subscribed)
   - Return results with snippets and timestamps
   - Add pagination

4. **User Permissions**
   - Filter search results by user_id
   - Implement per-user index aliases OR
   - Use Elasticsearch document-level security

**Deliverables:**
- Operational Elasticsearch cluster
- Automated indexing pipeline
- Functional search API with scopes

**Files to Create/Modify:**
- `backend/go/functions/search_indexer/main.go` (new)
- `backend/go/functions/search_api/main.go` (major update)
- `backend/go/pkg/search/elasticsearch.go` (new)
- `infra/terraform/modules/elasticsearch/` (new module)

---

### Phase 6: Authentication & Authorization (Week 8-9)

**Goal:** Secure all endpoints with Google OAuth and implement user verification.

#### Tasks

1. **Firebase Auth Setup**
   - Create Firebase project
   - Configure Google OAuth provider
   - Add web/mobile OAuth client IDs

2. **Token Verification Middleware**
   - Create `backend/go/pkg/auth/middleware.go`
   - Verify Firebase ID tokens
   - Extract user_id from token claims
   - Map to internal user ID

3. **Update All Functions**
   - Add auth middleware to all HTTP functions
   - Extract user context from request
   - Enforce authorization rules (user owns activity)

4. **Mobile App Integration**
   - Add Firebase Auth SDK to React Native app
   - Implement sign-in flow
   - Store and refresh tokens securely
   - Add Authorization header to API calls

**Deliverables:**
- Firebase Auth configured
- All endpoints protected with token verification
- Mobile app with Google Sign-In

**Files to Create/Modify:**
- `backend/go/pkg/auth/middleware.go` (new)
- `backend/go/pkg/auth/firebase.go` (new)
- Update all function handlers
- React Native app (separate task)

---

### Phase 7: Monitoring & Observability (Week 9-10)

**Goal:** Production-ready monitoring, alerting, and debugging tools.

#### Tasks

1. **Cloud Monitoring Dashboards**
   - Function invocation rates and errors
   - Pub/Sub message backlog
   - Database connection pool metrics
   - GCS storage usage
   - Elasticsearch query latency

2. **Alerting Policies**
   - Function error rate > 5%
   - Pub/Sub message age > 10 minutes
   - Database CPU > 80%
   - Cloud SQL connection pool exhaustion

3. **Error Reporting**
   - Enable Cloud Error Reporting
   - Add error grouping and stack traces
   - Set up notifications for critical errors

4. **Distributed Tracing**
   - Enable Cloud Trace
   - Add trace context propagation
   - Instrument database and external API calls

5. **Structured Logging**
   - Standardize log format across all functions
   - Add correlation IDs
   - Include user_id, episode_id in logs

**Deliverables:**
- Production monitoring dashboards
- Proactive alerting system
- Enhanced debugging capabilities

**Files to Create/Modify:**
- `infra/terraform/modules/monitoring/` (new module)
- `backend/go/pkg/logging/logger.go` (new)
- Update all functions with structured logging

---

### Phase 8: Production Environment & CI/CD (Week 10-11)

**Goal:** Create production environment with proper safeguards.

#### Tasks

1. **Production Terraform Config**
   - Create `infra/terraform/environments/prod/`
   - Use larger instance sizes
   - Enable backups and point-in-time recovery
   - Configure multi-region for critical resources
   - Add deletion protection

2. **Environment Promotion**
   - Define promotion criteria (tests, approvals)
   - Create GitHub Actions workflow for prod deploys
   - Add manual approval step
   - Implement blue/green deployment for functions

3. **Secrets Management**
   - Use Google Secret Manager for all secrets
   - Rotate database passwords
   - Document all required secrets
   - Add secret version management

4. **Disaster Recovery**
   - Document backup procedures
   - Test database restore process
   - Create runbook for common incidents
   - Implement automated backups

**Deliverables:**
- Production environment
- Automated deployment pipeline
- DR and incident response procedures

**Files to Create/Modify:**
- `infra/terraform/environments/prod/` (new directory)
- `.github/workflows/deploy-production.yml` (new)
- `docs/RUNBOOK.md` (new)
- `docs/SECRETS.md` (new)

---

### Phase 9: Testing & Quality Assurance (Week 11-12)

**Goal:** Comprehensive test coverage and quality gates.

#### Tasks

1. **Unit Tests**
   - Test all database operations
   - Test hash computation
   - Test search query building
   - Target 80% code coverage

2. **Integration Tests**
   - End-to-end activity ingestion flow
   - Transcription pipeline
   - Search indexing and querying
   - Auth flow

3. **Load Testing**
   - Test concurrent activity ingestion
   - Test search query performance
   - Identify bottlenecks
   - Validate auto-scaling

4. **Security Testing**
   - Verify auth on all endpoints
   - Test SQL injection prevention
   - Validate CORS configuration
   - Scan for dependency vulnerabilities

**Deliverables:**
- Comprehensive test suite
- Load test results and optimizations
- Security audit report

**Files to Create/Modify:**
- Add `*_test.go` files for all packages
- `tests/integration/` (new directory)
- `tests/load/` (new directory)

---

### Phase 10: Cost Optimization & Documentation (Week 12)

**Goal:** Optimize costs and provide complete documentation.

#### Tasks

1. **Cost Analysis**
   - Review current GCP spending
   - Identify cost optimization opportunities
   - Implement GCS lifecycle policies
   - Use committed use discounts where applicable

2. **Performance Tuning**
   - Optimize database queries
   - Add caching where appropriate
   - Tune Cloud Function memory/CPU
   - Implement request batching

3. **Documentation**
   - API documentation (OpenAPI/Swagger)
   - Architecture diagrams
   - Deployment guide
   - Developer onboarding guide
   - User documentation

**Deliverables:**
- Cost optimization report
- Complete project documentation
- Developer guides

**Files to Create/Modify:**
- `docs/API.md` (new)
- `docs/ARCHITECTURE.md` (update)
- `docs/DEPLOYMENT.md` (new)
- `docs/DEVELOPER-GUIDE.md` (new)

---

## Dependencies & Prerequisites

### External Services
- Google Cloud Project with billing enabled
- Firebase project
- Elastic Cloud account OR OpenSearch deployment

### GitHub Secrets (All Environments)
```
# GCP Authentication
WIF_PROVIDER
WIF_SERVICE_ACCOUNT
GCP_PROJECT_ID

# Cloud SQL
DB_REGION
DB_INSTANCE
DB_NAME
DB_USER
DB_PASSWORD

# Firebase (for auth)
FIREBASE_PROJECT_ID
FIREBASE_SERVICE_ACCOUNT_KEY

# Elasticsearch (if using Elastic Cloud)
ELASTICSEARCH_CLOUD_ID
ELASTICSEARCH_API_KEY
```

### Local Development Setup
```bash
# Install dependencies
brew install terraform gcloud postgresql

# Authenticate
gcloud auth login
gcloud auth application-default login

# Set up Cloud SQL Proxy for local dev
cloud-sql-proxy --port 5432 PROJECT:REGION:INSTANCE
```

---

## Success Metrics

### Technical Metrics
- API response time p95 < 500ms
- Transcription completion < 1 hour after activity
- Search query response < 200ms
- Function error rate < 1%
- Database connection pool utilization < 70%

### Business Metrics
- User activity tracking accuracy > 99%
- Transcript deduplication rate > 30%
- Search result relevance score > 0.8
- Cost per transcript < $0.10

---

## Risk Mitigation

| Risk | Impact | Mitigation |
|------|--------|------------|
| Speech-to-Text API costs exceed budget | High | Implement usage caps, batch processing, fallback to cheaper STT |
| Elasticsearch costs too high | Medium | Consider GCP-native alternatives (Firestore full-text) |
| Database connection exhaustion | High | Implement connection pooling, read replicas |
| Transcript storage costs | Medium | Implement lifecycle policies, compress old transcripts |
| Auth token verification latency | Low | Cache public keys, use connection pooling |

---

## Next Steps

1. Review and approve this roadmap
2. Set up project tracking (Jira, Linear, etc.)
3. Begin Phase 1: Database Schema & Core Data Model
4. Schedule weekly progress reviews
5. Adjust timeline based on actual velocity

---

**Document Status:** This roadmap is the master plan for backend implementation. Update this document as priorities shift or new requirements emerge.
