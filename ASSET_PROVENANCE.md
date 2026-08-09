---
layout: legal
title: 자산 출처 기록 · Asset Provenance
---

# Asset Provenance Record

[Full asset provenance record in English](https://chadaewoon.github.io/virtual-fpv-flight-connector/ASSET_PROVENANCE_EN.html)

대상 버전: VIRTUAL FPV FLIGHT CONNECTOR v0.48 공개 배포판  
기록일: 2026년 8월 2일

이 문서는 공개 저장소에 포함된 시각 자산의 출처와 권리 검토 기록을 남기기 위한 것입니다.

## 시작화면 궤도 지구 배경

- 형식: Base64로 HTML에 내장된 JPEG
- 용도: 시작화면 전체 배경
- 프로젝트 관리자 진술: ChatGPT를 통해 프로젝트 전용으로 생성
- 육안 확인: Google 로고, Google Maps UI, 지도 크레딧 또는 식별 가능한 제3자 상표가 보이지 않음
- 배포 조치: 원본 생성 파일·생성 시점·가능한 경우 프롬프트 또는 대화 기록을 별도 보관

생성형 이미지라는 사실만으로 모든 제3자 권리 위험이 자동 소멸하는 것은 아닙니다. 특정 사진·게임·영화·브랜드 자산을 직접 입력하거나 그대로 모사하도록 지시하지 않았다는 기록을 유지해야 합니다.

## 지구·FPV 기체 브랜드 아이콘

- 형식: HTML에 직접 포함된 SVG
- 용도: 프로젝트 타이틀 아이콘
- 구성: 일반적인 지구와 쿼드콥터 실루엣
- 확인사항: Google 로고, Google Maps 핀, DJI 등 특정 제조사 로고를 사용하지 않음

## Google Maps 공식 저작자 표시 로고

- 파일: `assets/google-maps-attribution/GoogleMaps_Logo_WithDarkOutline_2x.png`
- 제공자: Google
- 공식 출처: [Google Maps attribution assets](https://developers.google.com/maps/documentation/tile/policies#display_google_maps_attribution)
- 용도: 바쁜 지도 배경 위에서 Google Maps Platform 콘텐츠의 필수 출처 표시
- 처리: 원본 이미지를 수정하지 않고 화면 높이 18px, 규정상 여백, `Google Maps` 접근성 대체문구를 유지해 표시

이 로고와 Google 상표는 저장소의 MIT License에 포함되지 않습니다.

## 지도 장면

Google Photorealistic 3D Tiles는 저장소에 이미지 파일로 포함하지 않습니다. 프로그램 실행 시 사용자의 API 키를 통해 Google Maps Platform에서 실시간으로 제공되며, 화면상 크레딧과 Google 약관이 적용됩니다.

## 장소명과 좌표

프로그램의 고정 장소명과 위도·경도는 이륙 지점을 지정하기 위한 사실 정보입니다. v0.48 공개판은 Wikipedia, Wikimedia, OpenStreetMap, Nominatim 또는 Overpass의 장소 설명·데이터베이스를 호출하거나 복제하지 않습니다.

### 좌표 대조 기록

기본 이륙 지점 25곳의 좌표는 Google Maps Platform API 응답에서 취득한 것이 아니라, 공개된 지리 사실 정보를 참조해 프로젝트가 직접 지정한 값입니다. 이를 확인하기 위해 각 지점을 위키백과에 공개된 좌표와 대조했습니다.

- 대조 기준: 영문 위키백과 각 항목에 표기된 좌표
- 대조 방법: 십진 도 단위로 환산한 뒤 대권거리(great-circle distance)로 편차 산출
- 확인일: 2026년 8월 8일

| # | 이륙 지점 | 프로그램 좌표 | 대조 기준 항목 | 편차 |
|---|---|---|---|---|
| 1 | 뉴욕 · 맨해튼 | 40.7484, -73.9857 | Empire State Building | 52 m |
| 2 | 워싱턴 D.C. · 워싱턴 기념탑 | 38.8895, -77.0353 | Washington Monument | 7 m |
| 3 | 애리조나 · 그랜드캐니언 | 36.0591, -112.1094 | Mather Point (South Rim) | 313 m |
| 4 | 샌프란시스코 · 금문교 | 37.8199, -122.4783 | Golden Gate Bridge | 32 m |
| 5 | 라스베이거스 · 스트립 | 36.1147, -115.1728 | Las Vegas Strip | 591 m |
| 6 | 리우데자네이루 · 구세주 그리스도상 | -22.9519, -43.2105 | Christ the Redeemer (statue) | 8 m |
| 7 | 파리 · 에펠탑 | 48.8584, 2.2945 | Eiffel Tower | 20 m |
| 8 | 런던 · 빅벤·웨스트민스터 | 51.5007, -0.1246 | Big Ben (Elizabeth Tower) | 7 m |
| 9 | 로마 · 콜로세움 | 41.8902, 12.4922 | Colosseum | 0 m |
| 10 | 바르셀로나 · 사그라다 파밀리아 | 41.4036, 2.1744 | Sagrada Família | 76 m |
| 11 | 프라하 · 프라하성 | 50.0909, 14.4005 | Prague Castle | 197 m |
| 12 | 잘츠부르크 · 호엔잘츠부르크성 | 47.7952, 13.0477 | Hohensalzburg Fortress | 42 m |
| 13 | 베를린 · 브란덴부르크문 | 52.5163, 13.3777 | Brandenburg Gate | 0 m |
| 14 | 스위스 · 인터라켄 | 46.6863, 7.8632 | Interlaken | 5 m |
| 15 | 알프스 · 몽블랑산 | 45.8326, 6.8652 | Mont Blanc | 0 m |
| 16 | 이탈리아 · 베네치아 | 45.4342, 12.3388 | Piazza San Marco | 77 m |
| 17 | 아테네 · 파르테논 신전 | 37.9715, 23.7267 | Parthenon | 9 m |
| 18 | 도쿄 · 도쿄타워 | 35.6586, 139.7454 | Tokyo Tower | 4 m |
| 19 | 도쿄 · 신주쿠역 | 35.6900, 139.7003 | Shinjuku Station | 100 m |
| 20 | 일본 · 후지산 | 35.3606, 138.7274 | Mount Fuji | 0 m |
| 21 | 오사카 · 난바역 | 34.6663, 135.5001 | Ōsaka Namba Station | 126 m |
| 22 | 교토 · 교토역 | 34.9858, 135.7588 | Kyoto Station | 24 m |
| 23 | 타이베이 · 타이베이 101 | 25.0340, 121.5645 | Taipei 101 | 5 m |
| 24 | 홍콩 · 빅토리아항 | 22.2938, 114.1694 | Victoria Harbour | 428 m |
| 25 | 시드니 · 오페라하우스 | -33.8568, 151.2153 | Sydney Opera House | 0 m |

25곳 중 20곳이 100 m 이내에서 일치합니다. 편차가 100 m를 넘는 5곳은 좌표가 틀린 것이 아니라 대상이 점이 아닌 넓은 지역·시설이어서 대표점 정의가 다른 경우입니다.

- 그랜드캐니언: 협곡 전체가 아니라 사우스림 전망 구역을 이륙 지점으로 지정
- 라스베이거스 스트립: 약 6.8 km 길이의 도로 구간
- 프라하성: 동서 약 570 m 규모의 성 부지
- 오사카 난바역: JR·긴테쓰·한신·지하철 역사가 인접한 복합 역세권
- 빅토리아항: 홍콩섬과 카오룽 사이의 수역 전체

이 지점들은 비행 시작에 적합한 시야를 우선해 구역 내 지점을 선택한 것이며, 어느 경우에도 Google 서비스의 장소 데이터베이스를 참조하지 않았습니다.

## 스크린샷과 소개 영상

- 파일: `media/start-screen.jpg`, `media/flight-*.jpg` 5종, `media/preview.mp4`
- 제작자: 프로젝트 관리자 본인이 v0.48 공개판을 직접 실행해 촬영
- 촬영일: 2026년 8월 9일 (`start-screen.jpg` 포함)
- 용도: README와 공개 사이트의 프로그램 소개
- 처리: 배포 용량을 줄이기 위해 이미지는 가로 1600px JPEG로, 영상은 1280px 폭 H.264로 재인코딩했습니다. 화면 내용은 잘라내거나 덧그리지 않았습니다.

이들 화면에는 Google Photorealistic 3D Tiles가 배경으로 포함됩니다. 다음을 준수합니다.

- 화면에 표시된 Google Maps·데이터 제공자·Cesium 저작자 표시를 자르거나 가리거나 덮지 않았습니다.
- 지도 타일 자체를 이미지 자산으로 추출·보관할 목적이 아니라, 프로그램 실행 화면을 보여주기 위한 것입니다.
- API 키 문자열은 화면에 노출되지 않습니다.

## 향후 자산 추가 원칙

새 이미지, 음악, 영상, 글꼴, 아이콘 또는 3D 모델을 추가할 때는 다음을 기록해야 합니다.

- 제작자 또는 제공자
- 원본 URL 또는 생성 기록
- 라이선스와 상업·수정·재배포 허용 범위
- 필요한 저작자 표시 문구
- 프로젝트 저장소에 포함하는 파일명
- 검토일
