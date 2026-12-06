How to use the Nemesis Delta webapp, tab by tab. The **?** beside the title links here.

Across the top: the **time** button (the local time shown, live or looking back, and the period the charts cover; the popup also shows the race time since the start; it opens a popup at the top of the page, × closes it), then **Show** (which boats appear on every tab), **Up** (what the charts measure toward: ↑ Waypoint, Course, COG, North, Upwind or Downwind). Boats, TCF, Vectors and Chart are for racing; the ⚙ tab, Setup, holds Course, CYCA, Data and About, set up before the race.

A boat tapped on any tab stays selected (highlighted) on every tab until you tap elsewhere.

## Boats

Tap a boat's icon to mark or unmark it as a nemesis. Tap a name for details. Tap a heading to sort: Boat steps through name, SOG, COG and range (shown under the name, with the next mark when Up = Course), then each reversed; VMG and Lead sort by that column, tap again to reverse. A triangle marks the sort. Tap a strip chart to show its column full width, again for rows twice as tall, again to go back. 'Show' picks which boats appear on every view: Nemeses, Sailing, All, AIS in range (an AIS report within the 'Stale after' time; a tracker fix does not count) or None (just us). Each row has two strip charts over the period, newest on the right: VMG toward Up, and lead toward Up (how far ahead of us they are; + = they are ahead). Tapping the VMG heading steps through VMG best first, VMG reversed, delta VMG (theirs minus ours, so + = they are faster) best first, and reversed. Delta VMG stays while sorting by another column; only sorting by VMG again goes back to VMG. With Up = North the first chart is SOG (or delta SOG) in place of VMG, and lead is measured along our COG at the time shown, named beside the Lead heading, the same direction for every point of every chart. Every chart in a column shares one height, shown under the column title, but each is centred on its own data.

## TCF

Time-on-time handicap against us. Enter each boat's TCF (default 1.000; saved on the boat's server). With a CYCA race picked, the IRC TCFs come from its results automatically (see CYCA). Under each name is its next mark of the course. DTF is the distance to finish along the course from Setup, Course. Should is shown above Actual. Tap a heading to sort by it, again to reverse; the default is Net. Should = how far a boat must be ahead of us to be level on corrected time if the race ended at its report: the time owed over the elapsed time since the start (elapsed x the TCF ratio - 1), as a distance at the VMG to the waypoint of the boat that would be trailing. If it owes us time, at our VMG (Should +: it must be ahead); if we owe it time, at its VMG (Should -: it may be behind). VMGs are smoothed over the period set in the plugin config. Actual = how far it really is ahead toward Up. Net = Actual - Should, charted over the period (newest on the right) so an older report still shows the trend; + (orange) means it is beating us on handicap. Should is toward the waypoint, so it compares strictly with Actual only when Up = Waypoint.

## Vectors

Velocity vectors with the chosen Up at the top. Each hull points the way that boat is moving; distance from the centre is speed. The centre is zero speed. Comet tails join successive reports over the period, thick = now; untick Tails to see only the hulls. Boats are drawn see-through so overlapping ones show. Tap a boat to draw its true velocity vectors from the centre.

## Chart

Boats on the water, rotated so Up is at the top; the ringed WPT is the waypoint. Each boat's tail covers the period, and a line ahead of it shows its SOG and COG: as far as it would sail in the period at its latest speed and course (in its colour, bolder when selected). Tick TCF to correct those lines for handicap: each boat's SOG x our TCF / its TCF, so lengths compare on corrected time (a boat that owes us time gets a shorter line; ours is unchanged). A thin line shows our whole track back to the race start, and the selected boat's too (needs a start time). Drag to pan, pinch or wheel to zoom; it follows us until then. Fit reframes, and follows us again. The Course box shows the course from the Course tab, whatever Up is, as dashed legs; each leg is drawn a little to the right of its direction, so the return leg of an out-and-back course lies beside the outbound rather than on it. When our true wind is known, the Wind box shows the wind ladder: rungs across the wind, one through us, labelled in nm toward the wind (+ = upwind; with Up = Downwind, + = downwind), about 12 across the view. With Up = Upwind or Downwind the rungs are level. OSM and Sea basemaps need internet; White works offline.

