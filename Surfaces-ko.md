# 노면 (물리 재질)

[English](Surfaces) | **한국어**

Assetto Corsa Rally에서 차가 무엇 위를 달리는지는 도로가 어떻게 보이는지가 아니라, 바퀴 아래 충돌 메시의 **물리 재질**이 정합니다. 이 페이지는 게임(버전 0.7)에 있는 재질, 기본 스테이지가 쓰는 재질, 스테이지 파일에 무엇을 쓰는지를 정리합니다.

빌더의 `acr-ref` 도구로 게임 파일에서 읽었습니다(게임 빌드 26756580, 2026-11-29). 게임에서 복사한 것은 없고, 이름과 개수만 있습니다.

## 스테이지 파일에서

스테이지 파일(그리고 경로 파일의 노면 플레이스마크)은 도로를 만들 수 있는 모든 노면을 쓸 수 있습니다: 게임의 노면 재질 16개이고, `PM_Surface` 접두사 없이 씁니다. 제공하지 않는 것: `Kerb`, `Metal`, `Special`.

| 스테이지 파일 | 메뉴 분류 | 코드라이버 콜 | 기본 스테이지에서 쓰는 곳 | 도로용 |
|---|---|---|---|---|
| `TarmacSmooth` | 포장 | `OnAsphalt` | 알자스(Munster, Saverne), 몬테카를로(Bollène, Sisteron), 그리스 Elatia의 타막 구간 | 예 |
| `GravelHard` | 비포장 | `OnGravel` | **웨일스**(Hafren North, Hafren South) | 예 |
| `GravelFine` | 비포장 | `OnGravel` | **그리스**(Elatia, Loutraki) | 예 |
| `SnowSweden`, `DeepSnowSweden`, `SnowBankSweden` | 눈 | `OnSnow` | **스웨덴**(Vargåsen, Fredriksberg) | 예 |
| `DeepSnowLivigno` | 눈 | `OnSnow` | Livigno 빙판 드라이빙 스쿨 | 예 |
| `IceLivigno` | 눈 | `OnIce` | Livigno 빙판 드라이빙 스쿨 | 예 |
| `Rock` | 비포장 | `OnGravel` | 도로변에 흩어진 바위(그리스 Loutraki), 도로는 아님 | 시험 안 함, 자갈 계열 노면 |
| `Concrete` | 포장 | `OnConcrete` | 도로변의 연석, 배수로, 벽(알자스, 몬테카를로), 도로는 아님 | 짧은 구간만: 게임에서는 연석 |
| `Cobblestones` | 포장 | `OnAsphalt` | 5 × 5 m 물체 하나(알자스 Saverne), 도로는 아님 | 실험적: 덜 만들어진 것으로 보임 |
| `Grass`, `GrassGreece`, `GrassWales`, `GrassFinland` | 비포장 | `OnGravel` | 도로 밖(길섶, 들판) | 아니오: 유효한 트랙이 아님 |
| `Sand` | 비포장 | `OnGravel` | 쓰는 곳 없음 | 아니오: 유효한 트랙이 아님 |

**요약하면:** 기본 스테이지의 도로는 `TarmacSmooth`, `GravelHard`, `GravelFine`, 스웨덴 눈 세 가지, 그리고 (Livigno 빙판 스쿨의) `DeepSnowLivigno`와 `IceLivigno`로 되어 있습니다. 게임 어디에서도 이 밖의 재질을 도로로 달리지 않습니다.

코드라이버 콜은 노면이 바뀔 때의 콜입니다. ACRMG는 아직 스스로 이 콜을 넣지 않지만, 페이스노트 단계에서 손으로 더할 수 있습니다(아래 참고). "도로용" 열은 아래의 재질 설정에서 나온 것입니다.

고르는 법: 웨일스 숲 스테이지 같은 도로 → `GravelHard`; 그리스 스테이지 같은 도로 → `GravelFine`; 타막 → `TarmacSmooth`; 눈길 → 스웨덴 눈 중 하나. 앱의 노면 목록도 물리 (주행감) 아래에서 같은 것을 알려 줍니다("GravelHard · 단단한 자갈, 웨일스").

