# RN-CHORE-003: Expo Go에서 dev build로 실행 방식 전환

Expo Go 대신 이 앱 전용 개발 앱(dev build)으로 실행한다.

---

## Metadata

| Key | Value |
|-----|-------|
| Type | CHORE |
| Status | In Progress |
| 우선순위 | P0 |
| Layer | Config |
| Related | RN-CHORE-001, FEAT-044(mood-app), sairo-busan/sairo-app |

---

## Problem

- **현재 동작**: Expo Go로 실행한다. Expo Go에 없는 네이티브 모듈은 쓸 수 없고, 앱 주소가 Expo Go 것으로 잡혀 `com.moodfit.app://login-callback`을 확인할 수 없다
- **기대 동작**: `npm run android`로 무드핏 앱을 빌드해 설치하고, 이후 JS 변경은 `npm start`로 바로 반영된다
- **영향 범위**: 실행 방법만. 화면 코드는 바꾸지 않는다

---

## Context

### 지금 바꾸는 이유

- 카카오 로그인 앱 연동(FEAT-044)부터 앱 주소 확인에 dev build가 필요하다
- SAIRO(`sairo-app`)는 카카오맵 SDK 때문에 Expo Go로 실행할 수 없다. 두 앱의 실행 방식을 dev build로 맞춘다

### 팀 영향

- Android: Android Studio가 있어야 실행된다. 폰만으로는 실행할 수 없다
- 아이폰: Expo Go로 화면을 볼 수 없게 된다. Xcode(로컬) 또는 EAS Build(클라우드) 중 하나가 정해질 때까지 아이폰 확인이 멈춘다

---

## Scope

### 포함

1. `expo-dev-client` 설치 (`npx expo install`)
2. `package.json` — `android` · `ios` 스크립트를 `expo run:android` · `expo run:ios`로
3. README 실행 방법

### 제외

- 아이폰 실기기 설치 방법(Xcode · EAS Build) — 후속 티켓
- EAS 프로젝트 연결(`eas init`) — 스토어 빌드 준비 때

---

## 결정

- `android/` · `ios/`는 빌드 때 생성되고 커밋하지 않는다. 네이티브 설정은 `app.json`과 config plugin으로 한다

---

## Acceptance Criteria

- [x] `npm run android`로 에뮬레이터에 무드핏 앱이 설치되어 홈과 탭 5개가 뜬다
- [x] 앱을 연 상태에서 JS를 고치면 다시 빌드하지 않고 반영된다
- [x] `npx tsc --noEmit` · `npm run lint` · `npx expo-doctor` 통과
- [ ] 팀원 환경에서 README대로 실행된다

---

## Verification

1. `npx tsc --noEmit` · `npm run lint` · `npx expo-doctor`(20/20) — 통과
2. Android 에뮬레이터(API 35) `npm run android` — 통과. 첫 빌드 8분 10초, 홈 표시 · 탭 5개 전환
3. 홈 문구 수정 — 통과. 다시 빌드하거나 앱을 재시작하지 않고 반영
4. 팀원 환경 실행 — 확인 대기
