# Projects and folders

**English** | [한국어](Projects-and-folders-ko)

The reference, kept in step with the code: [docs/projects.md](https://github.com/icq4ever/ACRMapGenerator/blob/main/docs/projects.md). This page is the overview.

## The idea

- **A location** is a place in the game's menu ("La Fauge", France). **A project is one location**: one folder, one project file, any number of stages.
- **A stage** is one special stage of it (SS1, SS2, ...): a code, a place (its menu name, "Maurines") and **one line**. The line is the road, kept in the stage's route file. You draw it on the map along <abbr title="OpenStreetMap: the open world map ACRMG takes roads from">OSM</abbr> roads, or import it from a route file (<abbr title="Google Earth's file format for places and lines">KML</abbr>, <abbr title="A zipped KML file">KMZ</abbr>, <abbr title="GPS exchange format: tracks and routes from GPS devices and apps">GPX</abbr>, <abbr title="A JSON format for map shapes">GeoJSON</abbr>), then refine it by hand. The build follows it as it is. Start, splits, finish, stop, surface changes and side roads are placed along it.
- **The data is fetched around the line**: <abbr title="Light detection and ranging: a laser scanner, usually flown, that measures the ground and what stands on it as points">LiDAR</abbr> terrain, OSM roads, canopy height, point cloud and aerial imagery, kept in the stage's `build/` folder. When the line moves later, data is downloaded again only where it moved more than 10 m.
- **The steps** follow the work. Each one uses what the step before made:

```
                      you                                  the app
 1 Route      draw the line, its marks ───── Fetch ───► data around the line, centre line measured on it
 2 Terrain    surfaces and their look,  ◄──────────────  roadside, trees and buildings found in the data
              roadside runs
 3 Props      move, add, remove props   ◄──────────────  guardrails, rally-day signs, tape, spectators placed by rules
 4 Pacenotes  change, add, remove calls ◄──────────────  calls computed from the centre line
 5 Cameras    move, lock, turn off      ◄──────────────  replay cameras placed where they see the car
 6 Build                                     ─────────► Stage IR: ground, scenery, road, gates, calls, cameras, menu
 7 Menu       pictures, logo, rally plates ◄───────────  what the game's menu will show, from the Stage IRs
 8 Install                                   ─────────► the builder makes the ACR mod from the Stage IR
```

### What it makes: four things

| | What it is | Made by | Size | Shared? |
|---|---|---|---|---|
| **1. The stage's design** (the project) | what you make: the line, timing, surfaces, side roads, the roadside's look, props, pacenotes, cameras, menu pictures and logo (the project file, each stage's route file, stage file and pacenotes file, the images) | you, steps 1 to 5 and 7, kept by Save | small | yes: Settings, Export this project makes one zip; whoever opens it fetches and builds it again |
| **2. The downloaded data** (the cache) | the open data fetched around each line (LiDAR, canopy, aerial imagery, OSM roads) and what is computed from it | Fetch and Build | hundreds of MB a stage | no: anyone can download it again; can be deleted, at the cost of downloading it again |
| **3. The [Stage IR](What-is-a-Stage-IR)** (the build's result) | the stage as data: ground, road, scenery, gates, calls, menu, with the data's attribution and the tool's credit; no game files in it | Build (step 6) | about 60 to 100 MB a stage | it makes the same stage on any PC with the game |
| **4. The stage mod** (the files installed) | the files the game loads (`zz_acrmg_*`), made from the Stage IR by the builder with your own copy of the game, so they hold the game's assets too | Install (step 8) | | what players drive; how it may be shared is governed by the game's terms too |

## Where projects are

In the **work folder**'s `Projects` folder. The work folder is by default `ACR Map Generator` in your user folder on Windows (`%USERPROFILE%\ACR Map Generator`), in `Documents` on Linux and macOS; it will also hold data shared by all projects. The app's **Settings** shows the work folder and changes it (it moves or copies the projects into the new one's `Projects`). **Open** starts in the projects folder. A project opened from somewhere else works where it is.

```
ACR Map Generator/              the work folder
  Projects/                     the projects
    la_fauge/
```

From 0.5.0 (before, projects went in the work folder itself): projects still at the top of the work folder are listed, and the app asks once, when it opens, whether to move them into `Projects`.

## Inside a project

```
la_fauge/                       a project (folder name = location id)
  la_fauge.acrmg                  the project file: location id, menu name, country; author
  logo.png, tile.png              the location's own logo and menu tile (optional, 7 · Menu)
  .manifest.json                  what was downloaded, from where and when
  _cache/                         what the stages share and the app can make again (cache):
    lidar/                          the LiDAR point cloud files the stages downloaded
    draw/                           roads for drawing on the map
  ss1/                            a stage: stage id la_fauge_ss1
    ss1.route.geojson               its route: the line, its marks, its side roads
    ss1.toml                        the stage file: timing, surfaces, side roads, settings (see Stage file)
    ss1.pacenotes.json              its pacenotes changed by hand: each version, and the note before the stage
    ss1.pacenotes.~draft.json       the changes not saved yet (gone on Save)
    ss1.art.png                     its own menu picture (optional, 7 · Menu)
    build/                          the cache
      terrain/ terrain_fine/          LiDAR terrain: the stage area, and 0.5 m along the line
      terrain_vista/                  25 m terrain ~5 km around (distant scenery)
      roads/ route/ reach/            OSM roads; the line; the line the data was fetched around
      side_candidates/ junctions/     side roads that may be kept, and those kept
      canopy/ pointcloud/ imagery/    canopy height, LiDAR ground intensity, aerial imagery
      landuse/ ground_classes/        the land cover map (France, Estonia; Spain from the next release); the ground's classes
      scenery/                        the trees and buildings found in the point cloud
      centreline/                     the centre line measured on the data: width, profile, LiDAR suggestion
      surface/ package/               made by Build: the road surface; the stage package (optional)
      viewer/ import/                 pictures for the app's map
      manifest.json                   each step's fingerprint: what is out of date
    stage_ir/<IR id>/               the results: the Stage IR
  ss2/
  ...
```

- **A project is a folder** with `<folder name>.acrmg` in it.
- **A stage is a folder** in the project with `<folder name>.toml` in it. Its **stage id** is `<project>_<stage>`: `la_fauge/ss1/ss1.toml` is `la_fauge_ss1`. The command line takes it (`acr-map-generator build la_fauge_ss1`).
- **Files of a stage start with its name** (`ss1.pacenotes.json`, `ss1.art.png`).
- Names: lowercase letters, digits and `_`. The location's menu name ("La Fauge") gives the project's id (`la_fauge`). Leave the country out of the name: it is the project file's `country`, shown by its flag.

## Saving, renaming, deleting

- **Save** (Ctrl+S, one for every step) writes each stage's route file and stage file, the location's name and author, and the changes made in Terrain, Props, Pacenotes and Cameras, which wait until then in a temporary file beside the stage file (`<stage>.terrain.~draft.toml`, `<stage>.pacenotes.~draft.json`; still there when the app is closed, shown again next time). The menu's pictures, the logo and the door plate (7 · Menu) wait for Save too. A route file a project was made from (KML, KMZ, GPX, GeoJSON) is only read. **Export KML** writes all the stages as one KMZ to share (Google My Maps, Google Earth), with the icons of a rally's stage maps; a plain KML can still be chosen.
- **Renaming the location** renames the project folder on the next Save (asked first), and with it the stage ids (`la_fauge_ss1` becomes `lozere_2026_ss1`). **Renaming a stage** (SS1 to SS4) moves `ss1/` to `ss4/` with its files, data and <abbr title="ACRMG's output: the stage as data (road, terrain, objects), before it is made into a game mod">Stage IRs</abbr>. Nothing is downloaded again.
- **Delete stage** (right-click it in the tree) strikes it through until Save, which puts its folder in the recycle bin.

> **A stage already installed in the game** stays there under its old name and is not updated any more: remove it there, then build and install it again.

## Moving a project to another computer

Zip its folder and unzip it into the other computer's projects folder (`Projects` in the work folder). To keep the zip small, leave out the stages' `build/` and `stage_ir/` and the project's `_cache/`: the app makes them again.

## Examples

The repository's `examples/` has La Fauge as a zip, [`examples/la_fauge.zip`](https://github.com/icq4ever/ACRMapGenerator/tree/main/examples) (as Export this project makes it): four stages with their pacenotes (SS1 a test of the extremes, with hard gravel in the middle; SS2 worked on in detail; SS3 and SS4 not yet). Unzip it into your projects folder and open `la_fauge.acrmg`. The installed app has it too, in its `_internal\examples` folder.

See also: [App (GUI)](App), [Route files](Route-files), [Stage file](Stage-file).
