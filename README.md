# 날고적고 (FlyRecord)

승무원용 파일럿 로그북 앱 — iOS(App Store) · Android(Google Play).
프로젝트 규칙·구조는 `CLAUDE.md`, 상세 작업 이력은 `WORKLOG.md` 참고.

---

## 작업 마무리 기록

"오늘 마무리 하자" 때마다 그날 바뀐 내용을 맨 위에 추가한다.

### 2026-12-05
- **1.0.3 양 스토어 심사 제출 완료** (iOS·Android 동시) → PR [#2](https://github.com/rufnek737/pilot-logbook/pull/2) (main 병합 완료)
  - 🍎 iOS build 10 → `WAITING_FOR_REVIEW` (releaseType=MANUAL) · 🤖 Android vc7 → 프로덕션 심사 중. 둘 다 승인 후 수동 출시.
  - 편조 **사번 검색 + 이름 하이라이트**: 검색창에 사번(숫자)만 넣어도 부분검색, 결과 카드에서 일치 승무원 이름 하이라이트.
  - **Google 로그인 오류 수정**: capgo social-login `scopes` 파라미터 제거 — 11월 중순부터 Android 로그인 실패하던 문제 복구.
  - **앱 둘러보기(온보딩 투어)** + **새 기능 보기(What's New)** 추가 (메뉴 실행, 신규/버전변경 시 1회 자동).
  - 일회성 "과거 사번 채우기" 버튼 제거(개인 소급 완료). Worker loginOnly/range/preAuth는 배포 상태 유지.
  - 버전: iOS 1.0.3(build 10) · Android 1.0.3(vc 7).
- 남은 것: 심사 승인 후 **수동 출시**(양 스토어 동시) · 마케팅 사이트 1.0.3 반영.

### 2026-12-04
- **비행 검색에 편조 사번 검색 추가** → PR [#1](https://github.com/rufnek737/pilot-logbook/pull/1) (12/04 main 병합 완료)
  - CrewConnex 가져오기 때 버려지던 편조 사번을 저장해 검색에 포함 (카드·출력에는 미표시).
  - 기존에 가져온 편은 한 번 재가져오기 하면 사번만 보완됨.
- 남은 것: 실기기 확인 → iOS·Android **1.0.3 동시 제출**(맥북) · 마케팅 사이트 1.0.2 반영 확인.

### 2026-11-22
- 앱 현재 상태 점검: 양 스토어 **1.0.2** 공개 상태(11/17 기록 기준), `[디버그]` alert 0건 — 제거 완료 확인.
- `CLAUDE.md` 전면 정리: 6월 기준 낡은 내용(iOS 다음 작업, Netlify 배포 금지 등) 제거,
  배포 규칙(양 스토어 동시 동일 버전, push ≠ Worker 배포, 키 커밋 금지)·빌드/제출 방법·파일 구조 갱신.
- `README.md` 신설 + "오늘 마무리 하자" 규칙을 `CLAUDE.md`에 추가.
  → 마무리 시 **README 기록은 main에 바로**, **앱 코드 변경은 PR로** 남기도록 규칙 보완.
- 남은 것: 마케팅 사이트(rufnekcrew.com) 1.0.2 반영 여부 확인.
