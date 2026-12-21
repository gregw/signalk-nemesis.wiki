# Nemesis Delta: project brief

A Signal K server plugin and webapp that tracks how nearby competitors are sailing relative to us during a race, using AIS (and optionally race tracker feeds). It answers three questions in real time: who is going faster toward where we are heading, who is gaining or losing on us, and who is beating us on handicap.

The behaviour and UI were worked out in a standalone HTML prototype (`prototype/nemesis-delta.html`). This repo turns that into a production plugin. The prototype is the UI specification; this document is the behavioural specification.

## 1. Context

- **Boats:** Kanreki (Cookson 12, sail 7709, Vesper Cortex M1 AIS transponder, B&G H5000, Expedition on a Windows PC with an Actisense NGT-1) and Esprit (Archambault Grand Surprise, MYC-32, HALPI2 boat computer).
- **Primary runtime:** signalk-server 2.x (2.30.0 on HALPI2), Node 22.22.2 pinned on HALPI2 because of a canboatjs WASI regression on newer Node. Kanreki will run Signal K on the nav PC via the NGT-1.
- **Operating environment:** intermittent power and brownouts, unreliable WiFi, tablets and phones as displays. Race-critical: it must keep working and never mislead when data is missing.
- **Related plugin:** `signalk-racer` (start line, timer, next leg). Nemesis Delta is a separate plugin and must not depend on racer internals. It may consume racer's or the course API's published paths.

## 2. Data sources

### 2.1 AIS (primary)

Other vessels arrive as separate Signal K contexts. `TODO(verify)` the exact context and path names against the server: expected `vessels.urn:mrn:imo:mmsi:<MMSI>` with `navigation.position`, `navigation.courseOverGroundTrue` (rad), `navigation.speedOverGround` (m/s) and `name`.

Characteristics:

- Reports arrive irregularly, typically every 3 to 5 minutes for a Class B sailing boat (shorter for Class A when moving fast). Reports go missing.
- Range is limited. From our VHF antenna, assume reliable to about 8 nm and patchy out to about 20 nm.
- **AIS carries no DTG.** Distance to the waypoint must be computed by us, from their position to our active waypoint. VMC is derived from that.

### 2.2 Own vessel

Our own position, COG, SOG and (where available) heading, STW and true wind come from our own instruments continuously. **Whenever another boat reports, we always have our own exact state at that moment.** Every relative calculation compares their report with our state at their report time, never with our state "now".

### 2.3 Race tracker feeds (secondary, optional)

CYCA races (the Sydney Gold Coast, the Hobart and the Blue Water Pointscore) carry YB tracker units, published through the CYCA tracker feed. The SIs allow a boat to read it while racing: 2025 NSGCYR SI 10.3, and the BWPS Sailing Program's addition to RRS 41 e) (recheck each year's SIs). YB's own feed alone is not enough: no SOG/COG, and some races only send a fix every few hours.

The feed API v2, from the tracker page's own module (`goldcoast.cycaracing.com /_astro/feedsV2.*.js`), checked 2026-10-20:

- Base `https://feeds.cycaracing.com/v2`: `years/<y>/series`, `series/<id>/races`, `races/<id>` (start and end in UTC, `timeZone`, `isRunning`), `races/<id>/entries`, `races/<id>/at/<snap>/status` (the fleet), `races/<id>/entries/<entryId>/track/at/<snap>`. `<snap>` is `live`, `final` or race-local `yyyyMMddHHmm` on a 10 minute boundary. The tracker page polls `live` every minute. The old `/Yachts/<raceId>?raceTime=` still works.
- A position has SOG and COG (strings, knots and degrees), DTG and DTL (nm) and status, but **no fix time**: only its 10 minute slot (`raceTime`, race-local). YB fixes fall almost all in the first minute after the boundary (bwp2023), so a report is stamped with its slot. A track has one point per slot from the start while racing; the points after a finish are not slot fixes.
- There are no race or series names; the entry `cmsUrl` slug gives one for multi-race series. Entry ids change every race. At `final` the status has no positions.

In the plugin (decided 2026-10-20): the navigator picks the race on the CYCA tab (races we are entered in are marked); the plugin polls it 2 minutes after each slot, always, while the race runs. CYCA boats are their own boats (`cyca:<entryId>`) until linked to an AIS boat; links are kept across races by CYCA name and can be undone. A linked boat shows as its AIS boat, its tracker reports filling only gaps of more than 10 minutes either side of an AIS report. Nemesis boats are backfilled from their CYCA tracks over the display period. The tab suggests AIS boats that were in the same place at the same slot times over the latest hour both boats have data (not the hour before now, decided 2026-12-06, so a race reviewed afterwards still matches), and is highlighted while a likely match is not linked. Our own CYCA entry is not a competitor; its fixes fill our own track where no instrument sample is within 10 minutes (decided 2026-12-06), kept with src 'cyca', and between them our state at another boat's report is dead-reckoned from the latest (up to 11 minutes). Our own entry is dropped.

