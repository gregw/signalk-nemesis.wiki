How to work on the plugin: run it on a scratch Signal K server, feed it the recorded race, and run the tests.

The plugin has no runtime dependencies, so a checkout can be loaded by a server as it is:
the server finds plugins and webapps in `<config dir>/node_modules/` by their
`signalk-node-server-plugin` and `signalk-webapp` keywords (signalk-server
`src/modules.ts`, `modulesWithKeyword`). A plain symlink is enough; no `npm` is needed in
the server's config directory.

The recipe below was checked with signalk-server 2.30.0 on Node 22.22.2 (the HALPI2
versions), from an empty config directory.

## 1. A scratch server with its own config directory (recommended)

This keeps your real `~/.signalk` untouched. Pick any directory, here `~/sk-dev`:

```text
mkdir -p ~/sk-dev/server ~/sk-dev/config/node_modules ~/sk-dev/config/plugin-config-data
cd ~/sk-dev/server
npm init -y
npm install signalk-server@2.30.0
ln -s ~/src/signalk-nemesis ~/sk-dev/config/node_modules/signalk-nemesis
```

In this layout npm puts the server's bundled plugins in `~/sk-dev/server/node_modules/@signalk/`,
where the server does not look (it scans `<config dir>/node_modules/` and its own
`node_modules/`, signalk-server `src/modules.ts` `getModulePaths`). Link any you need, e.g. the
resources provider for waypoints such as the `nemesis` fallback:

```text
mkdir -p ~/sk-dev/config/node_modules/@signalk
ln -s ~/sk-dev/server/node_modules/@signalk/resources-provider ~/sk-dev/config/node_modules/@signalk/
```

Enable the plugin before the first start (or do it later in the admin UI, see step 2):

```text
echo '{"enabled":true,"configuration":{}}' \
  > ~/sk-dev/config/plugin-config-data/signalk-nemesis.json
```

Start the server on a port of your choice, with that config directory:

```text
cd ~/sk-dev/server
PORT=3399 npx signalk-server -c ~/sk-dev/config
```

To run on exactly the boat's Node version: `PORT=3399 npx -y -p node@22.22.2 node
node_modules/.bin/signalk-server -c ~/sk-dev/config`.

A fresh config has security off (the data feed in step 3 also works with it on). An
`EADDRINUSE :::10110` message only means another server already owns the NMEA 0183 TCP port;
it is harmless here.

## 2. Check it loaded

- Admin UI: <http://localhost:3399/admin/>, **Server > Plugin Config > Nemesis Delta**.
  Enable it there if you skipped the config file, and set the options (see [Configuration](Configuration)).
- Webapp: <http://localhost:3399/signalk-nemesis/> (also listed under **Webapps**).
- API: <http://localhost:3399/signalk/v1/api/nemesis/snapshot> returns JSON.

## 3. Feed it the recorded race

With no boats around, feed the seeded AIS simulation of the Gold Coast 2026 race (our boat
is Kanreki, MMSI 503029690; the other boats get made-up MMSIs) into the server over its
WebSocket:

```text
cd ~/src/signalk-nemesis
node test/sim/live-feed.js --url ws://127.0.0.1:3399 --hours 6 --live
```

`--hours 6` puts "now" 6 hours into the race; that history is sent at once, then `--live`
keeps sending in real time (Ctrl-C stops it). It sends the boat names, our own position, a made-up true wind direction (the recording has none)
and the finish as an NMEA RMB next waypoint, but no start time. It prints the replayed start
(`race start to set on Setup, Course ...`, local time and UTC): enter that on Setup, Course,
or run signalk-racer alongside.

With security on, add `--user <name>` (a user with read/write or admin permission). It
prompts for the password, logs in and sends with that token; the password can also be piped
in (`echo pw | node test/sim/live-feed.js ... --user admin`). Without it a secured server
silently drops the data. Only feed a test server: the feed sends our own position and a next
waypoint, which on a boat would mix with the real instruments.

### A raw NMEA 0183 log, as the boat's TCP feed

`--log0183` plays a signalk-server raw log of NMEA 0183 (the `skserver-raw_*.log` files a
server writes with logging on; a file or the folder holding them) the way the boat's
instruments served it. The tool listens on a TCP port and the server connects to it as an
ordinary data connection, so the server parses the sentences just as it did on the boat.
Add the connection once (admin UI **Server > Data Connections > Add**: input type NMEA 0183,
source TCP client, host 127.0.0.1, port 10111), then:

```text
node test/sim/live-feed.js --log0183 <log file or folder> --at 2026-12-05T06:00+11:00 \
  --start 2026-12-04T17:00+11:00 --live
