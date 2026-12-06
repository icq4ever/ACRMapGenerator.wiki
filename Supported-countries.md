# Supported countries

What ACRMG uses where, on `main` (2026-12-06; in the next release after 0.4.0). A stage gets each kind of data from
its country's own open data where ACRMG has a source for it, and from a worldwide one elsewhere. Roads come from
OpenStreetMap everywhere.

| Where | Terrain | Trees (canopy height) | Point cloud | Aerial imagery (ground colour, map) |
|---|---|---|---|---|
| France (incl. Corsica) | IGN LiDAR HD, 0.5 m | IGN LiDAR HD, 0.5 m | IGN LiDAR HD | IGN BD ORTHO, 20 cm |
| Wales | Welsh Government LiDAR, 1 m | Welsh Government LiDAR, 1 m | — | Sentinel-2, 10 m (no open aerial imagery) |
| Switzerland | Copernicus, 30 m | — | — | swisstopo SWISSIMAGE, 10 cm |
| Austria | Copernicus, 30 m | — | — | basemap.at, 30 cm |
| Spain | Copernicus, 30 m | — | — | IGN PNOA, 25 cm |
| Czechia | Copernicus, 30 m | — | — | ČÚZK, 25 cm |
| Estonia | Copernicus, 30 m | — | — | Maa- ja Ruumiamet, 40 cm |
| USA (not Alaska) | Copernicus, 30 m | — | — | USGS (NAIP), about 1–2 m |
| Japan | Copernicus, 30 m | — | — | GSI, 20–50 cm |
| Québec | Copernicus, 30 m | — | — | MRNF, 25 cm |
| Elsewhere | Copernicus, 30 m | — | — | Sentinel-2, 10 m |

## What the worldwide data means for a stage

- **Terrain from Copernicus (30 m)** is a surface model: under trees it gives the tree tops, so a forest road comes
  out too high, and the road's shape is coarse. It lets you try a stage anywhere; a country's own LiDAR is needed
  for a good one.
- **No trees data:** side roads are trimmed by sight distance alone, not where trees close them in.
- **No point cloud:** the road's centre line and width are measured from the terrain alone, not from the LiDAR
  points.
- **Sentinel-2 imagery (10 m)** colours the ground and the map, but at 10 m a pixel the road itself does not show.

## Aerial imagery notes

- **Québec:** the tile service names no licence of its own; it is used on the CC BY 4.0 licence of the same
  imagery's dataset, still to be confirmed with the MRNF.
- **Estonia:** the agency said it may lower the resolution or ask for a login later.
- **A country's server is down during Fetch:** the stage gets Sentinel-2 instead, with a warning. The next build or
  Update tries the country's server again; the app checks it in the background when the project opens and when the
  stage is selected, and Fetch turns orange once it answers.
- **Near a border:** a stage gets the data of the country its centre is in (borders from Natural Earth, about 1 km
  off). A stage right on a border can name its source in its stage file, see
  [docs/data-sources.md](https://github.com/icq4ever/ACRMapGenerator/blob/main/docs/data-sources.md#aerial-imagery).
- Each source's licence, the attribution a built stage carries, and how a country is added:
  [docs/data-sources.md, "Aerial imagery"](https://github.com/icq4ever/ACRMapGenerator/blob/main/docs/data-sources.md#aerial-imagery).

## More countries

Other countries' terrain, trees and imagery are being added one at a time:
[#38](https://github.com/icq4ever/ACRMapGenerator/issues/38). What each country publishes, and whether it is open
enough: [Open data by country](Open-data-by-country).

See also: [App (GUI)](App), [Projects and folders](Projects-and-folders).
