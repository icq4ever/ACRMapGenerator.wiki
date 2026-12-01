# App (GUI)

> **Steps 1 to 3 work** (in `main`, not in a release yet); 4 and 5 are planned. The plan:
> [docs/roadmap.md](https://github.com/icq4ever/ACRMapGenerator/blob/main/docs/roadmap.md).
> Screenshots: [Screenshots](Screenshots).

One desktop app that takes a stage from a route on a map to the game, in five steps. The stage list on the left
stays the same in every step; the top line switches steps (Ctrl+1–5); the line under it holds the step's tools; the
status bar at the bottom says what the app is doing.

```
(1) Route ── (2) Build ── (3) Pacenotes ── (4) Menu ── (5) Install
```

**Why use it for the route:** lines snap to the roads as you draw; start, splits, finish, stop and surfaces are
ready-made buttons; surfaces are suggested from OpenStreetMap's road data; you correct them over aerial imagery;
every change is checked at once; the result goes back into your KML and the stage files. A line drawn in Google Earth
only needs the marks put on. See [Route files](Route-files#finishing-in-the-app).

| Step | What it does | State |
|---|---|---|
| **1. Route** | Open a route file or draw stages, set timing points, surfaces and side roads, check, save | working |
| **2. Build** | Fetch and build per stage with progress; LiDAR terrain, canopy, point cloud, surface and Stage IR on the map, a 3D view and the elevation profile; refine the centre line by hand | working |
| **3. Pacenotes** | Calls computed from the centre line, on the map; change, add or remove calls, saved under a name; drive the stage top-down or in 3D with the calls | working |
| **4. Menu** | Location logo and tile, stage artwork, descriptions, credits (the build already makes the menu images; no app step yet) | planned |
| **5. Install** | Build the ACR mod with the builder and install it (for now with the builder's scripts, outside the app) | planned |

Run it from a clone of the repository (a Windows download comes later):

```
uv run --extra gui acr-map-generator-gui [route file | project folder]
```

What it keeps where (the project's folder in `locations/`, the results in `out/`, the cache in `data/`):
[Projects and folders](Projects-and-folders).

## The route file is the location

| Route file (KML) | In the app and the game |
|---|---|
| document name | the location (menu name; its id and every stage file id come from it) |
| document description | the location's description |
| document author (`atom:author`) | made by: a name or nickname, optionally an email and a website |
| a folder | a stage: its name is the stage code (`SS1`), its description the place (`Maurines`) |
| the line in the folder | the stage's route |
| placemarks in the folder | `start`, `split`, `finish`, `stop`, surfaces (see [Route files](Route-files)) |

The app writes back only what changed: folders, styles and notes made in Google Earth stay. A stage folder named
`SS1 Maurines` still works, and is saved as `SS1` with `Maurines` as its description. The file opened is only read: **Save** writes the project's own copy,
`locations/<location>/<location>.acrmg.kml`, beside its stage files, and opening the file again opens that copy;
**Save as** writes a new file where you choose; **Export KML** writes a clean map to share (each stage's centre line
with its start, finish and stop). Renaming the location renames the project's folders on the next Save:
[Projects and folders](Projects-and-folders#renaming-a-project).

## Step 1: Route

**On opening:** every stage on the map (in one colour, or each in its file colour), matched to OpenStreetMap roads in
the background. Click a stage (on the map or in the list) for its route coloured by surface, its timing points, the
surfaces, warnings and the stage file.

**Surfaces:** with surface placemarks, they decide. Without, OSM decides: the road's `surface` tag, else its type
(tracks and paths are gravel, other roads tarmac). OSM's changes show as faint tags; "Add as placemarks" turns them
all into placemarks, or click one while editing.

**Editing**

| Key | |
|---|---|
| **E** | placemarks: drag to move, click to change its kind, right-click to delete, click the map to add one |
| **L** | the line: drag a point, drag a faint middle point to add one, right-click to delete; click the map away from the line to extend it from the nearer end along the roads |
| **N** | a new stage: its code and place, then click points; each leg follows the roads (**F**: straight lines), right-click or Backspace takes a point back, Enter or a double-click finishes |
| double-click a stage, **F2** | rename (the stage code) |
| click the location | its name, description and author |
| **Ctrl+Z**, **Ctrl+S** | undo, save |

**Looking**

| Key | |
|---|---|
| **B** | background: OpenStreetMap, IGN aerial, IGN infrared (France) |
| **R**, **M** | route lines, placemarks on / off |
| hold **Space** | hide everything drawn, to compare with the aerial |
| **D** | tape measure: snaps to the selected route and gives the distance along it |

A warning with a ⌖ shows its stretch of road on the map when clicked.

Roads come from the public Overpass servers (when one does not answer, the next is tried) and are kept for 7 days,
so opening the same file again is instant.

See also: [Projects and folders](Projects-and-folders), [Route files](Route-files), [Stage file](Stage-file), [Surfaces](Surfaces), [Pacenotes](Pacenotes).