```

`--start` is the race's recorded start (here the 2026 Cabbage Tree race); the start to set on
Setup, Course is printed (moved with the log, or as recorded with `--real`). A log does not
say when the race started, so without `--start` it prints how to give it.

The 2026 Cabbage Tree race was the first BWPS race with divisional starts: Division 1 at
17:00 and Division 2 at 17:05. The CYCA race list gives the race one start, 17:00, and the
plugin has one start per race; that is close enough for its analysis, so divisions are not
told apart (yet).

To have the CYCA tab offer the race as well, add the plugin data dir the boat kept
(`--journal`) and a recorded race file to write (`--tracker-file`, named
`recorded-race-<key>.json` in the plugin's data dir). The CYCA fixes it journalled are
written there, shifted to the log's clock; the race and its start come from the journal's
`cyca-races.json`, so `--start` is not needed. Pick the race on the CYCA tab (refresh the
race list). Each run rewrites the file with new times; the plugin then drops the tracker fixes it holds from the earlier run (tracks, our own track and the journal) and polls the new run's afresh. AIS and our own instruments from an earlier run stay: press Clear history once the new run has started. For the 2026 Cabbage Tree race, the first 7 hours fast, then real time:

```text
node test/sim/live-feed.js --log0183 logs/sk-logs-kanreki-2026-12-05-09-31 \
  --journal logs/sk-logs-kanreki-2026-12-05-09-31/plugin-config-data/signalk-nemesis \
  --tracker-file /var/lib/signalk/plugin-config-data/signalk-nemesis/recorded-race-cabbage.json \
  --at 2026-12-05T00:00+11:00 --live
```

`--at` is the recorded time that becomes now (or `--hours N` after the log's first sentence;
by default its start). The history up to then is sent as fast as the server takes it once
it connects, then `--live` carries on in real time. Line times and the time and date fields
of RMC, GGA, GLL and ZDA are shifted to the present, and each sentence goes behind a tag
block with its shifted time (`\c:<epoch ms>*hh\`): the server stamps sentences without a
time (AIS, VTG, HDG, wind) on arrival, so without it the whole history would land at about
now. `--no-tags` sends the sentences as recorded. `--tcp-port` changes the port.

`--real` sends the log at its recorded times instead, all at once (up to `--at`, by default
its end), for looking back over a past race or exporting a review page. The tag blocks keep
the dates: the parser dates GGA and GLL from the tag time when there is one
(nmea0183-signalk `dist/lib/timestampFromTimeOfDay.js`). For a race more than a few days
old, raise the plugin's **Ignore a start time older than this** (default 96 h) and **Track
history kept** (120 h, counted from now) on the test server, and the **Full resolution
window** (6 h) to cover the race, or our older track is kept only every 2 minutes. Checked
with the 2026 Cabbage Tree log: 1.36 million sentences, our track and 150 AIS boats on
their recorded dates. To make a review page of the race, choose the finish time with Time
and use Setup, Data, Export review page. Nothing
goes over the WebSocket, so security does not matter. As with the race feed, only play it
into a test server: it becomes our own position.

### Tracker boats as the 2.0 importer would publish them

`test/sim/tracker-feed.js` is an experiment for 2.0 (`Plan-v2.md`), to see how other
plugins and apps show race tracker boats. It plays the raw log as `--log0183` does (AIS and
our own instruments over TCP) and, over the WebSocket, the CYCA tracker fixes the plugin
journalled on board, under the contexts of Plan-v2.md 6.3: a boat linked to an MMSI in the
race's `cyca-state.json` under that MMSI, a boat marked No AIS under
`vessels.urn:mrn:signalk:uuid:<uuid>` (fixed by its name), with `$source`
`signalk-race-tracker.cyca`. Unlinked boats and our own entry are left out, unless
`--unlinked uuid` puts unlinked boats under uuid contexts too; `--no-ais A,B` marks boats No
AIS. Each boat's latest fix up to now goes in once the log's history is sent (`--history`
sends them all), then fixes follow live, `--lag` seconds (default 60) after their 10 minute
slot. As in Plan-v2.md 6.3, a linked boat's fix is held back unless its fix time is more than
`--gap` seconds (default 180) after the boat's latest AIS position, and the name goes in only
when the boat has none, or one that differs by more than case and spacing. Both are decided
from the server's state, read over REST before each fix.

```text
node test/sim/tracker-feed.js --log0183 <log folder> \
  --journal <boat settings dir>/plugin-config-data/signalk-nemesis \
  --at 2026-12-05T06:00+11:00 --start 2026-12-04T17:00+11:00 --unlinked uuid --live --user admin
