# Transcription System Overview

## Current Implementation

Podrecaller uses a **self-hosted transcription service** running on Google Cloud Run with the faster-whisper model.

### Architecture

```
User plays episode
    ↓
POST /transcription/request (request_transcription function)
    ↓
Check: Does transcript exist for this audio URL?
    ├─ YES → Return existing transcript ID
    └─ NO  → Queue transcription
        ↓
    Pub/Sub: transcript-request-self-hosted
        ↓
    Cloud Function: transcriber-self-hosted
        ↓
    HTTP POST → Cloud Run: transcription-service
        ├─ faster-whisper (CPU mode)
        ├─ Word-level timestamps
        └─ Auto-scales 0→10 instances
        ↓
    Save to GCS + Update database + Trigger post-processing
```

### Key Features

✅ **Cost Effective**: $0.02 per 45-min episode (93% cheaper than OpenAI Whisper API)
✅ **Lazy Transcription**: Only transcribe when a user actually plays an episode
✅ **Deduplication**: Same audio URL = transcribed once, shared across all users
✅ **Word-Level Timestamps**: Full timing data for transcript navigation
✅ **Automatic Queueing**: Transparent to users - transcription happens in background
✅ **Self-Hosted**: No external API dependencies, full control over processing

### Components

| Component | Type | Purpose |
|-----------|------|---------|
| `request_transcription` | HTTP Cloud Function | API endpoint for requesting transcription |
| `transcriber_self_hosted` | Pub/Sub Cloud Function | Calls self-hosted service and manages database |
| `transcription-service` | Cloud Run (Docker) | Runs faster-whisper model for actual transcription |
| `media_hashes` table | PostgreSQL | Deduplication via content-addressed storage |
| `transcripts` table | PostgreSQL | Transcript metadata and status |
| GCS bucket | Cloud Storage | Stores full transcript JSON with timing data |

### Processing Time

- **CPU Mode** (current): ~15 minutes for 45-minute episode (3x real-time)
- **GPU Mode** (optional): ~2-3 minutes for 45-minute episode (20x real-time)

### Cost Comparison

| Solution | Cost per 45-min episode | Processing Time | Status |
|----------|--------------------------|-----------------|---------|
| **Self-Hosted CPU** (current) | **$0.02** | 15 min | ✅ Active |
| Self-Hosted GPU (optional) | $0.03 | 2.25 min | Available |
| OpenAI Whisper API | $0.27 | Instant | ❌ Removed |
| Google Speech-to-Text | $1.08 | Instant | ❌ Removed |

### Documentation

- **[SELF-HOSTED-TRANSCRIPTION.md](SELF-HOSTED-TRANSCRIPTION.md)**: Complete guide for the current implementation
- **[LAZY-TRANSCRIPTION-WHISPER.md](LAZY-TRANSCRIPTION-WHISPER.md)**: ⚠️ DEPRECATED - OpenAI Whisper API docs (for reference only)
- **[TRANSCRIPTION-ON-SUBSCRIPTION.md](TRANSCRIPTION-ON-SUBSCRIPTION.md)**: Eager transcription strategy (not implemented)

### Migration History

**2025-01-27**: Migrated from OpenAI Whisper API to self-hosted faster-whisper
**Reason**: 93% cost savings ($0.27 → $0.02 per episode)
**Removed**:
- OpenAI Whisper API integration
- Google Speech-to-Text integration
- Associated Pub/Sub topics and Cloud Functions

### Deployment

The self-hosted transcription service is deployed via:

```bash
cd backend/transcription-service
./deploy.sh  # CPU mode (recommended)
# OR
./deploy-gpu.sh  # GPU mode (faster but slightly more expensive)
```

See [SELF-HOSTED-TRANSCRIPTION.md](SELF-HOSTED-TRANSCRIPTION.md) for complete deployment instructions.

### Monitoring

Monitor transcription status via database queries:

```sql
-- Recent transcriptions
SELECT
  t.id,
  t.status,
  t.engine,
  t.word_count,
  t.duration_seconds,
  t.created_at,
  t.completed_at,
  m.enclosure_url
FROM transcripts t
JOIN media_hashes m ON t.media_hash_id = m.id
WHERE t.engine LIKE 'faster-whisper%'
ORDER BY t.created_at DESC
LIMIT 20;
```

Or via Cloud Run logs:

```bash
gcloud run services logs read transcription-service \
  --region=europe-west2 \
  --limit=50
```

---

**Last Updated**: 2025-11-04
**Current Engine**: faster-whisper (CPU mode)
**Status**: Production
**Cost**: $0.02 per 45-minute episode
