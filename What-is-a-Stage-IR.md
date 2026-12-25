# What is a Stage IR?

**English** | [한국어](What-is-a-Stage-IR-ko)

A **<abbr title="ACRMG's output: the stage as data (road, terrain, objects), before it is made into a game mod">Stage IR</abbr>** (intermediate representation) is what ACRMG produces: one folder per stage that describes a real road and its surroundings as data. It is not a game mod. A separate builder turns it into one.

```
open data (LiDAR, OSM, imagery) ──► ACRMG ──► Stage IR ──► builder ──► Assetto Corsa Rally stage mod
```

## Why a separate format

- **Data, not looks.** The IR records what is where on the real road: the road surface, the terrain, timing points, trees, buildings, roadside objects and the co-driver's calls. How the stage looks in a game is up to the builder, which maps the data onto the game's own assets.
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
| `render/land_cover/` | What the ground is beside the road (fields, meadows, forest, ...), for the game's own ground textures | The country's land cover map (France, Estonia; Spain from the next release) |
| `objects`, `render/objects.glb` | Trees and buildings; ditches, guardrails, walls and rockfaces; fences, tape, signs, vehicles, spectators and the other props | Trees and buildings: the LiDAR point cloud. Roadside: rules on the terrain. Props: placed in 3 · Props, by rules or by hand |
| `stage.json` `pacenotes` | The co-driver's calls, with your changes | Computed from the centre line ([Pacenotes](Pacenotes)) |
| `stage.json` `difficulty` | The menu's difficulty, 1 to 10 | Estimated from the pacenotes |
| `replay/cameras.json` | The replay's cameras beside the road | Placed where they see the car (5 · Cameras) |
| `menu/` | Your own menu pictures, when the project has them | 7 · Menu |
| `CREDITS.md` | Who made the stage, the tool, the design's licence and the open data | The project and its sources |

Coordinates are metres: x east, y up, z south, with real elevation.

## What is not in it (yet)

| Part | Status |
|---|---|
| Guardrails, signs, walls as they really are | Open data rarely has them. Guardrails, walls and ditches are placed by rules from the terrain (plausible, not a survey); the rest by hand in 3 · Props |
| Dips in the pacenotes | Crests and jumps are found; dips not yet |

ACRMG does not add artwork. What open data does not show is placed by rules or by you on the map; otherwise the IR leaves it out.

## More

- Field-by-field reference: [docs/stage-ir.md](https://github.com/icq4ever/ACRMapGenerator/blob/main/docs/stage-ir.md)
- Building and installing an IR: [builder/docs/ir-stages.md](https://github.com/icq4ever/ACRMapGenerator/blob/main/builder/docs/ir-stages.md)
- Which countries have the open data: [Open data by country](Open-data-by-country)
