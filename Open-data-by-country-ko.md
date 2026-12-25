# 나라별 공개 데이터

[English](Open-data-by-country) | **한국어**

ACRMG는 공개 데이터로만 스테이지를 만듭니다. 이 페이지는 나라마다 스테이지에 필요한 국가 데이터를 정리합니다: **지형**(고도), **나무**(수목고), **지면 영상**(정사영상). 도로는 어디서나 OpenStreetMap에서 가져옵니다.

> **마지막 확인**
>
> - 2026-11: 나라 전반
> - 2026-12: 항공사진 라이선스, 영국과 아일랜드, 데이터마다 받는 방법
> - 2026-12-19: 독일 16개 주, 대한민국
> - 2026-12-26: 스페인(지형, 포인트 클라우드, 토지 피복)
>
> 출처는 각 발행 기관의 자체 페이지입니다. *미확인*은 공식 출처에서 확인하지 못했다는 뜻입니다. provider를 작성하기 전에는 항상 라이선스 페이지를 다시 확인하세요.

## ACRMG가 쓰는 것

지금 ACRMG가 어디서 무엇을 쓰는지 정리했습니다(릴리스 0.12.0, 2026-12-24; 프랑스와 에스토니아의 토지 피복은 0.10.0부터). *다음 릴리스*라고 적은 것은 소스 코드에는 있고 내려받는 앱에는 아직 없습니다. 스테이지는 데이터 종류마다, ACRMG에 그 나라 공개 데이터의 출처가 있으면 그것을, 없으면 전 세계 데이터를 받습니다.

| 지역 | 지형 | 나무(수목고) | 포인트 클라우드 | 항공사진(지면 색, 지도) |
|---|---|---|---|---|
| 오스트리아 | Copernicus, 30 m | — | — | basemap.at, 30 cm |
| 체코 | Copernicus, 30 m | — | — | <abbr title="Český úřad zeměměřický a katastrální: 체코 측량·지도·지적청">ČÚZK</abbr>, 25 cm |
| 에스토니아 | Maa- ja Ruumiamet DTM, 1 m | Maa- ja Ruumiamet nDSM, 1 m | Maa- ja Ruumiamet LAZ, 약 4점/m² (1 km 도엽을 통째로 받음: 7.7 km 스테이지에 약 440 MB) | Maa- ja Ruumiamet, 40 cm |
| 프랑스(코르시카 포함) | <abbr title="국가 측량 기관: Institut national de l'information géographique et forestière(프랑스), Instituto Geográfico Nacional(스페인)">IGN</abbr> <abbr title="Light detection and ranging: 보통 항공기에서 쏘는 레이저 스캐너로, 지면과 그 위에 서 있는 것을 점으로 측정합니다">LiDAR</abbr> HD, 0.5 m | <abbr title="국가 측량 기관: Institut national de l'information géographique et forestière(프랑스), Instituto Geográfico Nacional(스페인)">IGN</abbr> LiDAR HD, 0.5 m | <abbr title="국가 측량 기관: Institut national de l'information géographique et forestière(프랑스), Instituto Geográfico Nacional(스페인)">IGN</abbr> LiDAR HD | <abbr title="국가 측량 기관: Institut national de l'information géographique et forestière(프랑스), Instituto Geográfico Nacional(스페인)">IGN</abbr> <abbr title="IGN의 프랑스 정사영상">BD ORTHO</abbr>, 20 cm |
| 폴란드 | GUGiK, 1 m | GUGiK, 1 m | GUGiK LAZ, 4–20점/m² (서버가 EU에서만 응답하는 것으로 보임, 그 밖에서는 Copernicus, 30 m) | Sentinel-2, 10 m |
| 스페인(카탈루냐 제외) | *다음 릴리스:* CNIG 0.5 m(직접 내려받은 파일), 도로에서 먼 곳은 IGN MDT05 5 m. 그 전까지 Copernicus, 30 m | *다음 릴리스:* 포인트 클라우드로 만듦, 1 m | *다음 릴리스:* PNOA-LiDAR 3차 측량, 약 5점/m²(직접 내려받은 파일) | <abbr title="국가 측량 기관: Institut national de l'information géographique et forestière(프랑스), Instituto Geográfico Nacional(스페인)">IGN</abbr> <abbr title="Plan Nacional de Ortofotografía Aérea: 스페인 국가 항공사진">PNOA</abbr>, 25 cm |
| 스페인: 카탈루냐 | ICGC LiDAR, 0.5 m | *다음 릴리스:* 포인트 클라우드로 만듦, 1 m | ICGC LiDAR, 약 25점/m² (1 km 도엽을 통째로 받음: 하나에 250–420 MB) | <abbr title="국가 측량 기관: Institut national de l'information géographique et forestière(프랑스), Instituto Geográfico Nacional(스페인)">IGN</abbr> <abbr title="Plan Nacional de Ortofotografía Aérea: 스페인 국가 항공사진">PNOA</abbr>, 25 cm |
| 스위스 | Copernicus, 30 m | — | — | swisstopo <abbr title="swisstopo의 스위스 정사영상 모자이크">SWISSIMAGE</abbr>, 10 cm |
| 영국: 웨일스 | Welsh Government LiDAR, 1 m | Welsh Government LiDAR, 1 m | — | Sentinel-2, 10 m (공개 항공사진 없음) |
| 캐나다: 퀘벡 | Copernicus, 30 m | — | — | <abbr title="Ministère des Ressources naturelles et des Forêts(퀘벡)">MRNF</abbr>, 25 cm |
| 미국(알래스카 제외) | Copernicus, 30 m | — | — | <abbr title="U.S. Geological Survey(미국 지질조사국)">USGS</abbr> (<abbr title="National Agriculture Imagery Program(미국): 항공사진">NAIP</abbr>), 약 1–2 m |
| 일본 | Copernicus, 30 m | — | — | <abbr title="Geospatial Information Authority of Japan(일본 국토지리원)">GSI</abbr>, 20–50 cm |
| 그 밖 | Copernicus, 30 m | — | — | Sentinel-2, 10 m |

**토지 피복**(도로변 땅이 무엇인지: 밭, 초지, 숲, 덤불, 마당, 습지)은 1 · 경로와 2 · 지형의 지도에 보이고, 게임 자체 지면 텍스처에 쓰입니다:

| 지역 | 토지 피복 |
|---|---|
| 에스토니아 | ETAK, 에스토니아 지형 데이터베이스(Maa- ja Ruumiamet) |
| 프랑스(코르시카 포함) | <abbr title="국가 측량 기관: Institut national de l'information géographique et forestière(프랑스), Instituto Geográfico Nacional(스페인)">IGN</abbr> BD TOPO, BD CARTO, BD Forêt V2와 농민이 신고한 필지(RPG), 보호 습지 |
| 스페인(카탈루냐, 발레아레스, 카나리아 포함) | *다음 릴리스:* 2017년 SIOSE AR(IGN과 자치 지방) 위에 농민이 해마다 신고하는 작물(SIGPAC, FEGA)을 겹침. 둘 다 CC BY 4.0 |
| 그 밖 | — |

