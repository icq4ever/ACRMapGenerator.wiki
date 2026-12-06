# Open data by country

ACRMG builds stages only from open data. This page lists, per country, the national data a stage needs: **terrain** (elevation), **trees** (canopy height) and **ground imagery** (orthophotos). Roads come from OpenStreetMap everywhere.

What ACRMG uses in each country now: [Supported countries](Supported-countries). This page is the survey behind it.

Last checked: 2026-11 (aerial imagery licences: 2026-12). Sources are the publishers' own pages. *Unconfirmed* means it could not be confirmed from an official source. Always check the licence page again before writing a provider.

## Summary

ACRMG column:

- **supported**: a provider exists in ACRMG. **imagery supported**: its aerial imagery is used, its terrain not yet.
- **ready**: terrain and licence are fine for CC BY-SA stages; ACRMG has no provider for it yet.
- **limited**: something is missing, restricted or needs registration (see notes).
- **no**: no open terrain data good enough for road detail.

| Country | Terrain | Trees | Imagery | Licence | ACRMG |
|---|---|---|---|---|---|
| Wales (UK) | [Welsh Government LiDAR](https://datamap.gov.wales/) DTM 1 m | DSM − DTM 1 m | none open (APGB is internal use) | Open Government Licence v3.0 | supported (imagery: Sentinel-2) |
| France | [LiDAR HD](https://geoservices.ign.fr/lidarhd) MNT 0.5 m, point cloud | MNH canopy height 0.5 m | BD ORTHO 20 cm | Etalab Licence Ouverte 2.0 | supported |
| Spain | [PNOA-LiDAR](https://centrodedescargas.cnig.es/) MDT 2 m, point cloud | DSM − DTM | PNOA 25 cm | CC BY 4.0 (fixed attribution wording) | imagery supported; terrain ready |
| Spain (Catalonia) | [ICGC](https://www.icgc.cat/) DTM 0.5 m, LiDAR | DSM − DTM | ICGC ortho | CC BY 4.0 | ready |
| Finland | [MML](https://www.maanmittauslaitos.fi/en/node/13295) DTM 2 m, sparse point cloud | Metsäkeskus CHM (being reworked) | MML ortho | CC BY 4.0 | ready |
| Estonia | [Maa- ja Ruumiamet](https://geoportaal.maaruum.ee/) DTM 1 m, LiDAR | Forest height 4 m, nDSM 1 m | Ortho (privacy limits possible) | MaRu open data licence (not CC; link the licence text) | imagery supported; terrain ready |
| Norway | [Kartverket](https://hoydedata.no/) DTM1 1 m | DOM1 − DTM1 | not openly downloadable | CC BY 4.0 (DTM) | ready (no imagery) |
| Sweden | [Lantmäteriet](https://api.lantmateriet.se/stac-hojd/v1/) grid 1+ 1 m, LiDAR | point cloud − DTM | not open | CC BY 4.0 / CC0 (Geotorget account needed) | limited |
| Poland | [GUGiK](https://www.geoportal.gov.pl/) NMT 1 m, LiDAR | NMPT − NMT | Ortho 5–25 cm | free use, no named licence | ready |
| Latvia | [LĢIA](https://www.lgia.gov.lv/en/atvertie-dati) LiDAR point cloud (DTM only 20 m) | from point cloud | Ortho 25 cm | CC BY 4.0 | limited (point cloud needed) |
| Czechia | [ČÚZK](https://cuzk.gov.cz/) DMR 5G | DMP 1G − DMR | Ortofoto 20 cm | CC BY 4.0 | imagery supported; terrain ready |
| Portugal | [DGT](https://cdd.dgterritorio.gov.pt/) MDT 0.5 m, LiDAR | MDS − MDT | licence unconfirmed | CC BY 4.0 | ready |
| New Zealand | [LINZ](https://data.linz.govt.nz/) DEM 1 m, DSM, LiDAR (per region) | DSM − DEM | Aerial imagery | CC BY 4.0 | ready |
| Japan | [GSI](https://fgd.gsi.go.jp/) DEM 1 m (partial), 5 m, 10 m | none | GSI photo tiles | PDL 1.0; Survey Act approval may apply; registration | imagery supported; terrain limited |
| Italy (Sardinia) | [Sardegna Geoportale](https://www.sardegnageoportale.it/) DTM 1 m, coast and towns only | unconfirmed | not open | CC BY 4.0 | limited |
| Croatia | DGU DMR is paid | — | WMS only | — | no |
| Greece | Ktimatologio DEM, licence unconfirmed | — | unconfirmed | unconfirmed | no (to check) |
| Switzerland, Austria, USA, Québec | not surveyed here | — | national aerial imagery | see [Supported countries](Supported-countries) | imagery supported |
| Elsewhere | Copernicus DEM GLO-30 (30 m surface model) | — | Sentinel-2 10 m | Copernicus licences | fallback (too coarse for road detail) |

## Notes

- **Trees.** Ready-made canopy height exists only in France (MNH) and Estonia (forest height, nDSM). Everywhere else, canopy height = surface model (DSM) − terrain model (DTM), or it comes from the classified point cloud.
- **Licences and CC BY-SA stages.**
  - CC BY 4.0, CC0 and Etalab 2.0 are compatible.
  - Spain requires a fixed attribution text ("Obra derivada de …").
  - Estonia's licence is not CC: attribute agency, dataset and date, and link the licence text.
  - Copernicus DEM carries an "all rights reserved" notice that conflicts with CC BY-SA if raw data is redistributed. ACRMG uses it only as a stopgap where no national terrain serves; check its notice before sharing such a stage.
- **Registration needed.** Sweden (Geotorget), Japan (download site), Croatia, Greece.
- **Not open or paid.** Finland 5 pts/m² laser data, Croatia DMR, Sardinia orthophotos (AGEA), Norway orthophotos (Norge i bilder), Sweden orthophotos.
- **Still unconfirmed.** Greek licence, Portuguese orthophoto licence, Norwegian DOM1 and point-cloud licence, Croatian orthophoto download terms.
- **Guardrails, signs, walls, junctions.** These come from OpenStreetMap tags where they are mapped. Coverage varies by region.

See also [What is a Stage IR?](What-is-a-Stage-IR) and [EA WRC fan maps](EA-WRC-fan-maps).
