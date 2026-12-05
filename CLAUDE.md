# 날고적고 (FlyRecord) — Claude Code 컨텍스트

> 이 파일은 **오래 유지되는 규칙·구조만** 담는다. 날짜별 상세 이력은 `WORKLOG.md`,
> 진행 중 할 일은 `다음-작업.md`를 볼 것. 상태가 바뀌면 아래 "현재 상태" 한 줄만 갱신.

## 프로젝트 개요
- 제주항공 승무원용 파일럿 로그북 앱 (Capacitor v8, iOS + Android)
- 앱 본체: `www/index.html` 한 파일짜리 SPA (iOS/Android 공통 번들)
- Firebase Auth(Google·이메일) + Firestore, CrewConnex 자동 가져오기는 Cloudflare Worker 경유
- 제주항공 공식 앱 아님 — 홍보·스토어 문구에 항상 명시

## 현재 상태 (2026-12-05)
- 🍎 App Store **1.0.2 (빌드 9)** 판매 중 · 🤖 Google Play **1.0.2 (vc 6)** 프로덕션 공개
- **1.0.3 양 스토어 심사 제출 완료**(PR #2 main 병합): 🍎 iOS build10 WAITING_FOR_REVIEW(releaseType=MANUAL) · 🤖 Android vc7 프로덕션 심사. 사번 검색·하이라이트 + 온보딩 투어 + Google 로그인 수정.
- 남은 것: 승인 후 **수동 출시**(양 스토어 동시 — 둘 다 승인돼야 함) · 마케팅 사이트 반영 확인

---

## ⚠️ 배포 규칙 (반드시 지킬 것)
1. **스토어는 애플·구글 항상 같은 최신 버전으로 동시에 공개.** 한쪽만 먼저 공개 금지.
   - 두 번들의 `www/` 내용이 바이트 단위로 같은지 검증 후 제출.
   - 버전 올릴 때 양쪽 함께: iOS `MARKETING_VERSION`/`CURRENT_PROJECT_VERSION`
     (`ios/App/App.xcodeproj/project.pbxproj`), Android `versionName`/`versionCode`
     (`android/app/build.gradle`).
2. **git push ≠ 배포.** Worker는 `cd workers && npx wrangler deploy`를 따로 해야 반영됨.
   배포 후 `npx wrangler deployments status`로 서빙 버전 확인.
3. 출시는 수동(releaseType=MANUAL) — 승인돼도 "출시/게시" 버튼 전엔 공개 안 됨.
4. 서비스 계정 JSON·App Store Connect `.p8` 키는 **저장소 밖**에 두고 절대 커밋 금지
   (`*-sa.json`은 gitignore됨).

## 🏁 "오늘 마무리 하자" 규칙
사용자가 (특히 폰/클라우드 세션에서) **"오늘 마무리 하자"**라고 하면:
1. 그날 세션에서 바뀐 내용을 `README.md`의 "작업 마무리 기록" **맨 위에** 날짜(YYYY-MM-DD) 항목으로 추가
   (무엇을 바꿨는지·남은 것, 짧게 bullet). 현재 상태가 바뀌었으면 이 파일의 "현재 상태" 한 줄도 갱신.
2. **README 기록(+ "현재 상태" 한 줄)은 `main`에 바로 커밋·푸시** — 이 두 문서 변경만 담은 별도 커밋으로.
   (`git fetch origin main` → main 최신에서 커밋 → `git push origin main`; 이후 작업 브랜치에 main을 merge)
3. **앱 코드 변경**(`www/`, `index.html`, `android/`, `ios/`, `workers/`, `scripts/`, 설정 파일 등)이 있으면
   `main`에 직접 올리지 말고 작업 브랜치에 커밋·푸시 → **`main` 대상 PR 생성**(이미 열린 PR이 있으면 갱신).
   README 기록에 PR 링크를 남긴다. 병합은 사용자가 결정.
4. 끝나면 main에 올라간 것 / PR로 남긴 것을 구분해 보고.

## 빌드·제출 방법
- **iOS** (macOS): `npx cap sync ios` → Xcode 아카이브 → export → `xcrun altool --upload-app`
  → App Store Connect API로 버전 생성·빌드 연결·심사 제출. `ios/App/App.xcworkspace`로 열 것(CocoaPods).
  심사 상태 조회: `python3 -I review-status.py`
- **Android**: `npx cap sync android` → AAB 빌드 → `scripts/play_api.py upload`로 업로드·프로덕션 제출
  (`play_api.py test`는 읽기 전용 확인).
- 실기기 개발빌드(iOS): Debug 빌드 → `xcrun devicectl device install` (USB 연결).

---

## 파일 구조 (주요)
```
www/index.html          ← 앱 본체 (여기만 수정)
www/splash-intro.mp4    ← 스플래시 영상 (1회)
www/auth-bg.mp4         ← 로그인 배경 영상 (루프)
index.html              ← 구 Netlify 웹 버전, 오래돼 사용 안 함 (정리 대상)
android/app/src/main/java/com/rufnek/pilotlogbook/MainActivity.java  ← Android PrintBridge
ios/App/App/PrintViewController.swift   ← iOS 인쇄 (UIMarkupTextPrintFormatter)
workers/crewconnex.js   ← CrewConnex 동기화 Worker (+ crewconnex.test.js)
scripts/play_api.py     ← Google Play 업로드 자동화
review-status.py        ← App Store 심사 상태 조회
WORKLOG.md / 다음-작업.md ← 이력 / 할 일
```
- 루트의 `fix_*.py`, `show_*.py` 등은 과거 일회성 패치 스크립트.
- 마케팅 사이트는 별도 레포 `rufnekcrew-site` (루트에서 `npm run build` → `npx wrangler deploy`).

## 기술 스택
| 항목 | 값 |
|------|-----|
| Firebase Project | pilot-logbook-22bb8 |
| iOS Bundle ID | com.rufnekcrew.flylog |
| Android applicationId | com.rufnek.pilotlogbook (Play 고정, 변경 불가) |
| Capacitor | v8 |
| Google Auth | @codetrix-studio/capacitor-google-auth@3.4.0-rc.4 |
| Workers URL | https://crewconnex.tae26001.workers.dev |
| GitHub | https://github.com/rufnek737/pilot-logbook (Private) |