밭이 푸른지 익었는지는 항공사진의 색으로 정합니다. 지도 서버가 응답하지 않으면 Fetch는 그것 없이 진행합니다. 출처와 분류: [docs/data-sources.md, "Land cover"](https://github.com/icq4ever/ACRMapGenerator/blob/main/docs/data-sources.md#land-cover)(영어).

### 전 세계 데이터가 스테이지에 미치는 영향

- **Copernicus 지형**(30 m)은 표면 모델입니다: 나무 아래에서는 나무 꼭대기의 높이를 주므로 숲속 도로가 너무 높게 나오고, 도로 모양도 거칩니다. 어디서든 스테이지를 시험해 볼 수는 있지만, 좋은 스테이지에는 그 나라의 LiDAR가 필요합니다.
- **나무 데이터 없음:** 갈림길은 시야 거리로만 잘리고, 나무가 둘러싸 가리는 곳에서 잘리지 않습니다.
- **포인트 클라우드 없음:** 도로의 중앙선과 폭을 LiDAR 점이 아니라 지형만으로 잽니다.
- **Sentinel-2 영상**(10 m)은 지면과 지도에 색을 입히지만, 픽셀 하나가 10 m라서 도로 자체는 보이지 않습니다.
- **토지 피복 지도 없음:** 게임 자체 지면 텍스처에서 트인 땅을 풀 한 가지가 덮습니다. 프랑스와 에스토니아, 다음 릴리스부터 스페인은 밭, 초지, 숲 바닥, 마당, 늪마다 텍스처를 받습니다.

### 항공사진 참고

- **퀘벡:** 타일 서비스 자체에는 라이선스가 적혀 있지 않습니다. 같은 영상의 데이터셋 라이선스인 <abbr title="Creative Commons Attribution: 출처를 밝히면 상업적 이용을 포함해 자유롭게 쓸 수 있음">CC BY</abbr> 4.0으로 쓰고 있으며, <abbr title="Ministère des Ressources naturelles et des Forêts(퀘벡)">MRNF</abbr>에 아직 확인해야 합니다.
- **에스토니아:** 기관의 <abbr title="Web Map Tile Service: 미리 잘라 둔 지도 타일을 줌과 번호로 내어 주는 서버">WMTS</abbr>에서 받습니다. 기관의 <abbr title="Web Map Service: 요청한 영역의 그림을 그려 주는 서버">WMS</abbr>는 그림 위에 기관 이름을 찍습니다. 빌드한 스테이지의 크레딧에는 라이선스가 요구하는 대로 Fetch한 날짜가 들어갑니다. 기관은 나중에 해상도를 낮추거나 로그인을 요구할 수 있다고 밝혔습니다.
- **Fetch 중에 나라 서버가 멈춘 경우:** 스테이지는 경고와 함께 대신 Sentinel-2를 받습니다. 다음 빌드나 업데이트 때 나라 서버를 다시 시도합니다. 앱은 프로젝트를 열 때와 스테이지를 고를 때 백그라운드에서 서버를 확인하고, 서버가 응답하면 Fetch가 주황색으로 바뀝니다.
- **국경 근처:** 스테이지는 중심이 있는 나라의 데이터를 받습니다(국경은 Natural Earth 기준, 약 1 km 오차). 국경 바로 위의 스테이지는 스테이지 파일에 출처를 지정할 수 있습니다. [docs/data-sources.md](https://github.com/icq4ever/ACRMapGenerator/blob/main/docs/data-sources.md#aerial-imagery)(영어) 참고.
- 출처마다의 라이선스, 빌드한 스테이지에 들어가는 출처 표기, 나라를 추가하는 방법: [docs/data-sources.md, "Aerial imagery"](https://github.com/icq4ever/ACRMapGenerator/blob/main/docs/data-sources.md#aerial-imagery)(영어).

다른 나라는 하나씩 추가하고 있습니다: [#38](https://github.com/icq4ever/ACRMapGenerator/issues/38).

## 나라마다 공개하는 것

ACRMG 열:

- **지원**: ACRMG에 provider가 있습니다. **영상 지원**: 항공사진은 쓰고, 지형은 아직 쓰지 않습니다.
- **준비됨**: 지형과 라이선스가 <abbr title="Creative Commons Attribution-ShareAlike: 출처를 밝히면 자유롭게 쓸 수 있고, 그것으로 만든 것도 같은 라이선스를 따름">CC BY-SA</abbr> 스테이지에 문제없지만, ACRMG에 아직 provider가 없습니다.
- **제한**: 무언가 빠졌거나, 제한되었거나, 등록이 필요합니다(비고 참고).
- **없음**: 도로 세부를 만들 만한 공개 지형 데이터가 없습니다.

### 유럽

| 나라 | 지형 | 나무 | 영상 | 라이선스 | ACRMG |
|---|---|---|---|---|---|
| 오스트리아 | [BEV](https://www.bev.gv.at/) <abbr title="Airborne laser scanning: 땅 위를 날며 하는 LiDAR">ALS</abbr> <abbr title="Digital terrain model: 나무와 건물을 뺀 맨땅의 높이">DTM</abbr> 1 m | <abbr title="Airborne laser scanning: 땅 위를 날며 하는 LiDAR">ALS</abbr> <abbr title="Digital surface model: 나무와 건물을 포함한 겉면의 높이">DSM</abbr> − <abbr title="Digital terrain model: 나무와 건물을 뺀 맨땅의 높이">DTM</abbr> | basemap.at 30 cm | <abbr title="Creative Commons Attribution: 출처를 밝히면 상업적 이용을 포함해 자유롭게 쓸 수 있음">CC BY</abbr> 4.0 | 영상 지원; 지형 준비됨 |
| 크로아티아 | <abbr title="Državna geodetska uprava: 크로아티아 측량 기관">DGU</abbr> <abbr title="Digital relief model(체코어, 크로아티아어): DTM">DMR</abbr>은 유료 | — | <abbr title="Web Map Service: 요청한 영역의 그림을 그려 주는 서버">WMS</abbr>만 | — | 없음 |
| 체코 | [ČÚZK](https://cuzk.gov.cz/) <abbr title="Digital relief model(체코어, 크로아티아어): DTM">DMR</abbr> 5G | <abbr title="Digitální model povrchu(체코어): DSM">DMP</abbr> 1G − <abbr title="Digital relief model(체코어, 크로아티아어): DTM">DMR</abbr> | Ortofoto 20 cm | <abbr title="Creative Commons Attribution: 출처를 밝히면 상업적 이용을 포함해 자유롭게 쓸 수 있음">CC BY</abbr> 4.0 | 영상 지원; 지형 준비됨 |
| 에스토니아 | [Maa- ja Ruumiamet](https://geoportaal.maaruum.ee/) <abbr title="Digital terrain model: 나무와 건물을 뺀 맨땅의 높이">DTM</abbr> 1 m, LiDAR | 숲 높이 4 m, <abbr title="Normalised DSM: 땅 위의 높이(DSM − DTM), 곧 나무와 건물">nDSM</abbr> 1 m | 정사영상(개인정보 보호로 제한될 수 있음) | <abbr title="Maa- ja Ruumiamet: 에스토니아 토지공간개발청">MaRu</abbr> 공개 데이터 라이선스(<abbr title="Creative Commons: 공개 라이선스 계열(CC BY, CC BY-SA, CC0)">CC</abbr> 아님; 라이선스 원문을 링크) | 지원: 지형, 수목고, 포인트 클라우드, 영상 |
| 핀란드 | [MML](https://www.maanmittauslaitos.fi/en/node/13295) <abbr title="Digital terrain model: 나무와 건물을 뺀 맨땅의 높이">DTM</abbr> 2 m, 저밀도 포인트 클라우드 | Metsäkeskus <abbr title="Canopy height model: 땅 위 나무의 높이">CHM</abbr>(재작업 중) | <abbr title="Maanmittauslaitos: 핀란드 국토조사청">MML</abbr> 정사영상 | <abbr title="Creative Commons Attribution: 출처를 밝히면 상업적 이용을 포함해 자유롭게 쓸 수 있음">CC BY</abbr> 4.0 | 준비됨 |
| 프랑스 | [LiDAR HD](https://geoservices.ign.fr/lidarhd) <abbr title="Modèle numérique de terrain(프랑스어): DTM">MNT</abbr> 0.5 m, 포인트 클라우드 | <abbr title="Modèle numérique de hauteur(프랑스어): 땅 위 나무와 건물의 높이">MNH</abbr> 수목고 0.5 m | <abbr title="IGN의 프랑스 정사영상">BD ORTHO</abbr> 20 cm | <abbr title="Licence Ouverte 2.0(프랑스, Etalab): 출처를 밝히면 상업적 이용을 포함해 자유롭게 쓸 수 있음">Etalab 2.0</abbr> | 지원 |
| 독일 | 주마다 다름, [독일 주별](#독일-주별) 참고: <abbr title="Digitales Geländemodell(독일어): 각 주의 1 m DTM">DGM1</abbr> 1 m는 16개 주 모두; LiDAR 포인트 클라우드는 8개 주에서 공개 | <abbr title="Digitales Oberflächenmodell(독일어): DSM">DOM</abbr> − <abbr title="Digitales Geländemodell(독일어): 각 주의 1 m DTM">DGM1</abbr>, 또는 주의 nDOM | <abbr title="Digitale Orthophotos(독일어): 항공사진">DOP</abbr> 10–20 cm, 16개 주 모두 | 주마다 <abbr title="Datenlizenz Deutschland – Namensnennung 2.0: 출처를 밝히면 상업적 이용을 포함해 자유롭게 쓸 수 있음">dl-de/by-2.0</abbr>, <abbr title="Datenlizenz Deutschland – Zero 2.0: 출처 표기 없이도 상업적 이용을 포함해 자유롭게 쓸 수 있음">dl-de/zero-2.0</abbr> 또는 <abbr title="Creative Commons Attribution: 출처를 밝히면 상업적 이용을 포함해 자유롭게 쓸 수 있음">CC BY</abbr> 4.0; 모든 주에서 상업적 이용 허용 | 준비됨(지형, 영상); 포인트 클라우드는 8개 주 |
| 그리스 | Ktimatologio <abbr title="Digital elevation model: 높이 격자(보통 맨땅의 높이)">DEM</abbr>, 라이선스 미확인 | — | 미확인 | 미확인 | 없음(확인 필요) |
| 아일랜드 | [GSI Open Topographic LiDAR](https://www.gsi.ie/) 1–2 m, 드문드문(국도, 도시, 남동부 해안) | 드묾(<abbr title="Digital surface model: 나무와 건물을 포함한 겉면의 높이">DSM</abbr>이 적음) | Tailte Éireann 정사영상은 비공개 | <abbr title="Creative Commons Attribution: 출처를 밝히면 상업적 이용을 포함해 자유롭게 쓸 수 있음">CC BY</abbr> 4.0(타일마다 출처 표기: <abbr title="Geological Survey Ireland(아일랜드 지질조사국)">GSI</abbr> / <abbr title="Office of Public Works(아일랜드)">OPW</abbr> / <abbr title="Transport Infrastructure Ireland(아일랜드 교통 인프라청)">TII</abbr>) | 제한(드문드문) |
| 이탈리아: 사르데냐 | [Sardegna Geoportale](https://www.sardegnageoportale.it/) <abbr title="Digital terrain model: 나무와 건물을 뺀 맨땅의 높이">DTM</abbr> 1 m, 해안과 도시만 | 미확인 | 비공개 | <abbr title="Creative Commons Attribution: 출처를 밝히면 상업적 이용을 포함해 자유롭게 쓸 수 있음">CC BY</abbr> 4.0 | 제한 |
| 라트비아 | [LĢIA](https://www.lgia.gov.lv/en/atvertie-dati) LiDAR 포인트 클라우드(<abbr title="Digital terrain model: 나무와 건물을 뺀 맨땅의 높이">DTM</abbr>은 20 m뿐) | 포인트 클라우드에서 | 정사영상 25 cm | <abbr title="Creative Commons Attribution: 출처를 밝히면 상업적 이용을 포함해 자유롭게 쓸 수 있음">CC BY</abbr> 4.0 | 제한(포인트 클라우드 필요) |
| 노르웨이 | [Kartverket](https://hoydedata.no/) <abbr title="Kartverket의 1 m DTM(노르웨이)">DTM1</abbr> 1 m | <abbr title="Kartverket의 1 m DSM(노르웨이)">DOM1</abbr> − <abbr title="Kartverket의 1 m DTM(노르웨이)">DTM1</abbr> | 공개 다운로드 불가 | <abbr title="Creative Commons Attribution: 출처를 밝히면 상업적 이용을 포함해 자유롭게 쓸 수 있음">CC BY</abbr> 4.0(<abbr title="Digital terrain model: 나무와 건물을 뺀 맨땅의 높이">DTM</abbr>) | 준비됨(영상 없음) |
| 폴란드 | [GUGiK](https://www.geoportal.gov.pl/) <abbr title="Numeryczny model terenu(폴란드어): DTM">NMT</abbr> 1 m, LiDAR 4–20점/m² | <abbr title="Numeryczny model pokrycia terenu(폴란드어): DSM">NMPT</abbr> − <abbr title="Numeryczny model terenu(폴란드어): DTM">NMT</abbr> | 정사영상 5–25 cm | 자유 이용, 이름 붙은 라이선스 없음 | 색인 확인; 서버가 EU에서만 응답하는 것으로 보임 ([#548](https://github.com/icq4ever/ACRMapGenerator/discussions/548)) |
| 포르투갈 | [DGT](https://cdd.dgterritorio.gov.pt/) <abbr title="Modelo digital del terreno(스페인어, 포르투갈어): DTM">MDT</abbr> 0.5 m, LiDAR | <abbr title="Modelo digital de superficie(스페인어, 포르투갈어): DSM">MDS</abbr> − <abbr title="Modelo digital del terreno(스페인어, 포르투갈어): DTM">MDT</abbr> | 라이선스 미확인 | <abbr title="Creative Commons Attribution: 출처를 밝히면 상업적 이용을 포함해 자유롭게 쓸 수 있음">CC BY</abbr> 4.0 | 준비됨 |
| 스페인 | [PNOA-LiDAR](https://centrodedescargas.cnig.es/) <abbr title="Modelo digital del terreno(스페인어, 포르투갈어): DTM">MDT</abbr> 0.5–2 m, 포인트 클라우드(3차 측량: 5점/m²) | <abbr title="Digital surface model: 나무와 건물을 포함한 겉면의 높이">DSM</abbr> − <abbr title="Digital terrain model: 나무와 건물을 뺀 맨땅의 높이">DTM</abbr> | <abbr title="Plan Nacional de Ortofotografía Aérea: 스페인 국가 항공사진">PNOA</abbr> 25 cm | <abbr title="Creative Commons Attribution: 출처를 밝히면 상업적 이용을 포함해 자유롭게 쓸 수 있음">CC BY</abbr> 4.0(정해진 출처 표기 문구) | 지원: 영상; 다음 릴리스: 5 m 지형, 토지 피복, 직접 내려받은 파일의 정밀 지형과 포인트 클라우드 ([#547](https://github.com/icq4ever/ACRMapGenerator/discussions/547)) |
| 스페인: 카탈루냐 | [ICGC](https://www.icgc.cat/) <abbr title="Digital terrain model: 나무와 건물을 뺀 맨땅의 높이">DTM</abbr> 0.5 m, LiDAR | <abbr title="Digital surface model: 나무와 건물을 포함한 겉면의 높이">DSM</abbr> − <abbr title="Digital terrain model: 나무와 건물을 뺀 맨땅의 높이">DTM</abbr> | <abbr title="Institut Cartogràfic i Geològic de Catalunya: 카탈루냐 측량 기관">ICGC</abbr> 정사영상 | <abbr title="Creative Commons Attribution: 출처를 밝히면 상업적 이용을 포함해 자유롭게 쓸 수 있음">CC BY</abbr> 4.0 | 지원: 지형, 포인트 클라우드; 영상은 PNOA |
| 스웨덴 | [Lantmäteriet](https://api.lantmateriet.se/stac-hojd/v1/) grid 1+ 1 m, LiDAR | 포인트 클라우드 − <abbr title="Digital terrain model: 나무와 건물을 뺀 맨땅의 높이">DTM</abbr> | 비공개 | <abbr title="Creative Commons Attribution: 출처를 밝히면 상업적 이용을 포함해 자유롭게 쓸 수 있음">CC BY</abbr> 4.0 / <abbr title="Creative Commons Zero: 권리를 주장하지 않음, 출처 표기 불필요">CC0</abbr>(Geotorget 계정 필요) | 제한 |
| 스위스 | [swisstopo](https://www.swisstopo.admin.ch/) swissALTI3D 0.5 m, swissSURFACE3D 포인트 클라우드 | swissSURFACE3D 래스터 − <abbr title="Digital terrain model: 나무와 건물을 뺀 맨땅의 높이">DTM</abbr> | <abbr title="swisstopo의 스위스 정사영상 모자이크">SWISSIMAGE</abbr> 10 cm | swisstopo 무료 지리 데이터(<abbr title="Open government data: 정부 공개 데이터">OGD</abbr>) | 영상 지원; 지형 준비됨 |
| 영국: 잉글랜드 | [EA LIDAR Composite DTM](https://environment.data.gov.uk/) 1 m(~99%), 포인트 클라우드(5 km zip) | EA Vegetation Object Model 1 m, 또는 first-return <abbr title="Digital surface model: 나무와 건물을 포함한 겉면의 높이">DSM</abbr> − <abbr title="Digital terrain model: 나무와 건물을 뺀 맨땅의 높이">DTM</abbr> | Vertical Aerial Photography: <abbr title="Open Government Licence(영국): 출처를 밝히면 상업적 이용을 포함해 자유롭게 쓸 수 있음">OGL</abbr>이지만 드문드문(홍수·해안 사업), <abbr title="큰 항공사진용 압축 형식; 전용 소프트웨어가 필요함">ECW</abbr> zip, 타일 서비스 없음; <abbr title="Aerial Photography Great Britain: 공공기관에만 이용이 허락되며, 공개되지 않음">APGB</abbr>와 <abbr title="Ordnance Survey: 그레이트브리튼 측량 기관">OS</abbr>는 비공개 | <abbr title="Open Government Licence(영국): 출처를 밝히면 상업적 이용을 포함해 자유롭게 쓸 수 있음">OGL</abbr> v3 | 준비됨(<abbr title="Web Coverage Service: 요청한 영역의 원본 데이터(예: 높이)를 돌려주는 서버">WCS</abbr> 요청 수 제한: 속도 조절 필요) |
| 영국: 북아일랜드 | [OSNI](https://www.opendatani.gov.uk/) 10 m <abbr title="Digital terrain model: 나무와 건물을 뺀 맨땅의 높이">DTM</abbr>, 북아일랜드 전체; 1 m LiDAR는 ~14%(하천 유역) | 1 m 구역에서 <abbr title="Digital surface model: 나무와 건물을 포함한 겉면의 높이">DSM</abbr> − <abbr title="Digital terrain model: 나무와 건물을 뺀 맨땅의 높이">DTM</abbr> | <abbr title="Land & Property Services(북아일랜드)">LPS</abbr> 정사영상은 유료; <abbr title="Department of Agriculture, Environment and Rural Affairs(북아일랜드)">DAERA</abbr> 10 cm는 해안 띠뿐(<abbr title="Open Government Licence(영국): 출처를 밝히면 상업적 이용을 포함해 자유롭게 쓸 수 있음">OGL</abbr>, 타일) | <abbr title="Open Government Licence(영국): 출처를 밝히면 상업적 이용을 포함해 자유롭게 쓸 수 있음">OGL</abbr> v3 | 제한(10 m) |
| 영국: 스코틀랜드 | [Scottish Remote Sensing Portal](https://remotesensingdata.gov.scot/) 0.5–1 m, 드문드문(전국 측량 2025–27 진행 중), 공개 <abbr title="Amazon의 클라우드 파일 저장소; 그 안의 파일을 웹으로 읽을 수 있음">S3</abbr> 버킷의 <abbr title="Cloud Optimized GeoTIFF: 앱이 웹으로 한 영역만 읽을 수 있게 배치한 GeoTIFF">COG</abbr> | <abbr title="Digital surface model: 나무와 건물을 포함한 겉면의 높이">DSM</abbr> − <abbr title="Digital terrain model: 나무와 건물을 뺀 맨땅의 높이">DTM</abbr> | 공개된 것 없음 | <abbr title="Open Government Licence(영국): 출처를 밝히면 상업적 이용을 포함해 자유롭게 쓸 수 있음">OGL</abbr> v3(Phase 2 포인트 클라우드: 비상업용) | 준비됨 |
| 영국: 웨일스 | [Welsh Government LiDAR](https://datamap.gov.wales/) <abbr title="Digital terrain model: 나무와 건물을 뺀 맨땅의 높이">DTM</abbr> 1 m | <abbr title="Digital surface model: 나무와 건물을 포함한 겉면의 높이">DSM</abbr> − <abbr title="Digital terrain model: 나무와 건물을 뺀 맨땅의 높이">DTM</abbr> 1 m | 공개된 것 없음(<abbr title="Aerial Photography Great Britain: 공공기관에만 이용이 허락되며, 공개되지 않음">APGB</abbr>는 내부용) | <abbr title="Open Government Licence(영국): 출처를 밝히면 상업적 이용을 포함해 자유롭게 쓸 수 있음">OGL</abbr> v3 | 지원(영상: Sentinel-2) |

### 독일 주별

독일에는 공개된 전국 지형이 없습니다: 연방 <abbr title="Bundesamt für Kartographie und Geodäsie: 독일 연방 측량 기관">BKG</abbr>는 <abbr title="Digitales Geländemodell(독일어): 각 주의 1 m DTM">DGM1</abbr> 모자이크를 판매합니다. 각 주가 자체 데이터를 공개하며, 2024년 6월 9일부터 EU 고가치 데이터셋(High-Value Datasets) 규정에 따라 공개되었습니다(헤센은 2021년). 2026-12-19에 주 측량청 페이지와 샘플 타일 다운로드로 확인했습니다.

| 주 | 지형(<abbr title="Digitales Geländemodell(독일어): 각 주의 1 m DTM">DGM1</abbr>, 1 m) | 포인트 클라우드 | 항공사진 | 라이선스(표기) | 받는 방법 |
|---|---|---|---|---|---|
| 바덴뷔르템베르크 | XYZ, 2 km zip | 비공개(유료, 80 €/km²) | 20 cm, <abbr title="Web Map Service: 요청한 영역의 그림을 그려 주는 서버">WMS</abbr> | <abbr title="Datenlizenz Deutschland – Namensnennung 2.0: 출처를 밝히면 상업적 이용을 포함해 자유롭게 쓸 수 있음">dl-de/by-2.0</abbr> (LGL) | 자동(이름으로 2 km zip; nDOM1도) |
| 바이에른 | GeoTIFF, 1 km | 공개: <abbr title="Compressed LAS: LiDAR 포인트 클라우드 파일">LAZ</abbr> 1 km, 샘플 22점/m²; 분류 6 건물, 20 식생 | 20 cm, <abbr title="Web Map Service: 요청한 영역의 그림을 그려 주는 서버">WMS</abbr> | <abbr title="Creative Commons Attribution: 출처를 밝히면 상업적 이용을 포함해 자유롭게 쓸 수 있음">CC BY</abbr> 4.0 (Bayerische Vermessungsverwaltung) | 자동(이름으로 타일) |
| 베를린 | XYZ, 2 km zip | 공개: 2025년 비행, 15점/m²; 구마다 LAS zip 하나(3–78 GB) | 20 cm, <abbr title="Web Map Service: 요청한 영역의 그림을 그려 주는 서버">WMS</abbr> | <abbr title="Datenlizenz Deutschland – Zero 2.0: 출처 표기 없이도 상업적 이용을 포함해 자유롭게 쓸 수 있음">dl-de/zero-2.0</abbr> | 자동(Atom); 포인트 클라우드는 수동 |
| 브란덴부르크 | GeoTIFF, 1 km | 공개: <abbr title="Compressed LAS: LiDAR 포인트 클라우드 파일">LAZ</abbr> 1 km, 샘플 17점/m² | 20 cm, <abbr title="Web Map Service: 요청한 영역의 그림을 그려 주는 서버">WMS</abbr> | <abbr title="Datenlizenz Deutschland – Namensnennung 2.0: 출처를 밝히면 상업적 이용을 포함해 자유롭게 쓸 수 있음">dl-de/by-2.0</abbr> (GeoBasis-DE/LGB) | 자동(디렉터리 목록) |
| 브레멘 | XYZ, 큰 zip 두 개 | 비공개 | 10 cm, <abbr title="Web Map Service: 요청한 영역의 그림을 그려 주는 서버">WMS</abbr> | <abbr title="Creative Commons Attribution: 출처를 밝히면 상업적 이용을 포함해 자유롭게 쓸 수 있음">CC BY</abbr> 4.0 | 자동(zip 안을 읽음) |
| 함부르크 | GeoTIFF, 1.4 GB zip 하나 | 비공개 | 20 cm, <abbr title="Web Map Service: 요청한 영역의 그림을 그려 주는 서버">WMS</abbr>(시리즈 일부는 비공개) | <abbr title="Datenlizenz Deutschland – Namensnennung 2.0: 출처를 밝히면 상업적 이용을 포함해 자유롭게 쓸 수 있음">dl-de/by-2.0</abbr> (LGV) | 자동(zip 안을 읽음) |
| 헤센 | GeoTIFF, 지자체마다 zip | 비공개(영상 매칭 표면만) | 20 cm, <abbr title="Web Map Service: 요청한 영역의 그림을 그려 주는 서버">WMS</abbr> | <abbr title="Datenlizenz Deutschland – Zero 2.0: 출처 표기 없이도 상업적 이용을 포함해 자유롭게 쓸 수 있음">dl-de/zero-2.0</abbr> | 자동(다운로드 센터) |
| 니더작센 | <abbr title="Cloud Optimized GeoTIFF: 앱이 웹으로 한 영역만 읽을 수 있게 배치한 GeoTIFF">COG</abbr>, 1 km | 비공개(유료) | 20 cm, <abbr title="SpatioTemporal Asset Catalog: 영역과 날짜로 찾을 수 있는 데이터 파일 목록">STAC</abbr> | <abbr title="Creative Commons Attribution: 출처를 밝히면 상업적 이용을 포함해 자유롭게 쓸 수 있음">CC BY</abbr> 4.0 (LGLN) | 자동(<abbr title="SpatioTemporal Asset Catalog: 영역과 날짜로 찾을 수 있는 데이터 파일 목록">STAC</abbr>) |
| 메클렌부르크포어포메른 | GeoTIFF, 2 km | 비공개(허가 필요) | 20 cm, <abbr title="Web Map Service: 요청한 영역의 그림을 그려 주는 서버">WMS</abbr> | <abbr title="Creative Commons Attribution: 출처를 밝히면 상업적 이용을 포함해 자유롭게 쓸 수 있음">CC BY</abbr> 4.0 (GeoBasis-DE/M-V) | 자동(Atom) |
| 노르트라인베스트팔렌 | GeoTIFF, 1 km | 공개: <abbr title="Compressed LAS: LiDAR 포인트 클라우드 파일">LAZ</abbr> 1 km, 샘플 16점/m² | 10 cm, <abbr title="Web Map Service: 요청한 영역의 그림을 그려 주는 서버">WMS</abbr> | <abbr title="Datenlizenz Deutschland – Zero 2.0: 출처 표기 없이도 상업적 이용을 포함해 자유롭게 쓸 수 있음">dl-de/zero-2.0</abbr> | 자동(색인이 있는 파일 트리) |
| 라인란트팔츠 | GeoTIFF, 1 km | 공개: <abbr title="Compressed LAS: LiDAR 포인트 클라우드 파일">LAZ</abbr> 1 km, 샘플 34점/m²(2023, 낙엽기) | 20 cm, <abbr title="Web Map Service: 요청한 영역의 그림을 그려 주는 서버">WMS</abbr> | <abbr title="Datenlizenz Deutschland – Namensnennung 2.0: 출처를 밝히면 상업적 이용을 포함해 자유롭게 쓸 수 있음">dl-de/by-2.0</abbr> (GeoBasis-DE / LVermGeoRP) | 자동(디렉터리 목록) |
| 자를란트 | GeoTIFF, 2025년 비행, 구마다 zip | 공개: 약 4점/m²(솎아 냄), 12–26 GB zip | 20 cm, <abbr title="Web Map Service: 요청한 영역의 그림을 그려 주는 서버">WMS</abbr> | <abbr title="Datenlizenz Deutschland – Namensnennung 2.0: 출처를 밝히면 상업적 이용을 포함해 자유롭게 쓸 수 있음">dl-de/by-2.0</abbr> (GeoBasis DE/LVGL-SL) | 자동, 느림(zip 안을 읽음) |
| 작센 | GeoTIFF, 2 km | 공개: <abbr title="Compressed LAS: LiDAR 포인트 클라우드 파일">LAZ</abbr>, 밀도 미확인 | 20 cm, <abbr title="Web Map Service: 요청한 영역의 그림을 그려 주는 서버">WMS</abbr> | <abbr title="Datenlizenz Deutschland – Namensnennung 2.0: 출처를 밝히면 상업적 이용을 포함해 자유롭게 쓸 수 있음">dl-de/by-2.0</abbr> (GeoSN) | 자동(링크가 바뀔 수 있는 공유 폴더) |
| 작센안할트 | GeoTIFF, <abbr title="Web Coverage Service: 요청한 영역의 원본 데이터(예: 높이)를 돌려주는 서버">WCS</abbr> | 비공개(무료 지역 두 곳뿐) | 20 cm, <abbr title="Web Map Service: 요청한 영역의 그림을 그려 주는 서버">WMS</abbr> | <abbr title="Datenlizenz Deutschland – Namensnennung 2.0: 출처를 밝히면 상업적 이용을 포함해 자유롭게 쓸 수 있음">dl-de/by-2.0</abbr> (GeoBasis-DE / LVermGeo ST) | 자동(<abbr title="Web Coverage Service: 요청한 영역의 원본 데이터(예: 높이)를 돌려주는 서버">WCS</abbr>) |
| 슐레스비히홀슈타인 | XYZ, 1 km(일부 타일은 2005–07년) | 비공개 | 20 cm, <abbr title="Web Map Service: 요청한 영역의 그림을 그려 주는 서버">WMS</abbr> | <abbr title="Creative Commons Attribution: 출처를 밝히면 상업적 이용을 포함해 자유롭게 쓸 수 있음">CC BY</abbr> 4.0 (GeoBasis-DE/LVermGeo SH) | 자동(다운로드 색인) |
| 튀링겐 | GeoTIFF, 1 km zip | 공개(이전 데이터 6–8점/m²; 2020–25년 파일은 미확인) | 20 cm, <abbr title="Web Map Service: 요청한 영역의 그림을 그려 주는 서버">WMS</abbr> | <abbr title="Creative Commons Attribution: 출처를 밝히면 상업적 이용을 포함해 자유롭게 쓸 수 있음">CC BY</abbr> 4.0 (GDI-Th) | 자동(Atom; 2026-12-19에 서버 다운) |

- **분류:** 대부분의 주는 점을 땅(2)과 나머지 전부(20)로만 나누고, 나무와 건물을 따로 나누지 않습니다. 바이에른은 건물(6)을 표시하고, 베를린의 식생 분류에는 건물이 섞여 있습니다. 건물은 거의 모든 주에서 공개된 주의 <abbr title="지붕 모양까지 담은 3D 건물 모델(CityGML)">LoD2</abbr> 모델로 걸러 낼 수 있습니다.
- **표기:** <abbr title="Datenlizenz Deutschland – Namensnennung 2.0: 출처를 밝히면 상업적 이용을 포함해 자유롭게 쓸 수 있음">dl-de/by-2.0</abbr> 주는 그 주의 출처 표기 문구와, 데이터를 변경했다는 표시("Daten bearbeitet")를 요구합니다. <abbr title="Datenlizenz Deutschland – Zero 2.0: 출처 표기 없이도 상업적 이용을 포함해 자유롭게 쓸 수 있음">dl-de/zero-2.0</abbr>은 아무것도 요구하지 않습니다.

### 북아메리카

| 나라 | 지형 | 나무 | 영상 | 라이선스 | ACRMG |
|---|---|---|---|---|---|
| 캐나다: 퀘벡 | [NRCan HRDEM](https://open.canada.ca/) 1 m; 퀘벡 <abbr title="Modèle numérique de terrain(프랑스어): DTM">MNT</abbr> ~1 m | 퀘벡 <abbr title="Modèle de hauteur de canopée(프랑스어): 수목고 모델">MHC</abbr> 수목고 ~1 m | <abbr title="Ministère des Ressources naturelles et des Forêts(퀘벡)">MRNF</abbr> 25 cm(라이선스 미확인) | <abbr title="Open Government Licence – Canada: 출처를 밝히면 상업적 이용을 포함해 자유롭게 쓸 수 있음">OGL-Canada 2.0</abbr>; <abbr title="Creative Commons Attribution: 출처를 밝히면 상업적 이용을 포함해 자유롭게 쓸 수 있음">CC BY</abbr> 4.0 | 영상 지원; 지형 준비됨 |
| 미국 | [USGS 3DEP](https://www.usgs.gov/3d-elevation-program) 1 m(측량한 곳), 10 m는 전역, 포인트 클라우드 | 3DEP 지면 위 높이 2 m | <abbr title="U.S. Geological Survey(미국 지질조사국)">USGS</abbr> / <abbr title="National Agriculture Imagery Program(미국): 항공사진">NAIP</abbr> | 퍼블릭 도메인 | 영상 지원; 지형 준비됨 |

### 아시아와 오세아니아

| 나라 | 지형 | 나무 | 영상 | 라이선스 | ACRMG |
|---|---|---|---|---|---|
| 대한민국 | [<abbr title="National Geographic Information Institute: 국토지리정보원(대한민국)">NGII</abbr>](https://map.ngii.go.kr/) 공개 <abbr title="Digital elevation model: 높이 격자(보통 맨땅의 높이)">DEM</abbr>은 90 m뿐; 5 m와 1 m, LiDAR와 <abbr title="Digital surface model: 나무와 건물을 포함한 겉면의 높이">DSM</abbr>은 보안 규정으로 제한 | 공개된 것 없음(임상도만) | VWorld 타일: 앱에서 보여 주기만 하고 저장하지 않음 | 표시용으로 <abbr title="Korea Open Government License: 공공누리">KOGL</abbr> 제1유형; 공간정보의 구축 및 관리 등에 관한 법률(제16조)은 허가 없이 <abbr title="National Geographic Information Institute: 국토지리정보원(대한민국)">NGII</abbr>의 지도, 고도, 정사영상을 국외로 반출하는 것을 금지 | 없음 |
| 일본 | [GSI](https://maps.gsi.go.jp/development/ichiran.html) <abbr title="Digital elevation model: 높이 격자(보통 맨땅의 높이)">DEM</abbr> 1 m(일부), 5 m, 10 m | 없음(시즈오카: 자체 포인트 클라우드에서) | <abbr title="Geospatial Information Authority of Japan(일본 국토지리원)">GSI</abbr> 사진 타일 | <abbr title="Public Data License(일본): 출처를 밝히면 상업적 이용을 포함해 자유롭게 쓸 수 있음">PDL</abbr> 1.0; 측량법 승인이 필요할 수 있음 | 영상 지원; 지형 제한 |
| 뉴질랜드 | [LINZ](https://data.linz.govt.nz/) <abbr title="Digital elevation model: 높이 격자(보통 맨땅의 높이)">DEM</abbr> 1 m, <abbr title="Digital surface model: 나무와 건물을 포함한 겉면의 높이">DSM</abbr>, LiDAR(지역마다) | <abbr title="Digital surface model: 나무와 건물을 포함한 겉면의 높이">DSM</abbr> − <abbr title="Digital elevation model: 높이 격자(보통 맨땅의 높이)">DEM</abbr> | 항공사진 | <abbr title="Creative Commons Attribution: 출처를 밝히면 상업적 이용을 포함해 자유롭게 쓸 수 있음">CC BY</abbr> 4.0 | 준비됨 |

### 대한민국

90 m보다 세밀한 고도, 포인트 클라우드, 좌표가 붙은 정사영상은 국가 공간정보 보안 규정으로 제한됩니다. VWorld 약관은 영상의 저장과 제공을 금지하므로, 스테이지의 지면 색으로 쓸 수 없습니다. 2026-12-03부터는 공간정보를 처리하거나 배포하는 누구나 고시된 보안 시설을 가려야 합니다. 찾은 유일한 길: 도로 구역의 고해상도 3D 데이터는 보안 심사를 거쳐 공개될 수 있습니다. 한국의 스테이지는 전 세계 데이터를 씁니다.

### 그 밖

Copernicus 라이선스를 따르는 Copernicus <abbr title="Digital elevation model: 높이 격자(보통 맨땅의 높이)">DEM</abbr> <abbr title="Copernicus DEM, 전 세계, 30 m">GLO-30</abbr>(30 m 표면 모델)와 Sentinel-2 영상(10 m): 어디서나 쓰는 ACRMG의 대체 데이터지만, 도로 세부에는 너무 거칩니다.

## 데이터마다 받는 방법

2026-12-06에 엔드포인트로 요청을 보내 확인했습니다(한국에서 보냄; 몇몇 유럽 호스트는 거기서 응답하지 않아 *미확인*으로 표시). 데이터마다:

- **자동**: 앱이 계정 없이 스테이지 영역만 직접 받을 수 있습니다(지도 타일, Cloud Optimized <abbr title="지도 좌표가 든 TIFF 이미지로, 높이나 영상에 씀">GeoTIFF</abbr>, <abbr title="Web Coverage Service: 요청한 영역의 원본 데이터(예: 높이)를 돌려주는 서버">WCS</abbr>, 파일 직접 링크가 있는 카탈로그나 색인).
- **키**: 같지만, 사용자가 무료 계정이나 API 키를 만든 뒤에 받을 수 있습니다.
- **수동**: 포털을 거쳐야만 받을 수 있습니다(로그인, 클릭, 큰 zip 묶음): 사용자가 파일을 내려받습니다.
- **비공개**: 유료이거나, 제한되었거나, 이 용도의 라이선스가 없습니다. **—**: 공개된 것이 없습니다.

### 유럽

| 나라 | 지형 | 나무 | 포인트 클라우드 | 항공사진 |
|---|---|---|---|---|
| 오스트리아 | 자동(<abbr title="Cloud Optimized GeoTIFF: 앱이 웹으로 한 영역만 읽을 수 있게 배치한 GeoTIFF">COG</abbr>, 50 km 타일) | 자동(<abbr title="Digital surface model: 나무와 건물을 포함한 겉면의 높이">DSM</abbr> − <abbr title="Digital terrain model: 나무와 건물을 뺀 맨땅의 높이">DTM</abbr>) | 비공개(연방) | 자동(basemap.at) |
| 크로아티아 | 비공개 | 비공개 | 비공개 | 자동(<abbr title="Web Map Service: 요청한 영역의 그림을 그려 주는 서버">WMS</abbr>, 라이선스 확인 필요) |
| 체코 | 자동(<abbr title="래스터 데이터(예: 높이)를 요청한 영역만큼 돌려주는 Esri ArcGIS 서비스">ImageServer</abbr>, 2 m) | 자동(<abbr title="Digitální model povrchu(체코어): DSM">DMP</abbr> 1G − <abbr title="Digital relief model(체코어, 크로아티아어): DTM">DMR</abbr> 5G) | 자동(Atom 색인 → 도엽마다 zip; 땅 점과 표면 점) | 자동(타일) |
| 에스토니아 | 자동(5 km 도엽마다 지오포털 파일 링크) | 자동(1 km 도엽마다 <abbr title="Normalised DSM: 땅 위의 높이(DSM − DTM), 곧 나무와 건물">nDSM</abbr> 1 m) | 자동(1 km 도엽마다 <abbr title="Compressed LAS: LiDAR 포인트 클라우드 파일">LAZ</abbr>, <abbr title="Cloud Optimized Point Cloud: 앱이 웹으로 한 영역만 읽을 수 있게 배치한 LAZ 파일">COPC</abbr> 아님) | 자동(<abbr title="Web Map Tile Service: 미리 잘라 둔 지도 타일을 줌과 번호로 내어 주는 서버">WMTS</abbr>) |
| 핀란드 | 키(<abbr title="Maanmittauslaitos: 핀란드 국토조사청">MML</abbr> <abbr title="Web Coverage Service: 요청한 영역의 원본 데이터(예: 높이)를 돌려주는 서버">WCS</abbr>) | 자동(Metsäkeskus <abbr title="Canopy height model: 땅 위 나무의 높이">CHM</abbr> 1 m, 6 km 도엽) | 키 또는 수동(0.5점/m²); 5점/m²는 비공개 | 키(<abbr title="Maanmittauslaitos: 핀란드 국토조사청">MML</abbr> <abbr title="Web Map Tile Service: 미리 잘라 둔 지도 타일을 줌과 번호로 내어 주는 서버">WMTS</abbr>) |
| 프랑스 | 자동(<abbr title="그림이 아니라 원본 높이를 돌려주는 IGN의 WMS">WMS-R</abbr>, 원본 높이) | 자동(<abbr title="그림이 아니라 원본 높이를 돌려주는 IGN의 WMS">WMS-R</abbr>) | 자동(<abbr title="Web Feature Service: 지도 객체를 돌려주는 서버(예: 다운로드 링크가 든 타일 색인)">WFS</abbr> 색인의 <abbr title="Cloud Optimized Point Cloud: 앱이 웹으로 한 영역만 읽을 수 있게 배치한 LAZ 파일">COPC</abbr> 타일) | 자동(<abbr title="Web Map Tile Service: 미리 잘라 둔 지도 타일을 줌과 번호로 내어 주는 서버">WMTS</abbr>) |
| 독일 | 16개 주 모두 자동, 주마다 다름([독일 주별](#독일-주별)) | 자동(표면 모델 − 지형) | 7개 주에서 자동, 베를린은 수동; 8개 주는 비공개 | 자동(주 지도 서비스) |
| 그리스 | 비공개(불분명) | — | — | 보기만(라이선스 명시 없음) |
| 아일랜드 | 자동(타일 색인 → 7z/zip 안의 2 km <abbr title="지도 좌표가 든 TIFF 이미지로, 높이나 영상에 씀">GeoTIFF</abbr>; 드문드문) | — | — | 비공개 |
| 이탈리아: 사르데냐 | 보기만(<abbr title="Ministero dell'Ambiente e della Sicurezza Energetica: 이탈리아 환경부">MASE</abbr> <abbr title="Web Map Service: 요청한 영역의 그림을 그려 주는 서버">WMS</abbr>); 수동(주 1 m, 라이선스가 서로 어긋남); 전국 20 m는 자동 | — | 비공개 | 비공개 |
| 라트비아 | 수동(20 m뿐); 1 m는 비공개 | 포인트 클라우드에서 | 자동(공개된 URL 목록 → 1 km <abbr title="LiDAR 포인트 클라우드의 표준 파일 형식">LAS</abbr>) | 자동이지만 무거움(315 MB 도엽, 2016–18); 최신은 비공개 |
| 노르웨이 | 자동(<abbr title="Web Coverage Service: 요청한 영역의 원본 데이터(예: 높이)를 돌려주는 서버">WCS</abbr> 1 m) | 자동(<abbr title="Digital overflatemodell(노르웨이어): DSM">DOM</abbr> <abbr title="Web Coverage Service: 요청한 영역의 원본 데이터(예: 높이)를 돌려주는 서버">WCS</abbr> − <abbr title="Digital terrain model: 나무와 건물을 뺀 맨땅의 높이">DTM</abbr>) | 수동(hoydedata.no 내보내기) | 비공개 |
| 폴란드 | 자동, EU만(<abbr title="Web Coverage Service: 요청한 영역의 원본 데이터(예: 높이)를 돌려주는 서버">WCS</abbr>; <abbr title="Web Feature Service: 지도 객체를 돌려주는 서버(예: 다운로드 링크가 든 타일 색인)">WFS</abbr> 색인) | 자동, EU만(<abbr title="Numeryczny model pokrycia terenu(폴란드어): DSM">NMPT</abbr> <abbr title="Web Coverage Service: 요청한 영역의 원본 데이터(예: 높이)를 돌려주는 서버">WCS</abbr>) | 자동, EU만(<abbr title="Web Feature Service: 지도 객체를 돌려주는 서버(예: 다운로드 링크가 든 타일 색인)">WFS</abbr> 색인 → <abbr title="Compressed LAS: LiDAR 포인트 클라우드 파일">LAZ</abbr>) | 자동, EU만(<abbr title="Web Map Tile Service: 미리 잘라 둔 지도 타일을 줌과 번호로 내어 주는 서버">WMTS</abbr>) |
| 포르투갈 | 수동(무료 계정; 1 km 타일 목록은 자동으로 얻을 수 있음) | 수동(같음) | 수동(같음) | 자동(<abbr title="Web Map Service: 요청한 영역의 그림을 그려 주는 서버">WMS</abbr>) *미확인* |
| 스페인 | 5 m는 자동(<abbr title="Web Coverage Service: 요청한 영역의 원본 데이터(예: 높이)를 돌려주는 서버">WCS</abbr>); 0.5–2 m는 수동(<abbr title="Centro Nacional de Información Geográfica: 스페인 IGN의 다운로드 센터">CNIG</abbr>) | 수동(<abbr title="Modelo digital de superficie(스페인어, 포르투갈어): DSM">MDS</abbr>, <abbr title="Centro Nacional de Información Geográfica: 스페인 IGN의 다운로드 센터">CNIG</abbr>) | 수동(<abbr title="Centro Nacional de Información Geográfica: 스페인 IGN의 다운로드 센터">CNIG</abbr> <abbr title="Compressed LAS: LiDAR 포인트 클라우드 파일">LAZ</abbr>, 1 또는 2 km, 확인 필요) | 자동(<abbr title="Plan Nacional de Ortofotografía Aérea: 스페인 국가 항공사진">PNOA</abbr> 타일) |
| 스페인: 카탈루냐 | 자동(<abbr title="Cloud Optimized GeoTIFF: 앱이 웹으로 한 영역만 읽을 수 있게 배치한 GeoTIFF">COG</abbr> 하나, 0.5 m) | 자동(<abbr title="Digital surface model: 나무와 건물을 포함한 겉면의 높이">DSM</abbr> <abbr title="Cloud Optimized GeoTIFF: 앱이 웹으로 한 영역만 읽을 수 있게 배치한 GeoTIFF">COG</abbr> − <abbr title="Digital terrain model: 나무와 건물을 뺀 맨땅의 높이">DTM</abbr>; 완성된 수목고 레이어는 비공개) | 자동(색인 → 1 km <abbr title="Compressed LAS: LiDAR 포인트 클라우드 파일">LAZ</abbr>) | 자동(<abbr title="Web Map Service: 요청한 영역의 그림을 그려 주는 서버">WMS</abbr>/<abbr title="Web Map Tile Service: 미리 잘라 둔 지도 타일을 줌과 번호로 내어 주는 서버">WMTS</abbr>, 25 cm) |
| 스웨덴 | 키(Geotorget; <abbr title="SpatioTemporal Asset Catalog: 영역과 날짜로 찾을 수 있는 데이터 파일 목록">STAC</abbr> → <abbr title="Cloud Optimized GeoTIFF: 앱이 웹으로 한 영역만 읽을 수 있게 배치한 GeoTIFF">COG</abbr>) | 키(포인트 클라우드에서); <abbr title="Digital surface model: 나무와 건물을 포함한 겉면의 높이">DSM</abbr>은 아마 비공개 | 키(<abbr title="Cloud Optimized Point Cloud: 앱이 웹으로 한 영역만 읽을 수 있게 배치한 LAZ 파일">COPC</abbr>) | 키(<abbr title="Cloud Optimized GeoTIFF: 앱이 웹으로 한 영역만 읽을 수 있게 배치한 GeoTIFF">COG</abbr>) |
| 스위스 | 자동(<abbr title="SpatioTemporal Asset Catalog: 영역과 날짜로 찾을 수 있는 데이터 파일 목록">STAC</abbr> → <abbr title="Cloud Optimized GeoTIFF: 앱이 웹으로 한 영역만 읽을 수 있게 배치한 GeoTIFF">COG</abbr>) | 자동(swissSURFACE3D 래스터 − <abbr title="Digital terrain model: 나무와 건물을 뺀 맨땅의 높이">DTM</abbr>) | 자동(<abbr title="SpatioTemporal Asset Catalog: 영역과 날짜로 찾을 수 있는 데이터 파일 목록">STAC</abbr> → 1 km las.zip) | 자동(<abbr title="Web Map Tile Service: 미리 잘라 둔 지도 타일을 줌과 번호로 내어 주는 서버">WMTS</abbr>) |
| 영국: 잉글랜드 | 자동(<abbr title="Web Coverage Service: 요청한 영역의 원본 데이터(예: 높이)를 돌려주는 서버">WCS</abbr>; 요청 수 제한) | 자동(Vegetation Object Model <abbr title="Web Coverage Service: 요청한 영역의 원본 데이터(예: 높이)를 돌려주는 서버">WCS</abbr>) | 수동(5 km zip; <abbr title="Web Feature Service: 지도 객체를 돌려주는 서버(예: 다운로드 링크가 든 타일 색인)">WFS</abbr> 색인) | 비공개(EA 사진: 수동, 드문드문) |
| 영국: 북아일랜드 | 수동(10 m: 200 MB zip 하나; 1 m: 하천 유역마다 zip) | 수동(1 m 구역) | — | 해안에서만 자동(<abbr title="Department of Agriculture, Environment and Rural Affairs(북아일랜드)">DAERA</abbr> 타일) |
| 영국: 스코틀랜드 | 자동(<abbr title="Amazon의 클라우드 파일 저장소; 그 안의 파일을 웹으로 읽을 수 있음">S3</abbr>의 <abbr title="Cloud Optimized GeoTIFF: 앱이 웹으로 한 영역만 읽을 수 있게 배치한 GeoTIFF">COG</abbr>; 드문드문) | 자동(<abbr title="Digital surface model: 나무와 건물을 포함한 겉면의 높이">DSM</abbr> <abbr title="Cloud Optimized GeoTIFF: 앱이 웹으로 한 영역만 읽을 수 있게 배치한 GeoTIFF">COG</abbr>) | 자동(<abbr title="Amazon의 클라우드 파일 저장소; 그 안의 파일을 웹으로 읽을 수 있음">S3</abbr>의 <abbr title="Compressed LAS: LiDAR 포인트 클라우드 파일">LAZ</abbr>; Phase 2는 비상업용) | — |
| 영국: 웨일스 | 자동(웨일스 전체 <abbr title="Cloud Optimized GeoTIFF: 앱이 웹으로 한 영역만 읽을 수 있게 배치한 GeoTIFF">COG</abbr> 하나) | 자동(<abbr title="Digital surface model: 나무와 건물을 포함한 겉면의 높이">DSM</abbr> <abbr title="Cloud Optimized GeoTIFF: 앱이 웹으로 한 영역만 읽을 수 있게 배치한 GeoTIFF">COG</abbr>) | — | 비공개 |

### 북아메리카

| 나라 | 지형 | 나무 | 포인트 클라우드 | 항공사진 |
|---|---|---|---|---|
| 캐나다: 퀘벡 | 자동(<abbr title="High Resolution Digital Elevation Model(캐나다 천연자원부)">HRDEM</abbr> <abbr title="Cloud Optimized GeoTIFF: 앱이 웹으로 한 영역만 읽을 수 있게 배치한 GeoTIFF">COG</abbr>; 퀘벡 <abbr title="Modèle numérique de terrain(프랑스어): DTM">MNT</abbr> ~1 GB 도엽) | 자동(<abbr title="Modèle de hauteur de canopée(프랑스어): 수목고 모델">MHC</abbr> ~1 GB 도엽) | 수동(<abbr title="Compressed LAS: LiDAR 포인트 클라우드 파일">LAZ</abbr> 포털) | 자동(라이선스 미확인) |
| 미국 | 자동(3DEP <abbr title="Cloud Optimized GeoTIFF: 앱이 웹으로 한 영역만 읽을 수 있게 배치한 GeoTIFF">COG</abbr>, <abbr title="래스터 데이터(예: 높이)를 요청한 영역만큼 돌려주는 Esri ArcGIS 서비스">ImageServer</abbr>) | 자동(지면 위 높이 2 m; 무료 익명 토큰) | 자동(<abbr title="Entwine Point Tile: 타일로 잘라 웹으로 한 영역씩 읽는 포인트 클라우드">EPT</abbr> / <abbr title="Cloud Optimized Point Cloud: 앱이 웹으로 한 영역만 읽을 수 있게 배치한 LAZ 파일">COPC</abbr>) | 자동(타일; <abbr title="National Agriculture Imagery Program(미국): 항공사진">NAIP</abbr> <abbr title="Cloud Optimized GeoTIFF: 앱이 웹으로 한 영역만 읽을 수 있게 배치한 GeoTIFF">COG</abbr>) |

### 아시아와 오세아니아

| 나라 | 지형 | 나무 | 포인트 클라우드 | 항공사진 |
|---|---|---|---|---|
| 대한민국 | 수동(90 m뿐); 더 세밀한 것은 비공개 | 비공개 | 비공개 | 키(VWorld; 표시만) |
| 일본 | 자동(<abbr title="Geospatial Information Authority of Japan(일본 국토지리원)">GSI</abbr> 고도 타일) | — | 시즈오카만: 색인으로 자동(250 MB zip; 일부 <abbr title="Open Database License(OpenStreetMap의 라이선스): 데이터베이스용 동일조건변경허락">ODbL</abbr>) | 자동(타일) |
| 뉴질랜드 | 자동(<abbr title="SpatioTemporal Asset Catalog: 영역과 날짜로 찾을 수 있는 데이터 파일 목록">STAC</abbr> → <abbr title="Cloud Optimized GeoTIFF: 앱이 웹으로 한 영역만 읽을 수 있게 배치한 GeoTIFF">COG</abbr>) | 자동(<abbr title="Digital surface model: 나무와 건물을 포함한 겉면의 높이">DSM</abbr> − <abbr title="Digital elevation model: 높이 격자(보통 맨땅의 높이)">DEM</abbr>) | 자동(OpenTopography <abbr title="Amazon의 클라우드 파일 저장소; 그 안의 파일을 웹으로 읽을 수 있음">S3</abbr> <abbr title="Compressed LAS: LiDAR 포인트 클라우드 파일">LAZ</abbr>) | 자동(<abbr title="Cloud Optimized GeoTIFF: 앱이 웹으로 한 영역만 읽을 수 있게 배치한 GeoTIFF">COG</abbr>); Basemaps 타일은 키 필요 |

## 비고

- **나무.** 완성된 수목고 데이터가 있는 곳: 프랑스(<abbr title="Modèle numérique de hauteur(프랑스어): 땅 위 나무와 건물의 높이">MNH</abbr>), 에스토니아(<abbr title="Normalised DSM: 땅 위의 높이(DSM − DTM), 곧 나무와 건물">nDSM</abbr>), 핀란드(Metsäkeskus <abbr title="Canopy height model: 땅 위 나무의 높이">CHM</abbr>), 잉글랜드(Vegetation Object Model), 미국(3DEP 지면 위 높이), 퀘벡(<abbr title="Modèle de hauteur de canopée(프랑스어): 수목고 모델">MHC</abbr>). 그 밖에서는 수목고 = 표면 모델(<abbr title="Digital surface model: 나무와 건물을 포함한 겉면의 높이">DSM</abbr>) − 지형 모델(<abbr title="Digital terrain model: 나무와 건물을 뺀 맨땅의 높이">DTM</abbr>)이거나, 분류된 포인트 클라우드에서 얻습니다.
- **라이선스와 <abbr title="Creative Commons Attribution-ShareAlike: 출처를 밝히면 자유롭게 쓸 수 있고, 그것으로 만든 것도 같은 라이선스를 따름">CC BY-SA</abbr> 스테이지.**
  - <abbr title="Creative Commons Attribution: 출처를 밝히면 상업적 이용을 포함해 자유롭게 쓸 수 있음">CC BY</abbr> 4.0, <abbr title="Creative Commons Zero: 권리를 주장하지 않음, 출처 표기 불필요">CC0</abbr>, <abbr title="Licence Ouverte 2.0(프랑스, Etalab): 출처를 밝히면 상업적 이용을 포함해 자유롭게 쓸 수 있음">Etalab 2.0</abbr>은 호환됩니다.
  - 스페인은 정해진 출처 표기 문구("Obra derivada de …")를 요구합니다.
  - 에스토니아의 라이선스는 <abbr title="Creative Commons: 공개 라이선스 계열(CC BY, CC BY-SA, CC0)">CC</abbr>가 아닙니다: 기관, 데이터셋, 날짜를 표기하고 라이선스 원문을 링크합니다.
  - Copernicus <abbr title="Digital elevation model: 높이 격자(보통 맨땅의 높이)">DEM</abbr>에는 "all rights reserved" 고지가 붙어 있어, 원본 데이터를 재배포하면 <abbr title="Creative Commons Attribution-ShareAlike: 출처를 밝히면 자유롭게 쓸 수 있고, 그것으로 만든 것도 같은 라이선스를 따름">CC BY-SA</abbr>와 충돌합니다. ACRMG는 국가 지형이 없는 곳에서 임시로만 씁니다. 그런 스테이지를 공유하기 전에 고지를 확인하세요.
- **등록 필요.** 무료: 대한민국(VWorld 키, 표시만), 스웨덴(Geotorget), 핀란드(<abbr title="Maanmittauslaitos: 핀란드 국토조사청">MML</abbr> API 키), 포르투갈(<abbr title="Direção-Geral do Território: 포르투갈 측량 기관">DGT</abbr> 다운로드), 일본(다운로드 사이트; 타일은 필요 없음). 공개적으로 허가하지 않음: 크로아티아, 그리스.
- **영국과 아일랜드의 영상.** 잉글랜드, 스코틀랜드, 웨일스, 북아일랜드, 아일랜드에는 타일이나 지도 서비스로 제공되는 공개 국가 정사영상이 없습니다: 거기서는 Sentinel-2를 씁니다.
- **비공개 또는 유료.** 독일 8개 주의 포인트 클라우드(위 참고), 핀란드 5점/m² 레이저 데이터, 크로아티아 <abbr title="Digital relief model(체코어, 크로아티아어): DTM">DMR</abbr>, 사르데냐 정사영상(<abbr title="Agenzia per le Erogazioni in Agricoltura(이탈리아); 그 항공사진은 공개되지 않음">AGEA</abbr>), 노르웨이 정사영상(Norge i bilder), 스웨덴 정사영상.
- **아직 미확인.** 그리스 라이선스, 포르투갈 정사영상 라이선스, 노르웨이 <abbr title="Kartverket의 1 m DSM(노르웨이)">DOM1</abbr>과 포인트 클라우드 라이선스, 크로아티아 정사영상 다운로드 조건.
- **가드레일, 표지판, 벽, 교차로.** 공개 데이터에는 가드레일과 벽이 거의 없습니다: ACRMG는 배수로와 함께 지형에서 규칙으로 배치하고(그럴듯하지만 측량은 아님), 랠리 당일의 표지판은 규칙이나 손으로 배치합니다(3 · 아이템). 교차로는 OpenStreetMap 도로에서 가져옵니다.
- **폴란드**(2026-12-23 확인). GUGiK 서버는 폴란드를 포함한 EU 11개국에서는 연결되었고, 시험한 다른 곳(한국, 일본, 미국, 캐나다, 브라질, 영국, 스위스, 튀르키예, 우크라이나 등)에서는 모두 시간 초과였습니다. 국가별로 막는 것으로 보이며, 공식 안내는 찾지 못했습니다. 표의 "EU만"은 이 뜻이고, 실제 데이터는 아직 받아 보지 못했습니다. 여러분의 나라에서 시험해 주세요: [#548](https://github.com/icq4ever/ACRMapGenerator/discussions/548).
- **카탈루냐 밖의 스페인.** 3차 측량의 정밀 데이터(0.5 m 지형, 분류된 포인트 클라우드)는 공개되어 있지만, 직접 링크와 색인이 없고 다운로드에 reCAPTCHA가 있다고 보고되어 앱이 받아올 수 없습니다. 다음 릴리스부터 앱이 직접 내려받은 파일을 읽습니다([#63](https://github.com/icq4ever/ACRMapGenerator/issues/63)). 스테이지에 필요한 파일과 넣을 폴더를 앱이 알려 줍니다: [docs/data-sources.md](https://github.com/icq4ever/ACRMapGenerator/blob/main/docs/data-sources.md#spain-files-downloaded-by-hand)(영어). @RAIV-esp 님의 조사: [#547](https://github.com/icq4ever/ACRMapGenerator/discussions/547).
- **카탈루냐의 지형**(ICGC)에는 가짜 구멍이 있습니다: 땅보다 훨씬 아래로 떨어진 단일 셀과, 한 스테이지에서는 도로변의 깊이 130 m짜리 수직 구멍. 0.10.0부터 사방이 막혀 있고 폭보다 훨씬 깊은 구멍은 주변 땅으로 메웁니다. 절벽, 협곡, 배수로는 그대로 둡니다.

[Stage IR이란?](What-is-a-Stage-IR-ko)과 [EA WRC 팬 지도](EA-WRC-fan-maps-ko)도 참고하세요.
