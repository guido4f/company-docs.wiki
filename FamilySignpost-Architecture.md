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
  App <-- "during a ride: positions sealed for the other riders" --> API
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

The central design rule is that **the signposts and the family only ever get a town**. A precise position leaves the
phone only during a ride someone has joined, and then only sealed for the other riders' phones (see
[Rides](#rides-exact-positions-sealed)).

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

**Moments** ("Robin and Jo are both in Lisbon") are worked out on each phone, from the signpost it already has. Nothing
is stored or sent for them, and nothing is said about anyone paused or not heard from for 13 hours.

**Background updates** use the phone's own background scheduler (WorkManager on Android, BGTaskScheduler on iPhone)
every few hours. The app sends an update only if the town has changed or the last one is more than 12 hours old, which
keeps both battery use and the data sent to a minimum.

## Families, roles and invitations

- **Families** own posts and people. Whoever starts the family, or sets up its first post, is its primary admin.
- **Roles:** admins manage people, roles, posts and designs; family members control their own sharing; family viewers
  see the family signpost and are never on one; sharers are on the signposts but see none of them, nor the family's
  messages (the service refuses them, not just the app).
- **The family signpost** is made for every family and lives only in the app: an arm for everyone but its viewers, no
  limit and no turns, with distances worked out from whoever is looking.
- **The family's link** is one link for everyone, for a group chat, made by an admin: one at a time, for 7 days, and
  only ever for members or viewers. Links like that get passed on, so it lets nobody in. Opening it shows the family's
  name, and allows a signed-in person to ask: one request each, at most 20 waiting, and 60 asks before a link wears out.
  An admin sees the name they typed and the email address they proved was theirs, and decides. The check and the joining
  are one transaction, so a request that was cancelled, or whose link has just been turned off, can't slip in. Only a
  fingerprint of the link's code is stored, with a seed the service needs its own secret to use.
- **Invitations** for one person are single-use links (also shown as QR codes) that expire after 3 days. A new admin
  joining a family that already has one waits 48 hours unless an existing admin approves, which protects a family if one
  admin account is taken over.
- **Consent:** joining never turns sharing on. Sharing records which posts may show you and which version of the
  privacy policy you agreed to.

## Rides: exact positions, sealed

A ride keeps a group together without anyone watching a screen. It needs exact positions, which the rest of the design
avoids, so it is built so that the service can't read them. Rides are switched on family by family; for the others the
service refuses every ride request.

```mermaid
sequenceDiagram
  participant A as Sam's phone
  participant S as Service
  participant B as Jo's phone
  A->>S: join, with a public key made for this ride
  B->>S: join, with a public key made for this ride
  S-->>A: Jo's public key
  Note over A: says that Jo has joined, then seals for Jo's key
  A->>S: Sam's position, sealed for Jo
  S-->>B: the latest box from Sam
  Note over B: opens it, and works out who has dropped back
```

- **Keys:** each phone makes a new X25519 key pair for each ride. The private half stays in the phone's secure storage
  and is deleted on leaving. The service has only the public half.
- **Sealing:** for each other rider, the two phones' shared secret goes through HKDF-SHA256, with the ride as salt and
  the sender and recipient as context, and the position is sealed with ChaCha20-Poly1305 under a new random nonce. A box
  holds the time, position, accuracy, speed and battery level, and is always the same size. An iPhone uses the system's
  own cryptography. A box older than the last from that rider is refused, so one can't be replayed.
- **What the service keeps:** the ride (its name, last day and alert distance, who is in it, their public keys and any
  pauses) and, apart from it, when each phone was last in touch and the latest box from each rider for each of the
  others. Each box replaces the last. Pausing or leaving deletes the rider's boxes at once, and ending the ride deletes
  everything. The boxes are never logged, indexed or copied, and the requests that carry them aren't logged unless one
  fails.
- **What it can't do, and what it could:** it can't read a box. But it passes the public keys on, so whoever controlled
  it could add a key of their own. That is why every phone says when someone joins, or joins again with a new key, and
  seals nothing for a key before it has said so. Riders who hear of someone unexpected can leave.
- **Alerts are worked out on each phone,** from the boxes it can open: who is in the main group, and who is further from
  it than the distance chosen, for long enough to be sure and allowing for how accurate the positions are. The group's
  own track, kept in memory for half an hour, tells "behind" from "off our route". Alerts are spoken over whatever is
  playing, and shown as notifications.
- **Never unseen:** Android runs a ride as a foreground service with a lasting notification, and an iPhone shows its
  blue location mark. A ride ends by itself after its last day, or after three days with nothing from any phone in it; a
  pause lasts four hours at most. Leaving the family, or deleting the account, takes someone out of the ride at once.

## Sign-in

Sign-in is by **email code**: no passwords to leak or reuse. Codes are six digits, work once for 10 minutes and are
stored only as a one-way fingerprint. Attempts are rate-limited. A successful sign-in creates a session key, kept in
the phone's secure storage (Keychain or Android Keystore), which expires after 90 days without use.

Signpost is for adults: signing in, you confirm you're 18 or over, and the account notes when.

## The display: decided on the server

Posts are deliberately simple. They never see accounts, coordinates or settings: each poll returns **ready-made
text** for each arm (name, place, distance, how old it is, the local time and weather), plus any messages, the weather
where the post stands (for a spare arm), the brightness and the layout.

- **Polling:** a post asks for its arms about every 10 minutes, and sooner when something is due to change (a message
  starting or ending, night dimming). While an admin has a post's page open in the app, it asks every 15 seconds for
  five minutes, so changes can be checked there and then. Each post adds a fixed delay of its own, up to a minute, so
  posts don't all ask at the same moment. Responses carry an ETag, so an unchanged display costs almost nothing.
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
Messages end at a set time, and are deleted automatically a day after they were sent, or when they end if that's later.
Each person can send a limited number a day.

- **Replies** to a message or status are one of five fixed emoji, one each, kept with the message.
- **Hearts** are kept on the person they were sent to: the last ten, for a day. The app shows those of the last hour. A
  post draws one as it would a status ("from Robin"), for a quarter of an hour, at most once an hour, so that hearts
  can't keep someone's town off their arm. A sender's second heart to the same person within five minutes changes
  nothing.
- **The countdown** is one a family, kept with its family signpost: words, an emoji and a date with no time zone, as
  each phone counts the days in its own. It is deleted once its day is over everywhere.
- **Notifications** go through Firebase Cloud Messaging. Someone hears of hearts and replies at most once in five
  minutes, and never of one from a person they've hidden. Only an arrival alert, which someone has asked for, contains a
  place.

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
- **Logs:** an allow-list decides what may be logged: request type, status, timing and sometimes an account or signpost
  ID. Places, positions, emails, codes and messages are never logged. Logs are kept for up to 30 days, and no backups
  are made.
- **A record of changes** in each family says which account did what kind of thing, and when, by email address and IDs:
  never what was said, a name or a place. Deleting an account keeps the record and replaces its address with "deleted
  account", there and wherever else it was noted.
- **The app's example** is the app itself, on an in-memory stand-in for the service with a made-up family, so it needs
  no account and can't send anything.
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

Place data from [GeoNames](https://www.geonames.org/), licensed under [CC BY
4.0](https://creativecommons.org/licenses/by/4.0/). Weather based on data from [MET Norway](https://api.met.no/),
licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Emoji artwork from Twemoji, licensed under [CC
BY 4.0](https://creativecommons.org/licenses/by/4.0/).

[Back to Family Signpost](FamilySignpost)
