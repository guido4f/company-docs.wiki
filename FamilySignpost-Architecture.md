# Family Signpost: how it's built

This page describes the design of Family Signpost: the phone app, the cloud service and the signposts, and the
decisions that keep location data to a minimum. It is written for anyone curious about how it works; the
[privacy policy](SignpostLocatorPrivacy) is the authoritative statement of what is kept.

## The parts

```mermaid
flowchart LR
  subgraph Phone
    App["Signpost app<br/>(Flutter)"]
    Index[("Place index<br/>on the phone")]
    App --- Index
  end
  subgraph Cloud["Google Cloud, London"]
    API["Signpost service<br/>(Go, Cloud Run)"]
    DB[("Firestore")]
    API --- DB
  end
  Post["Signpost<br/>(ESP32-S3, six screens)"]
  Mail["Google Workspace<br/>(sign-in emails)"]
  Weather["MET Norway<br/>(weather)"]

  App -- "town ID, messages, settings (HTTPS)" --> API
  Post -- "asks for its arms (HTTPS)" --> API
  API -- "ready-made text, signed updates" --> Post
  App -. "Wi-Fi details, during setup only (Bluetooth)" .-> Post
  API --> Mail
  API -- "town centre, rounded" --> Weather
```

| Part | What it is | What it does |
| --- | --- | --- |
| **App** | Flutter, for iPhone and Android | Sign-in, sharing, the family signpost, messages, setting up posts, family admin |
| **Service** | Go on Google Cloud Run, Firestore database, London region | Accounts, families, places, messages, building each post's display |
| **Signpost** | ESP32-S3 microcontroller driving six 1.9-inch colour screens | Polls for its arms and draws them; optional presence sensor |

## Location: decided on the phone

The central design rule is that **a precise position never leaves the phone**.

1. The app carries a compact index of towns and countries, built from [GeoNames](https://www.geonames.org/) data:
   every town and village of at least 1,000 people (cities1000), plus any in `data/extra-places.yaml`, and for the
   UK and Ireland every smaller village and hamlet too, used only for people who choose places of any size.
   Someone can instead choose towns of at least 5,000 people.
2. When it shares, the app asks the phone for an approximate position and snaps it to the nearest town in that index,
   or to the country if you chose country level.
3. It sends only the **town's ID** and when it was observed.

The service turns the town ID into a name, then works out the distance and compass direction to each post for the
display. It keeps one current place per person: each update overwrites the last, so there is no history to leak. That
place stays until the next update replaces it, and pausing deletes it at once.

**Background updates** use the phone's own background scheduler (WorkManager on Android, BGTaskScheduler on iPhone)
every few hours. The app sends an update only if the town has changed or the last one is more than 12 hours old, which keeps
both battery use and the data sent to a minimum.

## Families, roles and invitations

- **Families** own posts and people. Whoever starts the family, or sets up its first post, is its primary admin.
- **Roles:** admins manage people, roles, posts and designs; family members control their own sharing; family viewers
  see the family signpost and are never on one; sharers are on the signposts but see none of them, nor the family's
  messages (the service refuses them, not just the app).
- **The family signpost** is made for every family and lives only in the app: an arm for everyone but its viewers, no
  limit and no turns, with distances worked out from whoever is looking.
- **Invitations** are single-use links (also shown as QR codes) that expire after 3 days. A new admin joining a family
  that already has one waits 48 hours unless an existing admin approves, which protects a family if one admin account
  is taken over.
- **Consent:** joining never turns sharing on. Sharing records which posts may show you and which version of the
  privacy policy you agreed to.

## Sign-in

Sign-in is by **email code**: no passwords to leak or reuse. Codes are six digits, work once for 10 minutes and are
stored only as a one-way fingerprint. Attempts are rate-limited. A successful sign-in creates a session key, kept in
the phone's secure storage (Keychain or Android Keystore), which expires after 90 days without use.

Signpost is for adults: signing in, you confirm you're 18 or over, and the account notes when.

## The display: decided on the server

Posts are deliberately simple. They never see accounts, coordinates or settings: each poll returns **ready-made
text** for each arm (name, place, distance, how old it is, the local time and weather), plus any messages, the weather
where the post stands (for a spare arm), the brightness and the layout.

- **Polling:** a post asks for its arms about every 10 minutes, and sooner when something is due to change (a
  message starting or ending, night dimming). While an admin has a post's page open in the app, it asks every 15
  seconds for five minutes, so changes can be checked there and then. Each post adds a fixed delay of its own, up to a minute, so posts
  don't all ask at the same moment. Responses carry an ETag, so an unchanged display costs almost nothing.
- **Arranging arms:** with no more people than arms, each person has an arm of their own. With more people than arms,
  they take turns (30 minutes by default, set per post): whoever has waited longest goes next, someone who has moved to
  a new town since they were last on goes to the front, and someone staying on keeps the same arm. The service keeps
  when each person arrived in their current town for this.
- **Designs:** both sides, one side, alternating, or tall "beach hut" doors. Each arm's screen can be rotated in any of
  four orientations to match how it is mounted.
- **Weather:** the service asks MET Norway, the Norwegian Meteorological Institute, for the forecast at each town's
  centre, rounded to about 10 km. It keeps each forecast and asks again only every six hours for each 10 km square,
  however many people are there and however many posts show it. Nothing about anyone is sent.
- **The app's picture of a signpost:** a tablet left showing a signpost full screen is told by a silent push (Firebase
  Cloud Messaging, on Android) whenever what it shows changes, so it asks for the signpost only then, when something is
  due to change, and once an hour for the weather. The push says only "something changed"; the tablet then asks for
  the signpost as usual, signed in. Without pushes it asks as often as a post does.

