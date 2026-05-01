# Release Notes — Guido's TimeLapse Video App

## 0.1.0 — Internal testing (planned)

First release. Internal testing track only.

### Features

- BLE pairing with M5Stack CamS3 camera (`CamS3-Ride` advertisement, custom
  GATT service for wake / sleep / status)
- Auto-join camera SoftAP via `WifiNetworkSpecifier` (no system WiFi prompts)
- Single-stream MJPEG-AVI download — entire ride transferred in one HTTP request
- OpenCV ORB stabilisation with partial-affine warp
- ffmpeg-kit re-encode at user-selected fps (24/30/60) and quality preset
- Foreground service keeps the pipeline running with the screen off
- MediaStore output to `Movies/TimelapseRide/`
- Optional "keep raw AVI" toggle for downstream re-encoding
- Encrypted credential storage (`androidx.security.crypto`)

### Compatibility

- Android 10 (API 29) or newer
- arm64-v8a and armeabi-v7a only (no x86 builds)
- Tested against M5Stack Unit CamS3-5MP firmware tag — see the
  [firmware repo](https://github.com/guido4f/m5stack-timelapse) for the
  matching commit

### Known limitations

- The MJPEG-AVI streamer caps at 4096 frames per AVI (~68 minutes of source
  capture). Longer rides need to be split or re-encoded in chunks.
- No ride picker UI — when multiple unsynced rides are on the SD card, the
  app downloads them all as one concatenated AVI. A picker is on the roadmap.
- Strava integration is share-sheet only — no OAuth direct upload.
