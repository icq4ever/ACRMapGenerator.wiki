# What is a Stage IR?

A **<abbr title="ACRMG's output: the stage as data (road, terrain, objects), before it is made into a game mod">Stage IR</abbr>** (intermediate representation) is what ACRMG produces: one folder per stage that describes a real road and its surroundings as data. It is not a game mod. A separate builder turns it into one.

```
open data (LiDAR, OSM, imagery) ──► ACRMG ──► Stage IR ──► builder ──► Assetto Corsa Rally stage mod
```

## Why a separate format

- **Data, not looks.** The IR records what is where on the real road: the road surface, the terrain, timing points and, later, trees and roadside objects. How the stage looks in a game is up to the builder, which maps the data onto the game's own assets.
- **Reproducible.** The same open data and settings give the same IR. Anyone can check where every point came from.
- **Game independent.** The IR has no game files in it. It can be published under the stage licence (<abbr title="Creative Commons Attribution-ShareAlike: free use with credit; what is made from it carries the same licence">CC BY-SA</abbr> 4.0), and a builder for another game could read it too.
- **Shared contract.** The format is defined by [acr-extrastages](https://github.com/cherrymcgerry/acr-extrastages) (schema `acrxs/stage-ir` version 2). ACRMG is one producer of it.

## What is in it

| Part | What it is | Source |
|---|---|---|
| `stage.json` | Stage name and length, the coordinate frame, and the centreline as **gates** every 10 m (road edges, width, crossfall) | <abbr title="Light detection and ranging: a laser scanner, usually flown, that measures the ground and what stands on it as points">LiDAR</abbr> terrain + <abbr title="OpenStreetMap: the open world map ACRMG takes roads from">OSM</abbr> road |
| `stage.json` `timing` | Start, splits and finish | Chosen along the route |
| `collision.glb` | The drivable ground: terrain mesh within 250 m of the road, tagged with surface types (tarmac, gravel, verge, …) | LiDAR terrain |
| `render/vista.glb` | Distant scenery ring (hills on the horizon) | Elevation data |
| `render/ground_bake/` | Ground colour from aerial imagery, in tiles | National orthophotos |

Coordinates are metres: x east, y up, z south, with real elevation.

## What is not in it (yet)

| Part | Status |
|---|---|
| Trees | Detected from LiDAR canopy height and placed in tests; still to be written into the IR as objects (position, height, type) |
| Guardrails, signs, walls | Planned where open data has them (mostly OpenStreetMap tags) |
| Pacenotes | Computed from the road geometry; to move into ACRMG |

ACRMG does not add hand-made detail or artwork. Where open data has nothing, the IR leaves the field empty.

## More

- Field-by-field reference: [docs/stage-ir.md](https://github.com/icq4ever/ACRMapGenerator/blob/main/docs/stage-ir.md)
- Building and installing an IR: [builder/docs/ir-stages.md](https://github.com/icq4ever/ACRMapGenerator/blob/main/builder/docs/ir-stages.md)
- Which countries have the open data: [Open data by country](Open-data-by-country)
