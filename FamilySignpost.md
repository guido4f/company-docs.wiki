# Family Signpost

**A wooden fingerpost whose arms point to the people you miss, and tell you where they are today.**

Each arm of the signpost carries a small screen showing one family member's name, the town they are in (or just the
country, if they prefer) and how far away that is. The arms refresh every minute, so when someone travels, the sign
follows them.

It is a private family project: four posts, one per household, built for Christmas 2026. It is not a product and is
not available to the public; these pages explain how it works for the family members who use it.

## How it works

1. **Phones report where they are.** Each person's phone runs the free OwnTracks app (iPhone or Android), or a small
   iPhone Shortcut, which sends its position to the signpost service when the phone has moved a meaningful distance,
   and at most about once an hour otherwise.
2. **The service keeps only a town.** It snaps the position to the nearest town (or country), works out the distance
   to each post, and throws the coordinates away. Nothing finer than a town is ever stored, and there is no history:
   each new report replaces the last.
3. **The posts show ready-made text.** Each post asks the service every minute for the lines to draw on its arms, and
   only redraws an arm when its text changes.

## What the arms show

- **Name, town and distance**, in miles or kilometres as each household prefers.
- **A small dot** saying how fresh the place is:

| Dot | Meaning |
| --- | --- |
| White | The phone has reported in the last 3 days |
| Amber | Nothing from the phone for 3 days; the place shown may be out of date |
| Grey | Paused, not yet set up, or nothing for 14 days: the person's home town is shown instead |

- **Night dimming:** the screens dim in the evening and brighten in the morning, on each household's schedule.

## Pages

- [Signpost guide](FamilySignpost-Guide): setting up a post at home, Wi-Fi, the button and what the screens mean
- [Phone setup](FamilySignpost-Phone-Setup): putting your phone on the signpost, and keeping it reporting
- [Privacy](FamilySignpostPrivacy): exactly what is stored, for how long, and who can see it
- [Signpost Locator app: privacy](SignpostLocatorPrivacy): what the test version of the phone app collects
