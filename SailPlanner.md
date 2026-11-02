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

From the west coast of Ireland to the Gulf of Finland, and from Shetland south through the Bay of Biscay, Spain and
Portugal to Gibraltar and up the Mediterranean to Marseille, Corsica, Liguria and Sardinia.

| Area | Plannable stops |
|---|---:|
| Sweden | about 1,120 |
| France: Channel, Atlantic and Mediterranean coasts, Corsica | about 1,280 |
| Germany: North Sea coast, Kiel Canal, Baltic coast | about 1,030 |
| Netherlands | about 910 |
| Spain, including the Balearics | about 750 |
| United Kingdom: Great Britain and Northern Ireland | about 690 |
| Denmark | about 600 |
| Italy: the north-west, Sardinia and the other islands | about 590 |
| Estonia, Latvia, Lithuania | about 380 |
| Finland and Åland | about 430 |
| Poland: the Baltic coast | about 170 |
| Portugal | about 140 |
| Ireland | about 95 |
| Belgium | about 90 |
| Channel Islands and Isle of Man | about 40 |
| Gibraltar and Monaco | about 6 |
| **In total** | **about 8,300** |

Some coasts, especially the west of Scotland and Ireland, have fewer anchorages mapped in OpenStreetMap than are used in
practice; add your own anchorage where you know one. Norway and the eastern Mediterranean are not covered yet. Rivers
and canals reach inland harbours (about 1,300 of the stops), but not every lake behind a lock.

Long crossings are planned by hops along the coast: the data holds no hop of more than about 75 nautical miles, so a
passage such as the Bay of Biscay (Brest to A Coruña, about 330 nautical miles) is not planned as one crossing. The
planner goes round by the French and Spanish coasts and shows the longer legs, which you acknowledge. When a day's
sailing cannot be done in daylight, the plan is still shown, with the night sailing flagged and acknowledged.

## Choosing stops for the wind

For the days the weather forecast covers (about a week), the planner does not only pick each night's stop by distance. It
simulates the candidate legs of each day with the forecast wind, waves and currents and your boat's polar, and prefers the stop
whose leg costs least once the hours motoring and the hours beating to windward are counted. So it may take a slightly longer
leg that can be sailed in place of a shorter one into the wind. Beyond the forecast the stops are chosen by distance and your
boat's nominal speed, as before. The route of each leg is still the shortest water route; the planner does not bend a route to
the wind.

The preference "Prefer sailing over motoring" makes motoring and beating to windward count for more in that choice. It does not
forbid either.

When the forecast changed a day's stop, that day says why, with the planner's figures for both legs. "Chosen for the wind" means the
chosen leg has at least 15 minutes less motoring and beating than the stop the planner would have taken without the forecast.
"Chosen by the forecast conditions" means the stop differs because of the tidal stream and waves, and the wind figures are about
equal. "Beating" is time under sail with the wind within 45 degrees of the course.

Forecasts can be wrong, and the figures are a model's estimate, not what you will find. Check the latest forecast before you go. If
the search runs out of its time or work allowance, the day from which stops were chosen without the forecast carries a warning
(`FORECAST_SEARCH_LIMITED`), and the planner shows the plan it has.

## What it does not check

The planning route avoids known land to estimate distance and time. It has **not** checked rocks, drying areas, wrecks,
obstructions, traffic separation schemes, military or exclusion zones, cables, local restrictions, harbour entrance
conditions, Notices to Mariners, or whether the depth suits your boat (without the depth layer, routes know nothing of banks). Forecasts are model output at coarse resolution
(about 8 km for currents and sea level). The planner never says a route, anchorage or depth is free of danger: that is
the skipper's judgement, with official charts and pilotage.

## Depth

Where the depth layer is switched on (it is not yet on the public site), routes use the EMODnet DTM 2024: depths at chart datum (LAT) on a grid of about 115 m. Your boat is planned on the draft class that covers its draught (1.5, 2.0 or 2.6 m) plus a 0.5 m allowance; the tide is not counted. Water shallower than that costs three times as much to cross and drying ground ten times, so routes go round banks where they can, and each leg reports the miles that are shallow, that dry, or where the data is unknown, with warnings. The figures are planning estimates from a coarse survey model: not for navigation.

## Tide timing

Where a leg crosses ground that dries at chart datum and its date is inside the weather forecast, the planner times the crossing to the tide. It takes the forecast sea level (Open-Meteo, a grid of about 8 km, relative to mean sea level), adds the height of mean sea level above chart datum at that place, and offers only departures where the water over the highest ground of the stretch is at least your draught plus 0.5 m. Among those it prefers a departure with a further 0.5 m to spare, and says so when none has. If no departure of the day has the water, the leg says so and the planner may offer another day or stop.

The height of mean sea level above chart datum comes from the SHOM Références Altimétriques Maritimes at French ports within 25 km, otherwise from the EMODnet mean sea level conversion; where neither knows it, the stretch is not timed. Not timed either: legs beyond the forecast or with no start date (they say to plan to cross within about two hours of high water), and narrow river and estuary channels that the 115 m depth grid cannot see. The sea level is coarse in estuaries and harbours, so every timed crossing is approximate: check the tide tables for the harbour.

## Data and credits

- Stops, places, amenities and land: © OpenStreetMap contributors, ODbL.
- Map: © OpenFreeMap © OpenMapTiles, data from OpenStreetMap; seamarks © OpenSeaMap contributors.
- Depth: EMODnet Bathymetry Consortium (2024), EMODnet Digital Bathymetry (DTM 2024), CC BY 4.0, https://doi.org/10.12770/cf51df64-56f9-4a99-b1aa-36b8d7b743a1. Not for navigation.
- Tide reference (height of mean sea level above chart datum): Shom, 2025, Références Altimétriques Maritimes, https://dx.doi.org/10.17183/MAREE_COURANTS_RAM, Licence Ouverte 2.0 (Etalab); EMODnet Bathymetry Consortium (2024), EMODnet Digital Bathymetry (DTM 2024), mean sea level conversion, CC BY 4.0, https://doi.org/10.12770/cf51df64-56f9-4a99-b1aa-36b8d7b743a1. Approximate: check the tide tables for the harbour.
- Weather, waves, currents and sea level: Open-Meteo (CC BY 4.0), used under its free non-commercial terms.
- Port descriptions, where shown: Wikipedia and Wikivoyage contributors (CC BY-SA 4.0), with a link to each source.

## Privacy

There are no cookies, tracking or advertising, and signing in is optional. The planner stores only what its features need, in your browser and, if you sign in, on the server. Map tiles come from OpenFreeMap and OpenSeaMap, which see your internet address; the full notice is on the [Privacy and cookies](SailPlannerPrivacy) page.

---

*Sail Planner is a personal project, provided free of charge for personal use. It does not provide professional
navigation advice.*