도로가 어떻게 보이는지는 무엇으로 되어 있는지와 별개입니다. `TarmacSmooth`, `GravelHard`, `GravelFine`, `SnowSweden` 구간마다 모습을 정할 수 있고, 노면 뒤에 씁니다(`GravelHard wales`; 앱에서는 노면 옆의 모습만 메뉴): 게임 스테이지 하나의 도로(타막은 `montecarlo`, `alsace`, `alsace_dark`, `greece`; 자갈은 `wales`, `greece`, `elatia`; 눈은 `vargasen`), 또는 자갈이면 흙길 네 가지 중 하나: `dirt`(밝고 다져진 흙), `dirt_stony`(작은 돌이 섞인 흙), `dirt_dark`(갈색 숲길), `dirt_red`(적갈색 점토). 게임에는 자체 흙길이 없어서, 이것들은 게임의 흙 텍스처로 그립니다. 모습은 보이는 것만 바꿉니다: `GravelFine dirt`는 `GravelFine`처럼 달립니다. 목록은 [docs/stage-format.md](https://github.com/icq4ever/ACRMapGenerator/blob/main/docs/stage-format.md#road-looks)(영어)에 있습니다.

## 재질 설정

`PM_Surface…`마다 게임의 타이어 모델이 읽는 설정(`KunosPhysicalProperties`)이 들어 있습니다. 빌드 26756580용 usmap으로 게임 파일에서 읽었습니다. 표에 없는 설정은 그 설정의 게임 기본값 그대로입니다("기본값"으로 표시; 기본값 자체는 이 파일들에 없습니다).

| 노면 | 노면 타입 | 마찰 건조 / 젖음 / 눈 | 건조 최적 미끄럼 속도 | 건조 구름 저항 | 기타 |
|---|---|---|---|---|---|
| `TarmacSmooth` | 기본값 | 기본값 / 0.95 / 0.70 | 1.0 | 기본값 | dirt: asphalt |
| `GravelHard` | `ST_HARD_FINE_GRAVEL` | 0.77 / 0.74 / 0.70 | 7.5 | 0.004 | 바퀴 자국, 밀도 1600, dirt: gravel |
| `GravelFine` | `ST_HARD_FINE_GRAVEL` | 0.74 / 0.71 / 0.67 | 5.0 | 0.005 | 바퀴 자국(사인파 없음), 밀도 1400, dirt: gravel |
| `Rock` | `ST_HARD_FINE_GRAVEL` | 0.85 / 0.80 / 0.65 | 1.0 | 기본값 | dirt: wall |
| `Grass` | `ST_GRASS` | 0.85 / 0.82 / 0.77 | 5.0 | 0.003 | **유효한 트랙이 아님**, 타이어 마모 0.8 |
| `GrassGreece` / `GrassWales` / `GrassFinland` | `ST_GRASS` | 건조 0.69 / 0.72 / 0.74 | 5.0 / 7.5 / 5.0 | 0.003 | **유효한 트랙이 아님**, 타이어 마모 0.8 |
| `Sand` | `ST_SAND` | 기본값 | 기본값 | 기본값 | **유효한 트랙이 아님**, 타이어 마모 1.5, 진동 |
| `SnowSweden` | `ST_SNOW` | 0.45 / 0.43 / 0.42 | 0.5 | 0.003 | 바퀴 자국, 스터드 보너스 0.25 |
| `DeepSnowSweden` | `ST_SNOW` | 0.40 | 0.5 | 0.003 | 깊은 눈: 불도징 높이 0.025 |
| `SnowBankSweden` | `ST_SNOW` | 0.43 / 0.41 / 0.40 | 0.5 | 0.003 | |
| `DeepSnowLivigno` | `ST_SNOW` | 0.30 | 0.5 | 0.003 | 깊은 눈: 불도징 높이 0.025 |
| `IceLivigno` | `ST_SNOW` | 0.35 / 0.33 / 0.32 | 0.5 | 0.003 | 바퀴 자국, 스터드 보너스 0.25 |
| `Concrete` | `ST_KERB` | 기본값 | 기본값 | 기본값 | `Kerb`와 같음: 진동 길이 2 m, 타이어 마모 2.0, dirt: kerb |
| `Cobblestones` | `ST_SNOW` | 기본값 | 기본값 | 기본값 | 더 울퉁불퉁한 노면(10 m에 0.02 m, 타막: 3.5 m에 0.002 m)과 눈 dirt뿐 |
| `Kerb`, `Metal` | `ST_KERB` | 기본값 | 기본값 | 기본값 | 타이어 마모 2.0 |
| `Special` | `ST_KERB` | 기본값 | 기본값 | 기본값 | 타이어 마모 0 |

여기서 알 수 있는 것:

- **두 자갈은 이름만이 아니라 숫자도 다릅니다.** `GravelHard`가 조금 더 잘 붙고(0.77 대 0.74), 밀도가 높고, 더 빠른 속도에서 가장 잘 미끄러집니다(7.5 대 5.0). `GravelFine`은 구름 저항이 더 크고 바퀴 자국에 사인파가 없습니다.
- **`Concrete`는 연석입니다.** `PM_SurfaceKerb`와 설정이 같습니다. 짧은 슬래브나 다리에는 괜찮지만, 긴 구간에는 어색합니다.
- **`Cobblestones`는 덜 만들어진 것으로 보입니다.** 노면 타입이 눈이고, 눈 dirt에, 울퉁불퉁함만 설정되어 있습니다. 어느 기본 스테이지도 쓰지 않습니다.
- **풀과 모래는 "유효한 트랙이 아님"입니다**(`bIsValidTrack = False`). 아마 게임의 트랙 이탈 검사이므로, 도로용이 아닙니다.
- **그립 커브:** `FC_HardFineGravelGripDebrisCurve`(두 자갈)와 `FC_TarmacGripDebrisCurve`는 키 다섯 개가 같은 float 커브입니다(0.86 → 0, 0.90 → 0.3, 0.95 → 0.6, 0.98 → 0.9, 1.0 → 1.0). 그래서 여기서도 타막과 자갈은 다르지 않고, 차이는 위의 설정에서 납니다.

## 기본 스테이지

게임의 모든 스테이지(버전 0.7: 랠리 스테이지 열 개와 Livigno 빙판 드라이빙 스쿨). 스테이지 트랙 메시에서 각 노면 재질이 차지하는 비율이며, 삼각형 기준입니다. 도로변 지형도 포함되므로 풀은 대부분 도로 밖입니다:

| 스테이지 | 노면 재질 |
|---|---|
| 웨일스 — Hafren North | GravelHard 47 %, GrassWales 53 % |
| 웨일스 — Hafren South | GrassWales 57 %, GravelHard 42 % |
| 그리스 — Elatia | GravelFine 74 %, GrassGreece 22 %, TarmacSmooth 3 % |
| 그리스 — Loutraki | GravelFine 76 %, GrassGreece 24 % |
| 알자스 — Munster | TarmacSmooth 40 %, Grass 60 % |
| 알자스 — Saverne | TarmacSmooth 33 %, GravelFine 1 %, Grass 66 % |
| 몬테카를로 — Bollène | TarmacSmooth 39 %, GravelFine 60 % |
| 몬테카를로 — Sisteron | TarmacSmooth 32 %, GravelFine 2 %, Grass 65 % |
| 스웨덴 — Fredriksberg | SnowBankSweden 47 %, DeepSnowSweden 27 %, SnowSweden 25 % |
| 스웨덴 — Vargåsen | SnowBankSweden 46 %, SnowSweden 28 %, DeepSnowSweden 26 % |
| Livigno — 빙판 드라이빙 스쿨 | DeepSnowLivigno 45 %, IceLivigno 41 %, TarmacSmooth 14 % |

이것은 스테이지의 트랙 메시(도로와 그 옆의 땅)입니다. 충돌의 나머지는 모두 별도의 물체입니다:

| 재질 | 트랙 메시 밖에서 쓰는 곳 |
|---|---|
| `Concrete` | 알자스(Munster 1, Saverne 16)와 몬테카를로(Bollène 64, Sisteron 21)의 도로변 물체: 도로 가장자리와 높이가 같은 가는 띠(연석, 배수로, 암거, 길이는 280 m까지지만 넓이는 각각 몇 m²), 벽과 난간; 그리고 Bollène 트랙 메시 안의 16 × 16 m 조각 하나. 어느 것도 도로가 아닙니다. |
| `Cobblestones` | Saverne에 있는 5 × 5 m 평평한 물체 하나, 도로에서 떨어져 있음 |
| `Rock` | 그리스 Loutraki에 흩어진 바위(인스턴스 폴리지, 각각 약 1 m) |
| `DeepSnowSweden` | 스웨덴의 눈 덮인 풀과 폴리지 |
| `Sand`, `Kerb`, `Metal` | 쓰는 곳 없음 |

그리스 Elatia의 타막 구간은 `Concrete`가 아니라 `TarmacSmooth`입니다.

## 모든 재질

### 노면 (22개, 모두 등록됨)

| 묶음 | 재질 (`PM_Surface…`) |
|---|---|
| 타막 | `TarmacSmooth`, `Concrete`, `Cobblestones` |
| 자갈 | `GravelHard`, `GravelFine` |
| 땅 | `Grass`, `GrassGreece`, `GrassWales`, `GrassFinland`, `Sand`, `Rock` |
| 눈과 얼음 | `SnowSweden`, `DeepSnowSweden`, `SnowBankSweden`, `DeepSnowLivigno`, `IceLivigno` |
| 기타 | `Kerb`, `Metal`, `Special` |

### 벽과 물체 (등록됨)

`PM_GuardrailMetalHF`, `PM_GuardrailWoodHF`, `PM_DynamicHay`, 그리고 `PM_Wall…`: `Basic`, `Bush`, `Cardboard`, `Cloth`, `Concrete`, `HayBale`, `MetalBigObject`, `MetalGate`, `MetalGuardrail`, `MetalNet`, `MetalPlate`, `MetalPole`, `PlasticBarrier`, `PlasticCone`, `PlasticPole`, `Rock`, `Tire`, `Wood`, `WoodFence`, `WoodPole`, `WoodSolid`, `WoodTreeTrunks`.

### 등록되지 않음

`PM_Car`, `PM_Detachables`, `PM_Fallback`, `PM_WallSnow`는 파일로는 있지만 게임의 노면 레지스트리(`DA_PhysMaterialsMappingCommon`)에 없습니다. 등록되지 않은 재질을 쓴 스테이지 충돌체는 스테이지를 불러올 때 게임이 크래시하므로, 빌더는 등록된 재질만 받습니다.

## 노면 변화 코드라이버 콜

노면 콜은 `RoadDetails` 분류의 페이스노트 토큰입니다(표 `DT_PacenoteTokens_EA`). 노면마다 기본 토큰과 "on" 토큰이 있습니다:

| 노면 | 기본 | "On …" | 기본 스테이지에서 쓰는 곳 |
|---|---|---|---|
| 아스팔트 | `Asphalt` | `OnAsphalt` | 그리스 Elatia |
| 자갈 | `Gravel` | `OnGravel` | 그리스 Elatia |
| 푸석한 자갈 | `LoseGravel` (원문대로) | `OnLooseGravel` | 없음 |
| 콘크리트 | `Concrete` | `OnConcrete` | 없음 |
| 눈 | `Snow` | `OnSnow` | 없음 |
| 얼음 | `Ice` | `OnIce` | 없음 |
| 눈과 얼음 | `SnowAndIce` | `OnSnowAndIce` | 없음 |
| 젖음 | `Wet` | | 없음 |
| 진흙 | `Mud` | | 없음 |

기본 페이스노트 표 58개(모든 스테이지, 전체와 짧은 버전, 양방향) 중에서 노면을 콜하는 것은 **그리스 Elatia**뿐이고, 그것도 `OnAsphalt`와 `OnGravel`만 씁니다. 이곳의 자갈은 재질로는 `GravelFine`이고 `OnGravel`로 콜하므로, "loose gravel"이 곧 `GravelFine`의 콜인 것은 아닙니다. 스웨덴 눈 스테이지에는 노면 콜이 없습니다.

Elatia, 전체 스테이지:

| 방향 | 스플라인 거리 | 토큰 | 들리는 것 |
|---|---|---|---|
| 정방향 | 237 m | `Right4 OnGravel` | 첫 콜이 시작 노면을 말함 |
| 정방향 | 9,531 m | `Left4 Short` (다음 콜과 이어짐) | "4 left" |
| 정방향 | 9,609 m | `Dist170 OnAsphalt` | "170, on asphalt": 170 m 앞부터 타막 |
| 정방향 | 10,706 m | `Right3 OnGravel` | 이 코너부터 다시 자갈 |
| 역방향 | 1,430 m | `Left3 OnAsphalt` | 역방향 스테이지는 타막 구간에서 시작 |
| 역방향 | 2,405 m | `Dist200 OnGravel` | 200 m 앞부터 자갈 |
| 역방향 | 12,052 m | `SlowDown OnAsphalt And StopAtMarshals` | 피니시 뒤, 정지 지점까지 타막 |

정리하면 노면 토큰은 바뀌기 바로 앞의 콜에 붙습니다: 거리 콜에 붙으면 "그 거리 뒤부터", 코너에 붙으면 "이 코너부터"라는 뜻이고, 첫 콜은 시작 노면을 말할 수 있습니다. ACRMG는 아직 스스로 노면 변화를 콜하지 않습니다: 페이스노트 단계에서 콜에 손으로 더하는 단어입니다(`OnGravel`, `OnAsphalt`, ..., 표기는 `ON GRV`, `ON TAR`). 앞으로 스테이지 파일의 노면 변화에서 같은 방식으로 넣을 계획입니다: `TarmacSmooth` → `OnAsphalt`, `GravelHard`와 `GravelFine` → `OnGravel`(Elatia처럼).

[경로 파일](Route-files-ko)(노면 플레이스마크)과 [스테이지 파일](Stage-file-ko)도 참고하세요.
