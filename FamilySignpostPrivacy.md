# Family Signpost: privacy

This page covers the older way of reporting: phones running the OwnTracks app. Most people now use the Signpost app,
which is covered by the [Signpost app privacy policy](SignpostLocatorPrivacy). An admin can move an OwnTracks person to
the app at any time.

The signpost exists to show family members roughly where each other are. It is designed to know as little as possible
to do that.

## What is collected

When your phone reports, it sends its position (latitude and longitude) and the time. The service immediately
snaps the position to the nearest town or village of at least 1,000 people (or the size you chose: villages of any
size, or only towns of at least 5,000 people), or to a country if you've chosen country level, and **discards the
coordinates**. They are never stored, never written to logs and never sent to a signpost.

## What is stored

For each person, one record holding:

- the name shown on the arms and your home town;
- the town or country you were last in, and when;
- roughly when your phone last reported (to the hour, to show how fresh your place is), and when you arrived in that
  town;
- your privacy choices (town or country level, the size of town, any delay, paused or not);
- a one-way fingerprint of your personal password, never the password itself;
- any hearts someone in your family has sent you from the app: who from, by first name, and when. The last ten, for a
  day at most. One shows on your arm for a quarter of an hour.

Each report **replaces** the last. There is **no location history**: the service cannot say where you were yesterday.
The one exception is the optional delay: while a new town is waiting to be shown, it is held (as a town, never as
coordinates) until its time comes, then replaces the old one.

An administration log records changes such as "person added" or "signpost paired", by ID, with the email address of
whoever made them. It never contains places. If they delete their Signpost app account, their address in it is replaced
by the words "deleted account" (the [app policy](SignpostLocatorPrivacy#deleting-your-account-and-your-rights) says
where that may not reach).

## Who can see it

- **The signposts** see only the ready-made text for their arms: name, town or country, distance and how fresh it
  is, plus the local time and weather there.
- **Your family, in the Signpost app:** everyone in it, including family viewers (who see but are never shown), can see
  the same on the family signpost. Sharers are the exception: they're shown, but see no signposts. If you would rather
  your town weren't shown there, ask to be paused, or move to the Signpost app, where you choose which signposts may
  show you.
- **The family administrator** can see the same records through an admin tool.
- Nobody else. The service has no public pages, no sharing, no analytics and no adverts, and the data is never sold or
  passed to anyone.

**Weather:** to show the weather on an arm, the service asks MET Norway, the Norwegian Meteorological Institute's free
weather service, for the forecast at the centre of the town (or country) shown, rounded to about 10 km. It sends only
that point: no names, no IDs, nothing about who is there. It keeps each forecast and asks again at most every six
hours for each 10 km square, however many people are in it.

## Your choices

- **Country level:** only the country is ever stored or shown.
- **Delay:** a new place appears on the signposts only after a set number of hours.
- **Pause:** your arm shows your home town until you resume.
- **Removal:** ask an admin to remove you (in the app, or the admin page); your record is erased and you are taken off
  every arm.

## Where it runs

On Google Cloud in London (Cloud Run and Firestore, region europe-west2). All connections, from phones and from the
signposts, are encrypted (HTTPS), and every phone and signpost has its own password, which can be withdrawn
individually.

## Contact

Questions or requests go to your family's admin, or to signpost-support@guido4pas.com.

[Back to Family Signpost](FamilySignpost)
