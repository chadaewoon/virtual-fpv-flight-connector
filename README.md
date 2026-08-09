# VIRTUAL FPV FLIGHT CONNECTOR

한국어가 기본 언어인 브라우저 기반 가상 FPV 비행 시뮬레이터입니다. 사용자가 직접 발급받은 Google Maps Platform API 키와 실제 FPV 조종기 또는 게임패드를 이용해 Google Photorealistic 3D Tiles 위에서 가상 비행을 체험할 수 있습니다.

**Original creator and primary developer:** [Cha Daewoon (@chadaewoon)](https://github.com/chadaewoon)

> **안전 고지:** 이 프로젝트는 실제 드론과 통신하거나 실제 드론을 제어하지 않습니다. 실제 항법, 비행훈련, 공역 확인 또는 운항 판단에 사용하지 마세요.

VIRTUAL FPV FLIGHT CONNECTOR는 Google 또는 Cesium과 제휴하거나 이들의 공식 인증을 받은 제품이 아닙니다.

[Full README in English](https://chadaewoon.github.io/virtual-fpv-flight-connector/README_EN.html)

## 화면

![시작 화면](media/start-screen.jpg)

| | |
|---|---|
| ![뉴욕 · 맨해튼](media/flight-new-york.jpg) | ![파리 · 에펠탑](media/flight-paris.jpg) |
| ![런던 · 웨스트민스터](media/flight-london.jpg) | ![로마 · 성 베드로 대성당](media/flight-rome.jpg) |

![도쿄 · 도쿄타워](media/flight-tokyo.jpg)

**[비행 영상 보기 (25초)](media/preview.mp4)**

화면의 3D 지도 배경은 Google Photorealistic 3D Tiles이며, 모든 화면에 Google Maps·데이터 제공자·Cesium 크레딧이 그대로 표시되어 있습니다.

## 주요 기능

- 실제 FPV 조종기·USB 게임패드 입력
- 자동 조종기 감지, 보정 및 축 매핑
- Normal 및 Manual(Acro) 가상 비행 모드
- Google Photorealistic 3D Tiles 기반의 전 세계 가상 비행
- 위도·경도 숫자를 이용한 추가 이륙 지점 지정
- 한국어, 영어, 일본어, 중국어 간체·번체 UI
- 화면상 Google Maps·데이터 제공자·Cesium 크레딧 유지
- 사진 촬영, 영상 녹화, 지도 데이터 추출·저장 기능 없음

## 웹에서 실행

[VIRTUAL FPV FLIGHT CONNECTOR 실행하기](https://chadaewoon.github.io/virtual-fpv-flight-connector/) — GitHub Pages를 활성화한 뒤 설치 없이 브라우저에서 실행할 수 있습니다.

1. 본인의 Google Maps Platform API 키를 입력합니다.
2. 필요하면 API 키 저장을 선택합니다. 공용·공유 PC에서는 저장하지 마세요.
3. 조종기를 USB로 연결하고 스틱을 움직입니다.
4. 이륙 지점과 기체를 선택한 뒤 `ARM · TAKE OFF`를 누릅니다.

API 키는 이 프로젝트의 서버로 전송되지 않습니다. 현재 코드에서는 브라우저가 Google Maps Platform에 지도 데이터를 요청할 때 사용되며, 저장을 선택한 경우 해당 브라우저의 로컬 저장소에 보관됩니다.

API 키 입력은 기본적으로 가려지며 사용자가 `키 표시`를 선택한 동안에만 화면에 나타납니다.

## 로컬 버전

GitHub의 **Releases**에서 `virtual-fpv-flight-connector-v0.48-public.html`을 내려받아 브라우저로 열 수 있습니다. 별도의 설치 프로그램은 없습니다.

로컬 버전은 Google 3D 지도를 불러오고, 렌더링 엔진과 글꼴을 이 프로젝트의 GitHub Pages 주소에서 받아오므로 인터넷 연결이 필요합니다. 제3자 CDN은 사용하지 않습니다. 저장소 이름이 바뀌거나 GitHub Pages가 중단되면 이미 배포된 로컬 버전이 동작하지 않을 수 있습니다.

`file://` 방식에서는 브라우저가 요청 출처 정보를 생략할 수 있어 Google 웹사이트 제한이 적용된 API 키가 작동하지 않을 수 있습니다. 일반 사용자에게는 HTTPS GitHub Pages 버전을 권장합니다.

## Google API 키 준비

각 사용자는 자신의 Google Cloud 프로젝트와 결제 계정에 연결된 별도 API 키를 사용해야 합니다.

권장 설정:

1. Google Cloud에서 프로젝트 전용 키를 새로 만듭니다.
2. Google Maps Platform의 **Map Tiles API**를 활성화합니다.
3. 애플리케이션 제한을 **웹사이트**로 설정합니다.
4. GitHub Pages의 HTTPS 도메인만 허용합니다.
5. API 제한에서 **Map Tiles API**만 허용합니다.
6. 일일 할당량과 결제 알림을 설정합니다.

API 사용료와 과금 책임은 키 소유자에게 있습니다. API 키를 소스코드, Issue, 스크린샷 또는 영상에 공개하지 마세요.

> **EEA 제한:** 결제 계정 주소가 유럽경제지역(EEA)에 있는 프로젝트에는 Google Photorealistic 3D Tiles가 제공되지 않을 수 있습니다. [Google의 EEA Map Tiles 안내](https://developers.google.com/maps/comms/eea/map-tiles)를 확인하세요.

## 기본 조작

| 입력 | 기능 |
|---|---|
| `M` | Normal ↔ Manual(Acro) 모드 전환 |
| `R` | 비행 상태 리셋 |
| `W/A/S/D` | 키보드 수평 이동(Normal) |
| `Space / Shift` | 상승 / 하강(Normal) |
| 마우스 휠 | 속도 또는 카메라 각도 조정 |
| `Esc` | 시작 메뉴로 돌아가기 |

조종기별 축 배열이 다를 수 있으므로 처음 연결할 때 자동 보정과 매핑을 확인하세요.

## 개인정보와 외부 서비스

프로젝트 운영자가 별도 백엔드 서버, 계정 시스템 또는 분석 도구를 운영하지 않는 현재 버전을 기준으로 작성되었습니다.

v0.42부터 렌더링 엔진(CesiumJS 1.142), 글꼴(IBM Plex Mono), Google이 배포한 공식 Google Maps 저작자 표시 로고를 저장소에 직접 포함합니다. 제3자 CDN이나 Google Fonts에서 실행 가능한 코드를 불러오지 않습니다. 브라우저가 접속하는 외부 서비스는 **Google Maps Platform**(지도 데이터)과 **GitHub Pages**(프로그램·정적 파일 전달)입니다.

- [이용약관](https://chadaewoon.github.io/virtual-fpv-flight-connector/TERMS.html)
- [개인정보 안내](https://chadaewoon.github.io/virtual-fpv-flight-connector/PRIVACY.html)
- [제3자 구성요소 및 고지](https://chadaewoon.github.io/virtual-fpv-flight-connector/THIRD_PARTY_NOTICES.html)
- [보안 정책](https://chadaewoon.github.io/virtual-fpv-flight-connector/SECURITY.html)
- [자산 출처 기록](https://chadaewoon.github.io/virtual-fpv-flight-connector/ASSET_PROVENANCE.html)
- [English documentation index](https://chadaewoon.github.io/virtual-fpv-flight-connector/README_EN.html)

## 개발 및 기여

이 프로젝트는 단일 HTML 파일 중심의 정적 웹 애플리케이션입니다. 기여 전 [CONTRIBUTING.md](https://chadaewoon.github.io/virtual-fpv-flight-connector/CONTRIBUTING.html)를 확인하세요. Google 크레딧을 가리거나 지도 콘텐츠를 추출·저장·재배포하는 변경은 받지 않습니다.

## 라이선스

프로젝트가 독자적으로 작성한 코드는 [MIT License](LICENSE)로 공개됩니다. Google Maps 콘텐츠, Google 및 Cesium의 상표, CesiumJS, IBM Plex Mono 및 기타 제3자 구성요소에는 각 권리자의 별도 약관과 라이선스가 적용됩니다.

---

## English

VIRTUAL FPV FLIGHT CONNECTOR is a browser-based virtual FPV flight simulator. It uses a user-provided Google Maps Platform API key and an FPV controller or gamepad to provide virtual flight over Google Photorealistic 3D Tiles.

It does **not** communicate with or control a real drone and must not be used for real navigation, flight training, airspace checks, or operational decisions.

### Quick start

1. Open the HTTPS GitHub Pages URL shown under **Settings → Pages**.
2. Enter your own restricted Google Maps Platform API key.
3. Connect a controller and move a stick.
4. Select a launch point and aircraft, then choose `ARM · TAKE OFF`.

The downloadable single-file edition is available from GitHub Releases. It still requires an internet connection, and Google website restrictions may not work reliably when the file is opened through `file://`.

Project-authored code is provided under the [MIT License](LICENSE). Google Maps content and all third-party components remain subject to their respective terms and licenses.