## Messages

A family message or status is plain text with an optional emoji from a fixed set of 16 that the posts carry as small
pictures. The service converts text into characters the posts can draw before sending it. Statuses replace the
sender's town on their own arm; family messages appear on every arm in turn for 20 seconds every two minutes.
Messages end at a set time and are deleted automatically a day after they were sent. Each person can send a limited
number a day.

## The signpost

- **Hardware:** an ESP32-S3 module (Wi-Fi and Bluetooth, with PSRAM for two full-screen canvases) drives six ST7789
  screens on a shared SPI bus, each with its own chip-select and dimmable backlight. A custom circuit board carries the
  module, locking cable connectors for the screens, and inputs for the setup button and an optional presence sensor.
- **Setup:** a new post shows a QR code and advertises over Bluetooth. The app connects using a one-time secret from
  the QR code, hands over the Wi-Fi details, and claims the post for its family. The post then receives its own
  credentials and switches Bluetooth off.
- **Credentials:** each post has its own secret, which can be withdrawn on its own without affecting any other post.
- **Presence:** the optional radar sensor only turns the screens off when nobody has been near for a while. Presence
  is never stored or sent.

## Software updates for the posts

- **Signed:** every firmware release is signed with an ECDSA P-256 key that is never on the server, so even someone
  who took over the service couldn't make a post run their code. The signature covers the board
  type, version and the image's SHA-256 hash, and the post verifies it before installing. An unsigned or altered image
  is refused.
- **At night only:** the service offers an update only between 2 and 5 am local time at the post, and only a newer
  version for the right board.
- **Staged:** a release goes first to a chosen "canary" post, then to all.
- **Self-healing:** after an update, the post must start and reach the service within a set time. If it fails to
  start three times, or doesn't check in, it goes back to the previous version and marks the new one as bad.

## Security and operations

- **Encryption:** every connection (app, posts, the service's own calls) uses HTTPS.
- **Least privilege:** the service runs as its own account with access only to its database and its secrets; email is
  sent with a key that can only send mail.
- **No secrets in code:** keys live in Google Secret Manager; builds and deployments authenticate to Google without
  stored keys (workload identity federation).
- **Logs:** an allow-list decides what may be logged: request type, status and timing. Places, emails, codes and
  messages are never logged. Logs are kept for up to 30 days, and no backups are made.
- **Fewer, smaller requests:** when the app comes back to the front, or is pulled to refresh, it asks for
  everything on screen in one request. The service answers it from one read of each record, made in parallel, and
  compresses replies (gzip) for clients that accept it. Older apps, and the posts, ask as before.
- **Testing and release:** every change runs automated tests and static checks before it can deploy. The app is
  built and published to the app stores by CI; the posts' firmware is built and signed separately.

## Older reporting: OwnTracks

Before the app existed, family members' phones reported through the open-source OwnTracks app, which sends
coordinates. For those people the service snaps the coordinates to a town on arrival and discards them; they are never
stored or logged. See [OwnTracks privacy](FamilySignpostPrivacy).

## Credits

Place data from [GeoNames](https://www.geonames.org/), licensed under
[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Weather based on data from
[MET Norway](https://api.met.no/), licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Emoji
artwork from Twemoji, licensed under
[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).

[Back to Family Signpost](FamilySignpost)
