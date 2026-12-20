# 경로 파일 (KML, GPX)

[English](Route-files) | **한국어**

> **구현되어 있습니다:** `acr-map-generator import-route --all <file>`(파일의 모든 스테이지) 또는 `import-route <id> <file> --pick "SS1 Maurines"`(스테이지 하나)([docs/route-import.md](https://github.com/icq4ever/ACRMapGenerator/blob/main/docs/route-import.md)(영어)). [스테이지 파일 (TOML)](Stage-file-ko)에 설명한 형식으로 스테이지 파일을 씁니다. 아래 규칙에 대한 의견을 환영합니다.

경로 파일은 스테이지마다 **선**과, 계측 지점과 노면 변화가 어디에 있는지를 알려 줍니다. 선은 도로입니다: 빌드는 그린 그대로 선을 따라갑니다(<abbr title="OpenStreetMap: ACRMG가 도로를 가져오는 공개 세계 지도">OSM</abbr>은 도로 이름과 노면을 주고, <abbr title="Light detection and ranging: 보통 항공기에서 쏘는 레이저 스캐너로, 지면과 그 위에 서 있는 것을 점으로 측정합니다">LiDAR</abbr>는 선을 다듬을 제안을 찾습니다). 새 프로젝트를 경로 파일에서 만들거나 가져오기를 하면 프로젝트가 생깁니다: 스테이지마다 폴더 하나에 그 경로 파일 `<stage>/<stage>.route.geojson`과 스테이지 파일 `<stage>/<stage>.toml`([스테이지 파일](Stage-file-ko))이 들어갑니다. 연 경로 파일은 읽기만 합니다. 모든 것이 어디에 저장되는지: [프로젝트와 폴더](Projects-and-folders-ko).

```
route file (KML/GPX) ──► New project / import-route ──► <project>/<stage>/ ──► Fetch, Build ──► <stage>/stage_ir/ ──► builder ──► ACR stage
```

## 파일 하나는 장소 하나, 폴더 하나는 스테이지 하나

게임 메뉴에서 웨일스 같은 장소가 그 스테이지들을 나열하는 것과 같습니다:

| 경로 파일 | 게임 | 예 |
|---|---|---|
| 파일 (프로젝트의 이름) | **장소** | `Lozère` |
| 폴더 | **스테이지** | 설명이 `Maurines`인 `SS1` (또는 이름 `SS1 Maurines`) |
| 폴더 안의 선 + 그 플레이스마크 | 경로, 계측 지점, 노면 | `route`, `start`, `GravelFine` |

```
uv run acr-map-generator import-route --all lozere.kml
```

프로젝트 폴더에 프로젝트 `lozere/`를 씁니다: 프로젝트 파일 `lozere.acrmg`(장소 Lozère, 이름은 파일에서, 국가는 위치에서)와 스테이지마다 폴더 하나, `ss1/`, `ss2/`, ...(스테이지 id `lozere_ss1`, `lozere_ss2`). 플레이스마크가 없는 선(연결 구간)은 건너뜁니다. 파일 하나에 랠리나 지역 전체가 들어가서 공유하기 쉽습니다.

## 경로 그리기

**어디서든 그리고, 앱에서 마무리합니다.** 스테이지의 선은 아무 지도 도구에서나 그리고, 그다음 ACRMG 앱([앱 (GUI)](App-ko))에서 항공사진을 보며 그 선 위에 계측 지점과 노면을 놓습니다. 플레이스마크도 선과 같은 도구에서 그릴 수 있습니다(이름은 아래 참고).

### 선 그리기

<abbr title="Google Earth의 장소와 선 파일 형식">KML</abbr>, <abbr title="압축한 KML 파일">KMZ</abbr>, <abbr title="GPS exchange format: GPS 기기와 앱의 트랙과 경로">GPX</abbr>, <abbr title="지도 도형을 담는 JSON 형식">GeoJSON</abbr>으로 내보낼 수 있는 도구라면 무엇이든 됩니다:

- **Google Earth (웹)** (추천): 스테이지마다 폴더 하나를 만들어 그 안에 선을 넣고, *File → Export as KML file*. 인터페이스가 가장 알기 쉽습니다: 폴더가 있고, 플레이스마크 이름이 지도에 보입니다.
- **Google My Maps:** 스테이지마다 레이어 하나(레이어는 폴더로 내보내집니다), 그다음 KML/KMZ로 내보냅니다.
- **uMap** ([umap.openstreetmap.fr](https://umap.openstreetmap.fr), OpenStreetMap 기반): OpenStreetMap 기반 도구를 원할 때 씁니다. 마커 이름이 보이도록 라벨을 켭니다. GPX를 가져올 수 있고 KML / GPX / GeoJSON으로 내보냅니다.

가져오기는 파일에서 도로와 위치만 가져옵니다. 도로의 모양은 OpenStreetMap과 LiDAR에서 옵니다.

### 앱에서 마무리하기

앱에서 파일을 열면 스테이지가 도로에 맞춰져 지도에 나옵니다. 이 방법이 쉬운 이유:

- **선이 도로에 붙습니다.** 앱에서 새 스테이지를 그리면 클릭할 때마다 OpenStreetMap 도로를 따라 앞 클릭과 이어집니다. 다른 도구에서 그린 선은 그린 그대로 둡니다: 앱에서 LiDAR와 항공사진 위에서 다듬습니다.
- **플레이스마크가 미리 만들어져 있습니다.** 출발, 스플릿, 피니시, 정지 지점과 모든 노면이 버튼입니다: 경로를 클릭하고 하나를 고릅니다. 입력할 이름도, 오타도 없고, 정확히 경로 위에 놓입니다.
- **노면은 OpenStreetMap에서 시작합니다.** 앱이 각 도로의 OSM 태그(그 `surface`, 없으면 도로 종류: 트랙은 자갈)로 타막이나 자갈을 제안하고, 흐린 태그로 보여 줍니다. 클릭 한 번으로 모두 가져오거나, 하나씩 가져옵니다.
- **항공사진으로 확인합니다.** 배경을 <abbr title="국가 측량 기관: Institut national de l'information géographique et forestière(프랑스), Instituto Geográfico Nacional(스페인)">IGN</abbr> 항공사진이나 적외선 사진으로 바꾸고(B), 보는 동안 선을 숨기고(Space를 누르고 있기), 노면 변화를 도로가 실제로 바뀌는 곳으로 끌어 옮기고, 클릭해서 종류를 바꿉니다.
- **바로 보입니다.** 무엇을 바꾸든 경로를 다시 맞추고 노면 구간, 계측 길이, 경고를 갱신합니다(경고를 클릭하면 그 위치를 보여 줍니다).
- **프로젝트와 함께 저장됩니다.** 저장은 프로젝트 안에 각 스테이지의 경로 파일(`<stage>/<stage>.route.geojson`)을 씁니다. 연 파일은 읽기만 합니다. KML 내보내기는 모든 스테이지를 다시 공유할 KMZ 하나로 씁니다(Google My Maps, Google Earth). 랠리 스테이지 지도의 아이콘이 들어가며, 일반 KML을 고를 수도 있습니다. 노면 플레이스마크는 빠집니다: 프로젝트를 통째로 넘기려면 프로젝트 내보내기(설정)를 씁니다.

그러니 스테이지 하나는 이렇습니다: Google Earth에서(또는 앱에서) 선을 그리고, 앱에서 열고, 플레이스마크를 놓고, 저장합니다.

그리는 방법:

- **프로젝트 이름은 장소 이름으로**, 예: `Lozère`. 게임 메뉴의 장소가 됩니다(국가는 빼세요: 국기로 보입니다).
- **스테이지마다 폴더 하나**, 이름은 스테이지 코드로, 예: `SS1`, 폴더 설명에는 장소, 예: `Maurines`(메뉴 이름). 폴더 이름을 `SS1 Maurines`로 해도 됩니다. 앱이 코드와 설명으로 나눠 저장합니다.
- **폴더 안에 선 하나**, **주행 순서대로** 그립니다(점의 순서가 주행 방향입니다). 이름은 아무것이나 됩니다, 예: `route`.
- **선은 도로입니다**: 도로를 따라 그리고(앱의 새 스테이지는 OSM 도로를 대신 따라가 줍니다), 그다음 앱에서 LiDAR와 항공사진 위에서 다듬습니다. 교차로를 두 번 지나거나 스스로 교차하는 선도 괜찮습니다.
- **선은 출발선 100–200 m 앞에서 시작하고** **정지 지점을 지나서 끝냅니다**. 선의 첫 점이 게임에서 도로가 시작되는 곳입니다. 진입 구간이 80 m보다 짧으면 가져오기가 도로를 따라 경로를 뒤로 늘립니다.
- 닫힌 도형(폴리곤)은 그리지 마세요.

폴더 없이도 됩니다: 선 이름을 `<stage code> <place>`로, 모든 플레이스마크 이름을 `<stage code> <name>`(`SS1 start`)으로 합니다. 선이 하나뿐인 파일에서는 코드를 빼도 됩니다.

## 플레이스마크 이름

이름은 대소문자를 구분하지 않고, 앞뒤 공백은 무시하며, 설명도 무시합니다. 스테이지 폴더 안에서는(또는 스테이지가 하나인 파일에서는) 이름만 씁니다: `start`, `split`, `TarmacSmooth`. 그 밖의 곳에서는 스테이지 코드를 붙입니다: `SS1 start`.

### 계측 지점

| 이름 | 다른 이름 | 뜻 | 없으면 |
|---|---|---|---|
| `start` | `SS` | 출발선. 게임이 차의 대기 위치와 출발 마셜을 그 바로 앞에 둡니다. | 선 시작에서 80 m 뒤 |
| `split` | | 스플릿 타임. 하나도 주지 않거나, 둘 이상 줍니다: 스플릿마다 섹터가 하나씩 늘어납니다(게임 자체 스테이지는 스플릿이 최대 5개). | 스테이지의 1/3과 2/3 |
| `finish` | `FF` | 플라잉 피니시: 여기서 계측이 멈춥니다. | 선 끝에서 150 m 앞 |
| `stop` | `Stop control` | 정지 지점(stop control): 피니시 뒤에 차가 멈추는 곳. | 피니시 뒤 게임이 정한 거리 |

### 도로 노면

노면 플레이스마크는 다음 노면 플레이스마크나 끝까지 "**여기서부터**"를 뜻합니다. 이름은 게임 자체의 물리 재질입니다:

| 이름 | 노면 | 비슷한 기본 스테이지 |
|---|---|---|
| `TarmacSmooth` | 타막 | 알자스, 몬테카를로 |
| `GravelHard` | 자갈 | 웨일스 |
| `GravelFine` | 고운 자갈 | 그리스 |
| `Rock` | 바위 (자갈 계열 노면) | |
| `SnowSweden`, `DeepSnowSweden`, `SnowBankSweden`, `DeepSnowLivigno`, `IceLivigno` | 눈, 얼음 | 스웨덴, Livigno |
| `Concrete` | 콘크리트: 게임에서는 연석, 짧은 구간에만 | |
| `Cobblestones` | 돌길(포석): 실험적, 미완성으로 보임 | |
| `Grass`, `GrassGreece`, `GrassWales`, `GrassFinland`, `Sand` | 풀, 모래: 도로용이 아님(유효한 트랙이 아님) | |

기본 스테이지가 이 재질들을 어떻게 쓰는지, 그 설정, 그리고 게임의 다른 모든 재질: [노면](Surfaces-ko).

- 정확히 이 이름들만, 줄임말은 안 됩니다. `tarmac`, `gravel`, `loose`(예전 규칙)는 무시하고, 대신 무엇을 써야 하는지 경고로 알려 줍니다.
- 선 시작에서 25 m 안의 노면 플레이스마크가 스테이지가 시작하는 노면을 정합니다. 없으면 `--surface`로 준 노면입니다(기본값 `GravelHard`).
- 계측 지점과 노면은 이름 하나를 같이 쓸 수 있습니다, 예: `start GravelHard`.
- 노면 뒤에 **모습**을 붙일 수 있습니다. 거기서부터 게임에서 도로가 어떻게 그려지는지입니다: `GravelHard wales`, `TarmacSmooth alsace_dark`, `GravelFine elatia`, 또는 흙길 `GravelFine dirt`(그리고 `dirt_stony`, `dirt_dark`, `dirt_red`). 주행은 그 노면대로입니다. 모습을 받는 것은 `TarmacSmooth`, `GravelHard`, `GravelFine`, `SnowSweden`뿐입니다. 목록은 [노면](Surfaces-ko)에 있습니다.
- 메뉴의 노면 분류와 비율(예: Gravel 88 % / Tarmac 12 %)은 빌드할 때 측정합니다.

### 그 밖의 것

다른 이름의 플레이스마크는 무시하므로, 지도에 메모(마을 이름, 랜드마크)를 남겨 둘 수 있습니다.

## 스테이지 하나 가져오기

`--all`은 모든 폴더를 가져옵니다. 스테이지 하나만 가져오려면 스테이지 id를 주고 폴더 이름, 스테이지 코드, 또는 가져오기가 나열하는 번호로 고릅니다: `import-route lozere_ss1 lozere.kml --pick "SS1 Maurines"`.

도로를 함께 쓰거나 반대 방향으로 달리는 스테이지는 각자 자기 플레이스마크를 가집니다. "여기서부터"가 주행 방향에 따라 달라지기 때문입니다.

## 예시

처음 그린 스테이지 SS1 Maurines(Lozère), Google Earth(웹)에서: 폴더 `SS1 Maurines`에 선 `route`와 플레이스마크가 이름만으로 들어 있고, 다음 스테이지는 자기 폴더로 들어갑니다(아래의 `SS2`):

[![Google Earth (웹): 선 "route"와 그 플레이스마크가 든 폴더 SS1 Maurines](https://raw.githubusercontent.com/wiki/icq4ever/ACRMapGenerator/images/route-files-ss1-google-earth.jpg)](https://raw.githubusercontent.com/wiki/icq4ever/ACRMapGenerator/images/route-files-ss1-google-earth.jpg)

*사진과 지도: Google Earth. 이미지를 클릭하면 원래 크기로 봅니다.*

가져오기가 읽은 모습: OpenStreetMap 도로에 맞춘 선, 선 시작에서의 거리와 함께 경로 위에 놓인 각 플레이스마크, 노면별로 색칠한 계측 구간, 점선으로 표시한 진입 구간(헤어핀 포함)과 정지 지점까지의 나가는 구간:

[![가져오기가 읽은 SS1 Maurines: OpenStreetMap 도로 위의 경로, 거리가 붙은 플레이스마크, 노면 구간](https://raw.githubusercontent.com/wiki/icq4ever/ACRMapGenerator/images/route-files-ss1-imported-v3.jpg)](https://raw.githubusercontent.com/wiki/icq4ever/ACRMapGenerator/images/route-files-ss1-imported-v3.jpg)

*사진 © <abbr title="국가 측량 기관: Institut national de l'information géographique et forestière(프랑스), Instituto Geográfico Nacional(스페인)">IGN</abbr> – <abbr title="IGN의 프랑스 정사영상">BD ORTHO</abbr> (<abbr title="Licence Ouverte 2.0(프랑스, Etalab): 출처를 밝히면 상업적 이용을 포함해 자유롭게 쓸 수 있음">Etalab 2.0</abbr>). 도로 © OpenStreetMap contributors (<abbr title="Open Database License(OpenStreetMap의 라이선스): 데이터베이스용 동일조건변경허락">ODbL</abbr>). 위쪽이 북쪽.*

| 경로를 따라 | 플레이스마크 | |
|---|---|---|
| 0 m | `GravelFine` | 선 시작: 고운 자갈 |
| 142 m | `start` | 진입 구간 142 m |
| 1,154 m | `TarmacSmooth` | 여기서부터 타막 |
| 1,718 m | `split` | |
| 3,618 m | `split` | |
| 4,539 m | `finish` | 계측 길이 4.40 km |
| 4,667 m | `stop` | 피니시 뒤 128 m |
| 4,740 m | 선 끝 | |

저장소에는 이 스테이지가 앱에서 다시 그린 모습으로(지금은 D 65에서 시작합니다) 다른 세 스테이지와 함께, 경로 파일부터 스테이지 파일까지 들어 있습니다: [`examples/la_fauge.zip`](https://github.com/icq4ever/ACRMapGenerator/tree/main/examples) (`la_fauge.kml` → `ss1.toml` … `ss4.toml`). 이 KML은 OpenStreetMap 도로와 <abbr title="국가 측량 기관: Institut national de l'information géographique et forestière(프랑스), Instituto Geográfico Nacional(스페인)">IGN</abbr> 데이터를 따르므로 공유할 수 있습니다(<abbr title="Open Database License(OpenStreetMap의 라이선스): 데이터베이스용 동일조건변경허락">ODbL</abbr>). 어느 필드가 어디서 오는지: [Who fills in what](https://github.com/icq4ever/ACRMapGenerator/blob/main/docs/stage-format.md#who-fills-in-what)(영어).

가져올 때마다 이 두 가지 보기도 `<stage>/build/import/`에 씁니다: `route.png`(위 이미지와 같은 것)와 `route.html`(같은 내용을 브라우저의 OpenStreetMap 지도 위에).

## 검사

가져오기는 고칠 수 있는 것은 고치고 그렇다고 알려 줍니다. 무엇을 뜻했는지 알 수 없을 때만 멈춥니다.

멈추는 경우:

- 플레이스마크가 경로에서 **30 m** 넘게 떨어져 있을 때;
- 계측 플레이스마크의 순서가 틀렸을 때: `start` < `split` < `split` < `finish` < `stop`;
- `start`, `finish`, `stop`이 두 번 나올 때.

경고와 함께 고치는 경우:

- **짧은 진입 구간**(`start` 앞 80 m 미만): 경로를 도로를 따라 100 m까지 뒤로 늘립니다(교차로에서는 직진). 거기서 도로가 끝나면 대신 빌드가 출발을 앞으로 옮깁니다.
- **짧은 끝**(`stop` 뒤 15 m 미만, 또는 `stop`이 없을 때 `finish` 뒤 150 m 미만): 같은 방식으로 앞으로 늘립니다.
- 선의 일부를 따라 **OSM 도로가 없을 때**: 그곳에서는 경로가 그린 선을 따르고, LiDAR가 여전히 도로를 찾습니다. OSM의 보행로와 승마로도 씁니다(랠리가 가끔 그런 길을 엽니다).
- **`split`이 하나:** 무시합니다. 빌드가 1/3과 2/3에 두 개를 놓습니다.
- **`split`이 5개 초과:** 그대로 두고 경고합니다: 게임 자체 스테이지는 최대 5개이고, 그보다 많은 경우는 아직 게임에서 확인하지 않았습니다.

50 m 미만의 노면 구간, 앞의 노면을 반복하는 노면 플레이스마크, 모르는 플레이스마크 이름에도 경고합니다. 게임의 출발 절차에는 출발 앞뒤로 약 30 m의 곧고, 평평하고(< 5 %), 넓은(≥ 4.5 m) 도로가 필요합니다. `start`는 놓인 자리에서 쓰고, 그곳의 도로가 그렇지 않으면 빌드가 경고합니다. `start`가 없으면 빌드가 출발을 그런 첫 지점까지 앞으로 옮기며, 그러면 계측 길이가 바뀝니다.

## 게임이 이 지점들을 쓰는 방법

| 경로 파일 | 게임에서 |
|---|---|
| 선 시작 | 도로 시작 (진입 구간) |
| `start` | 차 대기 위치, 출발 트리거, 출발 마셜이 그 바로 앞에; 계측은 선에서 시작 |
| `split` | 스플릿 타임, 각각 뒤에 섹터 하나 |
| `finish` | 계측 멈춤 |
| `stop` | 정지 구역과 정지 지점 마셜; 경기 후 카메라 |
| 선 끝 | 도로 끝 |

경로가 스스로 교차하거나 교차로를 두 번 지나는 곳에서는 게임에서 운전자가 가로질러 갈 수 있습니다: [issue #9](https://github.com/icq4ever/ACRMapGenerator/issues/9).

## 남은 질문

- 30 m와 50 m 한도는 첫 추정치이고, 실제 파일로 조정할 것입니다.

[Stage IR이란?](What-is-a-Stage-IR-ko)과 [EA WRC 팬 지도](EA-WRC-fan-maps-ko)(팬이 만든 경로 지도)도 참고하세요.