The prototype used the v1 call, `GET https://feeds.cycaracing.com/Yachts/<raceId>?raceTime=YYYYMMDDHHMMSS` (local time); `tools/pull-gc2026.mjs` walks the 10 minute grid and writes `gc2026-tracks.json`. `/Weather?raceTime=...` returned a U/V wind grid; the v2 tracker reads weather from `https://weather.cycaracing.com`, one file per UTC hour (unused so far).

### 2.4 Recorded test data

`test/data/gc2026-tracks.json` holds the Noakes Sydney Gold Coast 2026 race (race id 194): 48 boats, start 13:00 25 Jul 2026 AEST, 439 samples per boat on an exact 10-minute grid to 14:00 28 Jul. Every sample is a fresh fix while racing; repeated positions only occur after a boat finishes. The 10-minute regularity comes from how the data was pulled, not from the trackers.

Schema:

```json
{ "race": { "id": 194, "name": "...", "start": "2026-07-25T13:00:00+10:00", "tz": "+10:00" },
  "step_s": 600,
  "sample_fields": ["t","lat","lon","sog_kn","cog_deg","dtg_nm","dtl_nm"],
  "boats": [ { "id": 18921, "name": "...", "club": "...", "owner": "...",
               "categories": [ { "name": "IRC", "division": "1" } ],
               "samples": [ ["2026-07-25T13:00:00+10:00", -33.85, 151.28, 8.1, 35, 380.2, 0.0] ] } ] }
```

Kanreki and Calibre 12 are both Cookson 12s in this fleet, which makes them a natural head-to-head test pair.

## 3. Core concepts and definitions

All formulas below are as implemented and validated in the prototype. Implement them in SI internally.

### 3.1 Up reference (frame)

The user picks what "up" means; it drives the vector plot rotation, the map rotation, VMG, and the lead/distance metrics.

| Frame | Up direction | Status |
|---|---|---|
| Waypoint | bearing from our position to the active waypoint | in prototype the waypoint is the finish (min-DTG fix); live: course API next point, `TODO(verify)` path |
| Course | bearing from us to our next mark of the course (decided 2026-10-16) | done |
| COG | our COG (called Course before 2026-10-16) | done |
| North | true north | done |
| Upwind | our true wind direction (TWD, where it blows from), smoothed | done (decided 2026-10-21) |
| Downwind | the opposite of Upwind | done (decided 2026-10-21) |

Upwind and Downwind are two choices picked by hand (decided 2026-10-21, rather than one Wind frame flipping by leg). TWD is our own `environment.wind.directionTrue`, a circular mean of the readings over `windSmoothSeconds` (default 120, decided 2026-10-21). It is kept with each own sample and each report's copy of our state, so a report is measured against the wind at its time. With no wind reading in the window there is no TWD: the frames say "no wind" and show nothing. Geo draws a wind ladder whenever TWD is known, in any frame, unless its Wind box is unticked (decided 2026-10-21; on by default, remembered per screen): rungs across the wind, one through us, about 12 across the view along the wind axis, the step rounded to 1, 2 or 5 x 10^n nm. Labels are nm toward the wind (+ = upwind), or downwind with Up = Downwind. With Up = Upwind or Downwind the rungs are level; in other frames they lie at the wind's angle.

The waypoint must come from a single `waypoint()` seam. The prototype has `waypoint(){ return FINISH; }`; the plugin reads the active course next point (Course API or NMEA), then the first found of the waypoint resources named in the configuration (default `nemesis`). Every named waypoint found can also be picked by hand as Up, per screen (decided 2026-10-16). With none, there is no waypoint and the waypoint based values are not shown (decided 2026-10-16: no fixed lat/lon fallback).

### 3.2 VMG toward Up

