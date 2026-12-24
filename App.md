# App (GUI)

**English** | [한국어](App-ko)

> **Every step works.** The plan: [docs/roadmap.md](https://github.com/icq4ever/ACRMapGenerator/blob/main/docs/roadmap.md). Screenshots: [Screenshots](Screenshots).

One desktop app takes a stage from a line on a map to the game, in eight steps. The **project bar** at the top holds New project, Open, Save, Export KML, the project's name and file and an unsaved mark, with Log, Settings and About on the right. The app speaks English, Spanish or Korean (Settings, Language). Under it the steps' line switches steps (Ctrl+1–8), with the step's own buttons at its right (Fetch, Fetch all). The stage tree on the left stays the same in every step; the log opens in a panel at the bottom (Log, Ctrl+\`). Errors the app shows are written there too, with where they came from, so Log, Copy gives a bug report what is needed.

```
(1) Route ── (2) Terrain ── (3) Props ── (4) Pacenotes ── (5) Cameras ── (6) Build ── (7) Menu ── (8) Install
```

| Step | What it does | State |
|---|---|---|
| **1. Route** | Draw or import the stages, put on the timing points, surfaces and side roads, **Fetch** the data around each line, refine the line over <abbr title="Light detection and ranging: a laser scanner, usually flown, that measures the ground and what stands on it as points">LiDAR</abbr> and aerial imagery | working |
| **2. Terrain** | The road's surfaces and their look in the game per stretch, painted lines, the ground's look, the ditches, walls and rockfaces beside the road, trees and buildings | working |
| **3. Props** | What stands along the road (guardrails, parapets, fences) and the rally's own items (signs, tape, barriers, spectators, chicanes) | working |
| **4. Pacenotes** | Calls computed from the fetched centre line, on the map and a height timeline; change, add or remove them; play them on the map, or drive the stage in 3D | working |
| **5. Cameras** | The replay's TV cameras on the map, each with the road it films and where the car is out of its sight; move one, put it on the other side or higher, lock it, turn it off; play the stage on the map or through the camera | working |
| **6. Build** | The <abbr title="ACRMG's output: the stage as data (road, terrain, objects), before it is made into a game mod">Stage IR</abbr> of each stage, with its calls and menu: what the builder makes the mod from; the Stage IR, surface and 3D on the map | working |
| **7. Menu** | The location's logo, tile and stage pictures and the cars' rally plates; what the game's menu will show for the location and each stage, read only | working |
| **8. Install** | Build the ACR mod with the bundled builder and install it in the game, per stage or all | working |

**One Save** (Ctrl+S, in the project bar) keeps every step's changes: Route's, and Terrain's, Props', Pacenotes', Cameras' and Menu's, which wait in a temporary file until then. Closing the app or opening another project with changes not saved asks Save, Don't save or Cancel. Changes left when the app stopped or crashed are asked about at the next open: Restore or Drop.

What a project is and where everything goes: [Projects and folders](Projects-and-folders).

## Getting started (Windows)

1. **Install.** Download `ACRMapGenerator-<version>-windows-x64-setup.exe` from the [Releases](https://github.com/icq4ever/ACRMapGenerator/releases) page and run it. It installs for you only, with no administrator rights, in `%LOCALAPPDATA%\Programs\ACR Map Generator`. Keep that folder: not `Program Files`, which is read only without administrator rights (the app writes next to itself). Windows SmartScreen may warn that the publisher is unknown (the installer is not signed): More info, Run anyway.
2. **Open Settings** (top right) and check the three folders (see [Settings](#settings)). The work folder and the game's folder are found by themselves; the **builder work folder** must be chosen before Install.
3. **Make a project:** New project, or Open one (the repository's `examples/` has two). Route, Terrain, Pacenotes and Build need nothing more than the internet.
4. **To put stages in the game** (step 8, Install), the builder also needs a few tools on your PC: PowerShell 7, the .NET 10 SDK, Rust and the C++ Build Tools. The installer's last page, **What else you need**, links each one's download; install them then or later. Install lists what is still missing (see [Install](#step-8-install)).

A new version installs over the old one; the app says when there is one, and shows a welcome card once after it is installed or updated. Uninstalling (Windows' Apps list) removes only the program: the projects, the settings and the builder work folder stay.

From a clone of the repository instead ([uv](https://docs.astral.sh/uv/), Windows or Linux):

```
uv run --extra gui acr-map-generator-gui [project folder]
```

## The map

- **Find a place** (Ctrl+F) in the box at the top left: a name or "lat, lon".
- **Layers and zoom** at the top right; the map's **tools** down the left side, in groups (View, Edit, Tools), each with its key.
- **The elevation** of the selected stage under the map in Route, Terrain and Build (**G** shows or hides it): the mouse over the road marks its place on the graph, and the other way round.

## Step 1: Route

- **New project**: a name and a country (type its name, pick it from the list with the flags). Empty (then find the place; right-click the location in the stage tree: **New stage**, or N, and click points: each leg follows the roads), or from a route file (<abbr title="Google Earth's file format for places and lines">KML</abbr>, <abbr title="A zipped KML file">KMZ</abbr>, <abbr title="GPS exchange format: tracks and routes from GPS devices and apps">GPX</abbr>, <abbr title="A JSON format for map shapes">GeoJSON</abbr>, one folder per stage; the file is only read). See [Route files](Route-files).
- **Place**: a stage's menu name, typed or picked from **Suggest** (the villages at its start and finish, from OpenStreetMap: "Start – Finish" or either one).
- **Marks**: start, splits, finish, stop and surface changes, from ready-made buttons. Surfaces start from OpenStreetMap's tags (faint tags; "Add as placemarks" takes them all).
- **Fetch** gets the stage's data around its line (terrain, <abbr title="OpenStreetMap: the open world map ACRMG takes roads from">OSM</abbr> roads, canopy, point cloud, aerial imagery) and measures the line on it. The button is orange while there is something to fetch. Stretches not fetched yet show as red dashes; only those are downloaded. **Fetch all** does every stage that needs it.
- After Fetch: **Checks** lists the LiDAR suggestion and the stretches worth a look (click one to go there), and the views over the map (Terrain, Canopy, Point cloud; Stage IR, Surface and 3D once built).
- **Refining the line** (L) over those views: few vertices where it is straight, more in bends. A moved vertex joins its neighbours with a smooth curve; a double-click rounds the line through a vertex.
- **The road's edges** (W): measured on the aerial imagery or the terrain; a side drawn by hand where they are wrong.

| Key | |
|---|---|
| **E** | placemarks: drag to move, click the map to add, right-click to delete |
| **L** | the line: drag a vertex, double-click to round through it, drag a faint middle point to add one, right-click to delete; click an end, then Shift+click the map to extend it along the roads |
| **W** | the road's edges: draw a side by hand |
| **N** | a new stage |
| **A** | add a side road; **Z**: a side-road zone (a polygon with the side roads' length) |
| **B** | background: OpenStreetMap, the country's aerial imagery where there is one, else aerial / satellite |
| **R**, **M** | route lines, placemarks on / off; hold **Space** to hide everything drawn |
| **D** | tape measure, snapped to the route: a new one each time; right-click takes the last point away, Esc clears it |
| **G** | the elevation under the map |
| double-click a stage, **F2** | rename (the stage code) |
| right-click a stage | Delete stage (struck through until Save; then into the recycle bin) |
| **Ctrl+Z**, **Ctrl+Y**, **Ctrl+S** | undo, redo, save |

Keys go to where the mouse is: over the map, the map's keys work even after a field or button was clicked.

## Step 2: Terrain

Per stage, after Fetch:

- **Surfaces**: the road's stretches along the route (Detect suggests them from OSM's tags); each stretch's surface and its **look** in the game (the asphalts, gravels and snow of the game's own stages), each change dragged along the road, added or removed. They are the route's surface placemarks, as in Route.
- **Painted lines** on the tarmac: edge lines, and a centre line where the road is wide enough.
- **Roadside**: a row for each kind (ditches, walls, rockfaces) with its icon (its picture on the mouse over) and how many are on the map and how long. **Place by terrain** puts that kind by rules on the LiDAR terrain, keeping clear of the other kinds on the map; the map's **Roadside** tools add one by hand (two clicks, on its side of the road, shown dashed from the first click; a picture of each on the mouse over); **Clear** takes the kind off; **Place all by terrain** does the three. Props' guardrails and parapets show faintly. An end is dragged along the road to move one; right-click removes one. What is on the map is what is built. The **Placed** list folds open; a run picked in it glows on the map. Advanced settings are the rules Place by terrain uses, and the ditches' lining (concrete, gravel, or earth: dug in the soil); a ditch clicked on the map can have its own.
- **Trees and buildings** from the classified point cloud, placed by the build; a box in the map's legend shows the last build's on the map (in Props and Pacenotes too). Two settings say where the trees go:

  | Setting | From the road's edge | Trees there | Buildings |
  |---|---|---|---|
  | **Near trees and buildings out to** (15-250 m, 60 by default) | up to it | solid: the car hits their trunks; kept clear of the road (Clearance) | only here |
  | **Far trees out to** (100-240 m, 100 by default) | from the near distance to it | drawn only: no trunk to hit, too far to reach anyway | none |

  The farther the far trees go, the longer the build reads the point cloud. They need the builder's default of placing the game's meshes by reference; without it the trees stop at the near distance.

  A stage takes only so many trees; when more are found, the nearest the road are kept: 30,000 within 30 m of the road and 100,000 past it. The 30 m is not a setting: it is about where the game starts drawing a tree as a cheap far version, so those cost it little. Only the nearest 30,000 near trees have a trunk to hit; any more are drawn without one. A short stage never reaches these caps. A long one used to fill a single cap of 30,000 with near trees, leaving out the far trees whatever the slider said (until 0.7.2).
- **Views** under it: the map, the LiDAR terrain shaded (where the cuts, banks and drops are), the canopy, the point cloud, or the last build (Stage IR, surface, 3D). The stage's side roads show too (read only; a box in the legend hides them).
- **L**, **W**, **D**, **B**, **G** work as in Route; hold **Space** to hide the roadside; **Fetch** is here too.

## Step 3: Props

What stands along the road, on the same map as Terrain (the stage's ditches, walls and rockfaces show faintly):

- **Along the road**: a row for the guardrails and one for the parapets, as Terrain's: **Place by terrain** (guardrails where the ground falls away, on the outside of tight bends and on bridges; parapets above the sea), **Clear**; **Place all by terrain** does both. Advanced settings: the guardrails' rules.
- **Wire, wooden and barbed wire fences, barbed wire net and safety netting** (Along the road): by hand only, the game's own pieces beyond the verge; a row each (how many, Clear), no Place by terrain. The car knocks the barbed wire and the netting's stakes over.
- **Rally items** (its own heading; **Signs, tape and spectators** switches it on or off): the start, flying finish and STOP signs with their warnings, the canopy tent over the desk at the STOP, radio and medical points, red and white tape on its poles, no-public signs, barriers, the ambulance and spectators, placed by rules from the FIA and RFEDA safety guides (side roads closed, the outside of tight bends taped off, spectators kept back from the road, never below it or outside a bend). A row per group: place by the rules again, or clear. **Spectators at most** (0-600) and **Shuffle** (the same number elsewhere). **Marshals at the start and the stop** (a prototype, off unless ticked): the game's own marshals, put in at the install. The car knocks signs, cones, barriers and poles over and breaks the tape.
- **On the map**, one button per set, by how a thing is placed and where it belongs: **Road lines** (guardrails, parapets, the fences, the safety netting, and tape and crowd barriers as lines), **Rally lines** (tape and crowd barriers point by point), **Control signs**, **Safety points**, **Course marking**, **Chicane** (round bales with chevrons, chevron signs, cones, wrapped and straw bales lying or standing on end; anywhere, on the road too), **Vehicles**, **Spectators** and **Trees**. Drag one to move it, click it to turn it (or flip its chevrons), right-click removes it. The button places the kind used last (its icon shows which), **▾** opens the set's picker (a picture of each on the mouse over). A kind picked stays picked: two clicks along the road add one, and two more another; **Esc** ends.

## Step 4: Pacenotes

The co-driver's calls, computed from the centre line as fetched: on the map, in a list and on a height timeline (the surfaces shortened on it, TS, GF, GH; the whole name on the mouse over). Click a call to change it, click the road to add one, drag its label to move it. Crests and jumps are found from the road's heights too ("right 4, over crest", "crest", "jump, maybe", "jump"); words only a person knows (caution) can be added, or a call of words alone. A click in the list goes to the call on the map; a double click there, or a click on the call on the map, changes it. **Spell out the calls** (in the panel) writes them in words, for newcomers. Changes wait in a temporary file until **Save** (Ctrl+S, with the rest of the project), Ctrl+Z undoes.

**Versions** (since 0.10.0): a list above the calls. **Generate new** makes one with every call as the app finds it on the road, **Copy this one** starts from the calls in use; a click changes between them, on the map, in 3D and while driving. Each has its own name and is changed on its own; all are saved, and Build uses the one in use. An older app (0.9) that saves the pacenotes keeps only the one in use: the others are lost. The map's legend shows the rally items placed in Props too (read only), with their own switch.

- **S** shows the surfaces' colours on the road and a band on the timeline; **B**, **D** as in Route; **G** folds the timeline.
- **Map | 3D | Drive:** the calls play along the road on the map (Space), or in 3D: a car runs along the road with the calls shown and read, the view turned and zoomed with the mouse; or driving with the calls ahead and a co-driver reading them (Space plays, C changes the call there, ← → 50 m back or on). Going between Map, 3D and Drive, it plays on from where it is. 3D needs the Stage IR's terrain: when the stage has none, or its line changed, the app asks and builds it first (about 30 s), then opens. The calls in 3D are the ones being edited.

- **Print…** (A4 or A5): the calls as a co-driver's pacenote book, one call per line with the distance to the next, START and FINISH, the km of each corner and room to write; print it or save it as a PDF. **Note before the stage**, under it, is printed under the book's header; it is kept with the pacenotes, the same for every version.

See [Pacenotes](Pacenotes).

## Step 5: Cameras

The replay's TV cameras, about one every 150 m along the road: on the map, each with the road it films, and in red where trees, houses, walls or banks hide the car from it. The app places them on the stage as built, so they need the stage's Stage IR (**Build the Stage IR** builds it when there is none); a stage changed since its last build shows the cameras of that build.

- **On the map:** drag a camera to move it (that locks it there), right-click to turn it off: no camera stands near there and those before and after film its road; click a turned-off place to turn it on again. The others are placed again round each change at once.
- **The camera's card** (click one, or ← → for the one before and after): how much road it films and on how much of it it sees the car, **Side** (left or right of the road, as far from its middle), **Over the road** (the lens's height), **Lock in place** and **Turn off** (Delete).
- **Along the road** lists every camera; **Place all again** forgets what was set by hand on the stage (Ctrl+Z brings it back).
- **Map | From the camera** and **Play** (Space): the car goes along the stage, on the map or seen through the camera in use, zoomed as the game does. The strip under it is the stage from start to finish, each camera's road and in red where the car is out of sight; click or drag it to move the car.
- What is set by hand is kept on **Save** (`[replay]` in the [stage file](Stage-file)). Under the cameras the panel says where the changes are: not saved yet, saved but not in the last build, or in it. **Build the cameras** places them in the Stage IR now, as Build does; then **Install** puts them in the game.
- **B** and **D** work as in Route; Ctrl+Z undoes.

## Step 6: Build

Writes the stage files from the project and builds each stage (or all) in the background with progress; **Update** runs only what is out of date. Edits not saved yet are saved first. The road surface, the Stage IR (road edges, gates, timing) and a 3D view of it show on the map; the list on the left says where to look. The build places the replay's cameras too, where the car is in sight, keeping those set in Cameras. The 3D view draws what stands beside the road too (guardrails, walls, fences, barriers, as simple shapes; the game has its own meshes), with a box to hide them. Its **ground** buttons show the aerial imagery or the game's look (2 · Terrain, Ground look).

Build also measures what the game's menu shows: the stage's difficulty (1-10, estimated from its pacenotes) and its road width (the median of the timed road). **📋 Copy credits** (beside Credits) puts the stage's credits on the clipboard as a few lines for a video's, a stream's or pictures' description; the full credit is in its CREDITS.md.

## Step 7: Menu

What the game's menus show for the location. From the top:

- **Location**: what the menu will carry, worked out from the Stage IRs as Install does, read only: the name, the country's flag, the surface split (the stages' weighted by length) and the info box's text (the place, the data's attribution and "Made with ACR Map Generator") and the difficulty (the mean of the stages').
- **Location logo**: the rally plate in one of eleven styles, or an image of your own put in the plate or fitted as it is, kept as one of "my templates" if wanted. Under it the cars' rally plates: the door banner (the style's, or an image of your own) and the round sticker (the logo). Details: [docs/menu-images.md](https://github.com/icq4ever/ACRMapGenerator/blob/main/docs/menu-images.md).
- **Stages**: each stage's length, start as the game writes it (`52°27'N 3°41'W`), sectors with their length and surface, surface split, elevation, difficulty and road width. A stage not built yet is measured at Build.
- **Pictures**: the location tile and a picture for each stage, from an image of your own (PNG, JPG, WebP, SVG, BMP, GIF or TIFF, any size). Frames show what the game cuts from it (the tile; the stage's backdrop, banner and lobby picture): drag them, zoom in, and see each one beside it as the game will. Kept in the project as `tile.png` and `<stage>/<stage>.art.png`. The route map, track map and elevation are drawn from the route.

Values in grey italics still come from the vanilla location or stage the builder copies: the difficulty and road width of a stage built before 0.11.0 (until it is built again), and the template's pictures (Wales') where you give none. What is changed here waits for Save, as in the other steps; Install marks the installed stages out of date.

## Step 8: Install

Builds each stage's ACR mod from its Stage IR with the bundled builder and installs it in the game, next to the other stage mods: **Install** or **Remove** on a stage's row, **Install all** and **Uninstall all** on the steps' line (a few minutes a stage, with the game closed). Each stage shows not installed, installed or out of date. In the game's menu the stages are listed under the project's name. After a stage is installed, a short note asks you to credit it in a video's, a stream's or pictures' description, with **📋 Copy credits** in its row.

**What the builder needs** is listed, one row each, and folds once it is all there. **Check** looks again.

| Row | How to get it |
|---|---|
| Assetto Corsa Rally | found in Steam; else choose it in [Settings](#settings) |
| PowerShell 7 | `winget install --id Microsoft.PowerShell --source winget` |
| .NET SDK 10 | `winget install --id Microsoft.DotNet.SDK.10 --source winget` |
| Builder work folder on the game's drive | choose it in [Settings](#settings) |
| retoc, acr-mappings | need [Rust](https://rustup.rs/) and the [C++ Build Tools](https://visualstudio.microsoft.com/visual-cpp-build-tools/) (workload *Desktop development with C++*); the row shows the `cargo install …` command to run (into the builder work folder) |
| Mappings (usmap) of the game's build | **Read them**: the app starts the game, reads it and closes it (a minute or two). Again after a game update. The button waits for acr-mappings and the .NET SDK. |
| Host level extracted from the game | **Extract**: the app takes it from the game's files. The button waits for the mappings (and retoc). |
| The game closed | close it before installing |

Run the commands in a terminal, then restart the app or press Check (a new install of PowerShell or .NET is seen by programs started after it).

## Settings

**Settings** (top right) has two columns: the app's folders, and this project.

| Folder | What it is | Default | Rules |
|---|---|---|---|
| **Work folder** | Your projects, in its `Projects` folder, next to data all projects share. New project makes them there, Open starts there. | `%USERPROFILE%\ACR Map Generator` (outside the folders OneDrive syncs) | Anywhere with room: a stage's data is hundreds of MB. **Change…** moves or copies the projects into the new one's `Projects` (you choose); **Default** goes back. |
| **Assetto Corsa Rally** | The game's folder, the one with `acr` in it. Install puts the stages in its mods folder; Drive reads the co-driver's voice from it. | found in the Steam libraries | Change it only if it is not found, or for another copy of the game. **Default** looks in Steam again. |
| **Builder work folder** | Where the builder keeps its tools (retoc, acr-mappings), the mappings of your game build, the host level taken from the game and the stages it builds. Several GB. | none: **choose it** | **On the same drive as the game** (the builder hard-links the game's files instead of copying them), and **not inside the app's folder**. E.g. game in `E:\SteamLibrary\...` → `E:\acr_work`. Changing it leaves the old one as it is. |

**Language**: English, Español or 한국어, at once. The co-driver's calls and the log stay in English.

**This project:** **Export this project…** makes the project as saved into one zip to send to someone (a bug report, a stage to build on another computer), without what Fetch and Build get again. Its **LiDAR download** (the classified point cloud for the trees, buildings and the road's surface, often hundreds of MB). **Delete it** frees the space; what was found in it stays, so the stages still build. It is downloaded again only when it must be read again (other choices, or a new line).

The settings themselves are kept in `%LOCALAPPDATA%\ACRMapGenerator` (Linux `~/.local/share/ACRMapGenerator`).

See also: [Projects and folders](Projects-and-folders), [Route files](Route-files), [Stage file](Stage-file), [Surfaces](Surfaces), [Pacenotes](Pacenotes).
