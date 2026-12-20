# 스크린샷

[English](Screenshots) | **한국어**

> 0.7.0 릴리스(2026년 12월)의 [앱](App-ko): 여섯 단계(경로, 지형, 페이스노트, 메뉴, 빌드, 설치). 스테이지는 프랑스의 La Fauge 테스트 스테이지입니다: <abbr title="국가 측량 기관: Institut national de l'information géographique et forestière(프랑스), Instituto Geográfico Nacional(스페인)">IGN</abbr> <abbr title="Light detection and ranging: 보통 항공기에서 쏘는 레이저 스캐너로, 지면과 그 위에 서 있는 것을 점으로 측정합니다">LiDAR</abbr> HD 지형, OpenStreetMap 도로.

## 경로

**한 프로젝트의 스테이지 네 개.** 프로젝트 바에 프로젝트와 그 파일 이름이 나오고, 저장 하나로 모든 것을 저장합니다. 장소 이름은 게임 메뉴에 들어갑니다. 스테이지는 각각 지도 위의 선이고, 그릴 때 OpenStreetMap 도로에 붙습니다.

![경로: 한 프로젝트의 스테이지 네 개를 지도에 표시](images/app-route-stages.jpg)

**스테이지 하나를 연 화면.** 출발, 스플릿, 피니시, 정지 지점, 그리고 노면이 바뀌는 곳(TS = TarmacSmooth, GH = GravelHard)이 각각 게임에서 갖게 될 모습과 함께 나옵니다. 교차로마다 갈림길도 나오는데, OpenStreetMap에서 가져오거나 손으로 그린 것입니다. 지명은 게임 메뉴에 들어갑니다(추천은 선을 따라 있는 지명에서 이름을 제안합니다).

![경로: 계측 지점과 노면 변화가 표시된 SS2](images/app-route-stage.jpg)

**OpenStreetMap 지도에서.** 같은 스테이지에 갈림길 28개를 표시한 화면입니다. 각 갈림길은 테이프로 막힌 곳까지 나옵니다.

![경로: OpenStreetMap 위의 SS2와 갈림길](images/app-route-stage-osm.jpg)

## 지형

**음영 지형.** LiDAR 지면 모델을 음영 처리해서 절개면, 둑, 낭떠러지가 보이고, 도로 가장자리, 도로변 구간(배수로, 벽, 난간), 포인트 클라우드에서 찾은 나무와 건물이 함께 나옵니다. 왼쪽에는 노면 구간마다 어떻게 달리는지(물리)와 어떻게 보이는지가 있습니다.

![지형: SS2 아래의 음영 LiDAR 지형](images/app-terrain-shaded.jpg)

**수관.** 스테이지를 따라 본 LiDAR 식생 높이.

![지형: SS2를 따라 본 수관](images/app-terrain-canopy.jpg)

**Stage IR.** 마지막 빌드: 가장자리와 게이트가 있는 도로, 그리고 도로를 따라 놓인 페이스노트 콜. [Stage IR이란?](What-is-a-Stage-IR-ko)을 보세요.

![지형: SS2의 Stage IR과 콜](images/app-terrain-stage-ir.jpg)

**3D.** 항공사진을 입힌 지형 회랑과 그 위의 도로 가장자리. 둘러보기로 주위를 돌거나, 주행으로 도로를 따라 달립니다.

![지형: 3D로 본 SS2](images/app-terrain-3d.jpg)

## 페이스노트

**지도 위의 콜.** LiDAR 중앙선에서 계산하고, 각 콜을 등급 색으로 표시합니다(6 = 가장 빠름, 1 = 가장 느림, square, hairpin...). 왼쪽에 목록이 있고, 아래에는 높이 타임라인을 따라 콜이 있으며 그 위에 노면(S)이 나옵니다. 표기법은 [페이스노트](Pacenotes-ko)를 보세요.

![페이스노트: 지도 위의 SS2 콜, 등급별 색](images/app-pacenotes.jpg)

**콜 바꾸기.** 콜 하나를 클릭하면 코너, 길이, 변화, 컷, 다음 콜과의 연결, 단어(경고, 코너, 도로, 지형지물)를 바꿀 수 있습니다. 바꾼 것은 계산한 콜과 따로 보관하므로 다시 빌드해도 남습니다. 도로를 클릭하면 콜을 추가합니다.

![페이스노트: 콜 하나 바꾸기](images/app-pacenotes-edit.jpg)

**3D와 주행.** 위에서 보거나 달리면서 콜이 도로를 따라 재생됩니다. 콜은 카드로 나타나고 코드라이버 음성이 읽어 줍니다. 미니맵, 속도, 단면 위의 위치가 함께 따라갑니다. 버전은 콜 묶음 하나를 이름을 붙여 보관합니다.

![페이스노트: 3D로 본 SS2의 콜](images/app-pacenotes-3d.jpg)

![페이스노트: 앞의 콜을 보며 SS2 주행](images/app-pacenotes-drive.jpg)

## 설치

**설치.** 스테이지마다 한 행: 길이, 노면, 도로 모습, 게임 속 이름, 설치 여부, 설치 또는 제거. 빌더에 필요한 것은 모두 갖춰지면 아래로 접힙니다.

![설치: 스테이지 네 개와 그 상태](images/app-install.jpg)
