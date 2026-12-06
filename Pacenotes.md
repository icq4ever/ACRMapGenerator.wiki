# Pacenotes

How ACRMG makes the co-driver calls for a stage, and how they reach the game. The calls are computed from the road geometry only: nobody drives the stage or writes notes by hand.

```
LiDAR centreline ──► ACRMG: corners, severity, calls ──► IR stage.json "pacenotes.tokens"
                                                              │
                     builder: map tokens to game calls ◄──────┘ ──► the game's pacenote table
```

## 1. ACRMG: from the centreline to tokens

Code: [`src/acr_map_generator/export/pacenotes.py`](https://github.com/icq4ever/ACRMapGenerator/blob/main/src/acr_map_generator/export/pacenotes.py), run as part of the `stage-ir` step.

1. **Resample and smooth.** The centreline is resampled every 2 m and smoothed with a Gaussian (σ = 8 m). The raw <abbr title="Light detection and ranging: a laser scanner, usually flown, that measures the ground and what stands on it as points">LiDAR</abbr> centreline wobbles about ±0.2 m sideways. Without smoothing, that wobble shows up as extra "corners".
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

## Writing them down: notation

There is no single standard. Each crew writes its own way, and books differ on details (some even number the corners the other way round, 1 being the fastest). The table below is the style ACRMG's app writes the calls in (the Pacenotes step, "note style"; the legend switches back to the game's own words). It follows what the sources below have in common.

How a call is read, in order. This is the order of the game's own stages (Caution 114 times before the corner and 14 after; Brake 78 before and 42 after; every other word after; the corner's shape before the cut):

`[caution, brake] corner [plus / minus] [length] [opens / tightens] [cut] [other words]`

| Meaning | Written | Spoken | Game call (ACR token) |
|---|---|---|---|
| Grade and side, 6 fastest .. 1 slowest | `4L`, `2R` (grade first, then the side) | "four left" | `Left4`, `Right2` |
| Flat, kink | `FL`, `KR` (capitals only: a lower-case l reads as I in many types) | "flat left", "kink right" | `LeftFlat`, `RightKink` |
| Square, hairpin | `SqL`, `HPR` | "square left", "hairpin right" | `LeftSquare`, `RightHP` |
| Acute / open hairpin, sudden | `aHPL`, `oHPR`, `SudL` | | `LeftAcuteHP`, `RightOpenHP`, `SuddenLeft` |
| Kinks (a straight that wiggles) | `Kinks`, `KinksL` | "kinks", "kinks starting left" | `Kinks`, `KinksStartingLeft` |
| Plus / minus (a little faster / tighter) | `4L`<sup>+</sup>, `4L`<sup>−</sup> (above, after the side) | "four left plus" | `Plus`, `Minus` |
| Long, very long, short | <sup>Lg</sup>`4L`, <sup>VLg</sup>`4L`, <sup>Sh</sup>`4L` (above, before the corner; said after it) | "four left long" | `Long`, `VeryLong`, `Short` |
| Tightens, opens | `4L>`, `4L<` (late: <sup>late</sup>; tightens to 2: `>2`) | "tightens", "opens" | `Tightens`, `Opens`, `TightensLate`, `Tighten2` `Late` |
| Don't cut, cut | `DC` (some write `X`), `C` | "don't cut" | `DontCut`, `Cut`, `SmallCut`, `BigCut` |
| Caution | `!` before (`!!`, `!!!` for worse) | "caution" | `Caution` |
| Keep left / right / middle / in / out | <sup>KpL</sup>, <sup>KpR</sup>, <sup>KpM</sup>, <sup>KpIn</sup>, <sup>KpOut</sup> (above, after) | "keep left" | `KeepLeft`, `KeepRight`, ... |
| Into (no straight between) | `4L → 3R` | "four left into three right" | `Into` |
| And (a short straight, the same flow) | `4L + 3R` | "four left and three right" | `And` |
| Distance to the next call (m) | `100`, at the end of the line | "one hundred" | `Dist100` |
| Over the ground | <sub>/Cr</sub>, <sub>/Jmp</sub>, <sub>/Bmps</sub>, <sub>/Br</sub> (below, after) | "over crest" | `OverCrest`, `OverJump`, `OverBumps`, `OverBridge` |
| Landmarks | <sup>@Jct</sup>, <sup>@Xrd</sup>, <sup>@Gate</sup> (above, after) | "at junction" | `AtJunction`, `AtTheCrossroad`, `AtTheGate` |
| Junction: the way to take | <sup>Go Straight</sup> | "go straight" | `GoStraight`, `GoLeft`, `GoRight` |