- Waypoint: VMC, the rate of change of the boat's distance to the waypoint between its own consecutive reports, positive when closing. Use the boat's own previous report, not a timeline step, and ignore gaps longer than the stale threshold. With no usable previous report (first report, or a longer gap), use that report's `SOG x cos(COG - the boat's own bearing to the waypoint)`, and ours the same way for delta VMG (decided 2026-10-16). A negative VMC usually means the boat has rounded the mark; until the whole course is known, that is left to show as it is.
- Course: as Waypoint, toward the boat's own next mark of the course (below).
- COG: `SOG x cos(COG_boat - COG_us)`, with our COG taken at their report time.
- North: `SOG x cos(COG)`.
- Upwind: `SOG x cos(COG - TWD)`, with our smoothed TWD at their report time. Downwind: the same toward `TWD + 180`.
- Delta VMG (the Boats VMG heading; the Mode menu until 2026-12-06) shows the boat's VMG minus ours at the same time.

### 3.3 Lead toward Up (+ = they are ahead)

- Waypoint: `DTG_us - DTG_boat`, with both measured to the same waypoint at their report time.
- Course: `DTF_us - DTF_boat`, each boat's own distance to finish along the course.
- COG: the displacement from us to them projected on our COG.
- North: the northward displacement.
- Upwind / Downwind: the displacement from us to them projected on the frame's direction (our TWD at their report time, or its opposite).

### 3.3a The course (Up = Course)

The course is set on the webapp's Course tab (decided 2026-10-20) and kept by the plugin (`course.json`): marks in order, the last being the finish, each a waypoint resource (following it if it is moved) or a fixed point (a route point that is not a waypoint). A Signal K route can be imported, replacing the course. Until one is set, the course is the `waypointNames` config, which otherwise only names the fallback waypoints. A mark may be listed more than once, e.g. Jervis, Tollgate, Jervis, NorthHead for a course passing Jervis Bay on the way out and back. Each report picks its own next mark by leg (decided 2026-10-20): of the marks it has positive instant VMC toward (`SOG x cos(COG - bearing to the mark)`), those whose leg (the heading from the previous mark) is within 100 degrees of its COG, the closest; a mark listed twice at the same distance goes to the better aligned leg. The first leg has no previous mark, so no heading test (with a start mark listed first, it is the pre-start). With no such mark: the closest with positive VMC, else the closest. 100 degrees allows for beating and current, and still tells the two legs of an out-and-back apart (about 170 degrees). Without the leg test, southbound boats on the Tollgate Islands course picked Jervis (positive VMC) and skipped the 100 nm out-and-back. Marks are picked per report, so a boat can switch back (decided 2026-10-16: a forward-only leg would take drifting backwards for a rounding). DTF = distance to that mark plus the legs from it to the finish. VMC between two reports is measured toward the newer report's mark for both, so a switch does not show as a leg-sized jump. Along a boat's series the held mark is durable (decided 2026-12-06, after Disko Trooper's COG wobbles in the Cabbage Tree race picked the outbound North Head and put its lead 70 nm out). Each mark has a gate (decided 2026-12-06): a line through the mark along the bisector of the widest angle between its two legs, pointing away from the course on the outside of the turn; its outer half is unbounded, its inner half reaches 1 nm (none where the legs are under 60 degrees apart, as at an out-and-back's turning mark, where it would lie along the legs). The first mark, the finish, and a mark the course runs straight on through get a full line across their leg, like a start or finish line. The held mark moves on when the track between two reports crosses its gate forward, and back when it crosses the previous mark's gate back (drifting back round it), whatever the speed. Where the legs are under 20 degrees apart either way round passes it. A crossing inside the turn within 2 nm of the mark also passes it when the boat's own pick is already the next mark (two fixes either side of a rounding join by a chord that cuts inside it), so a boat tacking up the leg is not counted. Otherwise the held mark moves forward to a later own pick where the track passes within 3 nm of every mark before it (a first fix already over the start line, a crossing missed in a short gap), changes to the own pick after a gap over 30 minutes that could have taken the boat there (25 m/s plus 1 nm), or after its own picks have agreed on another mark long enough: 5 minutes while the held mark is only a first pick, 60 minutes over at least 4 reports once a later report has agreed with it (CYAN MOON, a tracker boat, tacked away for two 10 minute fixes and swung its lead 20 nm). A report under 0.5 m/s says nothing to the pick. The own pick counts as the mark after while the boat is beyond its gate on the outside (LUNA BLUE, 2.6 nm off Fingal heading for Cabbage Tree, still picked Fingal as the nearest ahead). Before the race start every boat holds the first mark, and no boat picks a mark it could not have reached since the start at 25 m/s. A series' first pick is the plugin's held mark for that report (`mk` on each report of `GET /tracks`, from its walk of the whole track; an exported review page walks its own data the same way), else the own pick most of its first 5 reports within 30 minutes agree on (VIXEN's first fix in a 70 minute window was a wobble, a 62 nm lead blip). Progress toward a mark (DTF, and so VMC and VMG) is toward its gate's outer half when the boat is beyond the mark's abeam, else the mark itself; a full line is measured to the line, except the first mark's, which stays the mark. So a mark passed wide is not a point the boat sails away from: passing Fingal 0.9 nm off, our VMG toward the mark fell from 5.8 to 0.7 kn before the gates and stayed 5.4 to 6.1 kn with them. DTF steps a little at a crossing, by about the distance out along the gate times the cosine of the angle to the next leg: 0.15 nm at Fingal, up to the full distance out at a turning mark overstood wide (decided 2026-12-06, accepted). The finish is never left once reached after holding the mark before it, so a boat sailing on past the finish keeps DTF to the finish, not the whole course. Our dead-reckoned state follows on from its fix. Finishes (decided 2026-12-06) are recorded by the plugin (lib/finishes.js, `finishes.json`, written atomically, kept until the course changes or history is cleared): the same durable pick run over each whole track held, a boat finished when its track crosses the finish line (through the finish mark, across the last leg) after holding the mark before it, timed where it crosses, or comes within 926 m of the finish mark so (trackers stop short of the line). CYCA's official finish times override them when a race is picked (lib/cyca-finish-times.js: the default category's results, read every 5 minutes; `elapsedTime` is the finish as local race time, converted by the race's start given both ways). Checked against race 196: ours from the track 17:25:51, official 17:20:08; Disko Trooper 21:30 against 21:46. The snapshot carries `boats[].finishT` and `ownFinishT`, and where each finished, `boats[].finishFix` and `ownFinishFix` (the last report at or before the finish, else the first after); the webapp holds that state, stopped and finished, after the finish whenever no later sample is in its window (its window may start hours after the finish), and ends a boat's Lead and Net charts with a point at its finish time when its last report came before it (trackers stop up to a mile short; CALIBRE 12's last fix was 49 s before its official time). A boat with no CYCA entry once got `finishT: false` (`(off && ...) ?? det`), which marked its whole track finished; fixed 2026-12-06; the webapp marks every report at or after them finished: DTF 0, no VMC, no lead between two finished boats, and once one of the two has finished, Expected is the distance the one still racing can sail at its smoothed VMG in the time it has left to finish level on corrected time (decided 2026-12-06: before, Expected kept growing with elapsed time while Actual shrank as the racer closed on the line, so Net drifted with nothing changing). Net is then flat while the racer holds its VMG; both finished, Net is its value at the later finish (the result, as a distance at the later finisher's VMG). At the first finish it equals the race-ended-now Expected when the racer is the side that trails, else a small step as the VMG used changes side. On race 196, DISKO TROOPER's Net after our finish followed its VMG down from 7.4 to 1.2 kn as the wind died, +7 to -3 nm, with no step at our finish. Known weakness: a boat drifting or sailing away from its true next mark may pick a later mark that happens to lie that way, and briefly show a much smaller DTF.

### 3.4 Staleness and reception

- `STALE_MIN` is configurable, default 30 minutes.
- A boat is **current** if its latest report is no older than `STALE_MIN`. Its current position is that latest report.
- Gaps shorter than `STALE_MIN` are bridged: no greying out, lines drawn straight across. Gaps longer than that break lines and grey the boat out.
- **In range** means received within `STALE_MIN`. It is time-dependent, so recompute it continuously.

### 3.5 Nemesis list

- There is a single list: the boats we care about. It is the only per-boat selection.
- What is displayed is a separate filter, **Show**: Nemeses (default), All, AIS in range (an AIS report within `STALE_MIN`; a tracker fix does not count; renamed 2026-10-22), Div <n>, one per division of the picked CYCA race's IRC results (decided 2026-12-17: every division, not only ours; read once per race from the results' divisionName and kept in `cyca-divisions.json`), or None (just us). Our own boat is always shown.
- Show **Sailing** (decided 2026-10-16, after a busy harbour): nemesis and configured boats always; others when in range, moving at least 0.5 kn at the view time, and not of a known non sailing AIS ship type. Data model path `design.aisShipType`, value `{id, name}`; only 36 Sailing is kept (37 Pleasure is hidden unless nemesis or configured), and a boat with no type yet counts as sailing (Class B static data comes only every few minutes).
- Persist the list server-side in plugin config or the data dir, keyed by MMSI with the name as fallback, so it survives restarts and new races.

### 3.6 Handicap (TCF, time-on-time)

- Each boat has a TCF (default 1.000), entered by the user and persisted server-side, keyed by MMSI or name.
- With a CYCA race (or a recording of one) picked, the race's IRC TCFs from the CYCA results (feed `/v2/races/<id>/categories/<IRC id>/results/at/live`) are set automatically on every boat still at 1.000, retried every 10 minutes until the results list them, once per race (decided 2026-12-06); 'Reset TCFs from CYCA' on Setup, CYCA sets them all after a confirm. Ours goes on us; a linked entry on its AIS boat; any other on its CYCA boat and an AIS boat of the same name.
- Elapsed time `E` is measured from race start (prototype: the first sample). Corrected time `C = E x TCF`.
- **Should** (nm the boat must be ahead to be level on corrected time, if the race ended at its report; decided 2026-10-15, replacing a distance-from-start form that was too hard on complex courses and mixed many speeds): the time owed over the elapsed time, as a distance at the VMG of the boat that would be trailing at the finish.
  - It owes us (`TCF_boat > TCF_us`): `dt = E x (TCF_boat / TCF_us - 1)`, `Should = + VMG_us x dt` (it must be ahead).
  - We owe it (`TCF_boat < TCF_us`): `dt = E x (TCF_us / TCF_boat - 1)`, `Should = - VMG_boat x dt` (it may be behind).
  - VMG is VMC to the waypoint in use, smoothed over `tcfVmgSeconds` (default 600) at the boat's report time. Unknown or not positive: Should is not shown.
- The webapp labels Should as **Expected** (decided 2026-12-06).
- **Sailed** (decided 2026-12-07), above DTF: distance along the boat's track since the start, to its finish once finished. The plugin walks each track as it walks next marks and finishes (lib/finishes.js, DERIVE.sailedStep) and puts it on each report in `/tracks` (`sd`, metres) and on the finish fixes; a review page walks its own rows the same way. Legs join reports at least 9 minutes apart, so it measures the strategic route, not each tack, and AIS boats, our 1 s track and 10 minute tracker fixes alike; the leg across the start counts its share after the start. A longer gap with no fix reads short.
- **Actual** is the lead along the course (3.3), whatever Up is: the Race tab always works toward the course from Setup, Course, each boat's own next mark then the later marks, for both Actual and Should's VMC (decided 2026-12-06). **Net = Actual - Should**; positive means they are beating us on handicap. Sort the TCF list by Net.
- Worked values for tests: E = 6 h, TCF_us = 1.000, TCF_boat = 1.100, our VMG 6 kn: Should = +3.6 nm. TCF_us = 1.100, TCF_boat = 1.000, its VMG 8 kn: Should = -4.8 nm.
- Caveat: Should is toward the waypoint. It is only strictly comparable with Actual when Up = Waypoint.

### 3.7 Vector plot

- Each boat's velocity vector is drawn in the chosen frame, the origin zero velocity. (A Relative view with us at the origin went with the Mode menu, decided 2026-12-06.)
- Each report over the period window is a hull, fading with its **age** (by timestamp, not by index), so irregular AIS cadence renders correctly. The comet tails joining them went (decided 2026-12-07: they added nothing).
- TCF box: each boat's velocity x TCF_us / TCF_boat, as the Chart's TCF box scales its SOG/COG lines, so distance from the origin compares on corrected time; ours is unchanged (decided 2026-12-07).
- Wind box (on by default; our smoothed TWD known): a wind ladder, rungs across the wind at the ring step, the one through the origin solid, labelled in kn made good toward the wind (+ = upwind; with Up = Downwind, + = downwind). Boats on one rung are making equal VMG to windward (decided 2026-12-07).
- When a boat is selected, its true velocity vectors (origin to each hull icon) are drawn as dashed shafts.
- Auto-fit: the origin plus all shown boats, with a 10% margin.

## 4. Architecture

```
            +-------------------+     +--------------------+
 AIS ctx -->| AisSourceAdapter  |     | TrackerFeedAdapter |--> (CYCA, Yellow Brick ...)
            +---------+---------+     +---------+----------+
                      |   normalised Report {id, t, pos, cog, sog, src}
                      v                         v
                 +--------------------------------------+
                 | TrackStore (per boat ring buffers)   |<-- OwnState history (1 Hz)
                 +------------------+-------------------+
                                    v
                 +--------------------------------------+
                 | Derivation: frame, VMG, lead, TCF,   |<-- waypoint(), wind(), config
                 | staleness, in-range                  |
                 +------------------+-------------------+
                                    v
             REST snapshot + history  /  WebSocket stream  -->  Webapp
