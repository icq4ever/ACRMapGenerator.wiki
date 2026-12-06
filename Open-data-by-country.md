# Open data by country

ACRMG builds stages only from open data. This page lists, per country, the national data a stage needs: **terrain** (elevation), **trees** (canopy height) and **ground imagery** (orthophotos). Roads come from OpenStreetMap everywhere.

Last checked: 2026-11 (aerial imagery licences, the UK and Ireland, how each dataset is obtained: 2026-12). Sources are the publishers' own pages. *Unconfirmed* means it could not be confirmed from an official source. Always check the licence page again before writing a provider.

## What ACRMG uses

What ACRMG uses where now, on `main` (2026-12-06; in the next release after 0.4.0). A stage gets each kind of data from
its country's own open data where ACRMG has a source for it, and from a worldwide one elsewhere.

| Where | Terrain | Trees (canopy height) | Point cloud | Aerial imagery (ground colour, map) |
|---|---|---|---|---|
| Austria | Copernicus, 30 m | — | — | basemap.at, 30 cm |
| Czechia | Copernicus, 30 m | — | — | ČÚZK, 25 cm |
| Estonia | Copernicus, 30 m | — | — | Maa- ja Ruumiamet, 40 cm |
| France (incl. Corsica) | IGN <abbr title="Light detection and ranging: a laser scanner, usually flown, that measures the ground and what stands on it as points">LiDAR</abbr> HD, 0.5 m | IGN LiDAR HD, 0.5 m | IGN LiDAR HD | IGN BD ORTHO, 20 cm |
| Spain | Copernicus, 30 m | — | — | IGN PNOA, 25 cm |
| Switzerland | Copernicus, 30 m | — | — | swisstopo SWISSIMAGE, 10 cm |
| UK: Wales | Welsh Government LiDAR, 1 m | Welsh Government LiDAR, 1 m | — | Sentinel-2, 10 m (no open aerial imagery) |
| Canada: Québec | Copernicus, 30 m | — | — | MRNF, 25 cm |
| USA (not Alaska) | Copernicus, 30 m | — | — | USGS (NAIP), about 1–2 m |
| Japan | Copernicus, 30 m | — | — | GSI, 20–50 cm |
| Elsewhere | Copernicus, 30 m | — | — | Sentinel-2, 10 m |

### What the worldwide data means for a stage

- **Terrain from Copernicus (30 m)** is a surface model: under trees it gives the tree tops, so a forest road comes
  out too high, and the road's shape is coarse. It lets you try a stage anywhere; a country's own LiDAR is needed
  for a good one.
- **No trees data:** side roads are trimmed by sight distance alone, not where trees close them in.
- **No point cloud:** the road's centre line and width are measured from the terrain alone, not from the LiDAR
  points.
- **Sentinel-2 imagery (10 m)** colours the ground and the map, but at 10 m a pixel the road itself does not show.

### Aerial imagery notes

- **Québec:** the tile service names no licence of its own; it is used on the CC BY 4.0 licence of the same
  imagery's dataset, still to be confirmed with the MRNF.
- **Estonia:** from the board's <abbr title="Web Map Tile Service: a server that hands out pre-cut map tiles by zoom and number">WMTS</abbr>; its <abbr title="Web Map Service: a server that draws a picture of any area on request">WMS</abbr> prints the board's name over the picture. A built stage's credit
  carries the day of Fetch, as the licence asks. The agency said it may lower the resolution or ask for a login
  later.
- **A country's server is down during Fetch:** the stage gets Sentinel-2 instead, with a warning. The next build or
  Update tries the country's server again; the app checks it in the background when the project opens and when the
  stage is selected, and Fetch turns orange once it answers.