Example: "caution, four right minus, into three left tightens, don't cut, over crest, and five right, one hundred" is written `!4R`<sup>−</sup>` → 3L> DC `<sub>/Cr</sub>` + 5R  100`.

A `+` on the line is "and"; plus and minus are written small above the corner (`4L`<sup>+</sup>), so the two never mix. The length goes above before the corner, though it is said after it: written notes follow the book, not the voice. `KL` is a kink left, so keep left is `KpL`. Places and ground are short: Jct junction, Xrd crossroad, Rbt roundabout, Br bridge, Tnl tunnel, Cr crest, BigCr big crest, Jmp jump, Bmp / Bmps bump(s).

### Sources

- [Rally Pacenotes: How They Work, How to Write Them, and Call Them on Stage](https://raceandrally.com/blogs/all-blog-posts/rally-pacenotes-explained) (Race and Rally, 2026): grades 1–6 with 6 flat (some crews the other way round), "left 4" (direction first in speech), `>` for tightens, `Cr`, `BigCr`, `Jmp`, `Bmp`, `Dip`, distances as bare numbers, "and" for the same flow and "into" for a tighter corner straight after. Its example: "Right 3, into left 2, 50, crest, right 4 and left 4, 100, jump, left 1 DON'T CUT". It says its notation is one example, not a standard.
- A club rally's printed pacenote book (stage "Moll Carthys", 6 fastest): `4R`, `SqL` (grade first), `→` into, `+` and, `!` before the corner, <sup>Lg</sup> above, `<` after the grade, landmarks above (<sup>@Top</sup>, <sup>@Gate</sup>), the ground below (<sub>/bmps</sub>), the distance at the end of the line, and a line under the corners read as one call. ACRMG follows it.
- [Pacenotes guide (Steam community)](https://steamcommunity.com/sharedfiles/filedetails/?id=3600110885): the call terms, the and / into rules, how distances are called, and the warnings. Its pictures of the game's visual notes write "and" as `+` and "into" as `→` (`4R + 6L  80`, `5L → HP  50`).
- Assetto Corsa Rally's own call table (`DT_PacenoteTokens_EA`, game build 26756580) and its stages' pacenote tables: the game calls in the table above, and the order of the words.

## Known gaps and plan

- **Slight bends get no call.** The 20° / 140 m limits drop everything the game calls Kink or Flat. On the game's stage those are 2–13° turns at a 115–171 m radius. Lowering the limits brings the LiDAR wobble back, so a slight bend has to be told apart from noise. The fix is to measure the heading change over a longer stretch.
- **No speed estimate.** Kink, Flat, Crest and Jump depend on speed: can the corner be taken flat out, does the car take off over the crest. The plan:
  1. take the highest speed each point allows from its radius;
  2. limit it by acceleration and braking along the road;
  3. use that speed profile.
- **And / Into.** Today this is decided by the gap only. Co-driver practice also uses severity order: "Into" when the next corner is harder, "And" when it is easier.
- **Calibration.** The cut points come from one stage. The plan is to measure every stock pacenote table in the game against its own road, and set the limits for each call from that.

## References

- [Pacenotes guide (Steam community)](https://steamcommunity.com/sharedfiles/filedetails/?id=3600110885): the call terms, the AND/INTO rules, how distances are called, and the warnings.
