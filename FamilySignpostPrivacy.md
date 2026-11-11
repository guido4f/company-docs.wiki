# Family Signpost: privacy

The signpost exists to show family members roughly where each other are. It is designed to know as little as possible
to do that.

## What is collected

When your phone reports, it sends its position (latitude and longitude) and the time. The service immediately
snaps the position to the nearest town (or to a country, if you've chosen country level) and **discards the
coordinates**. They are never stored, never written to logs and never sent to a signpost.

## What is stored

For each person, one record holding:

- the name shown on the arms and your home town;
- the town or country you were last in, and when;
- roughly when your phone last reported (to the hour, for the freshness dot);
- your privacy choices (town or country level, any delay, paused or not);
- a one-way fingerprint of your personal password, never the password itself.

Each report **replaces** the last. There is **no location history**: the service cannot say where you were yesterday.
The one exception is the optional delay: while a new town is waiting to be shown, it is held (as a town, never as
coordinates) until its time comes, then replaces the old one.

An administration log records changes such as "person added" or "signpost paired", by ID only. It never contains
places.

## Who can see it

- **The signposts** see only the ready-made text for their arms: name, town or country, distance and the dot.
- **The family administrator** can see the same records through an admin tool.
- Nobody else. The service has no public pages, no sharing, no analytics and no adverts, and the data is never sold or
  passed to anyone.

## Your choices

- **Country level:** only the country is ever stored or shown.
- **Delay:** a new place appears on the signposts only after a set number of hours.
- **Pause:** your arm shows your home town until you resume.
- **Removal:** ask the administrator to delete you; your record is erased and you are taken off every arm.

## Where it runs

On Google Cloud in London (Cloud Run and Firestore, region europe-west2). All connections, from phones and from the
signposts, are encrypted (HTTPS), and every phone and signpost has its own password, which can be withdrawn
individually.

## Contact

Questions or requests go to the family administrator.

[Back to Family Signpost](FamilySignpost)
