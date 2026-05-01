# Guido's TimeLapse Video App — Privacy Policy

**Last updated:** 30 April 2026

## Summary

Guido's TimeLapse Video App ("the app") does not collect, store, or transmit any
personal data to any remote server. There is no backend; the app communicates
only with your local M5Stack CamS3 camera over Bluetooth Low Energy and a local
WiFi network created by that camera.

By using the app you agree to the practices described in this policy.

---

## Information we collect

**None.** The app does not contact any remote server we operate. There is no
account, no telemetry, no analytics, no crash reporting, no advertising
identifier collection.

### What stays on your device

The following data is generated and kept entirely on the Android device on
which the app is installed:

- **Camera credentials** — the SSID and password of your M5Stack camera's
  WiFi access point. Stored in `androidx.security.crypto.EncryptedSharedPreferences`,
  encrypted at rest with a key bound to the device.
- **App preferences** — selected output frame rate, quality preset, and the
  "keep raw AVI" toggle.
- **Synced timelapses** — the JPEGs downloaded from your camera and the
  stabilised MP4 produced from them. The MP4 is written to your device's
  `Movies/TimelapseRide/` folder via Android's MediaStore so you can view it
  in Google Photos.

### What we do not collect

- Location data
- Contacts, calendar, or address book
- Microphone or camera input from your phone (the app uses your phone as the
  receiver only — image capture is done by the standalone M5Stack camera)
- Phone numbers, IMEI, advertising IDs
- Browsing or search history
- Financial or payment information

---

## Permissions and why we need them

| Permission | Why we ask for it |
|---|---|
| Bluetooth scan + connect | Find and wake your M5Stack camera. The app does not scan for any other Bluetooth device. |
| Local WiFi access (`CHANGE_NETWORK_STATE`, `ACCESS_WIFI_STATE`) | Join the camera's local SoftAP to download footage. The app does not connect to any other network. |
| Foreground service (`dataSync` type) | Keep the sync + encode pipeline alive when the screen is off. |
| Notifications | Show sync and encode progress while the foreground service is running. |
| Read media (videos) | List previously-synced timelapses on the home screen. |
| Wake lock | Keep the CPU running during long encoding jobs. |

The app uses `WifiNetworkSpecifier` (Android 10+) so the camera's SoftAP
connection is scoped to this app only and does not affect your other WiFi
networks.

---

## Sharing

When you tap **Share** on a finished timelapse, Android's standard share sheet
launches. Whichever app you choose (Strava, Google Photos, etc.) receives the
video file directly. Guido's TimeLapse Video App is not involved after that
point and has no record of where you shared.

---

## Data retention and deletion

The app stores nothing remotely. To delete data:

- **Synced videos** — uninstall the app, or delete files from
  `Movies/TimelapseRide/` via your phone's Files / Photos app.
- **Camera credentials and preferences** — Android Settings → Apps →
  Guido's TimeLapse Video App → Storage → Clear data. Or uninstall the app.

---

## Children

The app is not directed at children under 13.

---

## Changes to this policy

If this policy changes, the "Last updated" date at the top will be revised
and a release-notes entry will explain what changed. Material changes will
be highlighted in the app's Play Store listing description.

---

## Contact

For privacy questions, raise an issue at
<https://github.com/guido4f/m5stack-timelapse/issues> or email
<james.fawke@gmail.com>.

---

## Hosting

The canonical version of this policy is hosted at:

<https://github.com/guido4f/company-docs/wiki/Timelapse-Privacy-Policy>
