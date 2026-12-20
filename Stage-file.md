# Stage file (TOML)

**English** | [한국어](Stage-file-ko)

Every stage is one <abbr title="A plain-text settings format; ACRMG's stage files use it">TOML</abbr> file in its folder in the project, `<project>/<stage>/<stage>.toml` (stage id `<project>_<stage>`); the project file `<project>.acrmg` says how the location is listed in the game's menu ([Projects and folders](Projects-and-folders)). The road itself is the line in the stage's route file (`<stage>.route.geojson`); the stage file says where the timing points are, where the surface changes, which side roads are kept, and how the stage is listed. It also keeps what you set in the app's other steps: the roadside, trees and ground look (2 · Terrain), the props (3 · Props), the replay's cameras (5 · Cameras) and where the stage's own menu picture is cut (7 · Menu). Everything else (the road surface itself, its width and height, the terrain) is measured from <abbr title="Light detection and ranging: a laser scanner, usually flown, that measures the ground and what stands on it as points">LiDAR</abbr> when the stage is built.

The full reference is [docs/stage-format.md](https://github.com/icq4ever/ACRMapGenerator/blob/main/docs/stage-format.md) in the repository; it is the one kept in step with the code. This page is the overview.

## Why its own format

The first stage files followed the stage pages of rally-maps.com (event, stage name, length, distance markers), and the plan was to import a stage from there. rally-maps.com blocks automated access, and I wrote to its administrators to ask about using their data; I have had no answer. So I stopped building on it. The stage file is now **ACRMG's own format, `acrmg/stage` version 1**, modelled on **Assetto Corsa Rally's** own tables rather than on any website. rally-maps.com pages can still go in `[[links]]` as a reference, like any other page.

Files in the earlier format (`schema = "acr-map-generator/stage"`) are refused with a pointer to the conversion table in the reference.

## How it maps to the game

| Stage file | Assetto Corsa Rally |
|---|---|
| `[location]` id, name, country, surface (in the project file `<project>.acrmg`) | menu location (`DT_TracksLocations`): flag, surface category Gravel / Tarmac / Snow; its row is named `AcrMg` followed by the location (`AcrMgCorsica`) |
| `[stage]` name | stage in the menu (`DT_Tracks` / `DT_TracksVariants`); its row starts with `AcrMg` too (`AcrMgCorsicaSS8`), so it does not clash with another stage mod's |
| `[timing]` start | `RaceSector0`: start line; the car waits and the start trigger stands just before it |
| `[timing]` splits (two or more) | `RaceSector1` .. `RaceSectorN-1`: a sector more than splits; the game's own stages have 3 to 6 sectors |
| `[timing]` finish | `RaceSectorN`: flying finish |
| `[timing]` stop | stop zone, stop marshal, post-race camera |
| `route.surface`, `[[route.surfaces]]` | physical materials `TarmacSmooth`, `GravelHard`, `GravelFine` |
| (measured at build time) | length, elevations, road width (the median width of the timed road), start position, surface mix (e.g. Tarmac 76 % / Gravel 24 %), sector lengths, difficulty (1 to 10, estimated from the pacenotes) |

## Example

The La Fauge project in the repository ([`examples/la_fauge.zip`](https://github.com/icq4ever/ACRMapGenerator/tree/main/examples); this shows an earlier copy, kept for the tests in [`tests/fixtures/la_fauge/`](https://github.com/icq4ever/ACRMapGenerator/tree/main/tests/fixtures/la_fauge)), made with `import-route --all` from its route file and then refined in the app. Its project file `la_fauge.acrmg`:

```toml
schema = "acrmg/project"
version = 1

[location]
id = "la_fauge"
name = "La Fauge"
country = "FR"
```

and the first stage, `ss1/ss1.toml` (stage id `la_fauge_ss1`; shortened; its line is in `ss1/ss1.route.geojson`). Which fields the import fills, which you fill and which the build measures: [Who fills in what](https://github.com/icq4ever/ACRMapGenerator/blob/main/docs/stage-format.md#who-fills-in-what).

```toml
schema = "acrmg/stage"
version = 1

[stage]
name = "Maurines"
title = "SS1 Maurines"

[event]
code = "SS1"

[route]
roads = ["D 413", "D 13"]
surface = "TarmacSmooth"          # from the line start (placemark TarmacSmooth)

[[route.surfaces]]                # gravel from here on (placemark GravelHard)
surface = "GravelHard"
lat = 44.8690471
lon = 3.1034585

[[route.surfaces]]                # tarmac from here on (placemark TarmacSmooth)
surface = "TarmacSmooth"
lat = 44.8660435
lon = 3.0928983

[timing]
start = { lat = 44.8677550, lon = 3.1056605 }
splits = [{ lat = 44.8676926, lon = 3.0875086 }, { lat = 44.8782850, lon = 3.0850394 }]
finish = { lat = 44.8851119, lon = 3.0855985 }
stop = { lat = 44.8853474, lon = 3.0840193 }

[export.stage_ir]
id = "la_fauge_ss1"
```

## Rules in short

- **Route:** the line in the stage's route file is the road, from where the road begins (80 m or more before the start line) to 15 m or more after the stop. The build follows it as it is; the LiDAR gives a suggestion to refine it by. Files with `[[route.waypoints]]` or `[[centreline.manual]]` (before 0.4.0) are refused.
- **Surfaces:** `route.surface` is the surface at the line start. Each `[[route.surfaces]]` point changes it "from here on". Names are the game's, 16 of them: `TarmacSmooth` (tarmac, like Alsace), `GravelHard` (gravel, like Wales), `GravelFine` (fine gravel, like Greece), `Rock`, the Swedish and Livigno snows and ice, and `Concrete`, `Cobblestones`, `Sand` and the grasses. Not all suit a road: `Concrete` is a kerb in the game, `Cobblestones` looks unfinished, grass and sand are not a valid track. See [Surfaces](Surfaces).
- **Timing:** start, two splits or more (or none: then at 1/3 and 2/3), finish, stop. All optional, all points on the road. A start is used where it is, with a warning when the road there is not straight, level and wide; without one, the build puts it at the first straight, level spot, because the game's start procedure does not trigger on a bend.
- **Points are coordinates**, within 30 m of the road, so they stay put when the route is rebuilt. The build places them on the LiDAR road and checks their order.
- **Props** (3 · Props) are written as placed, by rules or by hand. Along the road: `[roadside]` runs (ditches, guardrails, fences, crowd barriers, the tape, `barbed_net`, `safety_net`, ...). Anywhere: `[rally]` objects (signs, `canopy_tent`, vehicles, spectators, chicanes and bales: `hay_bale` is the Wrapped bale, `straw_bale`, and `hay_bale_standing`, `straw_bale_standing` on end). Trees planted by hand are `[planting]`, cameras set by hand `[replay]`.
- **Menu values are measured**, not typed: length, elevations, surface mix, road width, difficulty. `length_km` is only the published length, to compare against.

See also [Route files](Route-files) (drawing a route file and importing it) and [What is a Stage IR?](What-is-a-Stage-IR) (what the build makes from the stage file).
