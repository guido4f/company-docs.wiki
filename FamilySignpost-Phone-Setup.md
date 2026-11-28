# Family Signpost: phone setup

Your phone tells the signpost where you are. It reports only when you may have changed town (moved about 2 km, at most
every 15 minutes), and otherwise once a day to say it's still there. Only the town (or country) is kept; see
[Privacy](FamilySignpostPrivacy).

The family administrator gives you a **setup QR code** (or a link). Scan it with your phone's camera, or open the link
on the phone: the page that opens takes you through installing OwnTracks, connecting it, and the settings below, and
tells you when it's working. The code works once, for a few days; if it has expired, ask for a new one.

Some older setup links contain your own password for the signpost service. If you were sent one of those, keep it to
yourself and don't forward it.

| Your phone | Use | Backup |
| --- | --- | --- |
| Android | OwnTracks (Google Play) | Not needed |
| iPhone | OwnTracks (App Store) | An iPhone Shortcut, if your dot goes amber or you'd rather not install an app |

## OwnTracks

1. Install **OwnTracks** from the App Store or Google Play. It is free and has no adverts or account.
2. **iPhone only:** open OwnTracks, tap **ⓘ** then **Settings**, and turn on the option that allows **configuration by
   URL or file**. Newer versions refuse setup links until you do, with the message "URI or file configuration not
   allowed". You can turn it off again once connected.
3. Tap your setup link on the phone, or scan the QR code with the camera. OwnTracks opens and configures itself.
4. Allow location access, and change these settings so it can report in the background:

**iPhone**
- Settings > OwnTracks > Location: **Always**, with **Precise Location** on.
- Settings > OwnTracks: **Background App Refresh** on.
- Don't swipe OwnTracks away in the app switcher.

**Android**
- Location permission: **Allow all the time**.
- Settings > Apps > OwnTracks > Battery: **Unrestricted** (not Optimised).
- On Samsung, Xiaomi, OnePlus, Huawei and similar phones, also remove OwnTracks from any "sleeping apps" or battery saver
  list. [dontkillmyapp.com](https://dontkillmyapp.com) has the steps for each make.

5. In OwnTracks, tap the upload button once. Your arm on the signposts updates at their next check, within the hour
   (straight away if someone presses a signpost's button for two seconds).

OwnTracks uses very little battery: it relies on the phone's own "significant location change" signals rather than
GPS tracking.

## iPhone Shortcut (no app)

If you'd rather not install OwnTracks, or your iPhone stops reporting when it sits still for days, a Shortcut can
send your location instead. The administrator sends you the exact details (the address and your personal password
line); the steps are:

1. In the **Shortcuts** app, make a new shortcut called "Signpost".
2. Add **Get Current Location**.
3. Add **Get Contents of URL**, with the address you were sent, method **POST**, the **Authorization** header you were
   sent, and a JSON body with three fields: `_type` = `location` (text), `lat` = Current Location's Latitude (number),
   `lon` = Current Location's Longitude (number).
4. Run it once by hand and choose **Always Allow** for location.
5. In the **Automation** tab, add **Charger > Is Connected > Run Immediately**, running the Signpost shortcut. If you
   don't charge at a regular time, add a **Time of Day** automation too.

Test it with the phone locked before relying on it.

## Pausing

To stop reporting for a while, either ask the administrator to pause you (your arm shows your home town in grey) or, in
OwnTracks, switch the monitoring mode to **Quiet** or **Manual**. Turn it back to **Significant** to resume.

[Back to Family Signpost](FamilySignpost)
