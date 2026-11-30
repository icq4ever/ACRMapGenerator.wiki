# Screenshots

> The [app](App) **in development** (December 2026), not in a release yet. The stages are La Fauge test stages in
> France: IGN LiDAR HD terrain, OpenStreetMap roads.

## Step 1: Route

**Three stages in one route file.** The route file is the location: its name and description go to the game's
menu, each folder is a stage. Lines snap to the OpenStreetMap roads as you draw.

![Step 1: three stages of one location on the map](images/app-step1-stages.jpg)

**One stage open.** Start, splits, finish and stop, and where the surface changes (TS = TarmacSmooth, GH = GravelHard),
all as placemarks on the line. The stage file it writes (`stages/<id>.toml`) and the OSM roads it follows are listed
on the left.

![Step 1: SS1 with its timing points and surface changes](images/app-step1-stage-marks.jpg)

**Side roads.** Every junction along the stage gets the first metres of its side road, up to where it is taped
off; each one with its surface and length. They come from OpenStreetMap (+OSM / Refill) or are drawn
by hand (+Draw).

![Step 1: SS1's 27 side roads, each with its surface and length](images/app-step1-side-roads.jpg)

## Step 2: Build

**Terrain.** IGN LiDAR HD ground model at 0.5 m (trees and buildings removed), 60 m either side of the road. The
yellow line is the road the build uses; the elevation profile runs along the bottom with the start, splits and finish.

![Step 2: the shaded LiDAR terrain under the stage](images/app-step2-terrain.jpg)

**Canopy.** LiDAR vegetation height, 25 m either side: shrubs, trees, tall trees. The green dashes mark where the
road runs under trees (0.43 km on this stage), where the terrain cannot see the road bed.

![Step 2: LiDAR vegetation height along the stage](images/app-step2-canopy.jpg)

**Stage IR.** What the game gets: the road with its surfaces, edges and gates, and the co-driver's calls computed
from the centre line (`4R 4L 810`, `HPL`, ...). See [What is a Stage IR?](What-is-a-Stage-IR) and
[Pacenotes](Pacenotes).

![Step 2: the Stage IR with its pacenote calls](images/app-step2-stage-ir.jpg)

**3D.** The terrain corridor with the aerial imagery baked on, the centre line over it (steep stretches over 20 % in
pink). Orbit around it, or Drive along the road. The build steps and their times are on the left.

![Step 2: 3D view of the stage corridor with aerial imagery](images/app-step2-3d.jpg)
