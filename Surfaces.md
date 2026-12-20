# Surfaces (physical materials)

**English** | [한국어](Surfaces-ko)

What a car drives on in Assetto Corsa Rally is decided by the **physical material** of the collision mesh under its wheels, not by how the road looks. This page lists the materials in the game (version 0.7), which ones the stock stages use, and what to write in a stage file.

Read from the game's files with the builder's `acr-ref` tool (game build 26756580, 2026-11-29). Nothing is copied from the game; these are names and counts.

## In a stage file

A stage file (and a route file's surface placemarks) can use every surface a road can be made of: 16 of the game's surface materials, written without the `PM_Surface` prefix. Not offered: `Kerb`, `Metal`, `Special`.

| Stage file | Menu category | Co-driver call | Used by the stock stages | For a road |
|---|---|---|---|---|
| `TarmacSmooth` | Tarmac | `OnAsphalt` | Alsace (Munster, Saverne), Monte Carlo (Bollène, Sisteron), the tarmac stretch of Greece Elatia | yes |
| `GravelHard` | Gravel | `OnGravel` | **Wales** (Hafren North, Hafren South) | yes |
| `GravelFine` | Gravel | `OnGravel` | **Greece** (Elatia, Loutraki) | yes |
| `SnowSweden`, `DeepSnowSweden`, `SnowBankSweden` | Snow | `OnSnow` | **Sweden** (Vargåsen, Fredriksberg) | yes |
| `DeepSnowLivigno` | Snow | `OnSnow` | the Livigno ice driving school | yes |
| `IceLivigno` | Snow | `OnIce` | the Livigno ice driving school | yes |
| `Rock` | Gravel | `OnGravel` | loose rocks beside the road (Greece Loutraki), not the road | untested, a gravel-type surface |
| `Concrete` | Tarmac | `OnConcrete` | roadside kerbs, gutters and walls (Alsace, Monte Carlo), not the road | short stretches only: a kerb in the game |
| `Cobblestones` | Tarmac | `OnAsphalt` | one 5 × 5 m object (Alsace Saverne), not the road | experimental: looks unfinished |
| `Grass`, `GrassGreece`, `GrassWales`, `GrassFinland` | Gravel | `OnGravel` | off the road (verges, fields) | no: not a valid track |
| `Sand` | Gravel | `OnGravel` | nowhere | no: not a valid track |

**In short:** the roads of the stock stages are made of `TarmacSmooth`, `GravelHard`, `GravelFine`, the three Swedish snows and (at the Livigno ice school) `DeepSnowLivigno` and `IceLivigno`. Nothing else is driven on as a road anywhere in the game.

The co-driver call is the one for a surface change. ACRMG does not call one by itself yet, but it can be added by hand in the Pacenotes step (see below). "For a road" comes from the material settings below.

To choose: a road like the Welsh forest stages → `GravelHard`; like the Greek stages → `GravelFine`; tarmac → `TarmacSmooth`; a snow road → one of the Swedish snows. The app's surface lists say the same ("GravelHard · firm gravel, as in Wales"), under Physics.

How the road looks is apart from what it is made of. Each stretch of `TarmacSmooth`, `GravelHard`, `GravelFine` or `SnowSweden` can take a look, written after the surface (`GravelHard wales`; in the app, the Look only menu beside the surface): the road of one of the game's stages (`montecarlo`, `alsace`, `alsace_dark`, `greece` for tarmac; `wales`, `greece`, `elatia` for gravel; `vargasen` for snow), or for gravel one of four dirt roads: `dirt` (light, packed), `dirt_stony` (with small stones), `dirt_dark` (a brown forest road) and `dirt_red` (red-brown clay). The game has no dirt road of its own; these are drawn with its soil textures. A look changes only what is seen: `GravelFine dirt` drives as `GravelFine`. The list is in [docs/stage-format.md](https://github.com/icq4ever/ACRMapGenerator/blob/main/docs/stage-format.md#road-looks).

## Material settings

Each `PM_Surface…` holds the settings the game's tyre model reads (`KunosPhysicalProperties`). Read from the game files with a usmap for build 26756580; a setting not listed is left at the game's default for that setting (shown as "default"; the default values themselves are not in these files).

| Surface | Surface type | Friction dry / wet / snow | Optimal sliding speed dry | Rolling resistance dry | Other |
|---|---|---|---|---|---|
| `TarmacSmooth` | default | default / 0.95 / 0.70 | 1.0 | default | dirt: asphalt |
| `GravelHard` | `ST_HARD_FINE_GRAVEL` | 0.77 / 0.74 / 0.70 | 7.5 | 0.004 | ruts, density 1600, dirt: gravel |
| `GravelFine` | `ST_HARD_FINE_GRAVEL` | 0.74 / 0.71 / 0.67 | 5.0 | 0.005 | ruts (no sinusoid), density 1400, dirt: gravel |
| `Rock` | `ST_HARD_FINE_GRAVEL` | 0.85 / 0.80 / 0.65 | 1.0 | default | dirt: wall |
| `Grass` | `ST_GRASS` | 0.85 / 0.82 / 0.77 | 5.0 | 0.003 | **not a valid track**, tyre wear 0.8 |
| `GrassGreece` / `GrassWales` / `GrassFinland` | `ST_GRASS` | 0.69 / 0.72 / 0.74 dry | 5.0 / 7.5 / 5.0 | 0.003 | **not a valid track**, tyre wear 0.8 |
| `Sand` | `ST_SAND` | default | default | default | **not a valid track**, tyre wear 1.5, vibration |
| `SnowSweden` | `ST_SNOW` | 0.45 / 0.43 / 0.42 | 0.5 | 0.003 | ruts, stud bonus 0.25 |
| `DeepSnowSweden` | `ST_SNOW` | 0.40 | 0.5 | 0.003 | deep: bulldozing height 0.025 |
| `SnowBankSweden` | `ST_SNOW` | 0.43 / 0.41 / 0.40 | 0.5 | 0.003 | |
| `DeepSnowLivigno` | `ST_SNOW` | 0.30 | 0.5 | 0.003 | deep: bulldozing height 0.025 |
| `IceLivigno` | `ST_SNOW` | 0.35 / 0.33 / 0.32 | 0.5 | 0.003 | ruts, stud bonus 0.25 |
| `Concrete` | `ST_KERB` | default | default | default | the same as `Kerb`: vibration length 2 m, tyre wear 2.0, dirt: kerb |
| `Cobblestones` | `ST_SNOW` | default | default | default | only a bumpier surface (0.02 m over 10 m, tarmac: 0.002 m over 3.5 m) and snow dirt |
| `Kerb`, `Metal` | `ST_KERB` | default | default | default | tyre wear 2.0 |
| `Special` | `ST_KERB` | default | default | default | tyre wear 0 |

What follows from it:

- **The two gravels differ in the numbers, not in name only.** `GravelHard` grips a little more (0.77 against 0.74), is denser and slides best at a higher speed (7.5 against 5.0); `GravelFine` rolls heavier and its ruts have no sinusoid.
- **`Concrete` is a kerb.** Same settings as `PM_SurfaceKerb`. Fine for a short slab or a bridge, odd over a long stretch.
- **`Cobblestones` looks unfinished.** Snow surface type, snow dirt, only the bumpiness set. Not used by any stock stage.
- **Grass and sand are "not a valid track"** (`bIsValidTrack = False`), most likely the game's off-track check, so they are not for a road.
- **Grip curves:** `FC_HardFineGravelGripDebrisCurve` (both gravels) and `FC_TarmacGripDebrisCurve` are float curves with the same five keys (0.86 → 0, 0.90 → 0.3, 0.95 → 0.6, 0.98 → 0.9, 1.0 → 1.0), so tarmac and gravel do not differ there either; the settings above make the difference.

## Stock stages

Every stage in the game (version 0.7: ten rally stages and the Livigno ice driving school). Share of each surface material in a stage's track meshes, by triangles; the terrain beside the road is included, so the grass is mostly off the road:

| Stage | Surface materials |
|---|---|
| Wales — Hafren North | GravelHard 47 %, GrassWales 53 % |
| Wales — Hafren South | GrassWales 57 %, GravelHard 42 % |
| Greece — Elatia | GravelFine 74 %, GrassGreece 22 %, TarmacSmooth 3 % |
| Greece — Loutraki | GravelFine 76 %, GrassGreece 24 % |
| Alsace — Munster | TarmacSmooth 40 %, Grass 60 % |
| Alsace — Saverne | TarmacSmooth 33 %, GravelFine 1 %, Grass 66 % |
| Monte Carlo — Bollène | TarmacSmooth 39 %, GravelFine 60 % |
| Monte Carlo — Sisteron | TarmacSmooth 32 %, GravelFine 2 %, Grass 65 % |
| Sweden — Fredriksberg | SnowBankSweden 47 %, DeepSnowSweden 27 %, SnowSweden 25 % |
| Sweden — Vargåsen | SnowBankSweden 46 %, SnowSweden 28 %, DeepSnowSweden 26 % |
| Livigno — ice driving school | DeepSnowLivigno 45 %, IceLivigno 41 %, TarmacSmooth 14 % |

These are the stages' track meshes (the road and the ground along it). Everything else in the collision is separate objects:

| Material | Where, besides the track meshes |
|---|---|
| `Concrete` | roadside objects in Alsace (Munster 1, Saverne 16) and Monte Carlo (Bollène 64, Sisteron 21): thin strips flush with the road edge (kerbs, gutters, culverts, up to 280 m long but a few m² each) and walls and parapets; plus one 16 × 16 m patch in a Bollène track mesh. None is a road. |
| `Cobblestones` | one 5 × 5 m flat object in Saverne, away from the road |
| `Rock` | loose rocks (instanced foliage, about 1 m each) in Greece Loutraki |
| `DeepSnowSweden` | snow-covered grass and foliage in Sweden |
| `Sand`, `Kerb`, `Metal` | nowhere |

Greece Elatia's tarmac stretch is `TarmacSmooth`, not `Concrete`.

## All materials

### Surfaces (22, all registered)

| Group | Materials (`PM_Surface…`) |
|---|---|
| Tarmac | `TarmacSmooth`, `Concrete`, `Cobblestones` |
| Gravel | `GravelHard`, `GravelFine` |
| Ground | `Grass`, `GrassGreece`, `GrassWales`, `GrassFinland`, `Sand`, `Rock` |
| Snow and ice | `SnowSweden`, `DeepSnowSweden`, `SnowBankSweden`, `DeepSnowLivigno`, `IceLivigno` |
| Other | `Kerb`, `Metal`, `Special` |

### Walls and objects (registered)

`PM_GuardrailMetalHF`, `PM_GuardrailWoodHF`, `PM_DynamicHay`, and `PM_Wall…`: `Basic`, `Bush`, `Cardboard`, `Cloth`, `Concrete`, `HayBale`, `MetalBigObject`, `MetalGate`, `MetalGuardrail`, `MetalNet`, `MetalPlate`, `MetalPole`, `PlasticBarrier`, `PlasticCone`, `PlasticPole`, `Rock`, `Tire`, `Wood`, `WoodFence`, `WoodPole`, `WoodSolid`, `WoodTreeTrunks`.

### Not registered

`PM_Car`, `PM_Detachables`, `PM_Fallback`, `PM_WallSnow` exist as files but are not in the game's surface registry (`DA_PhysMaterialsMappingCommon`). A stage collider with a material that is not registered crashes the stage load, so the builder only accepts registered ones.

## Co-driver calls for surface changes

Surface calls are pacenote tokens of the category `RoadDetails` (table `DT_PacenoteTokens_EA`). Each surface has a plain token and an "on" token:

| Surface | Plain | "On …" | Used by stock stages |
|---|---|---|---|
| Asphalt | `Asphalt` | `OnAsphalt` | Greece Elatia |
| Gravel | `Gravel` | `OnGravel` | Greece Elatia |
| Loose gravel | `LoseGravel` (sic) | `OnLooseGravel` | none |
| Concrete | `Concrete` | `OnConcrete` | none |
| Snow | `Snow` | `OnSnow` | none |
| Ice | `Ice` | `OnIce` | none |
| Snow and ice | `SnowAndIce` | `OnSnowAndIce` | none |
| Wet | `Wet` | | none |
| Mud | `Mud` | | none |

Of all 58 stock pacenote tables (every stage, full and cut versions, both directions), only **Greece Elatia** calls surfaces, and only with `OnAsphalt` and `OnGravel`. Its gravel is `GravelFine` as a material and is called `OnGravel`, so "loose gravel" is not simply the call for `GravelFine`. The Swedish snow stages have no surface calls.

Elatia, full stage:

| Direction | Spline distance | Tokens | Heard as |
|---|---|---|---|
| forwards | 237 m | `Right4 OnGravel` | the first call names the starting surface |
| forwards | 9,531 m | `Left4 Short` (linked to the next) | "4 left" |
| forwards | 9,609 m | `Dist170 OnAsphalt` | "170, on asphalt": tarmac 170 m ahead |
| forwards | 10,706 m | `Right3 OnGravel` | gravel again from this corner |
| reverse | 1,430 m | `Left3 OnAsphalt` | the reverse stage starts on the tarmac stretch |
| reverse | 2,405 m | `Dist200 OnGravel` | gravel 200 m ahead |
| reverse | 12,052 m | `SlowDown OnAsphalt And StopAtMarshals` | after the finish, onto tarmac to the stop |

So the surface token goes on the call just before the change: on a distance call it means "after that distance", on a corner "from this corner"; the first call can name the starting surface. ACRMG does not call surface changes by itself yet: in the Pacenotes step they are words added by hand to a call (`OnGravel`, `OnAsphalt`, ..., written `ON GRV`, `ON TAR`). The plan is to add them from the stage file's surface changes the same way: `TarmacSmooth` → `OnAsphalt`, `GravelHard` and `GravelFine` → `OnGravel` (as Elatia does).

See also [Route files](Route-files) (surface placemarks) and [Stage file](Stage-file).
