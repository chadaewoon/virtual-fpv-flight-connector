---
layout: legal
title: 보안 정책 · Security Policy
---

# Security Policy

## 지원 버전

현재 보안 업데이트 대상은 최신 공개 버전인 v0.48입니다. 이전 실험·개발 버전은 지원하지 않습니다.

프로젝트 운영자는 공식 저장소 `chadaewoon/virtual-fpv-flight-connector`의 소유자이자 관리자 Cha Daewoon (@chadaewoon)입니다. 영문 전문은 [Security Policy (English)](https://chadaewoon.github.io/virtual-fpv-flight-connector/SECURITY_EN.html)에서 확인할 수 있습니다.

## 취약점 비공개 신고

API 키 노출, 키 탈취 가능성, 외부 전송, 스크립트 삽입 또는 공급망 취약점을 발견한 경우 공개 Issue에 상세 내용을 올리지 마세요.

GitHub 저장소의 **Security → Advisories → Report a vulnerability** 기능을 이용해 비공개로 신고해 주세요. 해당 기능이 아직 활성화되지 않았다면 공개 Issue에는 민감한 재현정보 없이 “비공개 보안 연락 방법이 필요하다”는 내용만 남겨 주세요.

신고에 포함할 내용:

- 영향을 받는 버전
- 문제의 종류와 예상 영향
- 안전한 범위의 재현 절차
- 비밀정보를 제거한 화면 또는 로그
- 제안하는 완화 방법(선택)

실제 API 키, Google Cloud 프로젝트 ID, 결제정보, 개인정보는 포함하지 마세요.

## API 키 안전수칙

- 프로젝트 전용 키를 별도로 사용하세요.
- 웹사이트 제한과 API 제한을 모두 적용하세요.
- 일일 할당량과 결제 알림을 설정하세요.
- API 키를 저장소, Issue, Pull Request, 영상 또는 스크린샷에 포함하지 마세요.
- 공용·공유 PC에서는 브라우저 저장 기능을 사용하지 마세요.
- 사용 후 시작화면의 `저장 키 삭제` 버튼으로 제거할 수 있습니다.
- 키가 노출되었다고 의심되면 Google Cloud에서 즉시 사용 중지 또는 교체하고 사용량을 확인하세요.

로컬 `file://` 실행에서는 웹사이트 제한이 안정적으로 작동하지 않을 수 있습니다. 보안상 HTTPS GitHub Pages 버전을 기본 사용 방식으로 권장합니다.

## 보안 범위

v0.42부터 렌더링 엔진 CesiumJS와 글꼴을 저장소에 포함해 자체 호스팅하며, 제3자 CDN에서 실행 가능한 코드를 불러오지 않습니다. 사용자의 API 키를 다루는 페이지에서 외부 코드가 실행되지 않도록 하기 위한 조치입니다.

프로젝트가 의존하는 외부 서비스는 Google Maps Platform(지도 데이터)과 GitHub Pages(프로그램·정적 파일 전달)입니다. Google Maps 공식 저작자 표시 로고는 Google이 배포한 원본 자산을 저장소에 포함해 제공하므로 Cesium 이미지 서버에 별도로 접속하지 않습니다.

이들 외부 서비스 자체의 취약점은 각 제공자의 보안 신고 절차를 이용하되, 프로젝트 구현으로 인해 문제가 확대되는 경우에는 본 프로젝트에도 알려 주세요.

## 적용 중인 방어 조치

- CesiumJS·글꼴 자체 호스팅 (제3자 CDN 의존성과 공급망 위험 감소)
- 콘텐츠 보안 정책(`Content-Security-Policy`)으로 스크립트 출처와 아웃바운드 연결 대상 제한
- CesiumJS 1.142 릴리스 빌드의 필수 `Function` 생성자와 WebAssembly 실행을 위해 `script-src`에 `'unsafe-eval'` 및 `'wasm-unsafe-eval'` 허용. 허용 범위는 자체 호스팅 스크립트에 한정하며 제3자 실행 스크립트 출처는 추가하지 않음
- `form-action 'none'`, `base-uri 'none'`, `object-src 'none'`
- `referrer` 정책 `strict-origin-when-cross-origin`
- 프로젝트 운영자 측 백엔드 서버·분석 도구·계정 시스템 없음

`'unsafe-eval'`은 CesiumJS 호환성을 위해 필요한 예외이지만, 이를 허용하지 않는 정책보다 스크립트 삽입 공격에 대한 방어력이 낮습니다. 따라서 프로젝트는 외부 CDN 스크립트를 실행하지 않고, 사용자 입력을 코드로 평가하지 않으며, 자체 호스팅 CesiumJS 파일과 프로젝트 코드를 공개 저장소에서 검토할 수 있도록 유지합니다.
