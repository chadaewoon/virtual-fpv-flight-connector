---
layout: legal
title: 개인정보 안내 · Privacy Notice
permalink: /PRIVACY.html
---

# 개인정보 안내 · Privacy Notice

시행일: 2026년 8월 2일  
대상 버전: VIRTUAL FPV FLIGHT CONNECTOR v0.48 공개 배포판

이 문서는 별도 백엔드 서버, 회원계정, 광고 또는 방문자 분석 도구가 없는 현재 공개판을 기준으로 작성되었습니다. 향후 서버·분석·문의폼 등의 기능이 추가되면 개정해야 합니다.

이 문서에서 **“프로젝트 운영자”**란 공식 GitHub 저장소 `chadaewoon/virtual-fpv-flight-connector`의 소유자이자 관리자 **Cha Daewoon (@chadaewoon)**을 의미합니다. 영문 전문은 [Privacy Notice (English)](https://chadaewoon.github.io/virtual-fpv-flight-connector/PRIVACY_EN.html)에서 확인할 수 있습니다.

> **요약** — 프로젝트 운영자는 API 키, 좌표, 조종기 입력 또는 이용기록을 직접 수집하지 않습니다. 브라우저가 접속하는 외부 서비스는 지도 데이터를 위한 **Google Maps Platform**과 프로그램·정적 파일을 위한 **GitHub Pages**입니다. API 키는 사용자가 저장을 선택한 경우에만 해당 브라우저 안에 남습니다.

## 1. 프로젝트 운영자가 직접 수집하는 정보

현재 프로그램 코드에는 프로젝트 운영자에게 API 키, 좌표, 조종기 입력 또는 이용기록을 전송하는 기능이 없습니다. 사용자 계정도 만들지 않습니다.

다만 GitHub Pages 등 호스팅 제공자는 통상적인 웹사이트 제공 과정에서 IP 주소, 접속 시각, 브라우저 정보와 같은 네트워크 로그를 처리할 수 있습니다. 해당 처리에는 호스팅 제공자의 개인정보 정책이 적용됩니다.

## 2. 브라우저에 저장되는 정보

현재 버전은 다음 정보를 브라우저의 로컬 저장소에 보관할 수 있습니다.

| 저장 항목 | 저장 키 | 목적 | 삭제 방법 |
|---|---|---|---|
| UI 언어 | `fpvEarthLang` | 선택 언어 유지 | 브라우저 사이트 데이터 삭제 |
| Google API 키 | `fpvEarthKey` | 사용자가 저장을 선택한 경우 재입력 생략 | 시작화면의 `저장 키 삭제` 또는 사이트 데이터 삭제 |
| 조종기 매핑 | `fpvEarthGpMap` | 조종기 축·버튼 설정 유지 | 브라우저 사이트 데이터 삭제 |

API 키 저장은 선택사항입니다. 공용·공유 PC에서는 저장하지 마세요. 저장된 정보는 해당 브라우저 프로필을 사용할 수 있는 사람이나 같은 사이트에서 실행되는 스크립트에 노출될 수 있습니다.

## 3. 외부 서비스로 전달될 수 있는 정보

프로그램은 기능 제공을 위해 다음 서비스에 접속합니다.

### Google Maps Platform

Google은 지도 제공 과정에서 API 키, IP 주소, 브라우저·요청 정보, 사용자가 선택한 위도·경도와 지도 시야 정보를 수신할 수 있습니다.

결제 계정 주소가 유럽경제지역(EEA)에 있는 경우 별도의 EEA 약관과 서비스 제한이 적용되며, Photorealistic 3D Tiles가 제공되지 않을 수 있습니다.

- [Google Privacy Policy](https://policies.google.com/privacy)
- [Google Maps End User Additional Terms](https://maps.google.com/help/terms_maps/)
- [Google Maps Platform EEA Terms](https://cloud.google.com/terms/maps-platform/eea)

현재 프로그램은 장치의 GPS 위치를 읽는 브라우저 Geolocation API를 사용하지 않습니다. 좌표는 사용자가 선택하거나 직접 입력한 가상 이륙 지점입니다.

### GitHub Pages

GitHub는 웹페이지와 프로그램 파일(렌더링 엔진 CesiumJS, 글꼴 포함)을 전달하며 통상적인 호스팅 로그와 보안 정보를 처리할 수 있습니다.

- [GitHub Privacy Statement](https://docs.github.com/en/site-policy/privacy-policies/github-privacy-statement)

로컬 배포판을 사용하는 경우에도 렌더링 엔진과 글꼴은 본 프로젝트의 GitHub Pages 주소에서 불러오므로, 같은 방식으로 GitHub가 접속 로그를 처리할 수 있습니다.

### v0.42에서 제거된 외부 접속처

v0.40까지는 CesiumJS를 `cesium.com` CDN에서, IBM Plex Mono 글꼴을 Google Fonts 서버에서 각각 내려받았습니다. **v0.42부터는 두 구성요소를 프로젝트 저장소에 직접 포함해 배포하므로, 브라우저가 `cesium.com` 및 `fonts.googleapis.com`·`fonts.gstatic.com`에 접속하지 않습니다.**

- 보안: 사용자의 API 키를 다루는 페이지에서 제3자 CDN 코드를 실행하지 않습니다.
- 개인정보: 지도 표시에 필요한 Google Maps Platform 외에, 글꼴 등을 이유로 사용자 IP가 제3자에게 전달되지 않습니다.

### 저작자 표시 로고

v0.48은 Google이 공식 배포한 `Google Maps` 저작자 표시 로고 원본을 저장소에 포함해 GitHub Pages에서 제공합니다. 따라서 로고 표시를 위해 Cesium 이미지 서버에 별도로 접속하지 않습니다. 지도 타일별 동적 데이터 출처 문구는 Google Maps Platform 응답에서 수신하며 CesiumJS가 화면에 표시합니다.

### 정리

현재 버전에서 브라우저가 접속하는 외부 서비스는 **Google Maps Platform**(지도 데이터)과 **GitHub Pages**(프로그램·정적 파일 전달)입니다.

## 4. 조종기 정보

브라우저의 Gamepad API를 통해 읽은 축·버튼 입력은 가상 비행 계산에 사용됩니다. 현재 프로그램 코드에는 실시간 조종기 입력을 프로젝트 운영자에게 전송하는 기능이 없습니다. 사용자가 저장한 축 매핑만 브라우저 로컬 저장소에 남을 수 있습니다.

## 5. 보관기간과 삭제

프로젝트 운영자가 별도 서버에 사용자 정보를 수집하지 않으므로 운영자가 보관하는 계정 데이터는 없습니다. 브라우저 로컬 저장소 정보는 사용자가 삭제하거나 브라우저 프로필·사이트 데이터가 제거될 때까지 남을 수 있습니다.

Google, GitHub, Cesium 등 외부 제공자가 처리하는 정보의 보관기간과 삭제 절차는 각 제공자의 정책에 따릅니다.

## 6. 국외 처리

사용자가 프로그램을 실행하면 브라우저가 해외에 있는 외부 서비스 제공자의 서버에 직접 접속할 수 있습니다. 프로젝트 운영자가 별도 서버에서 해당 정보를 수신하는 구조는 아니지만, 외부 제공자는 각자의 정책과 적용 법률에 따라 정보를 처리할 수 있습니다.

## 7. 아동

이 프로젝트는 아동을 대상으로 개인정보를 수집하도록 설계되지 않았습니다. 미성년자는 보호자의 지도 아래 Google Cloud 계정과 결제 조건을 확인해야 합니다.

## 8. 포크와 수정 배포판

제3자가 이 저장소를 포크하거나 코드를 수정해 배포한 버전에는 다른 데이터 처리 기능이 추가될 수 있습니다. 이 개인정보 안내는 공식 저장소의 해당 버전에만 적용됩니다.

## 9. 변경 및 문의

변경사항은 이 문서의 시행일과 저장소 변경 이력에 표시합니다. 개인정보 관련 일반 문의는 GitHub Issues를 이용하되, API 키나 개인정보는 공개 Issue에 게시하지 마세요. 보안 관련 내용은 `SECURITY.md`의 비공개 절차를 이용하세요.
