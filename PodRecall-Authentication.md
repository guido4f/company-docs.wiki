# Authentication Guide

**Date:** 2025-10-15
**Status:** Phase 6 Complete

---

## Overview

The Podrecaller backend uses Firebase Authentication to secure HTTP endpoints. All user-facing API calls must include a valid Firebase ID token in the `Authorization` header.

## Authentication Flow

```
1. User signs in via Firebase Auth (mobile/web app)
2. App receives Firebase ID token
3. App includes token in Authorization header: "Bearer <token>"
4. Cloud Function middleware verifies token with Firebase
5. User ID is extracted from verified token and added to request context
6. Handler uses authenticated user ID for all operations
```

## HTTP Functions with Authentication

### activity-ingest
**Endpoint:** `https://activity-ingest-6pwxazydya-nw.a.run.app`
**Method:** POST
**Authentication:** Required

**Request:**
```bash
curl -X POST https://activity-ingest-6pwxazydya-nw.a.run.app \
  -H "Authorization: Bearer $FIREBASE_ID_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "type": "listen",
    "podcastFeedUrl": "https://example.com/feed.xml",
    "episodeGuid": "episode-123",
    "enclosureUrl": "https://example.com/episode.mp3",
    "positionSeconds": 120,
    "at": "2025-10-15T12:00:00Z"
  }'
```

**Response:**
```json
{
  "id": "activity-uuid",
  "topic": "podrecaller-activity",
  "status": "created"
}
```

**Security Notes:**
- `userId` field is NOT accepted in request body (prevented spoofing)
- User ID is automatically extracted from Firebase token
- Requests without valid token receive 401 Unauthorized

### search-api
**Endpoint:** `https://search-api-6pwxazydya-nw.a.run.app`
**Method:** GET
**Authentication:** Optional (personalized results if authenticated)

**Request:**
```bash
# Authenticated search (personalized results)
curl "https://search-api-6pwxazydya-nw.a.run.app?q=machine+learning" \
  -H "Authorization: Bearer $FIREBASE_ID_TOKEN"

# Unauthenticated search (public results)
curl "https://search-api-6pwxazydya-nw.a.run.app?q=machine+learning"
```

**Response:**
```json
{
  "query": "machine learning",
  "hits": [
    {
      "episodeId": "uuid",
      "podcastId": "uuid",
      "title": "Intro to ML",
      "podcastTitle": "Tech Podcast",
      "author": "Jane Doe",
      "snippet": "...machine learning concepts...",
      "rank": 0.95,
      "hasTranscript": true
    }
  ],
  "total": 10,
  "limit": 20,
  "offset": 0
}
```

**Security Notes:**
- Authentication is optional
- If authenticated, `userId` is extracted from token for personalized results
- If not authenticated, returns public search results

---

## Implementation Details

### Middleware Architecture

Located in `/backend/go/pkg/auth/middleware.go`:

```go
type Middleware struct {
    authClient *auth.Client
}

// NewMiddleware initializes Firebase authentication
func NewMiddleware(ctx context.Context, projectID string, credentialsPath string) (*Middleware, error)

// HTTPMiddleware wraps HTTP handlers with token verification
func (m *Middleware) HTTPMiddleware(next http.Handler) http.Handler

// Helper functions to extract user info from context
func GetUserID(ctx context.Context) (string, bool)
func GetUserEmail(ctx context.Context) (string, bool)
func RequireUserID(ctx context.Context, w http.ResponseWriter) (string, bool)
```

### Function Integration Pattern

Each HTTP function follows this pattern in `init()`:

```go
var authMiddleware *auth.Middleware

func init() {
    ctx := context.Background()
    projectID := os.Getenv("GCP_PROJECT")

    var err error
    authMiddleware, err = auth.NewMiddleware(ctx, projectID, "")
    if err != nil {
        log.Printf("WARNING: Failed to initialize auth: %v", err)
    }

    if authMiddleware != nil {
        functions.HTTP("FunctionName", func(w http.ResponseWriter, r *http.Request) {
            authMiddleware.HTTPMiddleware(http.HandlerFunc(handler)).ServeHTTP(w, r)
        })
    } else {
        // Fallback without auth (development only)
        functions.HTTP("FunctionName", handler)
    }
}

func handler(w http.ResponseWriter, r *http.Request) {
    ctx := r.Context()

    // Extract authenticated user ID
    userID, ok := auth.GetUserID(ctx)
    if !ok && authMiddleware != nil {
        http.Error(w, "authentication required", http.StatusUnauthorized)
        return
    }

    // Use userID for operations...
}
```

---

## Mobile/Web Client Integration

### Firebase Setup

1. **Initialize Firebase in your app:**

```javascript
// Web
import { initializeApp } from 'firebase/app';
import { getAuth, signInWithPopup, GoogleAuthProvider } from 'firebase/auth';

const firebaseConfig = {
  apiKey: "YOUR_API_KEY",
  authDomain: "pod-recaller-dev.firebaseapp.com",
  projectId: "pod-recaller-dev",
};

const app = initializeApp(firebaseConfig);
const auth = getAuth(app);
```

```swift
// iOS
import FirebaseCore
import FirebaseAuth

FirebaseApp.configure()
let auth = Auth.auth()
```

```kotlin
// Android
import com.google.firebase.FirebaseApp
import com.google.firebase.auth.FirebaseAuth

FirebaseApp.initializeApp(this)
val auth = FirebaseAuth.getInstance()
```

### Getting ID Token

