# Guido's TimeLapse Video App

![Timelapse Icon](assets/timelapse-icon.png)

**Stabilised cycling timelapses, no laptop required.**

Pair your phone with an M5Stack CamS3 camera, sync a ride over Bluetooth + WiFi, and let the app stabilise and encode a shareable MP4 — entirely on-device.

![Feature Graphic](assets/timelapse-feature-graphic.png)

## Download

- **Google Play**: [Coming soon — internal testing]
- **Package**: `com.guido4pas.esp32.timelapse_video`

---

## How it works

1. **Camera captures** — the M5Stack CamS3 writes one 5MP JPEG per second to its SD card during your ride. WiFi is off; battery use is minimal.
2. **You tap *Sync ride*** — the app finds the camera over Bluetooth Low Energy and asks it to bring up a local WiFi access point.
3. **Phone joins the camera's WiFi** — automatically, with no system prompts (Android 10+ `WifiNetworkSpecifier`).
4. **Single-stream download** — the camera serves the entire ride as one MJPEG-AVI file over HTTP. No per-image transfer overhead.
5. **Stabilise on-device** — OpenCV ORB feature matching produces a partial-affine transform per frame; jitter from a handlebar mount disappears.
6. **Encode to MP4** — ffmpeg-kit re-encodes the stabilised frames at your chosen output frame rate (24/30/60 fps) using x264.
7. **Share** — the finished video lands in your gallery via Android's MediaStore. Use the system share sheet to send it to Strava, Google Photos, or anywhere else.

Every step happens on your phone. No cloud, no account, no telemetry.

---

## Features

### Hands-off pairing
- BLE wake/sleep — the camera only powers WiFi when you ask
- `WifiNetworkSpecifier` joins the camera's SoftAP without leaving the app
- Foreground service keeps the sync alive when you lock your phone

### Stabilised output
- OpenCV ORB feature matching for fast, robust frame alignment
- Partial-affine transform smoothing across the whole ride
- Configurable output frame rate (24, 30, 60 fps)

### Quality controls
- Three encoding presets (low / standard / high) trading file size against fidelity
- Optional "keep raw AVI" toggle if you want to re-encode later

### Privacy by design
- No backend. No analytics. No accounts.
- Nothing leaves your phone except when **you** tap Share.

---

## Hardware

| Component | Spec |
|---|---|
| Camera | M5Stack Unit CamS3-5MP (ESP32-S3, OV5647 5MP sensor) |
| Storage | microSD, FAT32, up to 256 GB tested |
| Phone | Android 10 or newer, Bluetooth Low Energy |
| SD layout | Per-ride subdirectories `/R<n>/<m>.JPG` (8.3-strict so FAT32 doesn't burn directory entries on long file names) |

Firmware is open source — flash it yourself from [`guido4f/m5stack-timelapse`](https://github.com/guido4f/m5stack-timelapse).

---

## Technology stack

| Component | Technology |
|---|---|
| Mobile app | Kotlin, Jetpack Compose, Material 3 |
| Stabilisation | OpenCV 4.10 (ORB feature matching, partial-affine warp) |
| Encoding | ffmpeg-kit (x264) |
| Networking | OkHttp + `WifiNetworkSpecifier` |
| Persistence | androidx.security (encrypted shared prefs for camera credentials) |
| Firmware | C++ on ESP32-S3 (Arduino), NimBLE 2.x, Arduino WebServer |
| Wire format | MJPEG-AVI streamed over HTTP from the camera |

---

## Documentation

- [[Timelapse-User-Guide|User Guide]] — first-time setup, sync flow, troubleshooting
- [[Timelapse-Privacy-Policy|Privacy Policy]]
- [[Timelapse-Release-Notes|Release Notes]]

---

## Links

- [GitHub repository](https://github.com/guido4f/m5stack-timelapse)
- [Privacy Policy](Timelapse-Privacy-Policy)
- [Release Notes](Timelapse-Release-Notes)
