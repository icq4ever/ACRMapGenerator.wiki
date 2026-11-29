# Stage file (TOML)

Every stage is one TOML file, `stages/<id>.toml`. It says where the road is (waypoints on OpenStreetMap roads),
where the timing points are, where the surface changes, and how the stage is listed in the game's menu. Everything
else (the road surface itself, its width and height, the terrain) is measured from LiDAR when the stage is built.

The full reference is [docs/stage-format.md](https://github.com/icq4ever/ACRMapGenerator/blob/main/docs/stage-format.md)
in the repository; it is the one kept in step with the code. This page is the overview.

## Why its own format

The first stage files followed the stage pages of rally-maps.com (event, stage name, length, distance markers),
and the plan was to import a stage from there. rally-maps.com blocks automated access, and I wrote to its
administrators to ask about using their data; I have had no answer. So I stopped building on it. The stage
file is now **ACRMG's own format, `acrmg/stage` version 1**, modelled on **Assetto Corsa Rally's** own tables rather
than on any website. rally-maps.com pages can still go in <code>&#91;&#91;links&#93;&#93;</code> as a reference, like any other page.

Files in the earlier format (`schema = "acr-map-generator/stage"`) are refused with a pointer to the conversion
table in the reference.

## How it maps to the game

| Stage file | Assetto Corsa Rally |
|---|---|
| `[location]` id, name, country, surface | menu location (`DT_TracksLocations`): flag, surface category Gravel / Tarmac / Snow |
| `[stage]` name | stage in the menu (`DT_Tracks` / `DT_TracksVariants`) |
| `[timing]` start | `RaceSector0`: start line; the car waits and the start trigger stands just before it |
| `[timing]` splits (two) | `RaceSector1`, `RaceSector2`: the game always has three sectors |
| `[timing]` finish | `RaceSector3`: flying finish |
| `[timing]` stop | stop zone, stop marshal, post-race camera |
| `route.surface`, <code>&#91;&#91;route.surfaces&#93;&#93;</code> | physical materials `TarmacSmooth`, `GravelHard`, `GravelFine` |
| (measured at build time) | length, elevations, road width, start position, surface mix (e.g. Tarmac 76 % / Gravel 24 %), sector lengths |

## Example

[`stages/lozere_maurines.toml`](https://github.com/icq4ever/ACRMapGenerator/blob/main/stages/lozere_maurines.toml),
made with `import-route` from the route file
[`examples/lozere_maurines.kml`](https://github.com/icq4ever/ACRMapGenerator/blob/main/examples/lozere_maurines.kml)
(the stage shown on [Route files](Route-files)). Which fields the import fills, which you fill and which the build
measures: [Who fills in what](https://github.com/icq4ever/ACRMapGenerator/blob/main/docs/stage-format.md#who-fills-in-what).

```toml
schema = "acrmg/stage"
version = 1

[location]
id = "lozere"
name = "Lozère"
country = "FR"

[stage]
name = "Maurines"
title = "SS1 Maurines (example)"

[event]
code = "SS1"

[route]
roads = ["D 413", "D 13"]
length_km = 4.41
surface = "GravelFine"            # from the line start (placemark GravelFine)

[[route.waypoints]]               # line start: where the road begins (run-up before the start)
name = "line start (Chemin des Espagnols)"
lat = 44.8677097
lon = 3.1020524

[[route.waypoints]]               # line end: after the stop
name = "line end (Rue du Champ Grand)"
lat = 44.8856526
lon = 3.0831990

[[route.surfaces]]                # tarmac from here on (placemark TarmacSmooth)
surface = "TarmacSmooth"
lat = 44.8660435
lon = 3.0928984

[timing]
start = { lat = 44.8676445, lon = 3.1012628 }
splits = [{ lat = 44.8676926, lon = 3.0875086 }, { lat = 44.8782850, lon = 3.0850395 }]
finish = { lat = 44.8851119, lon = 3.0855985 }
stop = { lat = 44.8853474, lon = 3.0840193 }

[export.stage_ir]
id = "lozere_maurines"
```

## Rules in short

- **Route:** from the line start (where the road begins, 80 m or more before the start line) to the line end (15 m
  or more after the stop). Waypoints are OSM road nodes: the two ends and any junction where the route could go
  another way.
- **No OSM road:** a waypoint with `link = "line"` is used where it is and reached by a straight line, for a
  stretch OSM has no road for (the import writes these where the drawn line leaves the OSM roads). The LiDAR still
  finds the road there.
- **Surfaces:** `route.surface` is the surface at the line start. Each <code>&#91;&#91;route.surfaces&#93;&#93;</code> point changes it
  "from here on". Names are the game's, 16 of them: `TarmacSmooth` (tarmac, like Alsace), `GravelHard` (gravel, like
  Wales), `GravelFine` (fine gravel, like Greece), `Rock`, the Swedish and Livigno snows and ice, and `Concrete`,
  `Cobblestones`, `Sand` and the grasses. Not all suit a road: `Concrete` is a kerb in the game, `Cobblestones`
  looks unfinished, grass and sand are not a valid track. See [Surfaces](Surfaces).
- **Timing:** start, two splits (or none: then at 1/3 and 2/3), finish, stop. All optional, all points on the
  road. The build moves the start forward to the first straight, level spot, because the game's start procedure
  does not trigger on a bend.
- **Points are coordinates**, within 30 m of the road, so they stay put when the route is rebuilt. The build
  places them on the LiDAR road and checks their order.
- **Menu values are measured**, not typed: length, elevations, surface mix. `length_km` is only the published length,
  to compare against.

See also [Route files](Route-files) (drawing a route file and importing it) and
[What is a Stage IR?](What-is-a-Stage-IR) (what the build makes from the stage file).