```

- **Source adapters** normalise to `Report {boatId, t, lat, lon, cogRad, sogMs, src}`. Boat identity is MMSI for AIS, with a name-to-MMSI mapping table for tracker feeds.
- **OwnState** keeps a bounded 1 Hz history (or sample-on-arrival) so we can look up our exact state at any report time.
- **TrackStore** is a ring buffer per boat with explicit caps on time span and count. It needs a lookup for "latest report at or before t".
- **Derivation** functions are pure and unit-tested. They take reports plus own state plus config and return values.
- **Persistence** covers the nemesis list, TCFs and settings, written atomically to the plugin data dir. Track history is optional (it is useful for post-race replay, but bound its size).
- **API:** REST snapshot and history endpoints for the webapp, plus a WebSocket stream of updates. `TODO(verify)` the current plugin router and webapp registration conventions in signalk-server 2.x before designing endpoints. Keep REST, PUT and model paths clearly separated.
- **Publishing to the data model:** optional and narrow, for example a "nearest nemesis lead" for instrument displays. Use our own namespace only; never write into other vessels' contexts.

## 5. Webapp (port of the prototype)

Plain JS with no framework, built for phones and tablets first.

- **Top bar (decided 2026-12-06):** the title, with a ? link to the wiki, and the Time button on one line, with ‹ and › either side of it stepping 10 minutes as in its popup (moved from the Chart tab 2026-12-06); Show and Up as unlabelled dropdowns below (Up kept per tab for Boats, Vectors and Chart, disabled on Race and Setup, decided 2026-12-06) (the Absolute/Relative Mode menu removed 2026-12-06; delta VMG moved to the Boats VMG heading) (one line on a wide screen). The Time popup opens at the top of the page with race time (slider, ‹ Live ›) and Period. Tabs: Chart (named Geo until 2026-12-06), Boats, Vectors, Race (named TCF until 2026-12-07, decided 2026-12-07), and a gear for Setup (Course, CYCA, Radar (decided 2026-12-19: the Bureau of Meteorology's radars to fetch images of, up to 8, none by default, and the range), Data: Stale after, Limit strip chart ranges, Clear history, Clear all TCFs, Export review page (through a dialog warning not to distribute it without permission and ticking the sources of tracked boats to include, decided 2026-12-14); About: version and links). The selected boat is kept across tabs.
- **Tabs, in this order:** Boats, TCF, Vectors, Chart (TCF moved second, decided 2026-10-15). The app opens on Boats.
- **Boats tab:**
  - Sort by tapping a heading: Boat cycles name, SOG, COG and range, then reversed; VMG; Lead. Tapping a strip chart widens its column, then doubles the row height, then goes back.
  - Each row has a boat icon (tap to toggle nemesis, highlighted when a nemesis), the name over SOG/COG, and two strip charts: VMG toward Up, and lead toward Up.
  - Strip charts put the newest point on the left, taper with age, and draw a dot plus the value above the latest point.
  - Each chart is centred on its own data, but every chart in a column shares one window height, shown in the column header.
  - Limit strip chart ranges (Setup, Data, on by default, decided 2026-12-06; named Limit chart ranges until 2026-12-16, to tell it from the Chart tab): lead (Boats) and Net (TCF) columns at most 5 nm high per 60 minutes of period, VMG and SOG at most 10 kn; a chart whose data spans more is centred on its latest value and clipped. A bad report then cannot flatten every chart in the column. With rows twice as tall (a chart tapped twice, Boats or TCF) the limits double. On TCF a tapped Net chart steps: TCF, DTF and Expected/Actual hidden for wider charts, then rows twice as tall, then back (decided 2026-12-06).
- **Vectors tab:** see 3.7. Boat-hull icons point along velocity; ours is the special dark hull. With another boat selected only it and we are drawn, ours at its report times (decided 2026-12-06).
- **Race tab** (the TCF tab until 2026-12-07): a TCF entry box per boat (its next mark under the name), then Sailed over DTF (along the course to its last mark), Should over Actual, and Net (Net coloured); sorted by Net, or by any heading.
- **Chart tab** (was Geo):
  - Web Mercator, rotated to Up, with the waypoint marker. Basemaps are White, OSM, and Sea (Esri Ocean base plus the OpenSeaMap seamark overlay), picked from a selector (decided 2026-12-06, in place of three buttons, to save width), and Dark (decided 2026-12-20: CSS darkslategray, #2f4f4f, so satellite cloud stands out; our own boat, the scale bar and the ladder labels drawn lighter on it).
  - The tick boxes are in a popup under a **View** button (decided 2026-12-06; in the order Course, Wind, Names, COG indicator, Relative performance, TCF since 2026-12-16; Radar and Satellite after Names since 2026-12-19): Course, Wind, COG indicator (each boat's SOG/COG line ahead; off by default since 2026-12-16, TCF on), TCF (correcting those lines and the halos; greyed out without either), Names (each other boat's name beside its hull, haloed, upright whatever the rotation; off by default, as 70 names clutter) and Relative performance (decided 2026-12-16: a halo round each other boat, green gaining on us, red losing, sized by the difference to 1 kn, no dead band; VMG toward Up, SOG with North up; TCF corrected when TCF is ticked, then dashed when the boat's TCF is unset, counted as 1.000; on by default). Since 2026-12-21 a heading, Relative performance:, with two boxes indented under it, Instant and Average, both on by default. Average is a disc with no border: the instant value averaged over the period (the tails' length), weighted by the time since each report, gaps longer than the stale time left out, none until half the period has values (DERIVE.relPerfAvg). Level, within 0.1 kn either way, is grey, disc and ring (decided 2026-12-21; it was green). The halos grow at the same rate up to 2 kn rather than 1 kn (decided 2026-12-21), the largest 1.06 hull lengths across the radius. A selected boat's popup gives the numbers (decided 2026-12-21): Δ VMC, VMG or SOG as Up measures, now and avg, (TCF) when corrected, under the ΔSOG line it always had; with North up as sailed only the average, as now would repeat ΔSOG. Only the size shows the value: the disc's fill and the ring's width are the same for every value (decided 2026-12-21). Instant is a ring with no fill on the same scale (the 2026-12-16 halo's, unchanged): outside the disc when doing better now, inside when worse, none when the same (same colour, radii within 1 px). The ring carries the dashes for a boat with no TCF. TCF applies to the COG indicator lines and the halos, and is usable while either is ticked. A tap outside closes it.
  - Overlays, each behind a tick box that is on by default and remembered per screen (decided 2026-10-21): **Course**, the Course tab's marks joined by a dashed line, whatever Up is (with Up = Course our next mark is the strong one; unticked, Up = Course still shows that mark); **Wind**, the wind ladder (3.1). A box is greyed out when there is no course or no TWD.
  - **Radar** (decided 2026-12-19; on by default, greyed out with no radar picked; the range picked in a selector beside the basemap, each screen its own, decided 2026-12-20 in place of a setting on Setup, Weather, offered as the satellite selector is): each radar picked on Setup, Weather (the sub-tab named Radar until 2026-12-19), as a mark (named with Names, as the boats), its coverage outline (the Bureau's IDR00006 polygons: one a radar, at most about 190 to 210 km, the same at every range; the Bureau publishes none per range), a dotted ring at the range picked (decided 2026-12-20, as the Bureau's range rings; labelled with Names), and its image for the time shown: fetched only near now (current radar only), but kept as long as the track history and shown when the time is moved back (decided 2026-12-20: the frame at or before the time shown, up to 10 minutes older; near now up to 15 older or 5 newer). The snapshot poll carries the time shown (`at=`), and the snapshot lists only frames near it. Images come from the Bureau of Meteorology's anonymous FTP service, fetched by the plugin only while some webapp shows them (decided 2026-12-19: no browser looking, no downloads; the snapshot poll says so, held 2 minutes), never exported (the Bureau's terms: personal use, not passed on).
  - **Satellite** (decided 2026-12-19; off by default): the Bureau's satellite cloud picture, the product picked in a selector beside the basemap, shown while Satellite is ticked, each screen its own choice (decided 2026-12-20, in place of a setting on Setup, Weather; near now every product is offered, looking back only those held from then over the view, the others disabled, and no selector when there is no choice): IDE00431 infrared (the default), IDE00433 enhanced infrared, IDE00432 visible, IDE00436 true colour (labelled Infrared, Enhanced, Visible and Colour, short so the Chart's controls fit one line on a phone; named by looking at them: the Bureau's ID code table is gone). These are latitude/longitude GeoTIFFs of 85 E to 195 E, 20 N to 55 S at 0.018 degrees, every 10 minutes, about 13 minutes late, in 256 px JPEG tiles with four coarser pages. The plugin reads the file's first 16 KB and then only the tiles a webapp's view needs, by FTP REST, on the finest page that covers the view in at most 12 tiles; only while a webapp shows it (the snapshot poll carries the view, held 2 minutes); frames kept as long as the track history, every product's (decided 2026-12-20), the snapshot giving the frame for the time shown. The webapp resamples each tile's rows onto Mercator, draws one page at a time (overlapping translucent pages would show darker), and for infrared and visible makes brightness the opacity, clear below 90 of 255 (infrared is temperature: the cold Southern Ocean reads as bright as low cloud, so low cloud is left out). Near now a frame up to 40 minutes old; further back the held frame at or before the time shown, up to 20 minutes older. Never exported.
  - Weather is built in for now (release 1.1.0), as a companion to the CYCA races. Later releases take the weather from another plugin, as they will the race tracker (Plan-v2.md, decision 8 and 7.5).
  - SOG/COG lines (decided 2026-12-06): from each current hull along its COG, for SOG x the period. A **TCF** tick box (off by default, remembered) scales each by our TCF / its TCF, the speed comparable with ours on corrected time (corrected time = elapsed x TCF, so SOG / TCF compares; times our TCF for our scale).
  - Pan with one finger or the mouse; zoom with pinch or the wheel.
  - Tapping a boat selects it; tapping water clears the selection.
- **Selection:** tapping a boat shows a compact popup with a close button that keeps the highlight. Any other tap clears the highlight.

### Lessons from the prototype (do not relearn these)

- Never let re-rendered SVG children be the target of an in-progress gesture. Set `pointer-events: none` on rendered content, keep a persistent root as the gesture target, and hit-test boats in code.
- Pinch must be computed from the state at the moment the second finger landed, not applied step by step (that drifts into a pan). Keep the point under the fingers fixed.
- Pointer capture mishandles a second finger on some browsers. Native touch events were reliable for pinch.
- Preserve list scroll position across re-renders, and don't re-render under a focused input.
- Clamp popups to the viewport. Lock horizontal page overflow on mobile.

## 6. Testing strategy

- **Unit:** frames, VMG, lead, VMC from own previous report, staleness bridging, TCF formula (worked value in 3.6), and circular COG interpolation (350 to 010 passes through 000).
- **Replay harness:** feed `gc2026-tracks.json` through an **AIS simulator** into the real pipeline:
  1. Interpolate each boat to 1-minute samples (linear for position, SOG and DTG; the short way round for COG).
  2. Keep each sample with probability 1/3, giving AIS-like gaps (measured on GC2026: median 2 min, 90th percentile 7 min).
  3. Drop by range from the receiver: always kept within 8 nm, drop chance rising linearly to 1 at 20 nm.
  4. Keep the receiver's own state at every report time.

  Use a seeded RNG so tests are deterministic.
- **Browser:** Playwright with headless Chromium for layout, touch, pinch, scroll and persistence checks (the prototype's test approach).
- **Performance budget:** around 15 ms per render with 48 boats and a 4-hour window was achieved in the prototype; don't regress it.

## 7. Phasing

1. **Skeleton:** plugin scaffold, config schema, AIS adapter, OwnState, TrackStore, staleness. A REST snapshot endpoint, and unit tests on replay data.
2. **Derivations:** frames, VMG, lead, TCF, in-range, all as pure tested functions.
3. **Webapp port:** Boats and Vectors first, then TCF and Geo, reading live data from the plugin API.
4. **Persistence and robustness:** nemesis list, TCFs and settings saved atomically; restart and brownout tests.
5. **Extras:** wind frame and VMG-to-wind (true wind from instruments, or the CYCA weather grid for replay); a tracker-feed adapter; post-race replay from stored history; instrument-display outputs.

## 8. Open decisions (Greg's call)

- Package name: `signalk-nemesis` (decided 2026-10-15; also the plugin id and URL path).
- TCF Should: decided 2026-10-15 as time owed at the trailing boat's smoothed VMG (3.6). The earlier course-distance form (route, named start waypoint, configured distance) was dropped.
- Next waypoint precedence between the Course API and raw NMEA: decided 2026-10-15, configurable (`waypointOrder`), default Course API first.
- Own state: decided 2026-10-15, both. Continuously for the recent window, and stored with each report.
- Track history persistence: decided 2026-10-15, append-only journal in the plugin data dir, 5 days by default.
- Strip chart sign: decided 2026-10-15, positive always means the other boat is doing better than us (ahead, or faster toward Up), so negative is good for us. This applies in every frame and to both columns. The prototype's Waypoint strip chart (`distMetric`) has the sign reversed and its North chart plots range; the port follows 3.3 instead.
- Which derived values, if any, to publish into the Signal K data model for instrument displays.
- How to map tracker-feed boat names to MMSIs: decided 2026-10-20, a CYCA tab with suggested matches by position, links kept across races by name.

## 9. Repo contents to bring across

- `prototype/nemesis-delta.html`: the UI and behaviour reference.
- `prototype/nemesis-delta-gc2026.html`: the same, with the race built in.
- `tools/pull-gc2026.mjs`: the CYCA feed puller.
- `test/data/gc2026-tracks.json`: the recorded race.
