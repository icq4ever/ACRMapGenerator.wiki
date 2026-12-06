# Screenshots

> The [app](App) in development (December 2026), before 0.4.0: Build was step 2 then, Pacenotes step 3 (now Route,
> Pacenotes, Menu, Build, Install). The stages are La Fauge test stages in
> France: <abbr title="National mapping agency: Institut national de l'information géographique et forestière (France), Instituto Geográfico Nacional (Spain)">IGN</abbr> <abbr title="Light detection and ranging: a laser scanner, usually flown, that measures the ground and what stands on it as points">LiDAR</abbr> HD terrain, OpenStreetMap roads.

## Route

**Three stages in one route file.** The route file is the location: its name and description go to the game's
menu, each folder is a stage. Lines snap to the OpenStreetMap roads as you draw.

![Step 1: three stages of one location on the map](images/app-step1-stages.jpg)

**One stage open.** Start, splits, finish and stop, and where the surface changes (TS = TarmacSmooth, GH = GravelHard),
all as placemarks on the line. The stage file it writes (`stages/<id>.toml`) and the <abbr title="OpenStreetMap: the open world map ACRMG takes roads from">OSM</abbr> roads it follows are listed
on the left.

![Step 1: SS1 with its timing points and surface changes](images/app-step1-stage-marks.jpg)

**Side roads.** Every junction along the stage gets the first metres of its side road, up to where it is taped
off; each one with its surface and length. They come from OpenStreetMap (+OSM / Refill) or are drawn
by hand (+Draw).

![Step 1: SS1's 27 side roads, each with its surface and length](images/app-step1-side-roads.jpg)

## Build

**Terrain.** <abbr title="National mapping agency: Institut national de l'information géographique et forestière (France), Instituto Geográfico Nacional (Spain)">IGN</abbr> LiDAR HD ground model at 0.5 m (trees and buildings removed), 60 m either side of the road. The
yellow line is the road the build uses; the elevation profile runs along the bottom with the start, splits and finish.

![Step 2: the shaded LiDAR terrain under the stage](images/app-step2-terrain.jpg)

**Canopy.** LiDAR vegetation height, 25 m either side: shrubs, trees, tall trees. The green dashes mark where the
road runs under trees (0.43 km on this stage), where the terrain cannot see the road bed.

![Step 2: LiDAR vegetation height along the stage](images/app-step2-canopy.jpg)

**<abbr title="ACRMG's output: the stage as data (road, terrain, objects), before it is made into a game mod">Stage IR</abbr>.** What the game gets: the road with its surfaces, edges and gates, and the co-driver's calls computed
from the centre line (`4R 4L 810`, `HPL`, ...). See [What is a Stage IR?](What-is-a-Stage-IR) and
[Pacenotes](Pacenotes).

![Step 2: the Stage IR with its pacenote calls](images/app-step2-stage-ir.jpg)

**3D.** The terrain corridor with the aerial imagery baked on, the centre line over it (steep stretches over 20 % in
pink). Orbit around it, or Drive along the road. The build steps and their times are on the left.

![Step 2: 3D view of the stage corridor with aerial imagery](images/app-step2-3d.jpg)

## Pacenotes

**The calls on the map.** Computed from the LiDAR centre line: SS2 has 57 corners in 42 calls, each card in its
grade's colour (6 = fastest, 1 = slowest, square, hairpin, flat, kink...). The call list is on the left, the calls
along the elevation profile at the bottom. See [Pacenotes](Pacenotes) for the notation.

![Step 3: SS2's calls on the map, coloured by grade](images/app-step3-calls-map.jpg)

**Changing a call.** Click one to change its corner (here call 23: turns 78°, radius 18.5 m, a square right), its
length, opens / tightens, cut, the link to the next call, and words (warnings, turns, road, landmarks). Changes are
kept apart from the computed calls, so a rebuild keeps them; click the road to add a call.

![Step 3: editing one call](images/app-step3-edit-call.jpg)

**Drive.** Runs the stage in 3D with the calls coming up as cards, like the game's visual notes, read out by a
co-driver voice; minimap, speed and the place on the profile follow along.

![Step 3: driving the stage in 3D with the calls ahead](images/app-step3-drive.jpg)
