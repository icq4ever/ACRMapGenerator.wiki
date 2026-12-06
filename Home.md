# ACRMapGenerator wiki

Notes that change more often than the docs in the repository.
For how the tool works, start with the [README](https://github.com/icq4ever/ACRMapGenerator#readme) and [docs/architecture.md](https://github.com/icq4ever/ACRMapGenerator/blob/main/docs/architecture.md).

[![The app in development: a stage over LiDAR terrain and aerial imagery in 3D](images/app-step2-3d.jpg)](Screenshots)

*The [app](App) in development: a stage over IGN LiDAR terrain with aerial imagery, in 3D. More in [Screenshots](Screenshots).*

## Pages

- [App (GUI)](App): the desktop app in development, its five steps (Route, Pacenotes, Menu, Build, Install), what
- [Screenshots](Screenshots): the app in development, step by step (route, side roads, LiDAR terrain, canopy, Stage IR, 3D, pacenotes, drive; taken before 0.4.0's step order)
  works and how to use it. The whole plan: [Roadmap](https://github.com/icq4ever/ACRMapGenerator/blob/main/docs/roadmap.md)
- [Projects and folders](Projects-and-folders): the idea (a project is one location, a stage is one line, data is fetched around it, the steps) and what is in each folder; saving, renaming, the examples
- [What is a Stage IR?](What-is-a-Stage-IR): what ACRMG produces, what is in it and what is not
- [Stage file (TOML)](Stage-file): the stage file format (`acrmg/stage`), modelled on the game's own tables, and why it replaced the rally-maps.com-based one
- [Surfaces](Surfaces): the game's physical materials, which ones the stock stages use (Wales = GravelHard, Greece = GravelFine), and the co-driver's surface calls
- [Route files (KML, GPX)](Route-files): drawing stages in Google Earth (one file = one location, one folder = one stage) and importing them (`import-route --all`), and the placemark names it reads
- [Pacenotes](Pacenotes): how the co-driver calls are computed from the road and turned into game calls, and what is not generated yet
- [Supported countries](Supported-countries): what ACRMG uses in each country now (terrain, trees, point cloud, aerial imagery), and what the worldwide fallbacks mean for a stage
- [Open data by country](Open-data-by-country): terrain, tree and imagery data each country publishes, licences, and whether ACRMG can use them
- [EA WRC fan maps](EA-WRC-fan-maps): fan-traced maps of the EA SPORTS WRC game stages, for finding which roads they use
