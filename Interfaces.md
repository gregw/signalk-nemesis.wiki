The plugin's REST endpoints and PUT handlers, what it reads from Signal K, and what it fetches from the internet.

- **REST (read):** `GET /signalk/v1/api/nemesis/snapshot` (`?radar=<km>`: this webapp is showing
  radar images at that range, 64, 128, 256 or 512 (`1` is 128); `?sat=product,west,south,east,north,degPerPx`: it is showing that satellite product over that view, degrees;
  `?at=<epoch ms>`: the time the Chart shows when moved back, for the radar and satellite
  images held from then), `/tracks?periodS=&toT=&sinceT=`,
  `/trails?toT=&id=` (full tracks from the race start: ours one point per thinning interval,
  and boat `id`'s at most one a minute, as `[t, lat, lon]`; none without a start time),
  `/export?toT=&prefs=&cyca=` (a review page: one HTML file with the webapp and the data
  from an hour before the start to `toT` baked in; with a CYCA race picked it first reads
  every CYCA boat's track from the start, unless `cyca=0` or `exclude` names `cyca`; `exclude`: sources of tracked boats to leave out, comma separated, `ais` and `cyca`, else 400; one at a time), `/export/sources` (the sources an export would hold, `{sources: [{id, label, boats}]}`, for its dialog), `/user`, `/course` (the course, resolved), `/course/waypoints` and `/course/routes` (what
  the Course tab can add), and for the CYCA tracker `/cyca` (poll state), `/cyca/races` (`?refresh=1` reads
  the feed first) and `/cyca/mapping`, and for the weather radar `/radar` (the Bureau's
  radar list, the picks with their coverage, and the fetching state; the list is read from
  the Bureau the first time it is asked for and again with `?refresh=1`; `?wait=1` answers
  once that read is done) and `/radar/img?f=<frame file>` (a held radar image, PNG), and for satellite `/satellite` (the
  products, the one picked, the newest frame held with its grid and tiles, and the fetching
  state) and `/satellite/img?f=<tile file>` (a held tile, JPEG) (also at `/plugins/signalk-nemesis/*`, which is admin
  only when security is on).
- **PUT handlers (write, need read/write access):** `navigation.racing.nemesis.setNemesis`
  `{id, nemesis}`, `.setTcf` `{id, tcf}` (id `self` is our boat), `.setStartTime`
  `{startTime: RFC 3339 | null}`, `.setCycaRace` `{raceId | null}`, `.setCycaLink`
  `{name: CYCA boat name, mmsi | null}`, `.setCycaNoAis` `{entryId, noAis}`, `.loadCycaRace`
  `true` (read every CYCA boat's track from the start; answers at once, progress in
  `/cyca` `tracks`), `.setCourse`
  `{marks: [{name, waypointId?, lat?, lon?}]}` or `{routeId}`, `.setRadar`
  `{sites: [radar id], at most 8}` (`{sites: []}` stops
  fetching). As REST: `PUT /signalk/v1/api/vessels/self/navigation/racing/nemesis/setTcf`
  with body `{"value": {...}}`.
- **Consumed:** other vessels' AIS position, COG, SOG and name; our position, COG, SOG,
  heading; our true wind direction (`environment.wind.directionTrue`, for Upwind and Downwind); the Course API and waypoint/route resources; NMEA next point
  (`navigation.courseRhumbline|courseGreatCircle.nextPoint.*`); signalk-racer's
  `navigation.racing.startTime`; our vessel name (to find our own CYCA entry).
- **Fetched (only with a CYCA race picked):** `https://feeds.cycaracing.com/v2/...`, the
  race list when the CYCA tab asks for it, the race's fleet every 10 minutes while it runs,
  and a nemesis boat's track when its history has a gap.
- **Fetched (only with a radar ticked on Setup, Weather, or that tab opened):** the Bureau of
  Meteorology's anonymous FTP service, `ftp://ftp.bom.gov.au`: the radar list and coverage
  (`/anon/home/adfd/spatial/IDR00006.dbf` and `.shp`, about 1.7 MB, once) and each ticked
  radar's newest image (`/anon/gen/radar/IDR<id><range>.T.<time>.png`, about 5 KB) about every
  5 minutes, only while a webapp shows them: `GET /snapshot?radar=<km>` says one does, at
  which range, and holds for 2 minutes; each range shown is fetched. The snapshot's `radar`
  gives the picks and, per radar and range, the images held near the time shown.
- **Fetched (only while a webapp shows View, Satellite):** from the same FTP service, the
  picked product's newest frame (`/anon/gen/gms/<product>.<time>.tif`), looked for every 3
  minutes: its first 16 KB (the GeoTIFF directories), then only the tiles the views named by
  `GET /snapshot?sat=...` need (FTP REST and a cut-short RETR; about 7 KB each, at most 12 a
  view), held for 2 minutes after the last ask. The snapshot's `satellite` gives, for each
  product, the frame held for the time shown (`?at=`, else now) and its tiles.
- **Published to the data model:** nothing yet.

All values are SI on the wire (radians, m/s, metres, epoch ms); the webapp converts to
knots, degrees and nm.