## Setup: Course

The race start (signalk-racer's, else the CYCA race's, unless set here: a date and time and Set, or Now; Clear goes back) and the course for Up = Course: its marks in order, the last being the finish. Add waypoints (made in Freeboard-SK or another chart app) and move them up and down, or import a route, which replaces the course. A mark passed twice, on the way out and again on the way back, is listed twice. Each boat's next mark is the closest one ahead of it whose leg (from the previous mark) points within 100 degrees of the way it is sailing, so the two passes are not confused. Waypoint marks follow the waypoint if it is moved; route points that are not waypoints stay where they were. The course is kept on the boat's server for every screen.

## Setup: CYCA

The CYCA race tracker, for boats beyond AIS range (it needs internet). Pick the race at the top: races we are entered in say so. Positions come every 10 minutes. Below, link each CYCA boat to its AIS boat so the two show as one; the plugin suggests AIS boats that were in the same place at the same times over the latest hour both were heard, so it works for a race looked at afterwards too (a highlighted button is a clear match). Links are kept for the next race; Unlink if one is wrong. 'No AIS' quiets a boat for this race. The ⚙ tab and CYCA have a dot while a CYCA boat has a likely AIS match not yet linked.

The feed's live positions include only boats still racing, so a race followed from part way through, or looked at after it ended, has gaps or no tracker data at all. Our own entry is not listed, but its fixes fill gaps in our own track where the instruments have none within 10 minutes (before a log starts, after it ends, an outage), so a race reviewed from a partial log still has our position, VMG and next mark; between fixes our position is dead-reckoned for comparing with other boats. Each boat's TCF can be edited here too, as on the TCF tab (kept on its AIS boat when linked). 'Load the whole race' reads every boat's track from the start (one fetch per boat, about 2 MB for a 70 boat fleet); press it again any time, only new fixes are added. Nothing is read this way unless you press it, apart from 'Export review page', which reads the whole race itself.

When a race is picked, its IRC TCFs are set from the results on every boat still at 1.000 (on its AIS boat when linked, or of the same name; else on its CYCA boat only); TCFs set by hand are kept. Before the results list TCFs it tries again every 10 minutes, and says so. 'Reset TCFs from CYCA' sets every TCF from the results, those set by hand too, after a confirm. The CYCA start is the race's: the feed has no divisional starts, so set ours by hand on Course if it differs.

## Setup: Data

'Stale after': a boat is greyed and its lines are broken only when its latest report is older than this; shorter gaps (missed AIS reports) are bridged. 'Clear history' forgets every boat's track and ours, here and on the server (names, nemeses, TCFs and links are kept). 'Clear all TCFs' sets every TCF back to 1.000, ours too. Both ask first.

'Export review page' saves one HTML file to send to someone, such as the crew or a protest committee. It holds the race from an hour before the start to the time shown on the button (now, or the race time chosen with Time), with your Show, Up, sort and chart settings. With a CYCA race picked, every CYCA boat's whole track is read from the tracker first, which can take a minute. Boats are kept at one report per 30 seconds, our track at one per 5 seconds.

The page opens in any browser with no server and no network (map tiles aside). It opens on the Chart, framing the whole course and our whole track (Fit goes back to framing the boats). It says 'review' and the export time in place of 'live', and in place of the Setup tab has an About tab (ⓘ) alone. Time works as usual, with 'End' in place of 'Live'. Show, Up, the sorts and nemesis marks can be changed, but only until the page is closed. TCFs can be seen but not changed. Up = Waypoint uses the waypoint at the time of the export.

## Setup: About

The plugin's version, and links to this wiki, the source on GitHub, the npm package and Signal K (they need internet access).
