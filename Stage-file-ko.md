# 스테이지 파일 (TOML)

[English](Stage-file) | **한국어**

스테이지마다 프로젝트 안의 자기 폴더에 <abbr title="일반 텍스트 설정 형식; ACRMG의 스테이지 파일이 이 형식을 씁니다">TOML</abbr> 파일 하나가 있습니다: `<project>/<stage>/<stage>.toml`(스테이지 id `<project>_<stage>`). 프로젝트 파일 `<project>.acrmg`는 장소가 게임 메뉴에 어떻게 나오는지를 정합니다([프로젝트와 폴더](Projects-and-folders-ko)). 도로 자체는 스테이지 경로 파일(`<stage>.route.geojson`)의 선이고, 스테이지 파일은 계측 지점이 어디에 있는지, 노면이 어디서 바뀌는지, 어느 갈림길을 남기는지, 스테이지가 메뉴에 어떻게 나오는지를 적습니다. 앱의 다른 단계에서 정한 것도 담습니다: 도로변, 나무, 지면의 모습(2 · 지형), 아이템(3 · 아이템), 리플레이 카메라(5 · 카메라), 스테이지 자체의 메뉴 그림을 자르는 위치(7 · 메뉴). 그 밖의 모든 것(도로 노면 자체, 도로의 폭과 높이, 지형)은 스테이지를 빌드할 때 <abbr title="Light detection and ranging: 보통 항공기에서 쏘는 레이저 스캐너로, 지면과 그 위에 서 있는 것을 점으로 측정합니다">LiDAR</abbr>에서 측정합니다.

