# Route files (KML, GPX)

**English** | [한국어](Route-files-ko)

> **Implemented** as `acr-map-generator import-route --all <file>` (every stage of a file) or `import-route <id> <file> --pick "SS1 Maurines"` (one stage) ([docs/route-import.md](https://github.com/icq4ever/ACRMapGenerator/blob/main/docs/route-import.md)). It writes stage files in the format described on [Stage file (TOML)](Stage-file). Feedback on the rules below is welcome.

A route file gives each stage's **line** and where the timing points and surface changes are. The line is the road: the build follows it as drawn (<abbr title="OpenStreetMap: the open world map ACRMG takes roads from">OSM</abbr> gives the road names and surfaces; the <abbr title="Light detection and ranging: a laser scanner, usually flown, that measures the ground and what stands on it as points">LiDAR</abbr> finds a suggestion to refine it by). New project from a route file, or the import, makes a project: one folder per stage with its route file `<stage>/<stage>.route.geojson` and its stage file `<stage>/<stage>.toml` ([Stage file](Stage-file)). The route file you opened is only read. Where everything goes: [Projects and folders](Projects-and-folders).

```
route file (KML/GPX) ──► New project / import-route ──► <project>/<stage>/ ──► Fetch, Build ──► <stage>/stage_ir/ ──► builder ──► ACR stage
```

## One file is one location, one folder is one stage

As in the game's menu, where a location such as Wales lists its stages:

| Route file | Game | Example |
|---|---|---|
| the file (the project's name) | **location** | `Lozère` |
| a folder | **stage** | `SS1` with the description `Maurines` (or the name `SS1 Maurines`) |
| the line in the folder + its placemarks | route, timing points, surfaces | `route`, `start`, `GravelFine` |

```
uv run acr-map-generator import-route --all lozere.kml
```

writes the project `lozere/` in the projects folder: its project file `lozere.acrmg` (the location Lozère, name from the file, country from the position) and one folder per stage, `ss1/`, `ss2/`, ... (stage ids `lozere_ss1`, `lozere_ss2`). A line without placemarks (a liaison) is skipped. One file holds a whole rally or region, which makes it easy to share.

## Drawing a route

**Draw anywhere, finish in the app.** Draw the stages' lines in any map tool, then put the timing points and the surfaces on them in ACRMG's app ([App (GUI)](App)), over aerial imagery. The placemarks can also be drawn in the same tools as the lines (names below).

### Drawing the lines

Any tool that exports <abbr title="Google Earth's file format for places and lines">KML</abbr>, <abbr title="A zipped KML file">KMZ</abbr>, <abbr title="GPS exchange format: tracks and routes from GPS devices and apps">GPX</abbr> or <abbr title="A JSON format for map shapes">GeoJSON</abbr> works:

- **Google Earth (web)** (recommended): one folder per stage with the line in it, then *File → Export as KML file*. The clearest interface: folders, and placemark names shown on the map.
- **Google My Maps:** one layer per stage (layers export as folders), then export as KML/KMZ.
- **uMap** ([umap.openstreetmap.fr](https://umap.openstreetmap.fr), on OpenStreetMap): if you prefer an OpenStreetMap-based tool. Turn on labels so the marker names show; it can import a GPX and exports KML / GPX / GeoJSON.

The import only takes the roads and the positions from the file; the road shape comes from OpenStreetMap and LiDAR.

### Finishing in the app

Open the file in the app and the stages are on the map, matched to the roads. What makes it the easy way:

- **Lines snap to the roads.** Draw a new stage in the app and each click is joined to the last one along the OpenStreetMap roads. A line from another tool is kept as drawn: refine it in the app over the LiDAR and the aerial imagery.
- **The placemarks are ready-made.** Start, splits, finish, stop and every surface are buttons: click the route and pick one. No names to type, no typos, and they sit exactly on the route.
- **Surfaces start from OpenStreetMap.** The app suggests tarmac or gravel from each road's OSM tags (its `surface`, else its type: tracks are gravel), shown as faint tags. Take them all with one click, or one by one.
- **Checked against the aerial imagery.** Switch the background to <abbr title="National mapping agency: Institut national de l'information géographique et forestière (France), Instituto Geográfico Nacional (Spain)">IGN</abbr> aerial or infrared imagery (B), hide the lines while you look (hold Space), drag a surface change to where the road really changes, click it to change its kind.
- **Seen at once.** Every change matches the route again and updates the surface stretches, the timed length and the warnings (a click on a warning shows the place).
- **Saved with the project.** Save writes each stage's route file (`<stage>/<stage>.route.geojson`) in the project; the file you opened is only read. Export KML writes all the stages as one KMZ to share again (Google My Maps, Google Earth), with the icons of a rally's stage maps; a plain KML can still be chosen. It leaves out the surface placemarks: to pass on a project whole, use Export this project (Settings).

So a stage is: draw the line in Google Earth (or in the app), open it in the app, put the marks on, save.

How to draw:

- **Name the project after the location**, e.g. `Lozère`: it becomes the location in the game's menu (leave the country out: it is shown by its flag).
- **One folder per stage**, named after its stage code, e.g. `SS1`, with the place in the folder's description, e.g. `Maurines` (its menu name). `SS1 Maurines` as the folder's name works too; the app saves it as code and description.
- **One line in the folder**, drawn **in driving order** (the order of the points is the driving direction). Call it anything, e.g. `route`.
- **The line is the road**: draw it along the road (the app's New stage follows the OSM roads for you), then refine it in the app over the LiDAR and the aerial imagery. Lines that pass a junction twice or cross themselves are fine.
- **Start the line 100–200 m before the start line** and **end it past the stop**. The line's first point is where the road begins in the game. If the run-up is shorter than 80 m, the import extends the route back along the road.
- Don't draw a closed shape (polygon).

Without folders it works too: name the line `<stage code> <place>` and every placemark `<stage code> <name>` (`SS1 start`); in a file with a single line, the code can be left out.

## Placemark names

Names are not case sensitive; spaces around them are ignored; descriptions are ignored. In a stage's folder (or a file with one stage) write just the name: `start`, `split`, `TarmacSmooth`. Elsewhere add the stage code: `SS1 start`.

### Timing points

| Name | Also | Meaning | If missing |
|---|---|---|---|
| `start` | `SS` | Start line. The game places the car's waiting spot and the start marshal just before it. | 80 m after the line start |
| `split` | | Split time. Give none, or two or more: each split adds a sector (the game's own stages have up to 5 splits). | at 1/3 and 2/3 of the stage |
| `finish` | `FF` | Flying finish: timing stops here. | 150 m before the line end |
| `stop` | `Stop control` | Stop control: where the car is stopped after the finish. | the game's distance after the finish |

### Road surface

A surface placemark means "**from here on**", until the next surface placemark or the end. The names are the game's own physical materials:

| Name | Surface | Like the stock stages of |
|---|---|---|
| `TarmacSmooth` | tarmac | Alsace, Monte Carlo |
| `GravelHard` | gravel | Wales |
| `GravelFine` | fine gravel | Greece |
| `Rock` | rock (a gravel-type surface) | |
| `SnowSweden`, `DeepSnowSweden`, `SnowBankSweden`, `DeepSnowLivigno`, `IceLivigno` | snow, ice | Sweden, Livigno |
| `Concrete` | concrete: a kerb in the game, short stretches only | |
| `Cobblestones` | cobblestones: experimental, looks unfinished | |
| `Grass`, `GrassGreece`, `GrassWales`, `GrassFinland`, `Sand` | grass, sand: not for a road (not a valid track) | |

How the stock stages use them, their settings, and every other material in the game: [Surfaces](Surfaces).

- Exactly these names, no short forms. `tarmac`, `gravel` or `loose` (the earlier rules) are ignored, with a warning that says what to write instead.
- A surface placemark within 25 m of the line start sets the surface the stage starts on. Without one, it is the one given with `--surface` (default `GravelHard`).
- A timing point and a surface can share one name, e.g. `start GravelHard`.
- A surface can be followed by a **look**, how the road is drawn in the game from there on: `GravelHard wales`, `TarmacSmooth alsace_dark`, `GravelFine elatia`, or a dirt road, `GravelFine dirt` (also `dirt_stony`, `dirt_dark`, `dirt_red`). It drives as its surface. Only `TarmacSmooth`, `GravelHard`, `GravelFine` and `SnowSweden` take a look; the list is in [Surfaces](Surfaces).
- The menu's surface category and mix (e.g. Gravel 88 % / Tarmac 12 %) are measured at build time.

### Anything else

Placemarks with other names are ignored, so you can keep notes on the map (village names, landmarks).

## Importing one stage

`--all` imports every folder. To import one stage only, give a stage id and pick it by folder name, stage code or the number the import lists: `import-route lozere_ss1 lozere.kml --pick "SS1 Maurines"`.

Stages sharing a road or driven in reverse each get their own placemarks, because "from here on" depends on the driving direction.

## Example

The stage SS1 Maurines (Lozère) as first drawn, in Google Earth (web): the folder `SS1 Maurines` holds the line `route` and the placemarks, with plain names; the next stage goes into its own folder (`SS2` below):

[![Google Earth (web): folder SS1 Maurines with the line "route" and its placemarks](https://raw.githubusercontent.com/wiki/icq4ever/ACRMapGenerator/images/route-files-ss1-google-earth.jpg)](https://raw.githubusercontent.com/wiki/icq4ever/ACRMapGenerator/images/route-files-ss1-google-earth.jpg)

*Imagery and map: Google Earth. Click an image for the full size.*

As the import reads it: the line matched to OpenStreetMap roads, each placemark on the route with its distance from the line start, the timed section coloured by surface, the run-up (with a hairpin) and the run-out to the stop dashed:

[![SS1 Maurines as the import reads it: route on OpenStreetMap roads, placemarks with their distances, surface stretches](https://raw.githubusercontent.com/wiki/icq4ever/ACRMapGenerator/images/route-files-ss1-imported-v3.jpg)](https://raw.githubusercontent.com/wiki/icq4ever/ACRMapGenerator/images/route-files-ss1-imported-v3.jpg)

*Imagery © <abbr title="National mapping agency: Institut national de l'information géographique et forestière (France), Instituto Geográfico Nacional (Spain)">IGN</abbr> – <abbr title="IGN's orthophoto of France">BD ORTHO</abbr> (<abbr title="Licence Ouverte 2.0 (France, Etalab): free use, commercial included, with credit">Etalab 2.0</abbr>). Roads © OpenStreetMap contributors (<abbr title="Open Database License (OpenStreetMap's): share-alike for databases">ODbL</abbr>). North up.*

| Along the route | Placemark | |
|---|---|---|
| 0 m | `GravelFine` | line start: fine gravel |
| 142 m | `start` | 142 m of run-up |
| 1,154 m | `TarmacSmooth` | tarmac from here |
| 1,718 m | `split` | |
| 3,618 m | `split` | |
| 4,539 m | `finish` | timed length 4.40 km |
| 4,667 m | `stop` | 128 m after the finish |
| 4,740 m | line end | |

The repository has this stage, redrawn in the app (it now starts on the D 65), with three more, from route file to stage files: [`examples/la_fauge.zip`](https://github.com/icq4ever/ACRMapGenerator/tree/main/examples) (`la_fauge.kml` → `ss1.toml` … `ss4.toml`). That KML follows OpenStreetMap roads and <abbr title="National mapping agency: Institut national de l'information géographique et forestière (France), Instituto Geográfico Nacional (Spain)">IGN</abbr> data, so it can be shared (<abbr title="Open Database License (OpenStreetMap's): share-alike for databases">ODbL</abbr>). Which field comes from where: [Who fills in what](https://github.com/icq4ever/ACRMapGenerator/blob/main/docs/stage-format.md#who-fills-in-what).

Every import also writes these two views to `<stage>/build/import/`: `route.png` (like the image above) and `route.html` (the same on an OpenStreetMap map in the browser).

## Checks

The import fixes what it can and says so; it stops only where it cannot tell what was meant.

It stops when:

- a placemark is more than **30 m** from the route;
- the timing placemarks are out of order: `start` < `split` < `split` < `finish` < `stop`;
- `start`, `finish` or `stop` appears twice.

It fixes, with a warning:

- **Short run-up** (under 80 m before `start`): the route is extended back along the road to 100 m (straight on at junctions). If the road ends there, the build moves the start forward instead.
- **Short end** (under 15 m after `stop`, or 150 m after `finish` without a `stop`): extended forward the same way.
- **No OSM road** along part of the line: the route follows the drawn line there, and the LiDAR still finds the road. Footpaths and bridleways in OSM are used too (rallies sometimes open one).
- **One `split`:** ignored; the build puts two at 1/3 and 2/3.
- **More than 5 `split`s:** kept, with a warning: the game's own stages have at most 5, and more has not been checked in the game yet.

It also warns about surface stretches under 50 m, a surface placemark that repeats the surface before it, and a placemark name it does not know. The game's start procedure needs about 30 m of straight, level (< 5 %) and wide (≥ 4.5 m) road on both sides of the start. A `start` is used where it is, and the build warns when the road there is not like that; without a `start`, the build moves it forward to the first such spot, which changes the timed length.

## How the game uses these points

| Route file | In the game |
|---|---|
| line start | road begins (run-up) |
| `start` | car waiting spot, start trigger and start marshal just before it; timing starts on the line |
| `split`s | split times, one sector after each |
| `finish` | timing stops |
| `stop` | stop zone and stop marshal; the post-race camera |
| line end | road ends |

Where a route crosses itself or passes a junction twice, a driver could cut across in the game: [issue #9](https://github.com/icq4ever/ACRMapGenerator/issues/9).

## Open questions

- The 30 m and 50 m limits are first guesses and will be tuned on real files.

See also [What is a Stage IR?](What-is-a-Stage-IR) and [EA WRC fan maps](EA-WRC-fan-maps) (fan-made route maps).