- **Near a border:** a stage gets the data of the country its centre is in (borders from Natural Earth, about 1 km
  off). A stage right on a border can name its source in its stage file, see
  [docs/data-sources.md](https://github.com/icq4ever/ACRMapGenerator/blob/main/docs/data-sources.md#aerial-imagery).
- Each source's licence, the attribution a built stage carries, and how a country is added:
  [docs/data-sources.md, "Aerial imagery"](https://github.com/icq4ever/ACRMapGenerator/blob/main/docs/data-sources.md#aerial-imagery).

Other countries are being added one at a time: [#38](https://github.com/icq4ever/ACRMapGenerator/issues/38).

## What each country publishes

ACRMG column:

- **supported**: a provider exists in ACRMG. **imagery supported**: its aerial imagery is used, its terrain not yet.
- **ready**: terrain and licence are fine for CC BY-SA stages; ACRMG has no provider for it yet.
- **limited**: something is missing, restricted or needs registration (see notes).
- **no**: no open terrain data good enough for road detail.

### Europe

| Country | Terrain | Trees | Imagery | Licence | ACRMG |
|---|---|---|---|---|---|
| Austria | [BEV](https://www.bev.gv.at/) ALS <abbr title="Digital terrain model: height of the bare ground, without trees or buildings">DTM</abbr> 1 m | ALS <abbr title="Digital surface model: height of the top surface, trees and buildings included">DSM</abbr> − <abbr title="Digital terrain model: height of the bare ground, without trees or buildings">DTM</abbr> | basemap.at 30 cm | CC BY 4.0 | imagery supported; terrain ready |
| Croatia | DGU <abbr title="Digital relief model (Czech, Croatian): DTM">DMR</abbr> is paid | — | <abbr title="Web Map Service: a server that draws a picture of any area on request">WMS</abbr> only | — | no |
| Czechia | [ČÚZK](https://cuzk.gov.cz/) <abbr title="Digital relief model (Czech, Croatian): DTM">DMR</abbr> 5G | <abbr title="Digitální model povrchu (Czech): DSM">DMP</abbr> 1G − <abbr title="Digital relief model (Czech, Croatian): DTM">DMR</abbr> | Ortofoto 20 cm | CC BY 4.0 | imagery supported; terrain ready |
| Estonia | [Maa- ja Ruumiamet](https://geoportaal.maaruum.ee/) <abbr title="Digital terrain model: height of the bare ground, without trees or buildings">DTM</abbr> 1 m, LiDAR | Forest height 4 m, <abbr title="Normalised DSM: height above the ground (DSM − DTM), i.e. trees and buildings">nDSM</abbr> 1 m | Ortho (privacy limits possible) | MaRu open data licence (not CC; link the licence text) | imagery supported; terrain ready |
| Finland | [MML](https://www.maanmittauslaitos.fi/en/node/13295) <abbr title="Digital terrain model: height of the bare ground, without trees or buildings">DTM</abbr> 2 m, sparse point cloud | Metsäkeskus <abbr title="Canopy height model: height of the trees above the ground">CHM</abbr> (being reworked) | MML ortho | CC BY 4.0 | ready |
| France | [LiDAR HD](https://geoservices.ign.fr/lidarhd) <abbr title="Modèle numérique de terrain (French): DTM">MNT</abbr> 0.5 m, point cloud | <abbr title="Modèle numérique de hauteur (French): height of trees and buildings above the ground">MNH</abbr> canopy height 0.5 m | BD ORTHO 20 cm | Etalab Licence Ouverte 2.0 | supported |
| Greece | Ktimatologio <abbr title="Digital elevation model: a grid of heights (usually of the bare ground)">DEM</abbr>, licence unconfirmed | — | unconfirmed | unconfirmed | no (to check) |
| Ireland | [GSI Open Topographic LiDAR](https://www.gsi.ie/) 1–2 m, patchy (national roads, towns, SE coast) | rarely (few DSMs) | Tailte Éireann ortho is not open | CC BY 4.0 (attribution per tile: GSI / OPW / TII) | limited (patchy) |
| Italy: Sardinia | [Sardegna Geoportale](https://www.sardegnageoportale.it/) <abbr title="Digital terrain model: height of the bare ground, without trees or buildings">DTM</abbr> 1 m, coast and towns only | unconfirmed | not open | CC BY 4.0 | limited |
| Latvia | [LĢIA](https://www.lgia.gov.lv/en/atvertie-dati) LiDAR point cloud (<abbr title="Digital terrain model: height of the bare ground, without trees or buildings">DTM</abbr> only 20 m) | from point cloud | Ortho 25 cm | CC BY 4.0 | limited (point cloud needed) |
| Norway | [Kartverket](https://hoydedata.no/) DTM1 1 m | DOM1 − DTM1 | not openly downloadable | CC BY 4.0 (<abbr title="Digital terrain model: height of the bare ground, without trees or buildings">DTM</abbr>) | ready (no imagery) |
| Poland | [GUGiK](https://www.geoportal.gov.pl/) <abbr title="Numeryczny model terenu (Polish): DTM">NMT</abbr> 1 m, LiDAR | <abbr title="Numeryczny model pokrycia terenu (Polish): DSM">NMPT</abbr> − <abbr title="Numeryczny model terenu (Polish): DTM">NMT</abbr> | Ortho 5–25 cm | free use, no named licence | ready |
| Portugal | [DGT](https://cdd.dgterritorio.gov.pt/) <abbr title="Modelo digital del terreno (Spanish, Portuguese): DTM">MDT</abbr> 0.5 m, LiDAR | <abbr title="Modelo digital de superficie (Spanish, Portuguese): DSM">MDS</abbr> − <abbr title="Modelo digital del terreno (Spanish, Portuguese): DTM">MDT</abbr> | licence unconfirmed | CC BY 4.0 | ready |
| Spain | [PNOA-LiDAR](https://centrodedescargas.cnig.es/) <abbr title="Modelo digital del terreno (Spanish, Portuguese): DTM">MDT</abbr> 2 m, point cloud | <abbr title="Digital surface model: height of the top surface, trees and buildings included">DSM</abbr> − <abbr title="Digital terrain model: height of the bare ground, without trees or buildings">DTM</abbr> | PNOA 25 cm | CC BY 4.0 (fixed attribution wording) | imagery supported; terrain ready |
| Spain: Catalonia | [ICGC](https://www.icgc.cat/) <abbr title="Digital terrain model: height of the bare ground, without trees or buildings">DTM</abbr> 0.5 m, LiDAR | <abbr title="Digital surface model: height of the top surface, trees and buildings included">DSM</abbr> − <abbr title="Digital terrain model: height of the bare ground, without trees or buildings">DTM</abbr> | ICGC ortho | CC BY 4.0 | ready |
| Sweden | [Lantmäteriet](https://api.lantmateriet.se/stac-hojd/v1/) grid 1+ 1 m, LiDAR | point cloud − <abbr title="Digital terrain model: height of the bare ground, without trees or buildings">DTM</abbr> | not open | CC BY 4.0 / CC0 (Geotorget account needed) | limited |
| Switzerland | [swisstopo](https://www.swisstopo.admin.ch/) swissALTI3D 0.5 m, swissSURFACE3D point cloud | swissSURFACE3D raster − <abbr title="Digital terrain model: height of the bare ground, without trees or buildings">DTM</abbr> | SWISSIMAGE 10 cm | swisstopo free geodata (OGD) | imagery supported; terrain ready |
| UK: England | [EA LIDAR Composite DTM](https://environment.data.gov.uk/) 1 m (~99%), point cloud (5 km zips) | EA Vegetation Object Model 1 m, or first-return <abbr title="Digital surface model: height of the top surface, trees and buildings included">DSM</abbr> − <abbr title="Digital terrain model: height of the bare ground, without trees or buildings">DTM</abbr> | Vertical Aerial Photography: <abbr title="Open Government Licence (UK): free use, commercial included, with attribution">OGL</abbr> but patchy (flood/coast projects), <abbr title="A compressed format for large aerial photos; needs special software">ECW</abbr> zips, no tile service; APGB and OS not open | <abbr title="Open Government Licence (UK): free use, commercial included, with attribution">OGL</abbr> v3 | ready (<abbr title="Web Coverage Service: a server that returns raw data (e.g. heights) for any area">WCS</abbr> rate-limited: needs throttling) |
| UK: Northern Ireland | [OSNI](https://www.opendatani.gov.uk/) 10 m <abbr title="Digital terrain model: height of the bare ground, without trees or buildings">DTM</abbr>, all of NI; 1 m LiDAR on ~14% (river basins) | <abbr title="Digital surface model: height of the top surface, trees and buildings included">DSM</abbr> − <abbr title="Digital terrain model: height of the bare ground, without trees or buildings">DTM</abbr> on the 1 m patches | LPS ortho is paid; DAERA 10 cm coastal strip only (<abbr title="Open Government Licence (UK): free use, commercial included, with attribution">OGL</abbr>, tiles) | <abbr title="Open Government Licence (UK): free use, commercial included, with attribution">OGL</abbr> v3 | limited (10 m) |
| UK: Scotland | [Scottish Remote Sensing Portal](https://remotesensingdata.gov.scot/) 0.5–1 m, patchy (national survey 2025–27 in progress), COGs on a public <abbr title="Amazon's cloud file storage; files there can be read over the web">S3</abbr> bucket | <abbr title="Digital surface model: height of the top surface, trees and buildings included">DSM</abbr> − <abbr title="Digital terrain model: height of the bare ground, without trees or buildings">DTM</abbr> | none open | <abbr title="Open Government Licence (UK): free use, commercial included, with attribution">OGL</abbr> v3 (Phase 2 point cloud: non-commercial) | ready |
| UK: Wales | [Welsh Government LiDAR](https://datamap.gov.wales/) <abbr title="Digital terrain model: height of the bare ground, without trees or buildings">DTM</abbr> 1 m | <abbr title="Digital surface model: height of the top surface, trees and buildings included">DSM</abbr> − <abbr title="Digital terrain model: height of the bare ground, without trees or buildings">DTM</abbr> 1 m | none open (APGB is internal use) | Open Government Licence v3.0 | supported (imagery: Sentinel-2) |

### North America

| Country | Terrain | Trees | Imagery | Licence | ACRMG |
|---|---|---|---|---|---|
| Canada: Québec | [NRCan HRDEM](https://open.canada.ca/) 1 m; Québec <abbr title="Modèle numérique de terrain (French): DTM">MNT</abbr> ~1 m | Québec MHC canopy height ~1 m | MRNF 25 cm (licence unconfirmed) | OGL-Canada 2.0; CC BY 4.0 | imagery supported; terrain ready |
| USA | [USGS 3DEP](https://www.usgs.gov/3d-elevation-program) 1 m (where flown), 10 m everywhere, point cloud | 3DEP height above ground 2 m | USGS / NAIP | public domain | imagery supported; terrain ready |

### Asia and Oceania

| Country | Terrain | Trees | Imagery | Licence | ACRMG |
|---|---|---|---|---|---|
| Japan | [GSI](https://maps.gsi.go.jp/development/ichiran.html) <abbr title="Digital elevation model: a grid of heights (usually of the bare ground)">DEM</abbr> 1 m (partial), 5 m, 10 m | none (Shizuoka: from its point cloud) | GSI photo tiles | PDL 1.0; Survey Act approval may apply | imagery supported; terrain limited |
| New Zealand | [LINZ](https://data.linz.govt.nz/) <abbr title="Digital elevation model: a grid of heights (usually of the bare ground)">DEM</abbr> 1 m, <abbr title="Digital surface model: height of the top surface, trees and buildings included">DSM</abbr>, LiDAR (per region) | <abbr title="Digital surface model: height of the top surface, trees and buildings included">DSM</abbr> − <abbr title="Digital elevation model: a grid of heights (usually of the bare ground)">DEM</abbr> | Aerial imagery | CC BY 4.0 | ready |

### Elsewhere

Copernicus <abbr title="Digital elevation model: a grid of heights (usually of the bare ground)">DEM</abbr> GLO-30 (30 m surface model) and Sentinel-2 imagery (10 m), under the Copernicus licences: ACRMG's
fallback everywhere, too coarse for road detail.

## How each dataset is obtained

Checked 2026-12-06 by sending requests to the endpoints (from Korea; a few European hosts did not answer from there,
marked *unconfirmed*). For each dataset:

- **auto**: an app can fetch just a stage's area itself, with no account (map tiles, a Cloud Optimized <abbr title="A TIFF image with map coordinates, for heights or imagery">GeoTIFF</abbr>, <abbr title="Web Coverage Service: a server that returns raw data (e.g. heights) for any area">WCS</abbr>, a
  catalogue or index with direct file links).
- **key**: the same, once the user has a free account or API key.
- **by hand**: only through a portal (log in, click through, big zip bundles): the user downloads the files.
- **not open**: paid, restricted, or no licence for this use. **—**: nothing published.

### Europe

| Country | Terrain | Trees | Point cloud | Aerial imagery |
|---|---|---|---|---|
| Austria | auto (<abbr title="Cloud Optimized GeoTIFF: a GeoTIFF laid out so an app can read just one area over the web">COG</abbr>, 50 km tiles) | auto (<abbr title="Digital surface model: height of the top surface, trees and buildings included">DSM</abbr> − <abbr title="Digital terrain model: height of the bare ground, without trees or buildings">DTM</abbr>) | not open (federal) | auto (basemap.at) |
| Croatia | not open | not open | not open | auto (<abbr title="Web Map Service: a server that draws a picture of any area on request">WMS</abbr>, licence to check) |
| Czechia | auto (ImageServer, 2 m) | auto (<abbr title="Digitální model povrchu (Czech): DSM">DMP</abbr> 1G − <abbr title="Digital relief model (Czech, Croatian): DTM">DMR</abbr> 5G) | auto (Atom index → zip per sheet; ground and surface points) | auto (tiles) |
| Estonia | auto (geoportal file links per 5 km sheet) | auto (<abbr title="Normalised DSM: height above the ground (DSM − DTM), i.e. trees and buildings">nDSM</abbr> 1 m per 1 km sheet) | auto (<abbr title="Compressed LAS: a LiDAR point cloud file">LAZ</abbr> per 1 km sheet, not <abbr title="Cloud Optimized Point Cloud: a LAZ file laid out so an app can read just one area over the web">COPC</abbr>) | auto (<abbr title="Web Map Tile Service: a server that hands out pre-cut map tiles by zoom and number">WMTS</abbr>) |
| Finland | key (MML <abbr title="Web Coverage Service: a server that returns raw data (e.g. heights) for any area">WCS</abbr>) | auto (Metsäkeskus <abbr title="Canopy height model: height of the trees above the ground">CHM</abbr> 1 m, 6 km sheets) | key or by hand (0.5 pt/m²); 5 pt/m² not open | key (MML <abbr title="Web Map Tile Service: a server that hands out pre-cut map tiles by zoom and number">WMTS</abbr>) |
| France | auto (WMS-R, raw heights) | auto (WMS-R) | auto (<abbr title="Cloud Optimized Point Cloud: a LAZ file laid out so an app can read just one area over the web">COPC</abbr> tiles from a <abbr title="Web Feature Service: a server that returns map features, e.g. a tile index with download links">WFS</abbr> index) | auto (<abbr title="Web Map Tile Service: a server that hands out pre-cut map tiles by zoom and number">WMTS</abbr>) |
| Greece | not open (unclear) | — | — | view only (no licence stated) |
| Ireland | auto (tile index → 2 km GeoTIFFs in 7z/zip; patchy) | — | — | not open |
| Italy: Sardinia | view only (MASE <abbr title="Web Map Service: a server that draws a picture of any area on request">WMS</abbr>); by hand (regional 1 m, licence conflicting); auto 20 m national | — | not open | not open |
| Latvia | by hand (20 m only); 1 m not open | from the point cloud | auto (published URL list → 1 km <abbr title="The standard file format for LiDAR point clouds">LAS</abbr>) | auto but heavy (315 MB sheets, 2016–18); newer not open |
| Norway | auto (<abbr title="Web Coverage Service: a server that returns raw data (e.g. heights) for any area">WCS</abbr> 1 m) | auto (<abbr title="Digital overflatemodell (Norwegian): DSM">DOM</abbr> <abbr title="Web Coverage Service: a server that returns raw data (e.g. heights) for any area">WCS</abbr> − <abbr title="Digital terrain model: height of the bare ground, without trees or buildings">DTM</abbr>) | by hand (hoydedata.no export) | not open |
| Poland | auto (<abbr title="Web Coverage Service: a server that returns raw data (e.g. heights) for any area">WCS</abbr>; <abbr title="Web Feature Service: a server that returns map features, e.g. a tile index with download links">WFS</abbr> index) *unconfirmed* | auto (<abbr title="Numeryczny model pokrycia terenu (Polish): DSM">NMPT</abbr> <abbr title="Web Coverage Service: a server that returns raw data (e.g. heights) for any area">WCS</abbr>) *unconfirmed* | auto (<abbr title="Web Feature Service: a server that returns map features, e.g. a tile index with download links">WFS</abbr> index → <abbr title="Compressed LAS: a LiDAR point cloud file">LAZ</abbr>) | auto (<abbr title="Web Map Tile Service: a server that hands out pre-cut map tiles by zoom and number">WMTS</abbr>) |
| Portugal | by hand (free account; the 1 km tiles can be listed automatically) | by hand (same) | by hand (same) | auto (<abbr title="Web Map Service: a server that draws a picture of any area on request">WMS</abbr>) *unconfirmed* |
| Spain | auto 5 m (<abbr title="Web Coverage Service: a server that returns raw data (e.g. heights) for any area">WCS</abbr>); by hand 0.5–2 m (CNIG) | by hand (<abbr title="Modelo digital de superficie (Spanish, Portuguese): DSM">MDS</abbr>, CNIG) | by hand (CNIG <abbr title="Compressed LAS: a LiDAR point cloud file">LAZ</abbr>, 2 km) | auto (PNOA tiles) |
| Spain: Catalonia | auto (one <abbr title="Cloud Optimized GeoTIFF: a GeoTIFF laid out so an app can read just one area over the web">COG</abbr>, 0.5 m) | auto (<abbr title="Digital surface model: height of the top surface, trees and buildings included">DSM</abbr> <abbr title="Cloud Optimized GeoTIFF: a GeoTIFF laid out so an app can read just one area over the web">COG</abbr> − <abbr title="Digital terrain model: height of the bare ground, without trees or buildings">DTM</abbr>; the ready canopy layer is closed) | auto (index → 1 km <abbr title="Compressed LAS: a LiDAR point cloud file">LAZ</abbr>) | auto (<abbr title="Web Map Service: a server that draws a picture of any area on request">WMS</abbr>/WMTS, 25 cm) |
| Sweden | key (Geotorget; <abbr title="SpatioTemporal Asset Catalog: a catalogue of data files, searchable by area and date">STAC</abbr> → <abbr title="Cloud Optimized GeoTIFF: a GeoTIFF laid out so an app can read just one area over the web">COG</abbr>) | key (from the point cloud); <abbr title="Digital surface model: height of the top surface, trees and buildings included">DSM</abbr> likely not open | key (<abbr title="Cloud Optimized Point Cloud: a LAZ file laid out so an app can read just one area over the web">COPC</abbr>) | key (<abbr title="Cloud Optimized GeoTIFF: a GeoTIFF laid out so an app can read just one area over the web">COG</abbr>) |
| Switzerland | auto (<abbr title="SpatioTemporal Asset Catalog: a catalogue of data files, searchable by area and date">STAC</abbr> → <abbr title="Cloud Optimized GeoTIFF: a GeoTIFF laid out so an app can read just one area over the web">COG</abbr>) | auto (swissSURFACE3D raster − <abbr title="Digital terrain model: height of the bare ground, without trees or buildings">DTM</abbr>) | auto (<abbr title="SpatioTemporal Asset Catalog: a catalogue of data files, searchable by area and date">STAC</abbr> → 1 km las.zip) | auto (<abbr title="Web Map Tile Service: a server that hands out pre-cut map tiles by zoom and number">WMTS</abbr>) |
| UK: England | auto (<abbr title="Web Coverage Service: a server that returns raw data (e.g. heights) for any area">WCS</abbr>; rate-limited) | auto (Vegetation Object Model <abbr title="Web Coverage Service: a server that returns raw data (e.g. heights) for any area">WCS</abbr>) | by hand (5 km zips; <abbr title="Web Feature Service: a server that returns map features, e.g. a tile index with download links">WFS</abbr> index) | not open (EA photos: by hand, patchy) |
| UK: Northern Ireland | by hand (10 m: one 200 MB zip; 1 m: zips per river basin) | by hand (1 m patches) | — | auto on the coast only (DAERA tiles) |
| UK: Scotland | auto (COGs on <abbr title="Amazon's cloud file storage; files there can be read over the web">S3</abbr>; patchy) | auto (<abbr title="Digital surface model: height of the top surface, trees and buildings included">DSM</abbr> COGs) | auto (<abbr title="Compressed LAS: a LiDAR point cloud file">LAZ</abbr> on <abbr title="Amazon's cloud file storage; files there can be read over the web">S3</abbr>; Phase 2 is non-commercial) | — |
| UK: Wales | auto (one <abbr title="Cloud Optimized GeoTIFF: a GeoTIFF laid out so an app can read just one area over the web">COG</abbr> for Wales) | auto (<abbr title="Digital surface model: height of the top surface, trees and buildings included">DSM</abbr> <abbr title="Cloud Optimized GeoTIFF: a GeoTIFF laid out so an app can read just one area over the web">COG</abbr>) | — | not open |

### North America

| Country | Terrain | Trees | Point cloud | Aerial imagery |
|---|---|---|---|---|
| Canada: Québec | auto (HRDEM COGs; Québec <abbr title="Modèle numérique de terrain (French): DTM">MNT</abbr> ~1 GB sheets) | auto (MHC ~1 GB sheets) | by hand (<abbr title="Compressed LAS: a LiDAR point cloud file">LAZ</abbr> portal) | auto (licence unconfirmed) |
| USA | auto (3DEP COGs, ImageServer) | auto (height above ground 2 m; free anonymous token) | auto (<abbr title="Entwine Point Tile: a point cloud cut into tiles, read one area at a time over the web">EPT</abbr> / <abbr title="Cloud Optimized Point Cloud: a LAZ file laid out so an app can read just one area over the web">COPC</abbr>) | auto (tiles; NAIP COGs) |

### Asia and Oceania

| Country | Terrain | Trees | Point cloud | Aerial imagery |
|---|---|---|---|---|
| Japan | auto (GSI elevation tiles) | — | Shizuoka only: auto via index (250 MB zips; part <abbr title="Open Database License (OpenStreetMap's): share-alike for databases">ODbL</abbr>) | auto (tiles) |
| New Zealand | auto (<abbr title="SpatioTemporal Asset Catalog: a catalogue of data files, searchable by area and date">STAC</abbr> → <abbr title="Cloud Optimized GeoTIFF: a GeoTIFF laid out so an app can read just one area over the web">COG</abbr>) | auto (<abbr title="Digital surface model: height of the top surface, trees and buildings included">DSM</abbr> − <abbr title="Digital elevation model: a grid of heights (usually of the bare ground)">DEM</abbr>) | auto (OpenTopography <abbr title="Amazon's cloud file storage; files there can be read over the web">S3</abbr> <abbr title="Compressed LAS: a LiDAR point cloud file">LAZ</abbr>) | auto (COGs); the Basemaps tiles need a key |

## Notes

- **Trees.** Ready-made canopy height exists in France (<abbr title="Modèle numérique de hauteur (French): height of trees and buildings above the ground">MNH</abbr>), Estonia (<abbr title="Normalised DSM: height above the ground (DSM − DTM), i.e. trees and buildings">nDSM</abbr>), Finland (Metsäkeskus <abbr title="Canopy height model: height of the trees above the ground">CHM</abbr>), England (Vegetation Object Model), the USA (3DEP height above ground) and Québec (MHC). Everywhere else, canopy height = surface model (<abbr title="Digital surface model: height of the top surface, trees and buildings included">DSM</abbr>) − terrain model (<abbr title="Digital terrain model: height of the bare ground, without trees or buildings">DTM</abbr>), or it comes from the classified point cloud.
- **Licences and CC BY-SA stages.**
  - CC BY 4.0, CC0 and Etalab 2.0 are compatible.
  - Spain requires a fixed attribution text ("Obra derivada de …").
  - Estonia's licence is not CC: attribute agency, dataset and date, and link the licence text.
  - Copernicus <abbr title="Digital elevation model: a grid of heights (usually of the bare ground)">DEM</abbr> carries an "all rights reserved" notice that conflicts with CC BY-SA if raw data is redistributed. ACRMG uses it only as a stopgap where no national terrain serves; check its notice before sharing such a stage.
- **Registration needed.** Free: Sweden (Geotorget), Finland (MML API key), Portugal (DGT download), Japan (the download site; the tiles need none). Not granted openly: Croatia, Greece.
- **UK and Ireland imagery.** No open national orthophoto with a tile or map service in England, Scotland, Wales, Northern Ireland or Ireland: Sentinel-2 there.
- **Not open or paid.** Finland 5 pts/m² laser data, Croatia <abbr title="Digital relief model (Czech, Croatian): DTM">DMR</abbr>, Sardinia orthophotos (AGEA), Norway orthophotos (Norge i bilder), Sweden orthophotos.
- **Still unconfirmed.** Greek licence, Portuguese orthophoto licence, Norwegian DOM1 and point-cloud licence, Croatian orthophoto download terms.
- **Guardrails, signs, walls, junctions.** These come from OpenStreetMap tags where they are mapped. Coverage varies by region.

See also [What is a Stage IR?](What-is-a-Stage-IR) and [EA WRC fan maps](EA-WRC-fan-maps).
