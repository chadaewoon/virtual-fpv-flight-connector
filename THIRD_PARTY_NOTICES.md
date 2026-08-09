---
layout: legal
title: 제3자 구성요소 및 고지 · Third-Party Notices
permalink: /THIRD_PARTY_NOTICES.html
---

# 제3자 구성요소 및 고지 · Third-Party Notices

대상 버전: VIRTUAL FPV FLIGHT CONNECTOR v0.48 공개 배포판  
최종 확인일: 2026년 8월 2일

프로젝트의 MIT License는 프로젝트가 독자적으로 작성한 코드에만 적용됩니다. 다음 서비스·구성요소·콘텐츠에는 각 권리자의 별도 약관과 라이선스가 적용됩니다.

영문 전문은 [Third-Party Notices (English)](https://chadaewoon.github.io/virtual-fpv-flight-connector/THIRD_PARTY_NOTICES_EN.html)에서 확인할 수 있습니다.

## 1. Google Maps Platform 및 Photorealistic 3D Tiles

프로그램은 사용자가 제공한 Google Maps Platform API 키를 이용해 Google Photorealistic 3D Tiles를 실시간으로 표시합니다.

- 제공자: Google LLC 및 관련 데이터 제공자
- 적용 문서:
  - [Google Maps Platform Terms of Service](https://cloud.google.com/maps-platform/terms)
  - [Google Maps Platform EEA Terms of Service](https://cloud.google.com/terms/maps-platform/eea)
  - [Google Maps Platform EEA Service Specific Terms](https://cloud.google.com/terms/maps-platform/eea/maps-service-terms/)
  - [Google Maps End User Additional Terms](https://maps.google.com/help/terms_maps/)
  - [Google Privacy Policy](https://policies.google.com/privacy)
  - [Map Tiles API Policies](https://developers.google.com/maps/documentation/tile/policies)

Google Maps 콘텐츠와 Google 상표는 이 저장소의 MIT License에 포함되지 않으며 재라이선스되지 않습니다. 실제 화면에 Google Maps와 데이터 제공자 크레딧이 동적으로 표시됩니다. 해당 표시는 제거·변형·가림·차단해서는 안 됩니다.

VIRTUAL FPV FLIGHT CONNECTOR는 Google과 제휴하거나 Google의 공식 인증·후원을 받은 제품이 아닙니다.

Google Maps가 3D 지도 배경과 동적 데이터 출처를 제공하며, 가상 드론·비행 물리·HUD는 본 프로젝트가 제공합니다. EEA 결제 계정에 연결된 프로젝트에는 Photorealistic 3D Tiles가 제공되지 않을 수 있습니다. [EEA Map Tiles 안내](https://developers.google.com/maps/comms/eea/map-tiles)를 확인하세요.

## 2. CesiumJS

- 구성요소: CesiumJS
- 사용 버전: 1.142.0 (npm 배포본 `cesium@1.142.0`의 `Build/Cesium` 릴리스 빌드)
- 제공 방식: **본 저장소에 복사해 자체 호스팅** (`lib/cesium/1.142/`)
- 저작권자: Copyright 2011-2026 CesiumJS Contributors
- 라이선스: [Apache License 2.0](https://www.apache.org/licenses/LICENSE-2.0)
- 프로젝트: [CesiumJS](https://github.com/CesiumGS/cesium)

### 재배포에 따른 고지

v0.42부터 CesiumJS는 제3자 CDN에서 불러오지 않고 본 저장소에 포함해 배포합니다. 사용자의 Google Maps Platform API 키를 다루는 페이지에서 외부 CDN 코드를 실행하지 않기 위한 보안 조치입니다.

Apache License 2.0 제4조에 따른 의무 이행을 위해 다음 파일을 원본 그대로 함께 배포합니다.

| 파일 | 내용 |
|---|---|
| `lib/cesium/1.142/LICENSE.md` | CesiumJS 저작권 표시, Apache License 2.0 전문, CesiumJS가 포함한 제3자 구성요소 라이선스 목록 |
| `lib/cesium/1.142/ThirdParty.json` | CesiumJS 내부 제3자 의존성과 각 라이선스의 기계 판독용 목록 |

- 원본 저작권 표시, 특허 고지, 상표 고지, 면책 조항을 삭제·변경하지 않았습니다.
- CesiumJS 소스코드는 수정하지 않았습니다. npm 배포본의 릴리스 빌드를 그대로 복사했으며, 파일 배치만 `lib/cesium/1.142/` 아래로 옮겼습니다.
- 배포에 포함한 항목: `Cesium.js`, `Assets/`, `Widgets/`, `Workers/`, `ThirdParty/`. ESM/CJS 진입점(`index.js`, `index.cjs`)과 비압축 빌드(`CesiumUnminified/`)는 사용하지 않으므로 제외했습니다.

CesiumJS 내부에는 Apache-2.0 외에도 MIT, BSD, SIL OFL 등 여러 라이선스의 구성요소가 포함되어 있습니다. 전체 목록과 각 라이선스 전문은 위 두 파일에 있습니다.

Apache License 2.0 제6조에 따라 "Cesium"·"CesiumJS" 상표 사용권은 부여되지 않습니다. 본 프로젝트는 해당 명칭을 오직 구성요소를 식별하기 위한 서술적 용도로만 사용합니다.

VIRTUAL FPV FLIGHT CONNECTOR는 Cesium과 제휴하거나 Cesium의 공식 인증·후원을 받은 제품이 아닙니다.

### Google Maps 저작자 표시 로고

Google의 현행 Map Tiles API 정책은 새로운 구현에서 `Google Maps` 표기를 사용하도록 안내합니다. 이 프로젝트는 Google이 공식 배포한 다음 원본 자산을 수정하지 않고 저장소에 포함해 사용합니다.

- 파일: `assets/google-maps-attribution/GoogleMaps_Logo_WithDarkOutline_2x.png`
- 공식 배포처: [Google Maps attribution assets](https://developers.google.com/maps/documentation/tile/policies#display_google_maps_attribution)
- 화면 표시: 바쁜 지도 배경용 외곽선 로고, 높이 18px, 규정상 여백과 `Google Maps` 접근성 대체문구 유지

이 로고와 Google 상표는 프로젝트의 MIT License에 포함되지 않습니다. Google Maps Platform 콘텐츠의 출처 표시에 필요한 범위에서만 사용합니다. CesiumJS 라이브러리 파일 자체는 수정하지 않았으며, 실행 시 기본 로고 크레딧 생성 함수만 공식 최신 자산을 가리키도록 구성합니다. 타일 응답에 포함된 동적 데이터 제공자 문구는 CesiumJS가 원문 그대로 수집해 `showCreditsOnScreen = true` 상태로 표시합니다.

### 로컬 배포판의 참조 경로

Releases로 배포되는 단일 HTML 파일은 CesiumJS를 파일 내부에 담을 수 없으므로, 제3자 CDN이 아닌 **본 프로젝트가 관리하는 GitHub Pages 주소**에서 동일한 자체 호스팅본을 불러옵니다.

```text
https://chadaewoon.github.io/virtual-fpv-flight-connector/lib/cesium/1.142/
```

## 3. IBM Plex Mono

- 글꼴: IBM Plex Mono (Latin, Latin Extended 서브셋 / weight 400·500·600)
- 제공 방식: **본 저장소에 복사해 자체 호스팅** (`lib/fonts/ibm-plex-mono/`)
- 출처: [@fontsource/ibm-plex-mono](https://www.npmjs.com/package/@fontsource/ibm-plex-mono) 5.3.0 배포본의 woff2 파일
- 원 저작권자: Copyright 2017 IBM Corp. 및 글꼴 기여자
- 라이선스: [SIL Open Font License 1.1](https://openfontlicense.org/open-font-license-official-text/)
- 프로젝트: [IBM Plex](https://github.com/IBM/plex)

### 재배포에 따른 고지

v0.42부터 글꼴은 Google Fonts에서 불러오지 않고 본 저장소에 포함해 배포합니다. 외부 접속을 줄이고 사용자 IP가 제3자에게 전달되지 않도록 하기 위한 조치입니다.

SIL Open Font License 1.1의 의무 이행을 위해 다음을 준수합니다.

- 저작권 표시와 라이선스 전문을 `lib/fonts/ibm-plex-mono/OFL.txt`로 원본 그대로 함께 배포합니다.
- 글꼴 파일 자체를 수정하지 않았으며, 예약된 글꼴 이름(Reserved Font Name)을 변경하거나 파생 글꼴을 만들지 않았습니다.
- 글꼴 파일을 단독으로 판매하지 않습니다.

한국어·일본어·중국어 문자는 IBM Plex Mono에 포함되지 않으므로 각 운영체제의 기본 글꼴로 표시됩니다. 별도의 CJK 글꼴 파일은 배포하지 않습니다.

로컬 배포판은 동일한 자체 호스팅 글꼴을 아래 주소에서 불러옵니다.

```text
https://chadaewoon.github.io/virtual-fpv-flight-connector/lib/fonts/ibm-plex-mono/
```

## 4. GitHub Pages

웹 버전은 GitHub Pages 정적 호스팅을 사용할 수 있습니다. GitHub의 서비스와 상표에는 GitHub의 별도 약관이 적용됩니다.

- [GitHub Terms of Service](https://docs.github.com/en/site-policy/github-terms/github-terms-of-service)
- [GitHub Privacy Statement](https://docs.github.com/en/site-policy/privacy-policies/github-privacy-statement)

## 5. 시작화면 배경과 아이콘

프로젝트 관리자의 기록에 따르면 시작화면의 궤도 지구 배경은 ChatGPT를 통해 생성한 이미지이며 HTML에 Base64 JPEG로 내장되어 있습니다. 지구·FPV 기체 아이콘은 프로젝트용 SVG 그래픽으로 HTML에 직접 포함되어 있습니다. 자세한 기록은 `ASSET_PROVENANCE.md`를 확인하세요.

## 6. 포함되지 않는 데이터 소스

v0.48 공개판은 Wikipedia, Wikimedia, OpenStreetMap, Nominatim 및 Overpass API의 장소정보나 데이터를 호출하거나 포함하지 않습니다.

## 7. 고지 오류 신고

누락되거나 잘못된 라이선스·저작권 고지를 발견하면 GitHub Issue를 등록해 주세요. 민감한 보안정보나 API 키는 공개 Issue에 포함하지 마세요.
