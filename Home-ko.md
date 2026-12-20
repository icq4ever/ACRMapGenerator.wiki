# ACRMapGenerator 위키

[English](Home) | **한국어**

저장소의 문서보다 자주 바뀌는 내용을 모았습니다. 도구가 어떻게 동작하는지는 [README](https://github.com/icq4ever/ACRMapGenerator/blob/main/README.ko.md)와 [docs/architecture.md](https://github.com/icq4ever/ACRMapGenerator/blob/main/docs/architecture.md)(영어)부터 읽어 주세요.

[![개발 중인 앱: LiDAR 지형과 항공사진 위의 스테이지, 3D](images/app-terrain-3d.jpg)](Screenshots-ko)

*개발 중인 [앱](App-ko): <abbr title="국가 측량 기관: Institut national de l'information géographique et forestière(프랑스), Instituto Geográfico Nacional(스페인)">IGN</abbr> <abbr title="Light detection and ranging: 보통 항공기에서 쏘는 레이저 스캐너로, 지면과 그 위에 서 있는 것을 점으로 측정합니다">LiDAR</abbr> 지형과 항공사진 위의 스테이지를 3D로 본 화면. 더 많은 화면은 [스크린샷](Screenshots-ko)에 있습니다.*

> **한눈에 보기**
>
> - **무료.** 앱은 [사용 조건](https://github.com/icq4ever/ACRMapGenerator/blob/main/TERMS.md)(영어)에 따라 무료로 쓸 수 있습니다.
> - **표기는 그대로.** 공유하는 스테이지와 그 영상, 스트림, 사진에는 ACR Map Generator와 공개 데이터를 표기합니다. 스테이지마다 CREDITS.md에 둘 다 들어 있습니다.
> - **판매는 먼저 허락을.** 이슈로 문의해 주세요.
> - **비공식 팬 도구.** 게임 제작사와 관계가 없고 승인받지 않았습니다. 스테이지는 오프라인 싱글 플레이용입니다.
>
> 전체 내용: README의 [표기와 라이선스](https://github.com/icq4ever/ACRMapGenerator/blob/main/README.ko.md#표기와-라이선스)와 [주의사항](https://github.com/icq4ever/ACRMapGenerator/blob/main/README.ko.md#주의사항), [사용 조건](https://github.com/icq4ever/ACRMapGenerator/blob/main/TERMS.md)(영어), [docs/licensing.md](https://github.com/icq4ever/ACRMapGenerator/blob/main/docs/licensing.md)(영어).

## 페이지

- [앱 (GUI)](App-ko): 개발 중인 데스크톱 앱, 여덟 단계(경로, 지형, 아이템, 페이스노트, 카메라, 빌드, 메뉴, 설치), 되는 것과 쓰는 법. 전체 계획: [로드맵](https://github.com/icq4ever/ACRMapGenerator/blob/main/docs/roadmap.md)(영어)
- [스크린샷](Screenshots-ko): 개발 중인 앱을 단계별로(경로, 갈림길, LiDAR 지형, 수관, <abbr title="ACRMG의 결과물: 게임 모드로 만들기 전, 데이터로 된 스테이지(도로, 지형, 물체)">Stage IR</abbr>, 3D, 페이스노트, 주행; 0.4.0의 단계 순서와 0.7.0의 프로젝트 바 이전에 찍은 화면)
- [프로젝트와 폴더](Projects-and-folders-ko): 기본 개념(프로젝트 하나가 장소 하나, 스테이지 하나가 선 하나, 그 주변에서 데이터를 받음, 단계들)과 폴더마다 들어 있는 것; 저장, 이름 바꾸기, 예제
- [Stage IR이란?](What-is-a-Stage-IR-ko): ACRMG가 만드는 것, 그 안에 들어 있는 것과 들어 있지 않은 것
- [스테이지 파일 (TOML)](Stage-file-ko): 게임 자체의 테이블을 본뜬 스테이지 파일 형식(`acrmg/stage`)과, rally-maps.com 기반의 이전 형식을 대신하게 된 이유
- [노면](Surfaces-ko): 게임의 물리 재질, 기본 스테이지가 쓰는 재질(웨일스 = GravelHard, 그리스 = GravelFine), 코드라이버의 노면 콜
- [경로 파일 (KML, GPX)](Route-files-ko): Google Earth에서 스테이지 그리기(파일 하나 = 장소 하나, 폴더 하나 = 스테이지 하나)와 가져오기(`import-route --all`), 읽어 들이는 플레이스마크 이름
- [페이스노트](Pacenotes-ko): 코드라이버 콜을 도로에서 계산해 게임의 콜로 바꾸는 방법과, 아직 생성하지 않는 것
- [나라별 공개 데이터](Open-data-by-country-ko): 지금 나라마다 ACRMG가 쓰는 데이터(지형, 나무, 포인트 클라우드, 항공사진; 전 세계 대체 데이터)와, 나라마다 공개하는 지형·나무·항공사진 데이터와 그 라이선스
- [EA WRC 팬 지도](EA-WRC-fan-maps-ko): 팬들이 그린 EA SPORTS WRC 게임 스테이지 지도로, 어떤 도로를 쓰는지 찾을 때 씁니다
