The plugin's REST endpoints and PUT handlers, what it reads from Signal K, and what it fetches from the internet.

- **REST (read):** `GET /signalk/v1/api/nemesis/snapshot`, `/tracks?periodS=&toT=&sinceT=`,
  `/trails?toT=&id=` (full tracks from the race start: ours one point per thinning interval,
  and boat `id`'s at most one a minute, as `[t, lat, lon]`; none without a start time),
  `/export?toT=&prefs=&cyca=` (a review page: one HTML file with the webapp and the data
  from an hour before the start to `toT` baked in; with a CYCA race picked it first reads
  every CYCA boat's track from the start, unless `cyca=0` or `exclude` names `cyca`; `exclude`: sources of tracked boats to leave out, comma separated, `ais` and `cyca`, else 400; one at a time), `/export/sources` (the sources an export would hold, `{sources: [{id, label, boats}]}`, for its dialog), `/user`, `/course` (the course, resolved), `/course/waypoints` and `/course/routes` (what
  the Course tab can add), and for the CYCA tracker `/cyca` (poll state), `/cyca/races` (`?refresh=1` reads
  the feed first) and `/cyca/mapping` (also at `/plugins/signalk-nemesis/*`, which is admin
  only when security is on).
- **PUT handlers (write, need read/write access):** `navigation.racing.nemesis.setNemesis`
  `{id, nemesis}`, `.setTcf` `{id, tcf}` (id `self` is our boat), `.setStartTime`
  `{startTime: RFC 3339 | null}`, `.setCycaRace` `{raceId | null}`, `.setCycaLink`
  `{name: CYCA boat name, mmsi | null}`, `.setCycaNoAis` `{entryId, noAis}`, `.loadCycaRace`
  `true` (read every CYCA boat's track from the start; answers at once, progress in
  `/cyca` `tracks`), `.setCourse`
  `{marks: [{name, waypointId?, lat?, lon?}]}` or `{routeId}`. As REST: `PUT /signalk/v1/api/vessels/self/navigation/racing/nemesis/setTcf`
  with body `{"value": {...}}`.
- **Consumed:** other vessels' AIS position, COG, SOG and name; our position, COG, SOG,
  heading; our true wind direction (`environment.wind.directionTrue`, for Upwind and Downwind); the Course API and waypoint/route resources; NMEA next point
  (`navigation.courseRhumbline|courseGreatCircle.nextPoint.*`); signalk-racer's
  `navigation.racing.startTime`; our vessel name (to find our own CYCA entry).
- **Fetched (only with a CYCA race picked):** `https://feeds.cycaracing.com/v2/...`, the
  race list when the CYCA tab asks for it, the race's fleet every 10 minutes while it runs,
  and a nemesis boat's track when its history has a gap.
- **Published to the data model:** nothing yet.

All values are SI on the wire (radians, m/s, metres, epoch ms); the webapp converts to
knots, degrees and nm.
