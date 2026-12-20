# Screenshots

**English** | [한국어](Screenshots-ko)

> The [app](App) at release 0.7.0 (December 2026): six steps, Route, Terrain, Pacenotes, Menu, Build, Install. The stages are La Fauge test stages in France: <abbr title="National mapping agency: Institut national de l'information géographique et forestière (France), Instituto Geográfico Nacional (Spain)">IGN</abbr> <abbr title="Light detection and ranging: a laser scanner, usually flown, that measures the ground and what stands on it as points">LiDAR</abbr> HD terrain, OpenStreetMap roads.

## Route

**Four stages in one project.** The project bar names the project and its file, with one Save for everything. The location's name goes to the game's menu; each stage is a line on the map that snaps to the OpenStreetMap roads as you draw.

![Route: the four stages of one project on the map](images/app-route-stages.jpg)

**One stage open.** Start, splits, finish and stop, and where the surface changes (TS = TarmacSmooth, GH = GravelHard), each with the look it gets in the game; the side roads at each junction, from OpenStreetMap or drawn by hand. The place name goes to the game's menu (Suggest offers names from the places along the line).

![Route: SS2 with its timing points and surface changes](images/app-route-stage.jpg)

**On the OpenStreetMap map.** The same stage with the 28 side roads shown, each up to where it is taped off.

![Route: SS2 and its side roads on OpenStreetMap](images/app-route-stage-osm.jpg)

## Terrain

**Shaded terrain.** The LiDAR ground model shaded, where the cuts, banks and drops are, with the road edges, the roadside runs (ditches, walls, parapets) and the trees and buildings from the point cloud. On the left, each surface stretch: how it drives (physics) and how it looks.

![Terrain: the shaded LiDAR terrain under SS2](images/app-terrain-shaded.jpg)

**Canopy.** LiDAR vegetation height along the stage.

![Terrain: the canopy along SS2](images/app-terrain-canopy.jpg)

**Stage IR.** The last build: the road with its edges and gates, and the pacenote calls along it. See [What is a Stage IR?](What-is-a-Stage-IR).

![Terrain: SS2's Stage IR with its calls](images/app-terrain-stage-ir.jpg)

**3D.** The terrain corridor with the aerial imagery on it and the road edges over it; Orbit around it, or Drive along the road.

![Terrain: SS2 in 3D](images/app-terrain-3d.jpg)

## Pacenotes

**The calls on the map.** Computed from the LiDAR centre line, each in its grade's colour (6 = fastest, 1 = slowest, square, hairpin...), with the list on the left and the calls along the height timeline at the bottom, the surfaces on it (S). See [Pacenotes](Pacenotes) for the notation.

![Pacenotes: SS2's calls on the map, coloured by grade](images/app-pacenotes.jpg)

**Changing a call.** Click one to change its corner, length, opens / tightens, cut, the link to the next call, and words (warnings, turns, road, landmarks). Changes are kept apart from the computed calls, so a rebuild keeps them; click the road to add a call.

![Pacenotes: changing one call](images/app-pacenotes-edit.jpg)

**3D and Drive.** The calls play along the road, from above or driving, coming up as cards and read out by a co-driver voice; minimap, speed and the place on the profile follow along. Versions keep a set of calls under a name.

![Pacenotes: SS2's calls in 3D](images/app-pacenotes-3d.jpg)

![Pacenotes: driving SS2 with the calls ahead](images/app-pacenotes-drive.jpg)

## Install

**Install.** Each stage's row: its length, surface, road look, its name in the game, installed or not, Install or Remove. What the builder needs folds below once it is all there.

![Install: the four stages and their state](images/app-install.jpg)
