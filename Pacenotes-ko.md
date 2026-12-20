# 페이스노트

[English](Pacenotes) | **한국어**

ACRMG가 스테이지의 코드라이버 콜을 어떻게 만들고, 그 콜이 어떻게 게임에 들어가는지 설명합니다. 콜은 도로의 형상만으로 계산합니다. 스테이지를 직접 달리는 사람은 없습니다. 그다음 앱의 페이스노트 단계에서 콜을 손으로 고치거나, 더하거나, 지울 수 있습니다. 스테이지마다 콜의 버전을 여러 개 두고 각각 이름을 붙일 수 있습니다(+ 새로 생성, + 지금 버전 복사). 빌드는 쓰는 중인 버전을 씁니다. 고친 내용, 모든 버전, 스테이지 앞 메모는 `<stage>.pacenotes.json`에 저장됩니다.

```
LiDAR centreline ──► ACRMG: corners, severity, calls ──► IR stage.json "pacenotes.tokens"
                                                              │
                     builder: map tokens to game calls ◄──────┘ ──► the game's pacenote table
```

## 1. ACRMG: 중앙선에서 토큰으로

코드: [`src/acr_map_generator/export/pacenotes.py`](https://github.com/icq4ever/ACRMapGenerator/blob/main/src/acr_map_generator/export/pacenotes.py), `stage-ir` 단계의 일부로 실행됩니다.

1. **다시 샘플링하고 다듬기.** 중앙선을 2 m마다 다시 샘플링하고 가우시안(σ = 8 m)으로 다듬습니다. 원래의 <abbr title="Light detection and ranging: 보통 항공기에서 쏘는 레이저 스캐너로, 지면과 그 위에 서 있는 것을 점으로 측정합니다">LiDAR</abbr> 중앙선은 옆으로 약 ±0.2 m 흔들립니다. 다듬지 않으면 이 흔들림이 가짜 "코너"로 나타납니다.
2. **코너 찾기.**
   - 반지름은 ±5 m 구간에서 잽니다.
   - 코너는 반지름 200 m보다 좁고 모두 같은 쪽으로 도는 점들이 이어진 구간입니다.
   - 10 m보다 가까운 구간들은 하나로 합칩니다.
   - 12° 이상 도는 코너만 남깁니다.
   - **완만한 굽이** (0.10): 5° 이상, 반지름 400 m까지의 굽이도 콜합니다. 게임 자체 스테이지에서는 6의 70 %와 flat, kink 거의 전부가 12°보다 적게 돕니다.
3. **등급.**
   - 점수 = √(도는 각도, 도) / 최소 반지름(m).
   - 1과 6 사이의 경계값은 게임의 아스팔트 스테이지 네 개(Bollène, Sisteron, Munster, Saverne)의 기본 콜로 양방향 모두 맞췄습니다: 등급이 있는 코너 966개와 헤어핀 58개(`scripts/pacenote_calibration.py`). 58 %가 정확히 맞고, 95 %가 한 단계 안입니다.
   - 헤어핀: 도는 각도 ≥ 125°, 반지름 < 20 m(다듬은 선 기준). 13 m 이상으로 넓은 헤어핀은 open hairpin으로, 제안으로 보여 줍니다.
   - **Flat**: 가장 완만한 굽이(점수 0.010 미만).
   - **Kinks**: 이쪽저쪽으로 번갈아 도는 완만한 굽이(각각 13° 이하, 반지름 90 m보다 좁지 않음)가 20 m보다 가까이 있으면 콜 하나로 묶습니다: "kinks starting left / right".
   - 자동 Square는 없습니다: 게임의 표에서 Square는 코너 1000개 중 2개뿐이고, 반지름과 각도 규칙으로는 틀린 것만 찾았습니다.
   - 아스팔트 스테이지 네 개의 콜과 처음부터 끝까지 비교하면: 콜의 98 %를 정밀도 93 %로 찾습니다(6은 90 %, flat 69 %, kinks 95 %).
4. **콜로 묶기.**
   - 40 m보다 가까운 코너들은 콜 하나가 되고, 코드라이버는 이것을 한 마디로 읽습니다.
   - 콜 하나에는 코너가 최대 4개이고, 모두 읽는 지점에서 150 m 안에 있습니다.
   - 콜 뒤에 40 m 이상의 직선이 있으면 거리가 됩니다("… 100").
5. **크레스트와 점프** (0.10). 도로가 차 아래로 떨어지는 곳: 앞뒤 15 m에서 차가 무게를 얼마나 잃는지를 봅니다. 속도는 굽이와 도로의 접지력(아스팔트, 자갈, 눈)으로 추정합니다. 코너 안의 크레스트는 코너 뒤에 붙는 단어가 되고("right 4, over crest"), 직선 위의 크레스트는 따로 콜이 됩니다. 손으로 고른 단어가 우선합니다.
6. **읽는 지점.** 콜은 첫 코너 90 m 앞에서 읽습니다. "Finish"는 피니시 50 m 앞에서 읽습니다.

완만한 굽이, 크레스트, 점프는 기본으로 켜져 있습니다. 0.10 전에 콜을 손으로 고친 스테이지는 이것들이 꺼진 채로 남아서, 콜이 그대로 유지됩니다.

IR의 토큰마다 담기는 것:
- 종류(`corner`, 직선 위의 크레스트처럼 단어만 있는 `note`, `distance`, `finish`);
- 방향과 등급;
- 도는 각도와 최소 반지름;
- 도로를 따라 코너가 시작하고 끝나는 지점.

형식은 [docs/stage-ir.md](https://github.com/icq4ever/ACRMapGenerator/blob/main/docs/stage-ir.md)(영어)에 있습니다.

빌드는 콜로 게임 메뉴에 나오는 스테이지 난이도(1~10)도 추정합니다: 좁은 코너와 km당 코너 수, 그리고 눈길, 노면이 바뀌는 도로, 좁은 도로에서는 더 높게. 게임 자체 스테이지에 맞췄습니다: 아홉 개 중 일곱 개가 정확히 맞고, 모두 한 단계 안입니다.

## 2. 빌더: 토큰에서 게임 콜로

코드: `builder/tools/acr-ref/Pacenotes.cs`. 매핑: [`builder/config/pacenote-map.toml`](https://github.com/icq4ever/ACRMapGenerator/blob/main/builder/config/pacenote-map.toml).

- **콜.** 토큰마다 `Left3`, `RightHP`, `LeftSquare`, `Dist100` 같은 게임 콜이 됩니다.
- **코너 잇기.** 콜 하나 안의 코너들은 15 m보다 가까우면 "Into"로, 아니면 "And"로 잇습니다.
- **거리.** 게임에 음성이 있는 콜로 맞춥니다: 40, 50, 60, 70, 80, 90, 100, 130, 150, 170, 200, 250, 300 …
- **배치.** 각 행은 빌드된 도로 위 코너의 구간에 놓입니다. 게임은 그 지점보다 앞에서 읽습니다.
- **모르는 토큰.** 매핑이 없는 토큰은 버리고 빌드 보고서에 기록합니다. 추측하지 않습니다.

## 콜 어휘

등급, 쉬운 것부터 어려운 것 순서:

| 콜 | 뜻 | 상태 |
|---|---|---|
| Kink | 직선 위의 약한 굽이 하나, 전속력 | 생성하지 않음: 약한 굽이 하나는 flat이나 6으로 콜합니다([알려진 부족한 점](#알려진-부족한-점과-계획) 참고) |
| Kinks | 이쪽저쪽으로 번갈아 가까이 있는 약한 굽이들 | 생성함 (0.10) |
| Flat | 완만한 커브, 아주 빠른 속도 | 생성함 (0.10) |
| 6 … 1 | 6 = 쉬움, 브레이크 없음; 1 = 아주 느림, 흔히 핸드브레이크 | 생성함 |
| Square | 약 90° 코너, 흔히 교차로 | 생성하지 않음: 페이스노트 단계에서 손으로 더합니다 |
| Hairpin | 약 180° 회전 | 생성함; open hairpin은 제안으로 보여 줌 |

게임 자체 스테이지는 이런 콜도 씁니다. 스테이지 하나에서 쟀고, 괄호 안 숫자는 각각 나온 횟수입니다.

| 묶음 | 콜 | ACRMG가 계산할 수 있나? |
|---|---|---|
| 코너 모양 | `Long` (13), `Short` (7), `VeryLong`, `Tightens`, `TightensLate`, `Tighten3`, `Opens`, `Kinks`, `KinksStartingLeft` | 예, 중앙선에서(`Kinks`, `KinksStarting…`는 0.10부터 생성) |
| 잇기 | `And` (16), `Into` (14) | 예, 간격과 등급 순서에서 |
| 높낮이 | `OverCrest` (9), `Crest`, `Dip`, `IntoDip` | 예, LiDAR 고도와 추정 속도에서(크레스트와 점프는 0.10부터 생성; dip은 아직) |
| 도로변 | `Junction`, `ThroughGate` | 예, OpenStreetMap에 있는 곳에서 |
| 경고 | `Caution`, `Brake`, `DontCut`, `SmallCut`, `KeepIn`, `KeepOut`, `KeepRight` | 대부분 아니오: 도로를 아는 사람이 필요합니다. `Caution`은 규칙으로 정할 수도 있습니다(갑자기 속도가 떨어지는 곳, 코너 바깥이 가파르게 떨어지는 곳) |

공개 데이터가 어떤 콜에 대해 아무것도 말해 주지 않으면 ACRMG는 그 콜을 넣지 않습니다.

## 적어 두기: 표기법

하나의 표준은 없습니다. 크루마다 자기 방식으로 쓰고, 책마다 세부가 다릅니다(심지어 코너 번호를 거꾸로 매겨 1이 가장 빠른 곳도 있습니다). 아래 표는 ACRMG 앱이 콜을 쓰는 방식입니다(4 · 페이스노트; **콜을 말로 풀어 쓰기**는 콜을 대신 말로 풀어 씁니다). 아래 출처들의 공통점을 따릅니다.

콜을 읽는 순서입니다. 게임 자체 스테이지의 순서를 따릅니다(Caution은 코너 앞에서 114번, 뒤에서 14번; Brake는 앞에서 78번, 뒤에서 42번; 나머지 단어는 모두 뒤; 코너 모양은 컷보다 앞):

`[caution, brake] corner [plus / minus] [length] [opens / tightens] [cut] [other words]`

| 뜻 | 쓰기 | 말하기 | 게임 콜(ACR 토큰) |
|---|---|---|---|
| 등급과 방향, 6 가장 빠름 .. 1 가장 느림 | `4L`, `2R` (등급 먼저, 그다음 방향) | "four left" | `Left4`, `Right2` |
| Flat, kink | `FL`, `KR` (대문자만: 소문자 l은 많은 글꼴에서 I로 읽힘) | "flat left", "kink right" | `LeftFlat`, `RightKink` |
| Square, hairpin | `SQL`, `HPR` | "square left", "hairpin right" | `LeftSquare`, `RightHP` |
| Acute / open hairpin, sudden | `aHPL`, `oHPR`, `SUDL` | | `LeftAcuteHP`, `RightOpenHP`, `SuddenLeft` |
| Chicane, chicane entry; left-right, right-left | `CHQL`, `CHQR IN`; `L-R`, `R-L` | "left chicane", "right chicane entry" | `LeftChicane`, `RightChicaneEntry`, `LeftRight`, `RightLeft` |
| Kinks (구불거리는 직선) | `KNS`, `KNSL` | "kinks", "kinks starting left" | `Kinks`, `KinksStartingLeft` |
| Plus / minus (조금 더 빠름 / 좁음) | `4L`<sup>+</sup>, `4L`<sup>−</sup> (위에, 방향 뒤) | "four left plus" | `Plus`, `Minus` |
| Long, very long, short | <sup>Lg</sup>`4L`, <sup>VLg</sup>`4L`, <sup>Sh</sup>`4L` (위에, 코너 앞; 말은 코너 뒤에) | "four left long" | `Long`, `VeryLong`, `Short` |
| Tightens, opens | `4L>`, `4L<` (늦게: `>LT`, `<LT`; 2로 좁아짐: `>2`) | "tightens", "opens" | `Tightens`, `Opens`, `TightensLate`, `Tighten2` `Late` |
| Don't cut, cut | `DC` (`X`로 쓰는 사람도 있음), `C` | "don't cut" | `DontCut`, `Cut`, `SmallCut`, `BigCut` |
| Caution | 앞에 `!` (더 심하면 `!!`, `!!!`); 안쪽 / 바깥쪽: <sup>! IN</sup>, <sup>! OUT</sup> | "caution" | `Caution`, `CautionInside`, `CautionOutside` |
| Brake, heavy brake, handbrake, slow down | 앞에 <sup>BR</sup>, <sup>HvBR</sup>, <sup>HBR</sup>; 뒤에 <sup>SD</sup> | "brake", "slow down" | `Brake`, `HeavyBrake`, `Handbrake`, `SlowDown` |
| Keep left / right / middle / in / out | <sup>KpL</sup>, <sup>KpR</sup>, <sup>KpM</sup>, <sup>KpIn</sup>, <sup>KpOut</sup> (위에, 뒤) | "keep left" | `KeepLeft`, `KeepRight`, ... |
| Into (사이에 직선 없음) | `4L / 3R` | "four left into three right" | `Into` |
| And (짧은 직선, 같은 흐름) | `4L + 3R` | "four left and three right" | `And` |
| 다음 콜까지 거리(m) | `100`, 줄 끝에 | "one hundred" | `Dist100` |
| 노면 기복: crest, jump, bumps, dip | `^` crest, `^^` jump, `~` bump, `~~` bumps, `DIP` (`BIG ^`, `SM ^^`, `^^?` jump일지도); 단독이면 코너 뒤 위에, 차가 넘거나(over) 들어가거나(into) 지나가면(through) 아래에 | "crest", "over crest" | `Crest`, `OverCrest`, `Jump`, `OverJump`, `Bumps`, `OverBumps`, `IntoDip` |
| Over, into, through, under | 아래에, 뒤: <sub>^</sub>, <sub>BRG</sub>, <sub>GATE</sub>, <sub>WTR</sub>, <sub>TNL</sub>, <sub>UND BRG</sub> | "over bridge", "through gate" | `OverBridge`, `ThroughGate`, `ThroughWater`, `ThroughTunnel`, `UnderBridge` |
| 장소: at, after, around | 위에, 뒤: <sup>@JCT</sup>, <sup>@XRD</sup>, <sup>@GATE</sup>, <sup>AFT JCT</sup>, <sup>ARND BALE</sup> | "at junction", "after junction" | `AtJunction`, `AtTheCrossroad`, `AfterJunction`, `AroundBale` |
| 교차로: 갈 방향 | <sup>GO ST</sup>, <sup>GO L</sup>, <sup>GO R</sup> | "go straight" | `GoStraight`, `GoLeft`, `GoRight` |

예: "caution, four right minus, into three left tightens, don't cut, over crest, and five right, one hundred"는 `!4R`<sup>−</sup>` / 3L> DC `<sub>^</sub>` + 5R  100`으로 씁니다.

줄 위의 `+`는 "and"입니다. plus와 minus는 코너 위에 작게 쓰므로(`4L`<sup>+</sup>) 둘이 섞이지 않습니다. 길이는 말로는 코너 뒤에 하지만 코너 앞 위에 씁니다: 적은 노트는 목소리가 아니라 책을 따릅니다. `KL`은 kink left이므로 keep left는 `KpL`입니다. 게임의 콜에 "then"이 없으므로 표기법에도 없습니다. 장소와 사물은 짧게 대문자로 씁니다: JCT 교차로, XRD 사거리, RBT 회전교차로, BRG 다리(BR은 brake), TNL 터널, WTR 물, GATE, HOUSE, RAIL, BALE, BARREL, TYRES, POLES, SIGN(S); IN / OUT 안쪽 / 바깥쪽.

그 밖의 단어, 짧게(위에, 코너 뒤): `-CMB` 나쁜 캠버, `FLO` 풀 스로틀(flat out), `IMM` 바로 이어서(immediate), `ERL` / `LT` 이르게 / 늦게, `BLD` 안 보임(blind), `HID` 가려짐(hidden), `NAR` / `WID` 좁아짐 / 넓어짐(`IN`, `OUT`, `L`, `R`과 함께), `HL` 구멍, `DT` 배수로, `RK` 바위, `TREE`, `LOG`(`IN` / `OUT`과 함께), `RGH` 거침, `LSE` 푸석함(loose), `WET`, `MUD`, `FORD`, `RUTS`, `SPL` 물 튐(water splash), `UP` / `DN` 오르막 / 내리막, `ARND` 둘러서(건초 더미, 표지판), `ON GRV` / `ON TAR` / `ON SNW` / `ON ICE` / `ON CON` / `ON COB` (노면이 바뀜).

### 종이에

페이스노트 단계는 콜을 페이스노트 북으로 인쇄합니다(인쇄…, A4 또는 A5; 인쇄하거나, 인쇄 창에서 PDF로 저장합니다. 이름은 `<location>-<stage>-a4.pdf`). 표기법은 위와 같지만, 차 안에서는 작게 올리거나 내린 단어가 읽기 어려우므로 모든 단어를 줄 위에 원래 크기로 씁니다: `6R ^ + 5L`, `LG 4R`, `! 4R NAR BRG  50`. Plus와 minus는 `⁺` `⁻`로 남습니다. 단어는 게임이 말하는 순서로 나옵니다. 한 줄에 콜 하나, 그 뒤에 다음 코너까지의 거리; 왼쪽에는 START, FINISH, 그리고 작게 각 코너가 시작하는 km를 씁니다(코드라이버는 책에서 콜을 미리 읽으므로, km는 게임이 읽는 지점이 아니라 코너의 위치입니다). km마다 실선이 그어지고, 이어진 코너 사이에서는 페이지가 넘어가지 않습니다. 스테이지 앞에 남기는 내 메모(인쇄… 아래의 칸, 예: "펜스 지나 젖은 구간")는 머리말 아래에 인쇄됩니다. 이 메모는 스테이지의 페이스노트와 함께 보관되고(`<stage>.pacenotes.json`의 `"memo"`, 최대 600자), 모든 버전에 같으며, 콜처럼 저장해야 남습니다. 빌드는 이것을 읽지 않습니다.

### 출처

- [Rally Pacenotes: How They Work, How to Write Them, and Call Them on Stage](https://raceandrally.com/blogs/all-blog-posts/rally-pacenotes-explained) (Race and Rally, 2026): 등급 1–6, 6이 flat(반대로 쓰는 크루도 있음), "left 4"(말할 때는 방향 먼저), tightens는 `>`, `Cr`, `BigCr`, `Jmp`, `Bmp`, `Dip`, 거리는 숫자만, 같은 흐름은 "and", 바로 이어지는 더 좁은 코너는 "into". 예시: "Right 3, into left 2, 50, crest, right 4 and left 4, 100, jump, left 1 DON'T CUT". 이 표기법은 하나의 예일 뿐 표준이 아니라고 밝힙니다.
- 한 클럽 랠리의 인쇄된 페이스노트 북(스테이지 "Moll Carthys", 6이 가장 빠름): `4R`, `SqL`(등급 먼저), into는 `→`, and는 `+`, 코너 앞에 `!`, 위에 <sup>Lg</sup>, 등급 뒤에 `<`, 위에 지형지물(<sup>@Top</sup>, <sup>@Gate</sup>), 아래에 노면 기복(<sub>/bmps</sub>), 줄 끝에 거리, 콜 하나로 읽는 코너들 아래에 밑줄. ACRMG는 이것을 따릅니다.
- [Pacenotes guide (Steam community)](https://steamcommunity.com/sharedfiles/filedetails/?id=3600110885): 콜 용어, and / into 규칙, 거리를 콜하는 방법, 경고. 이 가이드에 실린 게임 비주얼 노트 그림은 "and"를 `+`, "into"를 `→`로 씁니다(`4R + 6L  80`, `5L → HP  50`).
- Assetto Corsa Rally 자체의 콜 표(`DT_PacenoteTokens_EA`, 게임 빌드 26756580)와 스테이지들의 페이스노트 표: 위 표의 게임 콜과 단어 순서.

## 알려진 부족한 점과 계획

- **Kink 하나.** 약한 굽이 하나만 있으면 flat이나 6으로 콜하고, "kink"로는 콜하지 않습니다. 게임 제작진도 같은 굽이를 6이나 flat으로 콜하므로, 어느 정도는 단어 선택의 문제입니다.
- **Dip.** 크레스트와 점프는 찾지만, dip(`Dip`, `IntoDip`)은 아직 찾지 않습니다.
- **And / Into.** 지금은 간격만으로 정합니다(15 m 미만: "into"). 코드라이버들은 등급 순서도 씁니다: 다음 코너가 더 어려우면 "Into", 더 쉬우면 "And".
- **자갈길 보정.** 경계값은 게임의 아스팔트 스테이지에서 나왔습니다. 에스토니아의 자갈 스테이지 하나에서 손으로 만든 콜과 비교했지만(63개 중 53개 찾음), 자갈에 맞추지는 않았습니다.
- **경고.** Caution, Brake, Don't cut, Keep in/out은 도로를 아는 사람이 필요합니다: 페이스노트 단계에서 손으로 더하세요.

## 참고 자료

- [Pacenotes guide (Steam community)](https://steamcommunity.com/sharedfiles/filedetails/?id=3600110885): 콜 용어, AND/INTO 규칙, 거리를 콜하는 방법, 경고.
