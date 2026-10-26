# Sail Planner: privacy and cookies

## Summary

- Sail Planner sets no cookies and has no analytics, advertising or tracking.
- Your browser keeps only what the features you use need: your trip links, the boats you saved and a plan in progress.
- Signing in with Google is optional. If you sign in, the server keeps your account details and your trip and boat list.

## What your browser stores

The planner keeps these items in your browser's local storage. They exist for the features named below.

| Item | What it holds | Why |
|---|---|---|
| `sailplanner.trip.<id>` | The link of each trip you made or opened on this device | So you can reopen and edit it from My trips |
| `sailplanner.boats` | The boats you saved | So you can reuse them |
| `sailplanner.pending.<id>` | A planning request in progress | So a long plan carries on after a reload; removed when it finishes |
| Firebase sign-in session | Your sign-in with Google | Keeps you signed in. Only created when you sign in |

Clearing the site's data in your browser removes all of these. The trips stay reachable through their links.

## What the server keeps

- **Request logs.** The server records the internet address (IP address) of each request. These are kept for up to 30 days and used for rate limits and to deal with abuse.
- **Signed-in data.** If you sign in with Google, the server stores your Google account id, your email address and your name, and which trips and boats are on your list. The trip links on your list are stored in encrypted form. Nothing else about your Google account is read.
- **Where it is kept.** The planner runs on Google Cloud (Cloud Run, with Cloud SQL in London, europe-west2), and the site is served by Firebase Hosting.

## Other services your browser talks to

- **Map tiles.** Your browser loads map tiles directly from OpenFreeMap (tiles.openfreemap.org) and OpenSeaMap (tiles.openseamap.org). Those services receive your IP address and the area of the map you view, as with any web request. The site sends them nothing else.
- **Weather.** The server fetches forecasts from Open-Meteo for the route you plan. It never uses your device's location.
- **Sign-in.** If you choose to sign in, Google handles the sign-in through Firebase Authentication.
- **AI features.** The AI features of the planner are switched off on the public site.

## Cookies and consent

The site sets no cookies. There is no cookie banner, because everything the planner stores in your browser is strictly necessary for features you ask for. If analytics or advertising were ever added, the site would ask for your consent first.

## Your choices

- **Clear the stored data.** Clear the site's data in your browser settings to remove the trip links, saved boats and plans in progress held on your device. Your trips remain reachable through their links.
- **Do not sign in.** Signing in is optional, and the planner works without it.
- **Remove a trip.** When signed in, you can remove a trip from your list in the app.
- **Ask for deletion.** To delete your account record, or for any other privacy question, use the contact below.

## Contact

For privacy questions or deletion requests, open an issue at <https://github.com/guido4f/company-docs/issues>. The issues are public, so do not post personal details there. Say that you would like to be contacted, and the details can be arranged another way.

---

*Last updated 26 October 2026.*
