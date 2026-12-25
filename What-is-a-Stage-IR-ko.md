# Stage IR이란?

[English](What-is-a-Stage-IR) | **한국어**

**<abbr title="ACRMG의 결과물: 게임 모드로 만들기 전, 데이터로 된 스테이지(도로, 지형, 물체)">Stage IR</abbr>**(intermediate representation, 중간 표현)은 ACRMG가 만드는 것입니다: 스테이지마다 폴더 하나로, 실제 도로와 그 주변을 데이터로 기술합니다. 게임 모드가 아닙니다. 별도의 빌더가 이것을 게임 모드로 만듭니다.

```
공개 데이터 (LiDAR, OSM, 항공사진) ──► ACRMG ──► Stage IR ──► 빌더 ──► Assetto Corsa Rally 스테이지 모드
```

## 왜 별도의 형식인가

- **모습이 아니라 데이터.** IR은 실제 도로의 어디에 무엇이 있는지 기록합니다: 도로 노면, 지형, 계측 지점, 나무, 건물, 도로변 물체, 코드라이버의 콜. 게임에서 스테이지가 어떻게 보일지는 빌더가 정합니다. 빌더는 데이터를 게임 자체의 에셋에 대응시킵니다.
- **재현 가능.** 같은 공개 데이터와 설정이면 같은 IR이 나옵니다. 누구나 각 점이 어디서 왔는지 확인할 수 있습니다.
- **게임과 독립.** IR에는 게임 파일이 들어 있지 않습니다. 스테이지 라이선스(<abbr title="Creative Commons Attribution-ShareAlike: 출처를 밝히면 자유롭게 쓸 수 있고, 그것으로 만든 것도 같은 라이선스를 따름">CC BY-SA</abbr> 4.0)로 공개할 수 있고, 다른 게임용 빌더도 읽을 수 있습니다.
- **공유하는 약속.** 형식은 [acr-extrastages](https://github.com/cherrymcgerry/acr-extrastages)가 정합니다(스키마 `acrxs/stage-ir` 버전 2). ACRMG는 이 형식을 만드는 도구 중 하나입니다.

## 들어 있는 것

| 부분 | 무엇인가 | 출처 |
|---|---|---|
| `stage.json` | 스테이지 이름과 길이, 좌표계, 그리고 10 m마다의 **게이트**로 된 중앙선(도로 가장자리, 폭, 횡단 경사) | <abbr title="Light detection and ranging: 보통 항공기에서 쏘는 레이저 스캐너로, 지면과 그 위에 서 있는 것을 점으로 측정합니다">LiDAR</abbr> 지형 + <abbr title="OpenStreetMap: ACRMG가 도로를 가져오는 공개 세계 지도">OSM</abbr> 도로 |
| `stage.json` `timing` | 출발, 스플릿, 피니시 | 경로를 따라 고름 |
| `collision.glb` | 달릴 수 있는 지면: 도로에서 250 m 안의 지형 메시, 노면 종류(타막, 자갈, 길섶, …) 태그 포함 | LiDAR 지형 |
| `render/vista.glb` | 먼 풍경의 고리(지평선의 언덕) | 고도 데이터 |
| `render/ground_bake/` | 항공사진에서 가져온 지면 색, 타일로 | 국가 정사영상 |
| `render/land_cover/` | 도로변 지면이 무엇인지(밭, 초지, 숲, ...), 게임 자체의 지면 텍스처용 | 그 나라의 토지 피복 지도(프랑스, 에스토니아, 다음 릴리스부터 스페인) |
| `objects`, `render/objects.glb` | 나무와 건물; 배수로, 가드레일, 벽, 암벽; 울타리, 테이프, 표지, 차량, 관중과 그 밖의 아이템 | 나무와 건물: LiDAR 포인트 클라우드. 도로변: 지형에 규칙을 적용. 아이템: 3 · 아이템에서 규칙이나 손으로 배치 |
| `stage.json` `pacenotes` | 코드라이버의 콜, 내가 바꾼 것 포함 | 중앙선에서 계산([페이스노트](Pacenotes-ko)) |
| `stage.json` `difficulty` | 메뉴의 난이도, 1~10 | 페이스노트에서 추정 |
| `replay/cameras.json` | 도로변의 리플레이 카메라 | 차가 보이는 곳에 배치(5 · 카메라) |
| `menu/` | 프로젝트에 있으면, 직접 만든 메뉴 그림 | 7 · 메뉴 |
| `CREDITS.md` | 스테이지를 만든 사람, 도구, 설계의 라이선스, 공개 데이터 | 프로젝트와 그 출처 |

좌표는 미터입니다: x 동쪽, y 위, z 남쪽, 실제 고도 그대로.

## 들어 있지 않은 것 (아직)

| 부분 | 상태 |
|---|---|
| 실제 그대로의 가드레일, 표지, 벽 | 공개 데이터에 거의 없습니다. 가드레일, 벽, 배수로는 지형에서 규칙으로 배치합니다(그럴듯하지만 측량한 것은 아님). 나머지는 3 · 아이템에서 손으로 놓습니다 |
| 페이스노트의 딥(dip) | 크레스트와 점프는 찾지만, 딥은 아직 찾지 못합니다 |

ACRMG는 아트워크를 더하지 않습니다. 공개 데이터에 보이지 않는 것은 규칙으로, 또는 사용자가 지도에서 놓습니다. 그렇지 않으면 IR에서 빠집니다.

## 더 보기

- 필드별 참조: [docs/stage-ir.md](https://github.com/icq4ever/ACRMapGenerator/blob/main/docs/stage-ir.md)(영어)
- IR 빌드와 설치: [builder/docs/ir-stages.md](https://github.com/icq4ever/ACRMapGenerator/blob/main/builder/docs/ir-stages.md)(영어)
- 어느 나라에 공개 데이터가 있는지: [나라별 공개 데이터](Open-data-by-country-ko)