```

Checked on signalk-server 2.38.0 with the 2026 Cabbage Tree race (CYCA race 196): 68 tracker
boats, 52 linked. Before the gap rule, a linked boat's position had two sources, `<connection>.AI` and
`signalk-race-tracker.cyca`, and without source priorities the top level value is whichever
arrived last, not the newest. With it, at 06:00 29 of the 52 latest fixes were held back
behind AIS, and AIS names such as `CALIBRE 12` were kept. The server marks a uuid tracker boat
`sensors.ais.status: unconfirmed` (from `sk-ais-status`).

## 4. Edit, reload, repeat

- Changes under `public/` (the webapp) need only a browser reload with cache bypass
  (Ctrl+Shift+R).
- Changes to `index.js` or `lib/` need a server restart (Ctrl-C and start it again). The
  plugin's state (nemesis list, TCFs, start time override, 5 days of track history) is kept
  in `~/sk-dev/config/plugin-config-data/signalk-nemesis/` and survives restarts; delete that
  directory to start clean.

## Using an existing local server instead

The same symlink works in an existing server's config directory, typically `~/.signalk`:

```text
ln -s ~/src/signalk-nemesis ~/.signalk/node_modules/signalk-nemesis
```

then restart the server and enable the plugin in the admin UI. Caveats:

- Don't run `npm install` or `npm link` there for this. The link is not in
  `~/.signalk/package.json`, so an npm run in that directory (including installing or
  updating any plugin from the Appstore) can remove it as extraneous: checked with a copied
  (unpacked) plugin, which npm 10 removed; a symlink is expected to go the same way. Look
  with `readlink -f ~/.signalk/node_modules/signalk-nemesis` and recreate it if gone.
- With security on, feed with `--user` (step 3), and the webapp asks you to log in (the
  "login needed" link goes to the server's login page).

## Without a Signal K server

A stand-in server runs the plugin on the simulated race and serves the webapp, for quick UI
work:

```text
node test/sim/dev-server.js 3300 6     # port, hours into the race
```

then open <http://127.0.0.1:3300/signalk-nemesis/>.

## Tests

```text
npm test                  # unit and end-to-end replay tests (node:test)
npm run test:browser      # webapp in headless Chromium (Playwright)
npm run test:node22       # both, on Node 22.22.2
```

The first browser run on a machine needs `npm install` in the checkout and
`npx playwright install chromium`. `npm run format` applies the code style.

## Generated images

```text
npm run icon                   # the icon, public/assets/signalk-nemesis*.{svg,png}
node tools/readme-shots.js 6   # the README screenshots, docs/screenshots/, 6 hours into the race
node tools/halo-examples.js    # the halo pictures in Using-the-webapp, wiki/images/halo-*.svg (a test checks they are current)
```

Both render in headless Chromium, so they need Playwright installed as for the browser tests.

## Adding a data source

For contributors adding a position source, such as YB Tracking read directly or a satellite
AIS subscription. Please talk to Greg before writing much code (see the end of this section).

### What every source does

A source adapter turns its feed into normalised reports and hands them to the plugin
(brief section 4, `wiki/overview.md`):

```text
{boatId, t, lat, lon, cogRad, sogMs, src}
```

- SI units: `t` in ms since the epoch (the fix time, not the time it was received), `lat` and
  `lon` in degrees, `cogRad` in radians true, `sogMs` in m/s. Unknown COG or SOG is `null`.
- `src` names the source. Anything other than `'ais'` is drawn as a tracker fix (hollow,
  `public/draw.js` `isTracker`) and does not count for Show = AIS in range.
- `boatId` is the MMSI string for AIS. A source without MMSIs uses its own prefix, as CYCA uses
  `cyca:<entryId>`.
- The adapter never throws into the plugin: a failed poll is recorded and retried. One request
  chain at a time, and no blocking work.
- The adapter drops fixes timed more than 2 minutes in the future (as `lib/cyca-adapter.js`
  does; the plugin does not check). Late fixes are fine: the track store inserts them in time
  order (`lib/track-store.js`).

Everything after the adapter (track store, VMG, lead, TCF, snapshot, drawing) is independent
of the source. `lib/ais-adapter.js` and `lib/cyca-adapter.js` are the two examples.

### What is CYCA specific today

The second source, the CYCA tracker, was written for CYCA alone. Around its adapter are:

- `lib/cyca-races.js` and `lib/cyca-state.js`: the race list and the selected race, kept on disk.
- `lib/cyca-match.js` and `lib/cyca-mapping.js`: suggesting the AIS boat for each tracker boat.
  Links are kept by name, across races.
- `lib/cyca-merge.js`: a linked tracker boat shows as its AIS boat, its fixes filling only the
  gaps of more than 10 minutes either side of an AIS report.
- `lib/cyca-backfill.js`: nemesis boats' tracks filled from the tracker over the display period.
- The wiring in `index.js`, the `/cyca` endpoints and PUT handlers ([Interfaces](Interfaces)), and
  the CYCA tab (`public/tab-cyca.js`). Several places test for the `cyca:` prefix.

### YB Tracking directly

YB is a tracker like CYCA's (the CYCA feed carries YB fixes), so it needs the same race
picker, linking, merge and backfill. Please don't add a second copy of the `cyca-*` files. The
better change is to turn that layer into a general tracker layer with CYCA and YB as two
providers. That refactor should be agreed first.

Useful already: `test/sim/yb-kml.js` reads a YB race KML (`https://yb.tl/<raceKey>.kml`), and
was checked against a boat's own log for the 2026 Tollgate Islands race: `<when>` is the fix
time. Unlike CYCA, YB gives real fix times, not 10 minute slots.

