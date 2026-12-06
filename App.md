# App (GUI)

> **Route, Pacenotes and Build work** (release 0.5.0). Menu and Install are planned. The plan:
> [docs/roadmap.md](https://github.com/icq4ever/ACRMapGenerator/blob/main/docs/roadmap.md).
> Screenshots: [Screenshots](Screenshots).

One desktop app takes a stage from a line on a map to the game, in five steps. The stage tree on the left stays the
same in every step. The top line switches steps (Ctrl+1–5), the line under it holds the step's tools, and the status
bar at the bottom says what the app is doing.

```
(1) Route ── (2) Pacenotes ── (3) Menu ── (4) Build ── (5) Install
```

| Step | What it does | State |
|---|---|---|
| **1. Route** | Draw or import the stages, put on the timing points, surfaces and side roads, **Fetch** the data around each line, refine the line over <abbr title="Light detection and ranging: a laser scanner, usually flown, that measures the ground and what stands on it as points">LiDAR</abbr> and aerial imagery | working |
| **2. Pacenotes** | Calls computed from the fetched centre line, on the map and a height timeline; change, add or remove them, saved under a name; play them on the map, or drive the stage in 3D | working |
| **3. Menu** | Location logo and tile, stage artwork, descriptions, credits (the build already makes the menu images) | planned |
| **4. Build** | The <abbr title="ACRMG's output: the stage as data (road, terrain, objects), before it is made into a game mod">Stage IR</abbr> of each stage, with its calls and menu: what the builder makes the mod from; the Stage IR, surface and 3D on the map | working |
| **5. Install** | Build the ACR mod with the builder and install it (for now with the builder's scripts, outside the app) | planned |

Run it from a clone of the repository (a Windows download comes later):

```
uv run --extra gui acr-map-generator-gui [project folder]
```

What a project is and where everything goes: [Projects and folders](Projects-and-folders).

## Step 1: Route

- **New project**: empty (then find the place, **Ctrl+F** in the box at the top right of the map: a name or
  "lat, lon"; right-click the location: **New stage**, or N, and click points: each leg follows the roads), or from a route file (<abbr title="Google Earth's file format for places and lines">KML</abbr>, <abbr title="A zipped KML file">KMZ</abbr>, <abbr title="GPS exchange format: tracks and routes from GPS devices and apps">GPX</abbr>, <abbr title="A JSON format for map shapes">GeoJSON</abbr>, one folder per stage; the file is only read). See
  [Route files](Route-files).
- **Marks**: start, splits, finish, stop and surface changes, from ready-made buttons. Surfaces start from
  OpenStreetMap's tags (faint tags; "Add as placemarks" takes them all).
- **Fetch** gets the stage's data around its line (terrain, <abbr title="OpenStreetMap: the open world map ACRMG takes roads from">OSM</abbr> roads, canopy, point cloud, aerial imagery) and
  measures the line on it. The button is orange while there is something to fetch. Stretches not fetched yet show as
  red dashes; only those are downloaded. **Fetch all** does every stage that needs it.
- After Fetch: **Checks** lists the LiDAR suggestion and the stretches worth a look (click one to go there); the
  views over the map (Terrain, Canopy, Point cloud; Stage IR, Surface and 3D once built) and the **elevation** under
  the map (move over it to see the place, click to go there).
- **Refining the line** (L) over those views: few vertices where it is straight, more in bends. A moved vertex joins
  its neighbours with a smooth curve; a double-click rounds the line through a vertex.

| Key | |
|---|---|
| **E** | placemarks: drag to move, click the map to add, right-click to delete |
| **L** | the line: drag a vertex, double-click to round through it, drag a faint middle point to add one, right-click to delete; click an end, then Shift+click the map to extend it along the roads |
| **N** | a new stage |
| **A** | add a side road; **Z**: a side-road zone (a polygon with the side roads' length) |
| **B** | background: OpenStreetMap, <abbr title="National mapping agency: Institut national de l'information géographique et forestière (France), Instituto Geográfico Nacional (Spain)">IGN</abbr> aerial, <abbr title="National mapping agency: Institut national de l'information géographique et forestière (France), Instituto Geográfico Nacional (Spain)">IGN</abbr> infrared (France) |
| **R**, **M** | route lines, placemarks on / off; hold **Space** to hide everything drawn |
| **D** | tape measure, snapped to the route |
| double-click a stage, **F2** | rename (the stage code) |
| right-click a stage | Delete stage (struck through until Save; then into the recycle bin) |
| **Ctrl+Z**, **Ctrl+Y**, **Ctrl+S** | undo, redo, save |

Keys go to where the mouse is: over the map, the map's keys work even after a field or button was clicked.

## Step 2: Pacenotes

The co-driver's calls, computed from the centre line as fetched: on the map, in a list and on a height timeline.
Click a call to change it, click the road to add one, drag its label to move it. Words only a person knows
(caution, jump, over crest) can be added, or a call of words alone. Changes wait in a temporary file until **Save**
(with the rest of the project) or **Save as** under a name. Build puts the saved calls in the Stage IR.

**Map | 3D | Drive:** the calls play along the road on the map (Space), or in 3D: from above, or driving with the
calls ahead and a co-driver reading them. 3D needs the Stage IR's terrain: when the stage has none, or its line
changed, the app asks and builds it first (about 30 s), then opens. The calls in 3D are the ones being edited.
See [Pacenotes](Pacenotes).

## Step 4: Build

Writes the stage files from the project and builds each stage (or all) in the background with progress; **Update**
runs only what is out of date. Edits not saved yet are saved first. The road surface, the Stage IR (road edges, gates,
timing) and a 3D view of it show on the map.

See also: [Projects and folders](Projects-and-folders), [Route files](Route-files), [Stage file](Stage-file),
[Surfaces](Surfaces), [Pacenotes](Pacenotes).