전체 레퍼런스는 저장소의 [docs/stage-format.md](https://github.com/icq4ever/ACRMapGenerator/blob/main/docs/stage-format.md)(영어)이고, 코드와 함께 갱신되는 것은 그쪽입니다. 이 페이지는 개요입니다.

## 왜 자체 형식인가

처음의 스테이지 파일은 rally-maps.com의 스테이지 페이지(대회, 스테이지 이름, 길이, 거리 표시)를 따랐고, 거기서 스테이지를 가져오는 것이 계획이었습니다. rally-maps.com은 자동 접근을 막고 있고, 데이터 사용에 대해 관리자에게 문의했지만 답을 받지 못했습니다. 그래서 그 위에 쌓는 것을 그만두었습니다. 스테이지 파일은 이제 **ACRMG 자체 형식 `acrmg/stage` 버전 1**이고, 어떤 웹사이트가 아니라 **Assetto Corsa Rally** 자체의 테이블을 본떴습니다. rally-maps.com 페이지는 다른 페이지처럼 여전히 `[[links]]`에 참고로 넣을 수 있습니다.

예전 형식(`schema = "acr-map-generator/stage"`)의 파일은 거부하고, 레퍼런스의 변환표를 안내합니다.

## 게임과의 대응

| 스테이지 파일 | Assetto Corsa Rally |
|---|---|
| `[location]` id, name, country, surface (프로젝트 파일 `<project>.acrmg` 안) | 메뉴의 장소 (`DT_TracksLocations`): 국기, 노면 분류 Gravel / Tarmac / Snow; 그 행 이름은 `AcrMg` 뒤에 장소가 붙은 것 (`AcrMgCorsica`) |
| `[stage]` name | 메뉴의 스테이지 (`DT_Tracks` / `DT_TracksVariants`); 그 행도 `AcrMg`로 시작해서(`AcrMgCorsicaSS8`) 다른 스테이지 모드의 것과 겹치지 않음 |
| `[timing]` start | `RaceSector0`: 출발선; 차가 기다리고 출발 트리거가 그 바로 앞에 섬 |
| `[timing]` splits (둘 이상) | `RaceSector1` .. `RaceSectorN-1`: 섹터는 스플릿보다 하나 많음; 게임 자체 스테이지는 섹터가 3~6개 |
| `[timing]` finish | `RaceSectorN`: 플라잉 피니시 |
| `[timing]` stop | 정지 구역, 정지 지점 마셜, 경기 후 카메라 |
| `route.surface`, `[[route.surfaces]]` | 물리 재질 `TarmacSmooth`, `GravelHard`, `GravelFine` |
| (빌드할 때 측정) | 길이, 고도, 도로 폭(계측 구간 도로 폭의 중앙값), 출발 위치, 노면 비율(예: Tarmac 76 % / Gravel 24 %), 섹터 길이, 난이도(1~10, 페이스노트로 추정) |

## 예시

저장소의 La Fauge 프로젝트입니다([`examples/la_fauge.zip`](https://github.com/icq4ever/ACRMapGenerator/tree/main/examples); 여기 보이는 것은 [`tests/fixtures/la_fauge/`](https://github.com/icq4ever/ACRMapGenerator/tree/main/tests/fixtures/la_fauge)에 테스트용으로 남겨 둔 예전 사본입니다). 경로 파일에서 `import-route --all`로 만든 뒤 앱에서 다듬었습니다. 그 프로젝트 파일 `la_fauge.acrmg`:

```toml
schema = "acrmg/project"
version = 1

[location]
id = "la_fauge"
name = "La Fauge"
country = "FR"
```

그리고 첫 스테이지 `ss1/ss1.toml`(스테이지 id `la_fauge_ss1`; 줄임; 선은 `ss1/ss1.route.geojson`에 있습니다). 어느 필드를 가져오기가 채우고, 어느 것을 직접 채우고, 어느 것을 빌드가 측정하는지: [Who fills in what](https://github.com/icq4ever/ACRMapGenerator/blob/main/docs/stage-format.md#who-fills-in-what)(영어).

```toml
schema = "acrmg/stage"
version = 1

[stage]
name = "Maurines"
title = "SS1 Maurines"

[event]
code = "SS1"

[route]
roads = ["D 413", "D 13"]
surface = "TarmacSmooth"          # from the line start (placemark TarmacSmooth)

[[route.surfaces]]                # gravel from here on (placemark GravelHard)
surface = "GravelHard"
lat = 44.8690471
lon = 3.1034585

[[route.surfaces]]                # tarmac from here on (placemark TarmacSmooth)
surface = "TarmacSmooth"
lat = 44.8660435
lon = 3.0928983

[timing]
start = { lat = 44.8677550, lon = 3.1056605 }
splits = [{ lat = 44.8676926, lon = 3.0875086 }, { lat = 44.8782850, lon = 3.0850394 }]
finish = { lat = 44.8851119, lon = 3.0855985 }
stop = { lat = 44.8853474, lon = 3.0840193 }

[export.stage_ir]
id = "la_fauge_ss1"
```

## 규칙 요약

- **경로:** 스테이지 경로 파일의 선이 도로입니다. 도로가 시작되는 곳(출발선 80 m 이상 앞)부터 정지 지점 뒤 15 m 이상까지입니다. 빌드는 선을 그대로 따라가고, LiDAR는 선을 다듬을 제안을 줍니다. `[[route.waypoints]]`나 `[[centreline.manual]]`가 있는 파일(0.4.0 이전)은 거부합니다.
- **노면:** `route.surface`는 선 시작의 노면입니다. 각 `[[route.surfaces]]` 지점이 "여기서부터" 노면을 바꿉니다. 이름은 게임의 것으로 16가지입니다: `TarmacSmooth`(타막, 알자스처럼), `GravelHard`(자갈, 웨일스처럼), `GravelFine`(고운 자갈, 그리스처럼), `Rock`, 스웨덴과 Livigno의 눈과 얼음, 그리고 `Concrete`, `Cobblestones`, `Sand`와 풀들. 모두 도로에 맞지는 않습니다: `Concrete`는 게임에서 연석이고, `Cobblestones`는 미완성으로 보이고, 풀과 모래는 유효한 트랙이 아닙니다. [노면](Surfaces-ko) 참고.
- **계측:** 출발, 스플릿 둘 이상(또는 없음: 그러면 1/3과 2/3), 피니시, 정지 지점. 모두 선택 사항이고, 모든 지점은 도로 위에 있습니다. 출발은 놓인 자리에서 쓰며, 그곳의 도로가 곧고 평평하고 넓지 않으면 경고합니다. 출발이 없으면 빌드가 첫 번째 곧고 평평한 지점에 놓습니다. 게임의 출발 절차가 커브에서는 작동하지 않기 때문입니다.
- **지점은 좌표입니다**(도로에서 30 m 안). 그래서 경로를 다시 빌드해도 제자리에 있습니다. 빌드가 지점을 LiDAR 도로 위에 놓고 순서를 확인합니다.
- **아이템**(3 · 아이템)은 규칙으로든 손으로든 놓인 그대로 적습니다. 도로를 따라: `[roadside]` 구간(배수로, 가드레일, 울타리, 관중 펜스, 테이프, `barbed_net`, `safety_net`, ...). 어디든: `[rally]` 물체(표지, `canopy_tent`, 차량, 관중, 시케인과 건초 더미: `hay_bale`은 랩 건초 더미, `straw_bale`, 그리고 세워 놓은 `hay_bale_standing`, `straw_bale_standing`). 손으로 심은 나무는 `[planting]`, 손으로 놓은 카메라는 `[replay]`입니다.
- **메뉴 값은 측정합니다.** 입력하지 않습니다: 길이, 고도, 노면 비율, 도로 폭, 난이도. `length_km`는 비교용으로 공표된 길이일 뿐입니다.

[경로 파일](Route-files-ko)(경로 파일을 그리고 가져오기)과 [Stage IR이란?](What-is-a-Stage-IR-ko)(빌드가 스테이지 파일로 만드는 것)도 참고하세요.