### Satellite AIS

Satellite AIS boats have MMSIs, so no linking is needed, but:

- **Same boat, two sources.** Terrestrial and satellite fixes share the MMSI. Give satellite
  reports their own `src` (e.g. `'sat-ais'`) so they draw as tracker fixes and do not count
  as in range. Decide what happens when both have the same transmission a few seconds apart:
  near duplicates make the change in distance between reports noisy.
- **Not through Signal K vessel contexts.** A separate plugin writing satellite positions into
  `vessels.urn:mrn:imo:mmsi:<MMSI>` would be read by `lib/ais-adapter.js` as terrestrial AIS,
  and would put other vessels' data into the server's data model. Fetch it in a Nemesis source
  adapter instead.
- **Cost.** A paid feed needs a deliberate poll rate, a limit to the boats or area asked for,
  and an API key in the plugin config (not in the repository or the logs).
- **Latency.** Satellite fixes can arrive many minutes after their time. Stamp them with the fix
  time; staleness then shows them correctly.

### Testing

Every change comes with tests (`npm test`, and `npm run test:browser` for the webapp). Use the
recorded races: `test/sim/cyca-sim.js` serves a fake CYCA feed from the Gold Coast 2026 tracks,
and `test/plugin-cyca-replay.test.js` runs the plugin on it end to end with the AIS simulator.
A new source should have a fake feed of the same kind and a replay test like it.

### Before you start

Open an issue or contact Greg with what you plan: the source, how boats are identified, how
its fixes merge with AIS, and the configuration it needs. The tracker-layer refactor in
particular is easier to agree up front than to review afterwards.
