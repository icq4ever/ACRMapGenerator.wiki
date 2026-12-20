# Pacenotes

**English** | [한국어](Pacenotes-ko)

How ACRMG makes the co-driver calls for a stage, and how they reach the game. The calls are computed from the road geometry only: nobody drives the stage. In the app's Pacenotes step they can then be changed, added or removed by hand. A stage can keep versions of its calls, each with its own name (+ Generate new, + Copy this one); Build uses the one in use. The changes, every version and the note before the stage are kept in `<stage>.pacenotes.json`.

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
   - A corner is a run of points tighter than 200 m that all turn the same way.
   - Runs less than 10 m apart are merged.
   - A corner is kept only if it turns at least 12°.
   - **Gentle bends** (0.10): bends from 5° and up to a 400 m radius are called too. On the game's own stages 70 % of the 6s and nearly all flats and kinks turn less than 12°.
3. **Severity.**
   - Score = √(turn in degrees) / minimum radius in m.
   - The cut points between 1 and 6 were calibrated on the stock calls of the game's four tarmac stages (Bollène, Sisteron, Munster, Saverne), both directions: 966 graded corners and 58 hairpins (`scripts/pacenote_calibration.py`). 58 % exact, 95 % within one step.
   - Hairpin: turn ≥ 125° and radius < 20 m (on the smoothed line). One 13 m or wider is offered as an open hairpin, as a suggestion.
   - **Flat**: the gentlest bends (score under 0.010).
   - **Kinks**: gentle bends one way and the other (each turning 13° or less, no tighter than 90 m), less than 20 m apart, are one call: "kinks starting left / right".
   - No automatic Square: the game's tables have 2 in 1000 corners, and a radius and angle rule only found false ones.
   - Measured end to end against the calls of the four tarmac stages: 98 % of the calls found at 93 % precision (6s 90 %, flats 69 %, kinks 95 %).
4. **Group into calls.**
   - Corners less than 40 m apart form one call, which the co-driver reads as one phrase.
   - A call has at most 4 corners, all within 150 m of where it is read.
   - A straight of 40 m or more after a call becomes a distance ("… 100").
5. **Crests and jumps** (0.10). Where the road falls away under the car: how much of its weight the car would lose over 15 m either side, at a speed estimated from the bends and the road's grip (tarmac, gravel, snow). A crest in a corner is words after it ("right 4, over crest"), one on a straight a call of its own. Words chosen by hand win.
6. **Read point.** Each call is read 90 m before its first corner. "Finish" is read 50 m before the finish line.

The gentle bends, crests and jumps are on by default. A stage whose calls were changed by hand before 0.10 keeps them off, so its calls stay as they were.

Each token in the IR carries:
- kind (`corner`, `note` for words alone such as a crest on a straight, `distance`, `finish`);
- direction and severity;
- turn angle and minimum radius;
- the corner's start and end along the road.