```javascript
// Web
const user = auth.currentUser;
if (user) {
  const idToken = await user.getIdToken();
  // Use idToken in API requests
}
```

```swift
// iOS
if let user = Auth.auth().currentUser {
  user.getIDToken { idToken, error in
    if let idToken = idToken {
      // Use idToken in API requests
    }
  }
}
```

```kotlin
// Android
val user = FirebaseAuth.getInstance().currentUser
user?.getIdToken(true)?.addOnSuccessListener { result ->
  val idToken = result.token
  // Use idToken in API requests
}
```

### Making API Requests

```javascript
// Web
async function submitActivity(activityData) {
  const user = auth.currentUser;
  if (!user) throw new Error('User not authenticated');

  const idToken = await user.getIdToken();

  const response = await fetch('https://activity-ingest-6pwxazydya-nw.a.run.app', {
    method: 'POST',
    headers: {
      'Authorization': `Bearer ${idToken}`,
      'Content-Type': 'application/json',
    },
    body: JSON.stringify(activityData),
  });

  return response.json();
}
```

### Token Refresh

Firebase SDKs automatically refresh tokens. Ensure your HTTP client retries failed requests after refreshing the token:

```javascript
async function makeAuthenticatedRequest(url, options) {
  const user = auth.currentUser;
  if (!user) throw new Error('Not authenticated');

  // Get token (will refresh if needed)
  const idToken = await user.getIdToken(/* forceRefresh */ true);

  options.headers = {
    ...options.headers,
    'Authorization': `Bearer ${idToken}`,
  };

  return fetch(url, options);
}
```

---

## Testing Authentication

### With Firebase Emulator (Recommended for Development)

```bash
# Install Firebase emulator
npm install -g firebase-tools

# Start auth emulator
firebase emulators:start --only auth

# Configure your app to use emulator
# Web: connectAuthEmulator(auth, "http://localhost:9099");
# iOS/Android: See Firebase docs for emulator configuration
```

### With Real Firebase Project

1. Create a test user in Firebase Console
2. Sign in and get ID token
3. Use token in curl/Postman requests

### Testing Unauthenticated Requests

```bash
# Should return 401 for activity-ingest
curl -X POST https://activity-ingest-6pwxazydya-nw.a.run.app \
  -H "Content-Type: application/json" \
  -d '{"type":"listen"}'

# Should return 200 with public results for search-api
curl "https://search-api-6pwxazydya-nw.a.run.app?q=test"
```

---

## Error Responses

### 401 Unauthorized

```json
{
  "error": "authentication required"
}
```

**Causes:**
- Missing Authorization header
- Invalid token format (not "Bearer <token>")
- Expired token
- Token from wrong Firebase project
- Revoked token

**Solution:**
- Ensure Authorization header is present
- Refresh token and retry
- Verify Firebase project configuration

### 403 Forbidden

Currently not implemented, but may be added for:
- User banned/suspended
- Rate limiting exceeded
- Insufficient permissions

---

## Security Considerations

### Token Verification

- Tokens are verified server-side using Firebase Admin SDK
- Verification includes:
  - Signature validation
  - Expiration check
  - Issuer validation
  - Audience validation

### User ID Extraction

- User ID is extracted from verified token claims (`sub` claim)
- User cannot spoof their ID - it's cryptographically verified
- User ID format: Firebase UID (string, typically 28 characters)

### HTTPS Only

- All endpoints require HTTPS
- Tokens are never sent over unencrypted connections

### Token Storage

**Do:**
- Store tokens securely (iOS Keychain, Android KeyStore, web sessionStorage)
- Clear tokens on sign out
- Refresh tokens before they expire

**Don't:**
- Don't log tokens
- Don't store tokens in localStorage (web) - use sessionStorage
- Don't share tokens between users/devices

---

## Development vs Production

### Development Mode

If Firebase initialization fails, functions log a warning and disable authentication:

```
WARNING: Failed to initialize auth middleware: <error>
Authentication will be disabled. This should only happen in development.
```

This allows local testing without Firebase credentials.

### Production Mode

In production (Cloud Functions), authentication MUST work:
- Firebase credentials are provided via Application Default Credentials
- No FIREBASE_CONFIG environment variable needed (auto-detected)
- GCP_PROJECT or GOOGLE_CLOUD_PROJECT provides project ID

---

## Troubleshooting

### "Missing Authorization header"

- Ensure header name is exactly "Authorization" (capital A)
- Value format: "Bearer <token>" (note the space)

### "Invalid or expired token"

- Token may have expired (1 hour lifetime)
- Call `getIdToken(true)` to force refresh
- Verify Firebase project matches backend configuration

### "Failed to initialize auth middleware"

- Check GCP_PROJECT environment variable is set
- Verify Firebase Admin SDK has proper permissions
- Check Cloud Function logs for detailed error

### Rate Limiting (Future)

Currently not implemented. When added:
- Authenticated users: Higher rate limits
- Unauthenticated users: Lower rate limits
- Rate limit info in response headers

---

## Next Steps

1. Set up Firebase project (if not done)
2. Configure Firebase in mobile/web app
3. Implement sign-in flow
4. Test authentication with sample requests
5. Monitor Cloud Function logs for auth errors

---

## References

- [Firebase Authentication Docs](https://firebase.google.com/docs/auth)
- [Firebase Admin SDK](https://firebase.google.com/docs/admin/setup)
- [ID Token Verification](https://firebase.google.com/docs/auth/admin/verify-id-tokens)
- [Functions Framework Go](https://github.com/GoogleCloudPlatform/functions-framework-go)
