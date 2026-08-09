# GitHub 공개 및 GitHub Pages 게시 절차

이 안내서는 기술 지식이 많지 않은 프로젝트 관리자가 v0.48 공개 패키지를 GitHub에 올리는 과정을 기준으로 작성했습니다.

## 1. 저장소 만들기

1. GitHub에 로그인합니다.
2. 우측 상단 `+` → `New repository`를 선택합니다.
3. 저장소 이름을 `virtual-fpv-flight-connector`로 입력합니다.
4. 공개 범위를 `Public`으로 선택합니다.
5. 저장소를 생성합니다.

무료 GitHub Pages를 이용하려면 저장소를 공개 상태로 두어야 합니다.

## 2. 파일 올리기

`github-release-v0.48` 폴더의 다음 항목을 저장소 최상위에 올립니다.

- `index.html`
- `README.md`
- `README_EN.md`
- `LICENSE`
- `TERMS.md`
- `TERMS_EN.md`
- `PRIVACY.md`
- `PRIVACY_EN.md`
- `THIRD_PARTY_NOTICES.md`
- `THIRD_PARTY_NOTICES_EN.md`
- `SECURITY.md`
- `SECURITY_EN.md`
- `CONTRIBUTING.md`
- `CONTRIBUTING_EN.md`
- `CHANGELOG.md`
- `CHANGELOG_EN.md`
- `ASSET_PROVENANCE.md`
- `ASSET_PROVENANCE_EN.md`
- `CITATION.cff`
- `_config.yml`
- `_layouts` 폴더
- `lib` 폴더 ← **필수**
- `assets` 폴더 ← **필수**
- `release-assets` 폴더

`lib` 폴더에는 지도를 그리는 렌더링 엔진(CesiumJS)과 글꼴 파일이 들어 있습니다. 약 13MB이고 파일 수가 많습니다. **이 폴더를 빠뜨리면 지도가 전혀 표시되지 않습니다.** `assets` 폴더에는 Google이 공식 배포한 Google Maps 저작자 표시 로고가 있으며, 이를 빠뜨리면 필수 출처 표시가 깨집니다.

`_config.yml`은 법무 문서 페이지의 링크가 올바른 주소로 연결되도록 하는 설정 파일입니다. **저장소 이름을 `virtual-fpv-flight-connector`가 아닌 다른 이름으로 만들었다면 이 파일의 `baseurl` 값을 실제 저장소 이름으로 바꿔야 합니다.**

`release-assets` 폴더에는 시작화면의 `로컬판 다운로드` 링크가 사용하는 단일 HTML 파일이 들어 있습니다. 저장소에 함께 올리고, 동일한 파일을 GitHub Release 첨부파일로도 제공하는 것을 권장합니다.

GitHub 저장소 화면에서 `Add file` → `Upload files`를 선택한 뒤 파일과 폴더를 끌어다 놓고 `Commit changes`를 누릅니다.

> **파일이 많을 때** — `lib` 폴더 때문에 업로드 파일 수가 수백 개가 됩니다. 브라우저 업로드가 느리거나 실패하면 [GitHub Desktop](https://desktop.github.com/)을 설치해 폴더째 올리는 방식이 훨씬 안정적입니다.

> **로컬 배포판과 저장소 주소** — Releases로 배포하는 단일 HTML 파일은 렌더링 엔진과 글꼴, 약관 링크를 `https://chadaewoon.github.io/virtual-fpv-flight-connector/` 주소에서 불러옵니다. **저장소 이름을 바꾸거나 삭제하면 이미 배포된 로컬판이 동작하지 않습니다.** 저장소명을 변경할 계획이 있다면 공개 전에 확정하세요.

## 3. GitHub Pages 켜기

1. 저장소의 `Settings`를 엽니다.
2. 왼쪽 메뉴에서 `Pages`를 선택합니다.
3. `Build and deployment`의 Source를 `Deploy from a branch`로 설정합니다.
4. Branch를 `main`, 폴더를 `/(root)`로 선택합니다.
5. `Save`를 누릅니다.
6. 수 분 뒤 같은 화면에 나타나는 `Visit site`를 누릅니다.

주소는 일반적으로 다음 형태입니다.

```text
https://chadaewoon.github.io/virtual-fpv-flight-connector/
```

## 4. 웹 버전 확인

- 주소가 `https://`로 시작하는지 확인
- 한국어가 기본으로 표시되는지 확인
- 다섯 언어가 모두 전환되는지 확인
- 이용약관·개인정보·제3자 고지 링크가 열리는지 확인
- 사용자 키로 Google 3D 지도가 열리는지 확인
- API 키 저장과 삭제가 작동하는지 확인
- 조종기가 감지되는지 확인
- Google Maps·데이터 제공자·Cesium 크레딧이 가려지지 않는지 확인

시험에 사용한 API 키는 화면이나 저장소에 남기지 마세요.

## 5. 사용자용 Google 키 안내

README에는 사용자가 자신의 키를 만들고 다음 제한을 적용하도록 안내합니다.

- 애플리케이션 제한: 웹사이트
- 허용 사이트: 실제 GitHub Pages HTTPS 도메인
- API 제한: `Map Tiles API`만 허용
- 일일 할당량과 결제 알림 설정

현대 브라우저는 경로를 제외한 도메인만 Google에 전달할 수 있으므로 지나치게 세부적인 경로 제한은 피하고 실제 오류 응답에서 요구하는 출처를 확인합니다.

## 6. 로컬 실행 파일을 Release로 배포

1. 저장소 오른쪽의 `Releases`를 엽니다.
2. `Draft a new release`를 선택합니다.
3. 태그를 `v0.48`으로 입력합니다.
4. 제목을 `VIRTUAL FPV FLIGHT CONNECTOR v0.48`으로 입력합니다.
5. `release-assets/virtual-fpv-flight-connector-v0.48-public.html`을 첨부합니다.
6. 변경사항과 `file://` API 키 제한 주의사항을 적습니다.
7. `Publish release`를 누릅니다.

홍보영상은 이번 배포 패키지에 포함하지 않습니다.

## 7. 공개 직전 최종 확인

- 저장소 전체에서 `AIza`로 시작하는 실제 API 키 검색 (입력창 안내문구 `AIza...` 3건은 정상)
- `lib` 폴더가 빠짐없이 올라갔는지 확인 (지도가 안 뜨면 대부분 이 문제)
- `_config.yml`의 `baseurl`이 실제 저장소 이름과 일치하는지 확인
- 브라우저 개발자도구(F12) 콘솔에서 `Content Security Policy` 위반 메시지가 없는지 확인
- 실명·이메일·로컬 PC 경로 등 불필요한 개인정보 확인
- 라이선스와 제3자 고지 확인
- 실제 드론 제어가 아니라는 문구 확인
- 지도 캡처·녹화·내보내기 기능이 없는지 확인
- Google 정책 링크와 개인정보 링크 확인
- GitHub Pages 실화면의 크레딧 확인

## 8. 새 버전 게시

1. 로컬에서 새 버전을 별도 파일로 보존합니다.
2. 검증된 최신 파일을 `index.html`로 복사합니다.
3. `CHANGELOG.md`를 갱신합니다.
4. 법무·개인정보·제3자 의존성 변경 여부를 확인합니다.
5. GitHub에 Commit합니다.
6. 새 태그와 Release 첨부파일을 만듭니다.
