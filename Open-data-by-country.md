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
| France (incl. Corsica) | IGN LiDAR HD, 0.5 m | IGN LiDAR HD, 0.5 m | IGN LiDAR HD | IGN BD ORTHO, 20 cm |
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
- **Estonia:** from the board's WMTS; its WMS prints the board's name over the picture. A built stage's credit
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
| Austria | [BEV](https://www.bev.gv.at/) ALS DTM 1 m | ALS DSM − DTM | basemap.at 30 cm | CC BY 4.0 | imagery supported; terrain ready |
| Croatia | DGU DMR is paid | — | WMS only | — | no |
| Czechia | [ČÚZK](https://cuzk.gov.cz/) DMR 5G | DMP 1G − DMR | Ortofoto 20 cm | CC BY 4.0 | imagery supported; terrain ready |
| Estonia | [Maa- ja Ruumiamet](https://geoportaal.maaruum.ee/) DTM 1 m, LiDAR | Forest height 4 m, nDSM 1 m | Ortho (privacy limits possible) | MaRu open data licence (not CC; link the licence text) | imagery supported; terrain ready |
| Finland | [MML](https://www.maanmittauslaitos.fi/en/node/13295) DTM 2 m, sparse point cloud | Metsäkeskus CHM (being reworked) | MML ortho | CC BY 4.0 | ready |
| France | [LiDAR HD](https://geoservices.ign.fr/lidarhd) MNT 0.5 m, point cloud | MNH canopy height 0.5 m | BD ORTHO 20 cm | Etalab Licence Ouverte 2.0 | supported |
| Greece | Ktimatologio DEM, licence unconfirmed | — | unconfirmed | unconfirmed | no (to check) |
| Ireland | [GSI Open Topographic LiDAR](https://www.gsi.ie/) 1–2 m, patchy (national roads, towns, SE coast) | rarely (few DSMs) | Tailte Éireann ortho is not open | CC BY 4.0 (attribution per tile: GSI / OPW / TII) | limited (patchy) |
| Italy: Sardinia | [Sardegna Geoportale](https://www.sardegnageoportale.it/) DTM 1 m, coast and towns only | unconfirmed | not open | CC BY 4.0 | limited |
| Latvia | [LĢIA](https://www.lgia.gov.lv/en/atvertie-dati) LiDAR point cloud (DTM only 20 m) | from point cloud | Ortho 25 cm | CC BY 4.0 | limited (point cloud needed) |
| Norway | [Kartverket](https://hoydedata.no/) DTM1 1 m | DOM1 − DTM1 | not openly downloadable | CC BY 4.0 (DTM) | ready (no imagery) |
| Poland | [GUGiK](https://www.geoportal.gov.pl/) NMT 1 m, LiDAR | NMPT − NMT | Ortho 5–25 cm | free use, no named licence | ready |
| Portugal | [DGT](https://cdd.dgterritorio.gov.pt/) MDT 0.5 m, LiDAR | MDS − MDT | licence unconfirmed | CC BY 4.0 | ready |
| Spain | [PNOA-LiDAR](https://centrodedescargas.cnig.es/) MDT 2 m, point cloud | DSM − DTM | PNOA 25 cm | CC BY 4.0 (fixed attribution wording) | imagery supported; terrain ready |
| Spain: Catalonia | [ICGC](https://www.icgc.cat/) DTM 0.5 m, LiDAR | DSM − DTM | ICGC ortho | CC BY 4.0 | ready |
| Sweden | [Lantmäteriet](https://api.lantmateriet.se/stac-hojd/v1/) grid 1+ 1 m, LiDAR | point cloud − DTM | not open | CC BY 4.0 / CC0 (Geotorget account needed) | limited |
| Switzerland | [swisstopo](https://www.swisstopo.admin.ch/) swissALTI3D 0.5 m, swissSURFACE3D point cloud | swissSURFACE3D raster − DTM | SWISSIMAGE 10 cm | swisstopo free geodata (OGD) | imagery supported; terrain ready |
| UK: England | [EA LIDAR Composite DTM](https://environment.data.gov.uk/) 1 m (~99%), point cloud (5 km zips) | EA Vegetation Object Model 1 m, or first-return DSM − DTM | Vertical Aerial Photography: OGL but patchy (flood/coast projects), ECW zips, no tile service; APGB and OS not open | OGL v3 | ready (WCS rate-limited: needs throttling) |
| UK: Northern Ireland | [OSNI](https://www.opendatani.gov.uk/) 10 m DTM, all of NI; 1 m LiDAR on ~14% (river basins) | DSM − DTM on the 1 m patches | LPS ortho is paid; DAERA 10 cm coastal strip only (OGL, tiles) | OGL v3 | limited (10 m) |
| UK: Scotland | [Scottish Remote Sensing Portal](https://remotesensingdata.gov.scot/) 0.5–1 m, patchy (national survey 2025–27 in progress), COGs on a public S3 bucket | DSM − DTM | none open | OGL v3 (Phase 2 point cloud: non-commercial) | ready |
| UK: Wales | [Welsh Government LiDAR](https://datamap.gov.wales/) DTM 1 m | DSM − DTM 1 m | none open (APGB is internal use) | Open Government Licence v3.0 | supported (imagery: Sentinel-2) |

### North America

| Country | Terrain | Trees | Imagery | Licence | ACRMG |
|---|---|---|---|---|---|
| Canada: Québec | [NRCan HRDEM](https://open.canada.ca/) 1 m; Québec MNT ~1 m | Québec MHC canopy height ~1 m | MRNF 25 cm (licence unconfirmed) | OGL-Canada 2.0; CC BY 4.0 | imagery supported; terrain ready |
| USA | [USGS 3DEP](https://www.usgs.gov/3d-elevation-program) 1 m (where flown), 10 m everywhere, point cloud | 3DEP height above ground 2 m | USGS / NAIP | public domain | imagery supported; terrain ready |

### Asia and Oceania

| Country | Terrain | Trees | Imagery | Licence | ACRMG |
|---|---|---|---|---|---|
| Japan | [GSI](https://maps.gsi.go.jp/development/ichiran.html) DEM 1 m (partial), 5 m, 10 m | none (Shizuoka: from its point cloud) | GSI photo tiles | PDL 1.0; Survey Act approval may apply | imagery supported; terrain limited |
| New Zealand | [LINZ](https://data.linz.govt.nz/) DEM 1 m, DSM, LiDAR (per region) | DSM − DEM | Aerial imagery | CC BY 4.0 | ready |

### Elsewhere

Copernicus DEM GLO-30 (30 m surface model) and Sentinel-2 imagery (10 m), under the Copernicus licences: ACRMG's
fallback everywhere, too coarse for road detail.

## How each dataset is obtained

Checked 2026-12-06 by sending requests to the endpoints (from Korea; a few European hosts did not answer from there,
marked *unconfirmed*). For each dataset:

- **auto**: an app can fetch just a stage's area itself, with no account (map tiles, a Cloud Optimized GeoTIFF, WCS, a
  catalogue or index with direct file links).
- **key**: the same, once the user has a free account or API key.
- **by hand**: only through a portal (log in, click through, big zip bundles): the user downloads the files.
- **not open**: paid, restricted, or no licence for this use. **—**: nothing published.

### Europe

| Country | Terrain | Trees | Point cloud | Aerial imagery |
|---|---|---|---|---|
| Austria | auto (COG, 50 km tiles) | auto (DSM − DTM) | not open (federal) | auto (basemap.at) |
| Croatia | not open | not open | not open | auto (WMS, licence to check) |
| Czechia | auto (ImageServer, 2 m) | auto (DMP 1G − DMR 5G) | auto (Atom index → zip per sheet; ground and surface points) | auto (tiles) |
| Estonia | auto (geoportal file links per 5 km sheet) | auto (nDSM 1 m per 1 km sheet) | auto (LAZ per 1 km sheet, not COPC) | auto (WMTS) |
| Finland | key (MML WCS) | auto (Metsäkeskus CHM 1 m, 6 km sheets) | key or by hand (0.5 pt/m²); 5 pt/m² not open | key (MML WMTS) |
| France | auto (WMS-R, raw heights) | auto (WMS-R) | auto (COPC tiles from a WFS index) | auto (WMTS) |
| Greece | not open (unclear) | — | — | view only (no licence stated) |
| Ireland | auto (tile index → 2 km GeoTIFFs in 7z/zip; patchy) | — | — | not open |
| Italy: Sardinia | view only (MASE WMS); by hand (regional 1 m, licence conflicting); auto 20 m national | — | not open | not open |
| Latvia | by hand (20 m only); 1 m not open | from the point cloud | auto (published URL list → 1 km LAS) | auto but heavy (315 MB sheets, 2016–18); newer not open |
| Norway | auto (WCS 1 m) | auto (DOM WCS − DTM) | by hand (hoydedata.no export) | not open |
| Poland | auto (WCS; WFS index) *unconfirmed* | auto (NMPT WCS) *unconfirmed* | auto (WFS index → LAZ) | auto (WMTS) |
| Portugal | by hand (free account; the 1 km tiles can be listed automatically) | by hand (same) | by hand (same) | auto (WMS) *unconfirmed* |
| Spain | auto 5 m (WCS); by hand 0.5–2 m (CNIG) | by hand (MDS, CNIG) | by hand (CNIG LAZ, 2 km) | auto (PNOA tiles) |
| Spain: Catalonia | auto (one COG, 0.5 m) | auto (DSM COG − DTM; the ready canopy layer is closed) | auto (index → 1 km LAZ) | auto (WMS/WMTS, 25 cm) |
| Sweden | key (Geotorget; STAC → COG) | key (from the point cloud); DSM likely not open | key (COPC) | key (COG) |
| Switzerland | auto (STAC → COG) | auto (swissSURFACE3D raster − DTM) | auto (STAC → 1 km las.zip) | auto (WMTS) |
| UK: England | auto (WCS; rate-limited) | auto (Vegetation Object Model WCS) | by hand (5 km zips; WFS index) | not open (EA photos: by hand, patchy) |
| UK: Northern Ireland | by hand (10 m: one 200 MB zip; 1 m: zips per river basin) | by hand (1 m patches) | — | auto on the coast only (DAERA tiles) |
| UK: Scotland | auto (COGs on S3; patchy) | auto (DSM COGs) | auto (LAZ on S3; Phase 2 is non-commercial) | — |
| UK: Wales | auto (one COG for Wales) | auto (DSM COG) | — | not open |

### North America

| Country | Terrain | Trees | Point cloud | Aerial imagery |
|---|---|---|---|---|
| Canada: Québec | auto (HRDEM COGs; Québec MNT ~1 GB sheets) | auto (MHC ~1 GB sheets) | by hand (LAZ portal) | auto (licence unconfirmed) |
| USA | auto (3DEP COGs, ImageServer) | auto (height above ground 2 m; free anonymous token) | auto (EPT / COPC) | auto (tiles; NAIP COGs) |

### Asia and Oceania

| Country | Terrain | Trees | Point cloud | Aerial imagery |
|---|---|---|---|---|
| Japan | auto (GSI elevation tiles) | — | Shizuoka only: auto via index (250 MB zips; part ODbL) | auto (tiles) |
| New Zealand | auto (STAC → COG) | auto (DSM − DEM) | auto (OpenTopography S3 LAZ) | auto (COGs); the Basemaps tiles need a key |

## Notes

- **Trees.** Ready-made canopy height exists in France (MNH), Estonia (nDSM), Finland (Metsäkeskus CHM), England (Vegetation Object Model), the USA (3DEP height above ground) and Québec (MHC). Everywhere else, canopy height = surface model (DSM) − terrain model (DTM), or it comes from the classified point cloud.
- **Licences and CC BY-SA stages.**
  - CC BY 4.0, CC0 and Etalab 2.0 are compatible.
  - Spain requires a fixed attribution text ("Obra derivada de …").
  - Estonia's licence is not CC: attribute agency, dataset and date, and link the licence text.
  - Copernicus DEM carries an "all rights reserved" notice that conflicts with CC BY-SA if raw data is redistributed. ACRMG uses it only as a stopgap where no national terrain serves; check its notice before sharing such a stage.
- **Registration needed.** Free: Sweden (Geotorget), Finland (MML API key), Portugal (DGT download), Japan (the download site; the tiles need none). Not granted openly: Croatia, Greece.
- **UK and Ireland imagery.** No open national orthophoto with a tile or map service in England, Scotland, Wales, Northern Ireland or Ireland: Sentinel-2 there.
- **Not open or paid.** Finland 5 pts/m² laser data, Croatia DMR, Sardinia orthophotos (AGEA), Norway orthophotos (Norge i bilder), Sweden orthophotos.
- **Still unconfirmed.** Greek licence, Portuguese orthophoto licence, Norwegian DOM1 and point-cloud licence, Croatian orthophoto download terms.
- **Guardrails, signs, walls, junctions.** These come from OpenStreetMap tags where they are mapped. Coverage varies by region.

See also [What is a Stage IR?](What-is-a-Stage-IR) and [EA WRC fan maps](EA-WRC-fan-maps).
