# Open data by country

ACRMG builds stages only from open data. This page lists, per country, the elevation data a stage needs and whether ACRMG can use it yet. Roads come from OpenStreetMap everywhere.

This is a **first survey**. Check each licence and its coverage before writing a provider.

Status values:

- **supported**: a provider exists in ACRMG.
- **to add**: open data exists, but ACRMG has no provider for it yet.
- **to check**: availability, coverage or licence is not confirmed.
- **coarse**: only global ~30 m models, too coarse for road detail.

| Country | Elevation data | Publisher | Licence | ACRMG |
|---|---|---|---|---|
| France | LiDAR HD (MNT terrain, MNH canopy height) | IGN | Etalab Licence Ouverte 2.0 | supported |
| Spain (Catalonia) | LiDAR elevation models | ICGC | CC BY 4.0 | to add |
| Spain | PNOA LiDAR | IGN España / CNIG | CC BY 4.0 | to add |
| Finland | Laser scanning, elevation model 2 m | National Land Survey (NLS) | CC BY 4.0 | to add |
| Estonia | LiDAR elevation models | Estonian Land Board | open data licence | to add |
| Norway | Høydedata (LiDAR) | Kartverket | CC BY 4.0 | to add |
| Sweden | Markhöjdmodell (elevation model) | Lantmäteriet | to check | to check |
| Poland | NMT / LiDAR | GUGiK | open (free use) | to add |
| Latvia | LiDAR elevation models | LĢIA | open | to add |
| Czechia | DMR 5G | ČÚZK | open | to add |
| New Zealand | LiDAR 1 m DEM | LINZ | CC BY 4.0 | to add |
| Japan | 5 m DEM | GSI | GSI terms (attribution) | to add (5 m) |
| Portugal | LiDAR | DGT | to check | to check |
| Italy (Sardinia) | DTM | Sardegna Geoportale | to check | to check |
| Croatia | to check | to check | to check | to check |
| Greece | to check | to check | to check | to check |
| Elsewhere | Copernicus DEM GLO-30 | ESA / Copernicus | Copernicus licence (attribution) | coarse |

## Also useful

- **Aerial imagery** for the ground texture: France uses IGN BD ORTHO. Most of the national publishers above also publish orthophotos.
- **Tree positions**: these come from LiDAR canopy height, for example IGN's MNH layer. Where only a terrain model is published, tree positions need the point cloud or a canopy layer.
- **Guardrails, signs and walls**: these come from OpenStreetMap tags where they are mapped. Coverage varies by region.

See also [Real rally routes](Real-rally-routes) and [EA WRC fan maps](EA-WRC-fan-maps).
