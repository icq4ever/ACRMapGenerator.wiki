# Reference stage routes

Where modern rally stages run, and whether ACRMG can build them from open data.

## Source

The route maps below are **fan-made** and are not ACRMG data. Fans traced the stages of *EA SPORTS™ WRC* on Google My Maps, one map per rally, and collected them in a public spreadsheet:

- Spreadsheet: [EA SPORTS WRC stage list](https://docs.google.com/spreadsheets/d/173vt7jM0p8wJW97AoZg4kKJrCGpx1zGkCB5Lv3Lbuxs/) (stage names, lengths, layouts, map links)
- Discussion: [overtake.gg: EA SPORTS™ WRC stage maps](https://www.overtake.gg/threads/ea-sports%E2%84%A2-wrc-stage-maps.265802/)

All credit for the traces goes to their authors. ACRMG only links to them and does not copy or redistribute them. EA SPORTS WRC is a trademark of Electronic Arts. ACRMG is not affiliated with Electronic Arts or the WRC.

### How ACRMG uses them

- Traces only show **which public roads** a stage uses. They are hand-drawn and approximate.
- Stage geometry always comes from open data: OpenStreetMap roads plus national elevation and imagery. No trace is copied into an IR or into `stages/`.

## Rallies

The *open elevation* column is a first survey and still needs to be checked before a provider is written. Status values:

- **supported**: a provider exists in ACRMG.
- **to add**: open data exists; ACRMG still needs a provider for it.
- **coarse**: only global ~30 m models are available.

| Rally | Region | Surface | Unique km | Route map | Open elevation (first survey) | ACRMG |
|---|---|---|---|---|---|---|
| Rallye Monte-Carlo | Provence-Alpes-Côte d'Azur, FR | Tarmac | 49.6 | [map](https://www.google.com/maps/d/viewer?mid=16fdFAe8EVl_HjoTBDPWDb06wfSIcOPw) | IGN LiDAR HD (Etalab 2.0) | supported |
| Rally Mediterraneo | Haute-Corse, FR | Tarmac | 29.2 | [map](https://www.google.com/maps/d/viewer?mid=1Vzsz-BgKPNx8nstzbfj8mzCNQOazvT8) | IGN LiDAR HD (Etalab 2.0) | supported |
| Rally Iberia | Catalonia, ES | Tarmac | 35.3 | [map](https://www.google.com/maps/d/viewer?mid=1iil_uowFbTO4z6kEIJFat49urn1xe6k) | ICGC / PNOA LiDAR (CC BY 4.0) | to add |
| Rally Finland | Pirkanmaa, FI | Gravel | 34.0 | [map](https://www.google.com/maps/d/viewer?mid=1QYkgdwvtytfXI5HEKZI-2gqMribCYns) | NLS laser scanning (CC BY 4.0) | to add |
| Rally Estonia | Tartu, Valga & Põlva, EE | Gravel | 28.9 | [map](https://www.google.com/maps/d/viewer?mid=1z_xnSBe1oOz_soqFWl6Y4D_nGt7ZK0M) | Estonian Land Board LiDAR (open) | to add |
| Rally Sweden | Värmland, Västerbotten, SE; Innlandet, NO | Snow | 39.8 | [map](https://www.google.com/maps/d/viewer?mid=1pvb6l2BRHJGJiCZtw5-eXHqoRNjW0sU) | Lantmäteriet elevation (SE), Kartverket (NO) | to add |
| Rally Scandia | Vestfold og Telemark, NO | Snow | 31.8 | [map](https://www.google.com/maps/d/viewer?mid=1tKKa7GbwMm-yQedS_0-3QMg1atswnG8) | Kartverket høydedata (CC BY 4.0) | to add |
| Rally Poland | Mrągowo County, PL | Gravel | 28.0 | [map](https://www.google.com/maps/d/viewer?mid=1cUmeXkO0HFopFiHjXe33EoP0WlY5GxI) | GUGiK NMT / LiDAR (open) | to add |
| Rally Latvia | Kurzeme, LV | Gravel | 26.2 | [map](https://www.google.com/maps/d/viewer?mid=19IUqgS1GyRNYCfY7SI5pXdMWTdynF08) | LĢIA LiDAR (open) | to add |
| Central European Rally | Zlín Region, CZ | Tarmac | 32.4 | [map](https://www.google.com/maps/d/viewer?mid=1BOeGwEocyIxHIYM68Le5DdqHMphQbEk) | ČÚZK DMR 5G (open) | to add |
| Rally Oceania | Auckland Region, NZ | Gravel | 29.0 | [map](https://www.google.com/maps/d/viewer?mid=1g_IfryT2cPhhBx2M_rtayeJ2jtCgFzM) | LINZ LiDAR 1 m (CC BY 4.0) | to add |
| Rally de Portugal | Braga, PT | Gravel | 42.5 | [map](https://www.google.com/maps/d/viewer?mid=1vnLiPdtaOJAEfQ7tikIZY0HXrjhNCU4) | DGT LiDAR (coverage to check) | to check |
| Rally Italia Sardegna | Nuoro, IT | Gravel | 31.6 | [map](https://www.google.com/maps/d/viewer?mid=1VKNNiiVVd8vGSiQiD2PFkTDQ1zKzAa4) | Sardegna Geoportale DTM (to check) | to check |
| Croatia Rally | Zagreb & Krapina-Zagorje, HR | Tarmac | 25.6 | [map](https://www.google.com/maps/d/viewer?mid=15mmEu0pVmvRhrvFs2RgsXOaNWQARe-s) | to check | to check |
| Acropolis Rally Greece | Phocis, Corinthia, GR | Gravel | 39.0 | [map](https://www.google.com/maps/d/viewer?mid=1cSFVXWpgY1gGcdG_TnTIDV86Qj-q7fI) | to check | to check |
| Rally Japan | Chūbu, JP | Tarmac | 33.6 | [map](https://www.google.com/maps/d/viewer?mid=1Cpi5BDyLWkq17Z4EsB2dBgg4osoajBw) | GSI 5 m DEM | to add (5 m) |
| Safari Rally Kenya | Nakuru County, KE | Gravel | 30.4 | [map](https://www.google.com/maps/d/viewer?mid=1clYKg9WehNAcTh3XkfPZZK9tHk91w9k) | global DEM only | coarse |
| Rally Chile Biobío | Biobío, CL | Gravel | 34.8 | [map](https://www.google.com/maps/d/viewer?mid=1n6hNKPnHiU5jYwzVr4mUpfoblBXbG5Q) | global DEM only | coarse |
| Rally Mexico | Guanajuato, MX | Gravel | 26.7 | [map](https://www.google.com/maps/d/viewer?mid=1sKTOg6aqfavrmWfFz7j2bF6jNX21w7k) | global DEM only | coarse |
| Rally Pacifico | South Solok, ID | Gravel | 32.4 | [map](https://www.google.com/maps/d/viewer?mid=1C8J6aoAjAAxhYbN4PHJlS2HgYvKTNd8) | global DEM only | coarse |

Unique km comes from the spreadsheet.
