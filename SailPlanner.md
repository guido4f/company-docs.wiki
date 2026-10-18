# Sail Planner

**Plan a cruise the way a cruising skipper thinks about it: one sailing day at a time.**

Open the planner: **<https://sailing.guido4pas.com/planner/>**

> **Planning route only. Not for navigation.** Verify the route, depths, hazards, harbour approaches, local notices,
> weather and tides using current official nautical charts and pilotage information.

## The idea

Sail Planner is a cruise itinerary planner for sailing yachts: "Komoot for cruising yachts". You choose where you
start, where you want to end up, your boat and how long you have. The planner proposes the whole cruise: where to stop
each night, how long each day's sail is, where to wait for weather, and why it chose each stop.

It started with a simple question. If I buy a boat in Scotland or Ireland, or want to reach the Stockholm archipelago
from Dorset, how many days does it really take, with comfortable days and sensible stops?

It is built around how cruising crews actually plan:

- **Days, not miles.** Plan by hours a day (for example 5 hours: the planner keeps every day near it and tells you how
  many days the cruise takes, with rest days as you choose) or by number of days (the cruise fits your days, with longer
  sailing days if needed, and the plan says if it still does not fit).
- **Stops you would actually use.** Marinas, harbours, moorings and anchorages from OpenStreetMap, with your preference
  for each type. You can add your own anchorage where none is mapped.
- **Every choice explained.** Each day lists why it was chosen ("close to your target day length", "arrives in
  daylight", "stop type you prefer") and every warning ("long passage", "harbour approach not routed").
- **Honest about what it does not know.** Facilities nobody has recorded are shown as "not recorded", never as "no".
  Long days and long passages are always flagged, never hidden.

## What it does

- **Plans multi-day cruises** from a start to a destination, through any stops you want to call at, by hours a day or
  within your trip length and spare days for weather.
- **Draws a planning route** for every day that keeps clear of known land, with the harbour approach shown separately.
- **Uses the weather forecast** for the next days: wind, waves, swell and currents along the route, your boat's speed
  under sail or motor, and the best departure time within your window. It notes wind against tide, foul streams in
  tidal gates (Portland Race, Alderney Race, Chenal du Four, Raz de Sein) and, for spots you have surveyed, whether
  there is enough tide at your arrival time against your own figures.
- **Respects daylight**, including the long northern summer nights, and the rules of the Kiel Canal (motoring only, in
  daylight, with draft and mast-height limits).
- **Lets you change the plan as you go**: stay another day, replan from any day with a fresh forecast, stop somewhere
  else tonight (or drag a night's stop on the map onto a nearby anchorage, mooring or harbour), or add a stop on the
  way. Earlier days stay as they were.
- **Checks tonight's ports** against your must-haves (water, shore power, visitor berths) and the overnight forecast.
- **Helps choose a boat** (when you run the planner yourself): the keel decision compares candidate boats (fixed, twin
  or lifting keels) against spots you have surveyed, using your own depths and tide levels. It is not on the public site.
- **Keeps and shares your trips.** Without signing in, your trips are remembered in your browser. Sign in with Google
  (optional) to keep them on every device. Each trip has a view link and an edit link for your crew; someone signed in
  who opens either can save the trip to their own list.

## Coverage

From the west coast of Ireland to the Gulf of Finland, and from the Loire estuary in France to Shetland.

| Area | Plannable stops |
|---|---:|
| Sweden | about 870 |
| Denmark | about 810 |
| France: Loire, Brittany, Normandy, Picardy | about 750 |
| Germany: North Sea coast, Kiel Canal, Baltic coast | about 590 |
| Finland and Åland | about 430 |
| Estonia, Latvia, Lithuania | about 320 |
| Belgium and the Netherlands | about 220 |
| England: the Channel coast | about 200 |
| Scotland, including the Hebrides, Orkney and Shetland | about 150 |
| Ireland and Northern Ireland | about 120 |
| Poland: the Baltic coast | about 115 |
| England: the east coast | about 90 |
| Wales, north-west England and the Isle of Man | about 60 |
| Channel Islands | about 25 |
| **In total** | **about 4,800** |

Some coasts, especially the west of Scotland and Ireland, have fewer anchorages mapped in OpenStreetMap than are used in
practice; add your own anchorage where you know one. Norway and the inland waterways (Caledonian, Crinan and Göta
canals) are not covered yet.

## What it does not check

The planning route avoids known land to estimate distance and time. It has **not** checked rocks, drying areas, wrecks,
obstructions, traffic separation schemes, military or exclusion zones, cables, local restrictions, harbour entrance
conditions, Notices to Mariners, or whether the depth suits your boat. Forecasts are model output at coarse resolution
(about 8 km for currents and sea level). The planner never says a route, anchorage or depth is free of danger: that is
the skipper's judgement, with official charts and pilotage.

## Data and credits

- Stops, places, amenities and land: © OpenStreetMap contributors, ODbL.
- Map: © OpenFreeMap © OpenMapTiles, data from OpenStreetMap; seamarks © OpenSeaMap contributors.
- Weather, waves, currents and sea level: Open-Meteo (CC BY 4.0), used under its free non-commercial terms.
- Port descriptions, where shown: Wikipedia and Wikivoyage contributors (CC BY-SA 4.0), with a link to each source.

## Privacy

There is no tracking or advertising. Signing in is optional. Without it, a trip is reached only through its links, which
stay in your browser until you share them. If you sign in with Google, the planner stores your Google account's id, email
address and name, and which trips and boats are on your list (with copies of their links, encrypted), so your trips open on
every device you sign in on; nothing else about your Google account is read. To limit abuse, the server records the internet address
of each request in its logs, kept for up to 30 days, and uses it for rate limits. Map tiles are loaded by your browser from
OpenFreeMap and OpenSeaMap. Forecasts are fetched by the server for the route, not from your device's location. The AI
features of the planner are switched off on the public site.

---

*Sail Planner is a personal project, provided free of charge for personal use. It does not provide professional
navigation advice.*
