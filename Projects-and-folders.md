# Projects and folders

The reference, kept in step with the code:
[docs/projects.md](https://github.com/icq4ever/ACRMapGenerator/blob/main/docs/projects.md). This page is the overview.

## The idea

- **A location** is a place in the game's menu ("La Fauge", France). **A project is one location**: one folder, one
  project file, any number of stages.
- **A stage** is one special stage of it (SS1, SS2, ...): a code, a place (its menu name, "Maurines") and **one
  line**. The line is the road, kept in the stage's route file. You draw it on the map along <abbr title="OpenStreetMap: the open world map ACRMG takes roads from">OSM</abbr> roads, or import it
  from a route file (<abbr title="Google Earth's file format for places and lines">KML</abbr>, <abbr title="A zipped KML file">KMZ</abbr>, <abbr title="GPS exchange format: tracks and routes from GPS devices and apps">GPX</abbr>, <abbr title="A JSON format for map shapes">GeoJSON</abbr>), then refine it by hand. The build follows it as it is. Start, splits,
  finish, stop, surface changes and side roads are placed along it.
- **The data is fetched around the line**: <abbr title="Light detection and ranging: a laser scanner, usually flown, that measures the ground and what stands on it as points">LiDAR</abbr> terrain, OSM roads, canopy height, point cloud and aerial imagery,
  kept in the stage's `build/` folder. When the line moves later, data is downloaded again only where it moved more
  than 10 m.
- **The steps** follow the work. Each one uses what the step before made:

```
                      you                                  the app
 1 Route      draw the line, its marks ───── Fetch ───► data around the line, centre line measured on it
 2 Terrain    surfaces and their look,  ◄──────────────  roadside, trees and buildings found in the data
              roadside runs
 3 Pacenotes  change, add, remove calls ◄──────────────  calls computed from the centre line
 4 Menu       images, descriptions, credits
 5 Build                                     ─────────► Stage IR: ground, scenery, road, gates, calls, menu
 6 Install                                   ─────────► the builder makes the ACR mod from the Stage IR
```

| | What | Size |
|---|---|---|
| **What you make** | the project file, each stage's route file and stage file, your pacenote changes, menu images | small: keep it, share it |
| **The results** | each stage's [Stage IR](What-is-a-Stage-IR), which the builder makes the game mod from | about 60 MB a stage; Build makes it again |
| **The cache** | what Fetch and Build download and compute | hundreds of MB a stage; can be deleted, at the cost of downloading it again |

## Where projects are

In the **work folder**'s `Projects` folder. The work folder is by default `ACR Map Generator` in your user folder on
Windows (`%USERPROFILE%\ACR Map Generator`), in `Documents` on Linux and macOS; it will also hold data shared by all
projects. The app's **Settings** shows the work folder and changes it (it moves or copies the projects into the new
one's `Projects`). **Open** starts in the projects folder. A project opened from somewhere else works where it is.

```
ACR Map Generator/              the work folder
  Projects/                     the projects
    la_fauge/
    corsica/
```

From 0.5.0 (before, projects went in the work folder itself): projects still at the top of the work folder are
listed, and the app asks once, when it opens, whether to move them into `Projects`.

## Inside a project

```
la_fauge/                       a project (folder name = location id)
  la_fauge.acrmg                  the project file: location id, menu name, country; author
  logo.png, tile.png              the location's menu images (optional)
  .manifest.json                  what was downloaded, from where and when
  _draw/                          roads for drawing on the map (cache)
  ss1/                            a stage: stage id la_fauge_ss1
    ss1.route.geojson               its route: the line, its marks, its side roads
    ss1.toml                        the stage file: timing, surfaces, side roads, settings (see Stage file)
    ss1.pacenotes.json              its pacenotes changed by hand
    ss1.pacenotes.fast.json         a named version of them
    ss1.art.png                     its menu art (optional)
    build/                          the cache
      terrain/ terrain_fine/          LiDAR terrain: the stage area, and 0.5 m along the line
      terrain_vista/                  25 m terrain ~5 km around (distant scenery)
      roads/ route/ reach/            OSM roads; the line; the line the data was fetched around
      side_candidates/ junctions/     side roads that may be kept, and those kept
      canopy/ pointcloud/ imagery/    canopy height, LiDAR ground intensity, aerial imagery
      centreline/                     the centre line measured on the data: width, profile, LiDAR suggestion
      surface/ package/               made by Build: the road surface; the stage package (optional)
      viewer/ import/                 pictures for the app's map
      manifest.json                   each step's fingerprint: what is out of date
    stage_ir/<IR id>/               the results: the Stage IR
  ss2/
  ...
```

- **A project is a folder** with `<folder name>.acrmg` in it.
- **A stage is a folder** in the project with `<folder name>.toml` in it. Its **stage id** is
  `<project>_<stage>`: `la_fauge/ss1/ss1.toml` is `la_fauge_ss1`. The command line takes it
  (`acr-map-generator build la_fauge_ss1`).
- **Files of a stage start with its name** (`ss1.pacenotes.json`, `ss1.art.png`).
- Names: lowercase letters, digits and `_`. The location's menu name ("La Fauge") gives the project's id
  (`la_fauge`). Leave the country out of the name: it is the project file's `country`, shown by its flag.

## Saving, renaming, deleting

- **Save** (Ctrl+S, one for every step) writes each stage's route file and stage file, the location's name and
  author, and the changes made in Terrain and Pacenotes, which wait until then in a temporary file beside the stage
  file (`<stage>.terrain.~draft.toml`, `<stage>.pacenotes.~draft.json`; still there when the app is closed, shown
  again next time). A route file a project was made from (KML, KMZ, GPX, GeoJSON) is only read. **Export KML** writes
  all the stages as one KML to share.
- **Renaming the location** renames the project folder on the next Save (asked first), and with it the stage ids
  (`la_fauge_ss1` becomes `lozere_2026_ss1`). **Renaming a stage** (SS1 to SS4) moves `ss1/` to `ss4/` with its
  files, data and <abbr title="ACRMG's output: the stage as data (road, terrain, objects), before it is made into a game mod">Stage IRs</abbr>. Nothing is downloaded again.
- **Delete stage** (right-click it in the tree) strikes it through until Save, which puts its folder in the recycle
  bin.

> **A stage already installed in the game** stays there under its old name and is not updated any more: remove it
> there, then build and install it again.

## Moving a project to another computer

Zip its folder and unzip it into the other computer's projects folder (`Projects` in the work folder). To keep the zip small, leave out the stages'
`build/` and `stage_ir/` and the project's `_draw/`: the app makes them again.

## Examples

The repository's `examples/` has projects in this layout:
[`examples/la_fauge/`](https://github.com/icq4ever/ACRMapGenerator/tree/main/examples/la_fauge) (three stages, with
lines refined by hand and pacenote edits) and
[`examples/corsica/`](https://github.com/icq4ever/ACRMapGenerator/tree/main/examples/corsica) (the first stage
driven in the game). Open the folder in the app, or copy it into your projects folder first to keep the original.

See also: [App (GUI)](App), [Route files](Route-files), [Stage file](Stage-file).
