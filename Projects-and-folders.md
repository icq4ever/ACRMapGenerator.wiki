# Projects and folders

A **project** is one location: a Google Earth project with one folder per stage, opened in ACRMG. Everything ACRMG
keeps about it is in three folders of the repository clone, none of them versioned:

| Folder | What | |
|---|---|---|
| `locations/<location>/` | **what you make**: the route file the app saves, the location, one stage file per stage, the pacenotes you changed | small; keep it, share it |
| `out/<location>/stage_ir/<IR id>/` | **the results**: each stage's [Stage IR](What-is-a-Stage-IR), which the builder makes the game mod from | about 60 MB a stage; the build makes it again |
| `data/<stage>/` | **the cache**: what the build downloads (LiDAR, point cloud, aerial imagery, OSM) and computes on the way | hundreds of MB a stage; can be deleted, at the cost of downloading it again |

## The project title is the location

```
Google Earth project "La Fauge"             the KML document's name
  ├─ folder "SS1", description "Maurines"   a stage: its code, and its place (the menu name)
  ├─ folder "SS2"
  └─ folder "SS3"
        │
        ▼
location  "La Fauge" (menu name), id la_fauge   (no country in the name: it is location.toml's country)
  locations/la_fauge/
    la_fauge.acrmg.kml       the route file as the app saves it
    location.toml               the location: id, menu name, country
    ss1.toml  ss2.toml  ss3.toml            the stages: ids la_fauge_ss1, _ss2, _ss3
    ss2.pacenotes.json          SS2's pacenotes changed by hand (more files of a stage start with its name)
  out/la_fauge/stage_ir/la_fauge_ss1/ ...  the Stage IRs
  data/la_fauge_ss1/ ...                       the cache, per stage
```

- The **location id** is the project title in lowercase with `_` (`La Fauge` → `la_fauge`); it names the
  folders. A **stage id** is the location id and the stage code (`la_fauge_ss1`); commands take it
  (`acr-map-generator build la_fauge_ss1`).
- The menu name in the game is `location.toml`'s `name`, the project title. Leave the country out of it
  (`La Fauge`, not `FR La Fauge`): it is `country`, shown by its flag.
- A stage's file is named after its code only (`ss1.toml`): changing its place (Maurines) moves nothing.

## Opening and saving

- **Open** any route file (KML, KMZ, GPX, GeoJSON), wherever it is: it is only read.
- **Save** writes the route file into the project, `locations/<location>/<location>.acrmg.kml`, beside the stage
  files. Save is on for a route file that is not the project's yet, even with nothing changed.
- **Opening the same route file again** opens the saved one (the file line at the top says so), so the edits saved
  before are there.
- **Opening a project by its folder:** `uv run --extra gui acr-map-generator-gui locations/la_fauge`.
- **Build** (step 2) writes the stage files from the route as it is in the app, then builds.

## Renaming a project

Rename the location in the app (step 1, click the location) and Save: the app asks first, then moves
`locations/<old>/` to `locations/<new>/` and with it the stage ids (`la_fauge_ss1` becomes `lozere_2026_ss1`),
their cache in `data/`, their Stage IRs in `out/`, Stage IR ids that were the stage ids, and the saved route file.
Nothing is downloaded again.

> **A stage already installed in the game** stays there under its old name and is not updated any more: remove it
> there, then build and install it again.

**Renaming a stage** (its code, SS1 to SS4) works the same way: `ss1.toml` becomes `ss4.toml` with its `ss1.*` files,
its data, its Stage IR and its names. **Apply** in the location panel saves at once (and asks first when the name
changed).

## Examples

The repository's `examples/` has projects in the same layout:
[`examples/la_fauge/`](https://github.com/icq4ever/ACRMapGenerator/tree/main/examples/la_fauge) (three stages
with a route file, hand-drawn centre line stretches and pacenote edits) and
[`examples/corsica/`](https://github.com/icq4ever/ACRMapGenerator/tree/main/examples/corsica) (the first stage driven
in the game). To use one, copy its folder into `locations/`:

```
cp -r examples/la_fauge locations/        # Windows: xcopy /e /i examples\la_fauge locations\la_fauge
uv run --extra gui acr-map-generator-gui locations/la_fauge
```

The details: [locations/README.md](https://github.com/icq4ever/ACRMapGenerator/blob/main/locations/README.md) and
[examples/README.md](https://github.com/icq4ever/ACRMapGenerator/blob/main/examples/README.md).

See also: [App (GUI)](App), [Route files](Route-files), [Stage file](Stage-file).
