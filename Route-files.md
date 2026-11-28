# Route files (KML, GPX)

> **Implemented** as `acr-map-generator import-route <id> <file> [--pick SS1]`
> ([docs/route-import.md](https://github.com/icq4ever/ACRMapGenerator/blob/main/docs/route-import.md)). It writes a
> stage file in the format described on [Stage file (TOML)](Stage-file). Not yet: `--all`, placemarks assigned by
> KML folder. Feedback on the rules below is welcome.

A route file says **which roads** a stage uses and where the timing points are. It is only a hint: the line is
snapped to OpenStreetMap roads, and the road itself is still measured from LiDAR. The import writes a normal
`stages/<id>.toml` ([Stage file](Stage-file)), which you can edit afterwards. From then on the TOML file is the
source of truth.

```
route file (KML/GPX) ──► import ──► stages/<id>.toml ──► build ──► Stage IR ──► builder ──► ACR stage
```

## Drawing a route

Any tool that exports KML or GPX works, for example:

- **Google Earth (web):** draw a path, add placemarks, then *File → Export as KML file*.
- **Google My Maps:** draw a line, add markers, then export the layer as KML/KMZ.
- **Route planners on OpenStreetMap** (e.g. gpx.studio): the line already follows OSM roads, which makes snapping
  easy. Tracks that are not in OSM can't be routed there.

How to draw:

- **One line per stage**, drawn **in driving order**: the order of the points is the driving direction.
- Don't draw a polygon (closed shape).
- The points don't have to be exact. Put a point at every junction and at big corners (hairpins), so the line can't
  cut across to another road.
- **Start the line 100–200 m before the start line** and **end it past the stop point**. The line's first point is
  where the road begins in the game; nobody spawns there.
- **Name the line `<stage code> <place>`**, e.g. `SS1 Maurines`. The first word is the stage code.
- A file can hold **several stages**, so a whole rally can be drawn and viewed in one project. See
  [Several stages in one file](#several-stages-in-one-file).

## Placemark names

Write every placemark as **`<stage code> <name>`**, with the stage code of its line: `SS1 start`, `SS1 split`,
`SS1 TarmacSmooth`. The tables below list the part after the code. Names are not case sensitive. Leading and trailing
spaces are ignored. Descriptions are ignored.

### Timing points

| Name | Also | Meaning | If missing |
|---|---|---|---|
| `Start` | `SS`, `Départ` | Start line (start marshal). The game places the car's waiting spot and the start marshal just before it. | 80 m after the line's first point |
| `Split` | | Split time. Give none or two. | at 1/3 and 2/3 of the stage |
| `Finish` | `FF`, `Arrivée` | Flying finish: timing stops here. | 150 m before the line's last point |
| `Stop` | `Stop control` | Stop control (stop marshal): where the car is stopped after the finish. | the game's default distance after the finish |

### Road surface

A surface placemark means "**from here on**", until the next surface placemark or the end.

| Name | Surface (the game's physical material) |
|---|---|
| `TarmacSmooth` | tarmac |
| `GravelHard` | hard gravel |
| `GravelFine` | loose gravel |

- The names are exactly the stage file's, with no short forms: `SS1 tarmac` or `SS1 loose` is not a surface
  placemark. The import warns about a placemark that has the stage's code but an unknown name, and ignores it.
- A timing point and a surface can share one name, e.g. `SS1 start GravelHard`.
- A surface placemark within 25 m of the line start sets the surface the stage starts on. Without one, it is the
  one given with `--surface` (default: `GravelHard`).
- In the stage file, the starting surface becomes `route.surface` and each later placemark a `[[route.surfaces]]`
  point ("from here on"). The menu's surface category and mix (e.g. Tarmac 76 % / Gravel 24 %) are measured at build
  time.

### Anything else

Placemarks with other names are ignored, so you can keep notes on the map (village names, landmarks).

## Several stages in one file

Every line is a stage (or a liaison you can leave out). Import one with `--pick <stage code>` (`--all` is planned). A placemark belongs to a line by its **prefix**: line `SS1 Maurines`, placemarks `SS1 start`, `SS1 GravelFine`,
`SS1 finish`. Stages sharing a road or driven in reverse each get their own placemarks (`SS1 TarmacSmooth`,
`SS2 TarmacSmooth`), because "from here on" depends on the driving direction.

Two exceptions, for files made elsewhere:

- **One line only:** placemarks without a prefix belong to it.
- **Folders** (planned): a placemark without a prefix belongs to the only line in its KML folder (Google My Maps
  layers are folders).

Any other placemark without a prefix is an error.

## What the exported file looks like

Google Earth (web) exports the whole project as one KML file:

- one `Document` with all placemarks side by side, **no folders**;
- the line as a `LineString`, the markers as `Point`s, names exactly as typed;
- coordinates as longitude, latitude in degrees (WGS84). Lines have altitude 0, points carry the ground elevation.
  Both altitudes are ignored: heights come from LiDAR;
- descriptions as HTML, and Google styles and extensions (`gx:CascadingStyle`, `ex:extension`). All ignored.

A first example from the web version (line `SS1 Maurines`, Lozère):

![Google Earth (web): stage SS1 Maurines with its placemarks, and the line's elevation profile](https://raw.githubusercontent.com/wiki/icq4ever/ACRMapGenerator/images/route-files-ss1-google-earth.jpg)

*Imagery and map: Google Earth. Shown only to explain the placemarks; no geometry is taken from it.*

| Along the line | Placemark | |
|---|---|---|
| 0 m | `SS1 GravelFine` | line start |
| 143 m | `SS1 start` | 143 m of run-up |
| 1,165 m | `SS1 TarmacSmooth` | |
| 1,729 m | `SS1 split` | 36 % of the timed length |
| 3,629 m | `SS1 split` | 79 % |
| 4,552 m | `SS1 finish` | timed length 4.41 km |
| 4,680 m | `SS1 stop` | 128 m after the finish |
| 4,754 m | line end | 74 m after the stop |

All placemarks are within 1 m of the line. The line has 148 points (median spacing 24 m), with one 247 m straight
segment: on a curving road, add points there so the line can't snap onto another road.

The repository has the same stage as an example, from route file to stage file:
[`examples/lozere_maurines.kml`](https://github.com/icq4ever/ACRMapGenerator/blob/main/examples/lozere_maurines.kml) →
[`stages/lozere_maurines.toml`](https://github.com/icq4ever/ACRMapGenerator/blob/main/stages/lozere_maurines.toml).
That KML follows OpenStreetMap roads instead of the drawing above, so it can be shared (ODbL); a file drawn over
Google imagery stays on your computer, and only the stage file it produces goes into the repository.

The same file as the import reads it: the line snapped to OpenStreetMap roads and each placemark projected onto the
route, with its distance from the line start. The timed section runs from `SS1 start` to `SS1 finish` and is coloured
by surface ("from here on"); the run-up before the start (with a hairpin) and the run-out to the stop are dashed.

![SS1 Maurines as the import reads it: route on OpenStreetMap roads, placemarks with their distances, surface stretches](https://raw.githubusercontent.com/wiki/icq4ever/ACRMapGenerator/images/route-files-ss1-imported-v2.jpg)

*Imagery © IGN – BD ORTHO (Etalab 2.0). Roads © OpenStreetMap contributors (ODbL). North up. Distances are along
the snapped route, so they differ by a few metres from the table above (measured along the drawn line).*

## Checks

The import stops with an error when:

- a timing or surface placemark is more than **30 m** from the route;
- the order is not: line start < `Start` < `Split` < `Split` < `Finish` < `Stop` < line end;
- there is less than **80 m** of road before `Start`, or less than **15 m** after `Stop`
  (150 m after `Finish` when there is no `Stop`);
- `Start`, `Finish` or `Stop` appears more than once for one stage, or a stage has exactly one `Split`;
- a placemark has no prefix and can't be assigned to a line (see
  [Several stages in one file](#several-stages-in-one-file)).

It warns when:

- a surface stretch is shorter than 50 m;
- `Start` is in a bend. The game's start procedure needs about 30 m of straight, level (< 5 %) and wide (≥ 5 m)
  road, so the start line is moved forward to the first such spot. This changes the timed length.

Placemarks are projected onto the snapped route, so their order in the file does not matter.

## How the game uses these points

The builder places the game's start and finish actors relative to these points:

| Route file | In the game |
|---|---|
| line start | road begins (run-up) |
| `Start` | car waiting spot, start trigger and start marshal just before it; timing starts on the line |
| `Split` × 2 | split times |
| `Finish` | timing stops |
| `Stop` | stop zone and stop marshal; the post-race camera |
| line end | road ends |

## Open questions

- More French names (`terre`, `asphalte`)? `Départ` and `Arrivée` are accepted.
- The 30 m and 50 m limits are first guesses and will be tuned on real files.

Decided: exactly one `Split` is an error (the game has three sectors, so give none or two).

See also [What is a Stage IR?](What-is-a-Stage-IR) and [EA WRC fan maps](EA-WRC-fan-maps) (fan-made route maps).
