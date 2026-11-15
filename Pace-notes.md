# Pace notes

How ACRMG makes the co-driver calls for a stage, and how they reach the game. The calls are computed from the road geometry only: nobody drives the stage or writes notes by hand.

```
LiDAR centreline ──► ACRMG: corners, severity, calls ──► IR stage.json "pacenotes.tokens"
                                                              │
                     builder: map tokens to game calls ◄──────┘ ──► the game's pace-note table
```

## 1. ACRMG: from the centreline to tokens

Code: [`src/acr_map_generator/export/pacenotes.py`](https://github.com/icq4ever/ACRMapGenerator/blob/main/src/acr_map_generator/export/pacenotes.py), run as part of the `stage-ir` step.

1. **Resample and smooth.** The centreline is resampled every 2 m and smoothed with a Gaussian (σ = 8 m). The raw LiDAR centreline wobbles about ±0.2 m sideways. Without smoothing, that wobble shows up as extra "corners".
2. **Find corners.**
   - Radius is measured over a ±5 m window.
   - A corner is a run of points tighter than 140 m that all turn the same way.
   - Runs less than 10 m apart are merged.
   - A corner is kept only if it turns at least 20°.
3. **Severity.**
   - Score = √(turn in degrees) / minimum radius in m.
   - The cut points between 1 and 6 were calibrated on the stock calls of one game stage: 50 corners, 46 % exact, 85 % within one step.
   - Hairpin: radius < 8 m and turn > 120°.
   - Square: radius < 15 m and turn 60–120° (junctions).
4. **Group into calls.**
   - Corners less than 40 m apart form one call, which the co-driver reads as one phrase.
   - A call has at most 4 corners, all within 150 m of where it is read.
   - A straight of 40 m or more after a call becomes a distance ("… 100").
5. **Read point.** Each call is read 90 m before its first corner. "Finish" is read 50 m before the finish line.

Each token in the IR carries:
- kind (`corner`, `distance`, `finish`);
- direction and severity;
- turn angle and minimum radius;
- the corner's start and end along the road.

The format is in [docs/stage-ir.md](https://github.com/icq4ever/ACRMapGenerator/blob/main/docs/stage-ir.md).

## 2. Builder: from tokens to game calls

Code: `builder/tools/acr-ref/Pacenotes.cs`. Mapping: [`builder/config/pacenote-map.toml`](https://github.com/icq4ever/ACRMapGenerator/blob/main/builder/config/pacenote-map.toml).

- **Calls.** Each token becomes a game call such as `Left3`, `RightHP`, `LeftSquare` or `Dist100`.
- **Joining corners.** Corners in one call are linked with "Into" if they are under 15 m apart, otherwise "And".
- **Distances.** These are snapped to the calls the game has audio for: 40, 50, 60, 70, 80, 90, 100, 130, 150, 170, 200, 250, 300 …
- **Placement.** Each row is placed on the corner's span along the built road. The game reads it ahead of that point.
- **Unknown tokens.** A token with no mapping is dropped and logged in the build report. It is never guessed.

## Call vocabulary

Severity, easiest to hardest:

| Call | Meaning | Status |
|---|---|---|
| Kink | slight bend on a straight, full speed | not generated yet (see [known gaps](#known-gaps-and-plan)) |
| Flat | gentle curve, very high speed | not generated yet (see [known gaps](#known-gaps-and-plan)) |
| 6 … 1 | 6 = easy, no braking; 1 = very slow, often handbrake | generated |
| Square | ~90° corner, often a junction | generated |
| Hairpin | ~180° turn | generated |

The game's own stages also use these calls. Measured on one stage; numbers in brackets are how often each appears.

| Group | Calls | Can ACRMG compute it? |
|---|---|---|
| Corner shape | `Long` (13), `Short` (7), `VeryLong`, `Tightens`, `TightensLate`, `Tighten3`, `Opens`, `Kinks`, `KinksStartingLeft` | yes, from the centreline |
| Links | `And` (16), `Into` (14) | yes, from the gap and severity order |
| Vertical | `OverCrest` (9), `Crest`, `Dip`, `IntoDip` | yes, from LiDAR elevation and estimated speed |
| Roadside | `Junction`, `ThroughGate` | yes, where OpenStreetMap has them |
| Warnings | `Caution`, `Brake`, `DontCut`, `SmallCut`, `KeepIn`, `KeepOut`, `KeepRight` | mostly no: these need someone who knows the road. `Caution` may be set by rule (a sudden drop in speed, or a steep drop outside the corner) |

When open data says nothing about a call, ACRMG leaves it out.

## Known gaps and plan

- **Slight bends get no call.** The 20° / 140 m limits drop everything the game calls Kink or Flat. On the game's stage those are 2–13° turns at a 115–171 m radius. Lowering the limits brings the LiDAR wobble back, so a slight bend has to be told apart from noise. The fix is to measure the heading change over a longer stretch.
- **No speed estimate.** Kink, Flat, Crest and Jump depend on speed: can the corner be taken flat out, does the car take off over the crest. The plan:
  1. take the highest speed each point allows from its radius;
  2. limit it by acceleration and braking along the road;
  3. use that speed profile.
- **And / Into.** Today this is decided by the gap only. Co-driver practice also uses severity order: "Into" when the next corner is harder, "And" when it is easier.
- **Calibration.** The cut points come from one stage. The plan is to measure every stock pace-note table in the game against its own road, and set the limits for each call from that.

## References

- [Pacenotes guide (Steam community)](https://steamcommunity.com/sharedfiles/filedetails/?id=3600110885): the call terms, the AND/INTO rules, how distances are called, and the warnings.
