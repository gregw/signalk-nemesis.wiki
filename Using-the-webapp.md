How to use the Nemesis Delta webapp, tab by tab. The **?** beside the title links here.

Across the top: **Mode** (Absolute, or Relative to us), **Up** (what the charts measure toward: Waypoint, Course, COG, North, Upwind or Downwind), the **time** button (live or looking back, and the period the charts cover) and **Show** (which boats appear on every tab).

## Boats

Tap a boat's icon to mark or unmark it as a nemesis. Tap a name for details; the boat stays selected (highlighted) on every tab until you tap elsewhere. 'Show' picks which boats appear on every view: Nemeses, Sailing, All, AIS in range (an AIS report within the 'Stale after' time; a tracker fix does not count) or None (just us). Each row has two strip charts over the period, newest on the right: VMG toward Up, and lead toward Up (how far ahead of us they are; + = they are ahead). In Relative mode VMG is theirs minus ours, so + = they are faster. Every chart in a column shares one height, shown under the column title, but each is centred on its own data.

## TCF

Time-on-time handicap against us. Enter each boat's TCF (default 1.000; saved on the boat's server), or, with a CYCA race picked, 'IRC TCFs from CYCA' sets them all from its results (on its AIS boat when linked, or of the same name; else on its CYCA boat only). DTF is the distance to finish along the course from the Course tab. Should = how far a boat must be ahead of us to be level on corrected time if the race ended at its report: the time owed over the elapsed time since the start (elapsed x the TCF ratio - 1), as a distance at the VMG to the waypoint of the boat that would be trailing. If it owes us time, at our VMG (Should +: it must be ahead); if we owe it time, at its VMG (Should -: it may be behind). VMGs are smoothed over the period set in the plugin config. Actual = how far it really is ahead toward Up. Net = Actual - Should, charted over the period (newest on the right) so an older report still shows the trend; + (orange) means it is beating us on handicap. Should is toward the waypoint, so it compares strictly with Actual only when Up = Waypoint.

## Vectors

Velocity vectors with the chosen Up at the top. Each hull points the way that boat is moving; distance from the centre is speed. The centre is zero speed (Absolute) or our boat (Relative: their velocity minus ours). Comet tails join successive reports over the period, thick = now. Tap a boat to draw its true velocity vectors from the centre.

## Geo

Boats on the water, rotated so Up is at the top; the ringed WPT is the waypoint. Each boat's tail covers the period; a thin line shows our whole track back to the race start, and the selected boat's too (needs a start time). Drag to pan, pinch or wheel to zoom (in Relative mode this switches to Absolute). Relative centres on us and fits all shown boats. Fit reframes. The Course box shows the course from the Course tab, whatever Up is. When our true wind is known, the Wind box shows the wind ladder: rungs across the wind, one through us, labelled in nm toward the wind (+ = upwind; with Up = Downwind, + = downwind), about 12 across the view. With Up = Upwind or Downwind the rungs are level. OSM and Sea basemaps need internet; White works offline.

## Course

The course for Up = Course: its marks in order, the last being the finish. Add waypoints (made in Freeboard-SK or another chart app) and move them up and down, or import a route, which replaces the course. A mark passed twice, on the way out and again on the way back, is listed twice. Each boat's next mark is the closest one ahead of it whose leg (from the previous mark) points within 100 degrees of the way it is sailing, so the two passes are not confused. Waypoint marks follow the waypoint if it is moved; route points that are not waypoints stay where they were. The course is kept on the boat's server for every screen.

## CYCA

The CYCA race tracker, for boats beyond AIS range (it needs internet). Pick the race at the top: races we are entered in say so. Positions come every 10 minutes. Below, link each CYCA boat to its AIS boat so the two show as one; the plugin suggests AIS boats that were in the same place at the same times over the last hour (a highlighted button is a clear match). Links are kept for the next race; Unlink if one is wrong. 'No AIS' quiets a boat for this race. The tab is highlighted while a CYCA boat has a likely AIS match not yet linked.
