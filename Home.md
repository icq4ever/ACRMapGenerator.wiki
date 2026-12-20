# ACRMapGenerator wiki

**English** | [한국어](Home-ko)

Notes that change more often than the docs in the repository. For how the tool works, start with the [README](https://github.com/icq4ever/ACRMapGenerator#readme) and [docs/architecture.md](https://github.com/icq4ever/ACRMapGenerator/blob/main/docs/architecture.md).

[![The app in development: a stage over LiDAR terrain and aerial imagery in 3D](images/app-terrain-3d.jpg)](Screenshots)

*The [app](App) in development: a stage over <abbr title="National mapping agency: Institut national de l'information géographique et forestière (France), Instituto Geográfico Nacional (Spain)">IGN</abbr> <abbr title="Light detection and ranging: a laser scanner, usually flown, that measures the ground and what stands on it as points">LiDAR</abbr> terrain with aerial imagery, in 3D. More in [Screenshots](Screenshots).*

> **In short**
>
> - **Free.** The app is free to use, under its [terms of use](https://github.com/icq4ever/ACRMapGenerator/blob/main/TERMS.md).
> - **Keep the credits.** A stage you share, and a video, stream or pictures of one, credit ACR Map Generator and the open data. Each stage's CREDITS.md holds both.
> - **Selling needs permission first.** Ask in an issue.
> - **Unofficial fan tool.** Not affiliated with or endorsed by the game's makers. Stages are for offline, single-player play.
>
> The full text: the README's [Credit and licences](https://github.com/icq4ever/ACRMapGenerator#credit-and-licences) and [Disclaimer](https://github.com/icq4ever/ACRMapGenerator#disclaimer), the [terms of use](https://github.com/icq4ever/ACRMapGenerator/blob/main/TERMS.md) and [docs/licensing.md](https://github.com/icq4ever/ACRMapGenerator/blob/main/docs/licensing.md).

## Pages

- [App (GUI)](App): the desktop app in development, its eight steps (Route, Terrain, Props, Pacenotes, Cameras, Build, Menu, Install), what works and how to use it. The whole plan: [Roadmap](https://github.com/icq4ever/ACRMapGenerator/blob/main/docs/roadmap.md)
- [Screenshots](Screenshots): the app in development, step by step (route, side roads, LiDAR terrain, canopy, <abbr title="ACRMG's output: the stage as data (road, terrain, objects), before it is made into a game mod">Stage IR</abbr>, 3D, pacenotes, drive; taken before 0.4.0's step order and 0.7.0's project bar)
- [Projects and folders](Projects-and-folders): the idea (a project is one location, a stage is one line, data is fetched around it, the steps) and what is in each folder; saving, renaming, the examples
- [What is a Stage IR?](What-is-a-Stage-IR): what ACRMG produces, what is in it and what is not
- [Stage file (TOML)](Stage-file): the stage file format (`acrmg/stage`), modelled on the game's own tables, and why it replaced the rally-maps.com-based one
- [Surfaces](Surfaces): the game's physical materials, which ones the stock stages use (Wales = GravelHard, Greece = GravelFine), and the co-driver's surface calls
- [Route files (KML, GPX)](Route-files): drawing stages in Google Earth (one file = one location, one folder = one stage) and importing them (`import-route --all`), and the placemark names it reads
- [Pacenotes](Pacenotes): how the co-driver calls are computed from the road and turned into game calls, and what is not generated yet
- [Open data by country](Open-data-by-country): what ACRMG uses in each country now (terrain, trees, point cloud, aerial imagery; the worldwide fallbacks), and the terrain, tree and imagery data each country publishes, with licences
- [EA WRC fan maps](EA-WRC-fan-maps): fan-traced maps of the EA SPORTS WRC game stages, for finding which roads they use
