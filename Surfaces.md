# Surfaces (physical materials)

What a car drives on in Assetto Corsa Rally is decided by the **physical material** of the collision mesh under
its wheels, not by how the road looks. This page lists the materials in the game (version 0.7), which ones the stock
stages use, and what to write in a stage file.

Read from the game's files with the builder's `acr-ref` tool (game build 26756580, 2026-11-29). Nothing is copied
from the game; these are names and counts.

## In a stage file

A stage file (and a route file's surface placemarks) can use every surface a road can be made of: 16 of the
game's surface materials, written without the `PM_Surface` prefix. Not offered: `Kerb`, `Metal`, `Special`.

| Stage file | Menu category | Co-driver call | Used by the stock stages |
|---|---|---|---|
| `TarmacSmooth` | Tarmac | `OnAsphalt` | Alsace (Munster, Saverne), Monte Carlo (Bollène, Sisteron), the tarmac stretch of Greece Elatia |
| `GravelHard` | Gravel | `OnGravel` | **Wales** (Hafren North, Hafren South) |
| `GravelFine` | Gravel | `OnGravel` | **Greece** (Elatia, Loutraki) |
| `Concrete` | Tarmac | `OnConcrete` | none as a road |
| `Cobblestones` | Tarmac | `OnAsphalt` | none as a road |
| `Sand` | Gravel | `OnGravel` | none as a road |
| `Rock` | Gravel | `OnGravel` | off the road (Greece Loutraki) |
| `Grass`, `GrassGreece`, `GrassWales`, `GrassFinland` | Gravel | `OnGravel` | off the road (verges, fields) |
| `SnowSweden`, `DeepSnowSweden`, `SnowBankSweden` | Snow | `OnSnow` | Sweden (Fredriksberg) |
| `DeepSnowLivigno` | Snow | `OnSnow` | Livigno |
| `IceLivigno` | Snow | `OnIce` | Livigno |

The co-driver call is the one ACRMG will use for a surface change (not yet; see below).

To choose: a road like the Welsh forest stages → `GravelHard`; like the Greek stages → `GravelFine`; tarmac →
`TarmacSmooth`; a snow road → one of the Swedish snows. The two gravels share one grip curve in the game files (`FC_HardFineGravelGripDebrisCurve`; tarmac has
`FC_TarmacGripDebrisCurve`), so they differ in the other material settings, not in a separate grip curve.

## Stock stages

Share of each surface material in a stage's collision mesh (triangles, the whole mesh, so the terrain beside the
road is included: the grass is mostly off the road):

| Stage | Surface materials |
|---|---|
| Wales — Hafren North | GravelHard 47 %, GrassWales 53 % |
| Wales — Hafren South | GravelHard 42 %, GravelFine 2 %, GrassWales 56 % |
| Greece — Elatia | GravelFine 76 %, TarmacSmooth 3 %, GrassGreece 21 % |
| Greece — Loutraki | GravelFine 53 %, Rock 32 %, GrassGreece 14 % |
| Alsace — Munster | TarmacSmooth 40 %, Grass 60 % |
| Alsace — Saverne | TarmacSmooth 33 %, GravelFine 1 %, Grass 66 % |
| Monte Carlo — Bollène | TarmacSmooth 39 %, GravelFine 60 % |
| Monte Carlo — Sisteron | TarmacSmooth 32 %, GravelFine 2 %, Grass 65 % |
| Sweden — Fredriksberg | SnowBankSweden 43 %, DeepSnowSweden 33 %, SnowSweden 23 % |
| Sweden — Vargåsen | not read yet |

Not used as a surface by any stock stage: `Concrete`, `Cobblestones`, `Sand`, `Metal`, `Kerb`, `Special`. Greece
Elatia's tarmac stretch is `TarmacSmooth`, not `Concrete`. A road-only reading (the material under the stage's
centre line, with the km where it changes) is planned, so the gravel / tarmac split of the road itself can be given
apart from the terrain.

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

`PM_GuardrailMetalHF`, `PM_GuardrailWoodHF`, `PM_DynamicHay`, and `PM_Wall…`: `Basic`, `Bush`, `Cardboard`, `Cloth`,
`Concrete`, `HayBale`, `MetalBigObject`, `MetalGate`, `MetalGuardrail`, `MetalNet`, `MetalPlate`, `MetalPole`,
`PlasticBarrier`, `PlasticCone`, `PlasticPole`, `Rock`, `Tire`, `Wood`, `WoodFence`, `WoodPole`, `WoodSolid`,
`WoodTreeTrunks`.

### Not registered

`PM_Car`, `PM_Detachables`, `PM_Fallback`, `PM_WallSnow` exist as files but are not in the game's surface registry
(`DA_PhysMaterialsMappingCommon`). A stage collider with a material that is not registered crashes the stage load,
so the builder only accepts registered ones.

## Co-driver calls for surface changes

Surface calls are pace-note tokens of the category `RoadDetails` (table `DT_PacenoteTokens_EA`). Each surface has a
plain token and an "on" token:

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

Of all 58 stock pace-note tables (every stage, full and cut versions, both directions), only **Greece Elatia** calls
surfaces, and only with `OnAsphalt` and `OnGravel`. Its gravel is `GravelFine` as a material and is called
`OnGravel`, so "loose gravel" is not simply the call for `GravelFine`. The Swedish snow stages have no surface calls.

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

So the surface token goes on the call just before the change: on a distance call it means "after that distance", on
a corner "from this corner"; the first call can name the starting surface. ACRMG does not call surface changes yet.
The plan is to add them from the stage file's surface changes the same way: `TarmacSmooth` → `OnAsphalt`,
`GravelHard` and `GravelFine` → `OnGravel` (as Elatia does).

See also [Route files](Route-files) (surface placemarks) and [Stage file](Stage-file).
