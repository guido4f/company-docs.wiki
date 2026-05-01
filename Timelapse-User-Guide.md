# User Guide — Guido's TimeLapse Video App

## What you need

- An M5Stack Unit CamS3-5MP running [matching firmware](https://github.com/guido4f/m5stack-timelapse) — the firmware is open-source, you flash it once
- A microSD card (FAT32, 32 GB is plenty for a long ride; 256 GB tested)
- A phone running Android 10 or newer with Bluetooth Low Energy
- A way to mount the camera on your bike — handlebar clamp, helmet rail, etc.

---

## First-time setup

### 1. Install the app

Install from Google Play (link will appear here once published) or sideload
the AAB if you're a beta tester.

Grant the permissions when prompted:

- Bluetooth nearby devices
- Notifications

These are the only runtime permissions the app needs. Location is *not*
required (we declare `BLUETOOTH_SCAN` with `neverForLocation`).

### 2. Configure camera credentials

Open the app, tap the gear icon (top-right), and enter:

- **SSID** — the SoftAP name your firmware uses (default: `CamS3-AP`)
- **Password** — the SoftAP password (default: `timelapse`)

Choose your preferred:

- **Output frame rate** — 24, 30, or 60 fps. 30 fps is a good default.
- **Quality** — `low` (smallest file, ~5 Mbps), `standard` (~10 Mbps), `high` (~20 Mbps).

Toggle **Keep raw AVI after encode** if you want to re-encode later with
different settings or in another tool. The raw file is large (around 1 MB
per second of capture) so leave it off unless you need it.

Tap **Save**.

### 3. Power on the camera

- Insert the SD card.
- Connect a USB-C battery pack (the M5Stack has no internal battery).
- Wait for three slow LED blinks — this means SD + camera initialised correctly.
- The camera now captures one JPEG per second to a new ride directory on the SD card. WiFi stays off.

If you see five fast blinks the camera failed to initialise — usually a
missing or unformatted SD card. The Makefile in the firmware repo has
`make format-sd` to format a card as FAT32 cleanly.

---

## Doing a ride

There's nothing for you to do during the ride. Power-on equals capture-on.
Power-off ends the session — the next power-on starts a fresh ride directory.

A 90-minute ride at 1 fps produces ~5400 JPEGs at roughly 1 MB each → ~5 GB on
the SD card. After stabilisation and re-encoding to 30 fps standard quality
the resulting MP4 is around 200–400 MB.

---

## Syncing a ride

### 1. Tap *Sync ride* on the home screen

The app shows a vertical step list:

- Connect BLE
- Wake camera WiFi
- Join camera WiFi
- Download timelapse
- Sleep camera
- Stabilise
- Encode MP4

Each step ticks off as it completes. The whole flow takes roughly the same
amount of time as the ride itself (1–2× ride duration, depending on phone CPU).

### 2. Wait, or lock your phone

A foreground service notification keeps the pipeline running while the
screen is off. You can switch apps, lock the phone, even put it in your
pocket — just don't kill the app from recents.

### 3. Tap *Share*

When the pipeline finishes you'll see **Done!** and two buttons:

- **Share** — opens the Android share sheet. Pick Strava, Google Photos,
  Drive, anywhere.
- **Open in Photos** — jumps straight to the file in your gallery.

The MP4 is in `Movies/TimelapseRide/` on internal storage. You can also find
it via the recent rides list on the home screen.

---

## Tips

### Mount stability matters
The stabiliser is good but not magic. A loose handlebar mount produces blurry
frames that ORB feature matching can't recover. Tighten everything before you
ride.

### Battery
The camera draws ~150 mA while capturing. A 10,000 mAh USB-C battery pack will
keep it running for ~60 hours of capture time. For a typical day-ride a 5,000
mAh pack is more than enough.

### SD card
Use a Class 10 or U3 card. The camera writes 5MP JPEGs (~1 MB) once per second
plus retries on write-verify failures, so anything slower will start dropping
frames.

### Light
The OV5647 sensor handles bright daylight and overcast well. Dawn / dusk gives
you visible noise — the encoder smooths some of it but for the cleanest result
ride in good light.

---

## Troubleshooting

### "Connect BLE" hangs forever

- Is the camera powered? LED solid means SD is mounted.
- Is your phone's Bluetooth on? Some phones disable it overnight.
- Distance: BLE is rated for ~10 m line-of-sight. Indoors with walls between
  you and the bike it can drop sooner.
- Try toggling the app's Bluetooth permission off and on in Android Settings.

### "Join camera WiFi" fails

- The camera's SoftAP comes up after the BLE wake command — give it ~5 seconds.
- Confirm SSID and password in Settings match what you flashed into the firmware.
- Make sure no other WiFi network has the same SSID — Android will pick the
  wrong one.

### Sync starts then stops

- The app uses a foreground service, but very aggressive battery optimisers
  (Samsung, Xiaomi) can still kill it. Allow the app to "run in background" /
  "ignore battery optimisations" in your phone's app settings.

### Stabilised video looks wrong

- Check the orientation of the camera mount — if the camera was upside-down
  during capture, the stabiliser still works but the final video is upside-down.
- For very short rides (<30 s) ORB has too few frames to settle. Capture at
  least a minute of footage.

### Camera not waking from BLE

- Power-cycle the camera. BLE radio occasionally gets into a stuck state
  after a deep-sleep timeout.

---

## Privacy and data

The app does not contact any remote server. Everything happens on your
phone and your camera. See the [[Timelapse-Privacy-Policy|Privacy Policy]]
for details.

---

## Reporting bugs

Open an issue at <https://github.com/guido4f/m5stack-timelapse/issues> with:

- Phone make / model / Android version
- Firmware commit hash (visible in the camera's serial console)
- Step where it failed
- Anything in the Android system log (`adb logcat | grep timelapse_video`)