The format is in [docs/stage-ir.md](https://github.com/icq4ever/ACRMapGenerator/blob/main/docs/stage-ir.md).

Build also estimates the stage's difficulty in the game's menu (1 to 10) from the calls: tight corners and corners per km, more on snow, on a road whose surface changes and on a narrow road. Fitted on the game's own stages: seven of nine exact, all within one step.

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
| Kink | one slight bend on a straight, full speed | not generated: a single slight bend is called flat or 6 (see [known gaps](#known-gaps-and-plan)) |
| Kinks | slight bends one way and the other, close together | generated (0.10) |
| Flat | gentle curve, very high speed | generated (0.10) |
| 6 … 1 | 6 = easy, no braking; 1 = very slow, often handbrake | generated |
| Square | ~90° corner, often a junction | not generated: add it by hand in the Pacenotes step |
| Hairpin | ~180° turn | generated; open hairpin offered as a suggestion |

The game's own stages also use these calls. Measured on one stage; numbers in brackets are how often each appears.

| Group | Calls | Can ACRMG compute it? |
|---|---|---|
| Corner shape | `Long` (13), `Short` (7), `VeryLong`, `Tightens`, `TightensLate`, `Tighten3`, `Opens`, `Kinks`, `KinksStartingLeft` | yes, from the centreline (`Kinks`, `KinksStarting…` generated since 0.10) |
| Links | `And` (16), `Into` (14) | yes, from the gap and severity order |
| Vertical | `OverCrest` (9), `Crest`, `Dip`, `IntoDip` | yes, from LiDAR elevation and estimated speed (crests and jumps generated since 0.10; dips not yet) |
| Roadside | `Junction`, `ThroughGate` | yes, where OpenStreetMap has them |
| Warnings | `Caution`, `Brake`, `DontCut`, `SmallCut`, `KeepIn`, `KeepOut`, `KeepRight` | mostly no: these need someone who knows the road. `Caution` may be set by rule (a sudden drop in speed, or a steep drop outside the corner) |

When open data says nothing about a call, ACRMG leaves it out.

## Writing them down: notation

There is no single standard. Each crew writes its own way, and books differ on details (some even number the corners the other way round, 1 being the fastest). The table below is the style ACRMG's app writes the calls in (4 · Pacenotes; **Spell out the calls** writes them in words instead). It follows what the sources below have in common.

How a call is read, in order. This is the order of the game's own stages (Caution 114 times before the corner and 14 after; Brake 78 before and 42 after; every other word after; the corner's shape before the cut):

`[caution, brake] corner [plus / minus] [length] [opens / tightens] [cut] [other words]`

| Meaning | Written | Spoken | Game call (ACR token) |
|---|---|---|---|
| Grade and side, 6 fastest .. 1 slowest | `4L`, `2R` (grade first, then the side) | "four left" | `Left4`, `Right2` |
| Flat, kink | `FL`, `KR` (capitals only: a lower-case l reads as I in many types) | "flat left", "kink right" | `LeftFlat`, `RightKink` |
| Square, hairpin | `SQL`, `HPR` | "square left", "hairpin right" | `LeftSquare`, `RightHP` |
| Acute / open hairpin, sudden | `aHPL`, `oHPR`, `SUDL` | | `LeftAcuteHP`, `RightOpenHP`, `SuddenLeft` |
| Chicane, chicane entry; left-right, right-left | `CHQL`, `CHQR IN`; `L-R`, `R-L` | "left chicane", "right chicane entry" | `LeftChicane`, `RightChicaneEntry`, `LeftRight`, `RightLeft` |
| Kinks (a straight that wiggles) | `KNS`, `KNSL` | "kinks", "kinks starting left" | `Kinks`, `KinksStartingLeft` |
| Plus / minus (a little faster / tighter) | `4L`<sup>+</sup>, `4L`<sup>−</sup> (above, after the side) | "four left plus" | `Plus`, `Minus` |
| Long, very long, short | <sup>Lg</sup>`4L`, <sup>VLg</sup>`4L`, <sup>Sh</sup>`4L` (above, before the corner; said after it) | "four left long" | `Long`, `VeryLong`, `Short` |
| Tightens, opens | `4L>`, `4L<` (late: `>LT`, `<LT`; tightens to 2: `>2`) | "tightens", "opens" | `Tightens`, `Opens`, `TightensLate`, `Tighten2` `Late` |
| Don't cut, cut | `DC` (some write `X`), `C` | "don't cut" | `DontCut`, `Cut`, `SmallCut`, `BigCut` |
| Caution | `!` before (`!!`, `!!!` for worse); inside / outside: <sup>! IN</sup>, <sup>! OUT</sup> | "caution" | `Caution`, `CautionInside`, `CautionOutside` |
| Brake, heavy brake, handbrake, slow down | <sup>BR</sup>, <sup>HvBR</sup>, <sup>HBR</sup> before; <sup>SD</sup> after | "brake", "slow down" | `Brake`, `HeavyBrake`, `Handbrake`, `SlowDown` |
| Keep left / right / middle / in / out | <sup>KpL</sup>, <sup>KpR</sup>, <sup>KpM</sup>, <sup>KpIn</sup>, <sup>KpOut</sup> (above, after) | "keep left" | `KeepLeft`, `KeepRight`, ... |
| Into (no straight between) | `4L / 3R` | "four left into three right" | `Into` |
| And (a short straight, the same flow) | `4L + 3R` | "four left and three right" | `And` |
| Distance to the next call (m) | `100`, at the end of the line | "one hundred" | `Dist100` |
| Ground: crest, jump, bumps, dip | `^` crest, `^^` jump, `~` bump, `~~` bumps, `DIP` (`BIG ^`, `SM ^^`, `^^?` jump maybe); alone above after the corner, below it when the car goes over, into or through | "crest", "over crest" | `Crest`, `OverCrest`, `Jump`, `OverJump`, `Bumps`, `OverBumps`, `IntoDip` |
| Over, into, through, under | below, after: <sub>^</sub>, <sub>BRG</sub>, <sub>GATE</sub>, <sub>WTR</sub>, <sub>TNL</sub>, <sub>UND BRG</sub> | "over bridge", "through gate" | `OverBridge`, `ThroughGate`, `ThroughWater`, `ThroughTunnel`, `UnderBridge` |
| Places: at, after, around | above, after: <sup>@JCT</sup>, <sup>@XRD</sup>, <sup>@GATE</sup>, <sup>AFT JCT</sup>, <sup>ARND BALE</sup> | "at junction", "after junction" | `AtJunction`, `AtTheCrossroad`, `AfterJunction`, `AroundBale` |
| Junction: the way to take | <sup>GO ST</sup>, <sup>GO L</sup>, <sup>GO R</sup> | "go straight" | `GoStraight`, `GoLeft`, `GoRight` |

Example: "caution, four right minus, into three left tightens, don't cut, over crest, and five right, one hundred" is written `!4R`<sup>−</sup>` / 3L> DC `<sub>^</sub>` + 5R  100`.

A `+` on the line is "and"; plus and minus are written small above the corner (`4L`<sup>+</sup>), so the two never mix. The length goes above before the corner, though it is said after it: written notes follow the book, not the voice. `KL` is a kink left, so keep left is `KpL`. There is no "then" in the game's calls, so the notation has none either. Places and things are short and in capitals: JCT junction, XRD crossroad, RBT roundabout, BRG bridge (BR is brake), TNL tunnel, WTR water, GATE, HOUSE, RAIL, BALE, BARREL, TYRES, POLES, SIGN(S); IN / OUT inside / outside.

Other words, short (above, after the corner): `-CMB` bad camber, `FLO` flat out, `IMM` immediate, `ERL` / `LT` early / late, `BLD` blind, `HID` hidden, `NAR` / `WID` narrows / widens (with `IN`, `OUT`, `L`, `R`), `HL` hole, `DT` ditch, `RK` rocks, `TREE`, `LOG` (with `IN` / `OUT`), `RGH` rough, `LSE` loose, `WET`, `MUD`, `FORD`, `RUTS`, `SPL` water splash, `UP` / `DN` uphill / downhill, `ARND` around (a bale, a sign), `ON GRV` / `ON TAR` / `ON SNW` / `ON ICE` / `ON CON` / `ON COB` (the surface changes).

### On paper

The Pacenotes step prints the calls as a pacenote book (Print…, A4 or A5; print it, or save it as a PDF in the print dialog, named `<location>-<stage>-a4.pdf`). The notation is the one above, with every word on the line at full size, since small raised and lowered words are hard to read in a car: `6R ^ + 5L`, `LG 4R`, `! 4R NAR BRG  50`. Plus and minus stay as `⁺` `⁻`. Words come in the order the game says them. One call per line, the distance to the next corner after it; on the left START, FINISH and, small, the km where each corner starts (the co-driver reads the call early from the book, so the km is the corner's, not where the game reads it). A solid line marks each whole km, and the page does not turn between linked corners. A note of your own before the stage (the box under Print…, e.g. "wet patch after the fence") is printed under the header; it is kept with the stage's pacenotes (`"memo"` in `<stage>.pacenotes.json`, at most 600 characters), the same for every version, and waits for Save like the calls. The build does not read it.

### Sources

- [Rally Pacenotes: How They Work, How to Write Them, and Call Them on Stage](https://raceandrally.com/blogs/all-blog-posts/rally-pacenotes-explained) (Race and Rally, 2026): grades 1–6 with 6 flat (some crews the other way round), "left 4" (direction first in speech), `>` for tightens, `Cr`, `BigCr`, `Jmp`, `Bmp`, `Dip`, distances as bare numbers, "and" for the same flow and "into" for a tighter corner straight after. Its example: "Right 3, into left 2, 50, crest, right 4 and left 4, 100, jump, left 1 DON'T CUT". It says its notation is one example, not a standard.
- A club rally's printed pacenote book (stage "Moll Carthys", 6 fastest): `4R`, `SqL` (grade first), `→` into, `+` and, `!` before the corner, <sup>Lg</sup> above, `<` after the grade, landmarks above (<sup>@Top</sup>, <sup>@Gate</sup>), the ground below (<sub>/bmps</sub>), the distance at the end of the line, and a line under the corners read as one call. ACRMG follows it.
- [Pacenotes guide (Steam community)](https://steamcommunity.com/sharedfiles/filedetails/?id=3600110885): the call terms, the and / into rules, how distances are called, and the warnings. Its pictures of the game's visual notes write "and" as `+` and "into" as `→` (`4R + 6L  80`, `5L → HP  50`).
- Assetto Corsa Rally's own call table (`DT_PacenoteTokens_EA`, game build 26756580) and its stages' pacenote tables: the game calls in the table above, and the order of the words.

## Known gaps and plan

- **A single kink.** One slight bend alone is called flat or 6, never "kink". The game's authors also call the same bends 6 or flat, so this is partly a choice of words.
- **Dips.** Crests and jumps are found; dips (`Dip`, `IntoDip`) are not yet.
- **And / Into.** Today this is decided by the gap only (under 15 m: "into"). Co-driver practice also uses severity order: "Into" when the next corner is harder, "And" when it is easier.
- **Gravel calibration.** The cut points come from the game's tarmac stages. Checked against calls made by hand on one gravel stage in Estonia (53 of 63 found), not fitted on gravel.
- **Warnings.** Caution, Brake, Don't cut and Keep in/out need someone who knows the road: add them by hand in the Pacenotes step.

## References

- [Pacenotes guide (Steam community)](https://steamcommunity.com/sharedfiles/filedetails/?id=3600110885): the call terms, the AND/INTO rules, how distances are called, and the warnings.
