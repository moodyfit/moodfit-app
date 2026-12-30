# RN-CHORE-001: Expo 프로젝트 세팅과 dev build

빈 Expo 앱이 Android 에뮬레이터에서 탭 5개로 뜨고, 이 앱 전용 개발 앱(dev build)으로 실행되는 데까지.

---

## Metadata

| Key | Value |
|-----|-------|
| Type | CHORE |
| Status | In Progress |
| 우선순위 | P0 |
| Layer | Config |
| Related | 2026-12-15 회의, FEAT-044(mood-app), sairo-busan/sairo-app |

---

## Problem

- **현재 동작**: 앱은 Next.js 화면을 Capacitor로 감싼 구조이고, RN 프로젝트가 없다
- **기대 동작**: 새 레포 `moodfit-app`의 Expo 앱이 홈 · 피드 · 챗봇 · 옷장 · 마이 탭으로 뜬다. `npm run android`로 무드핏 앱을 빌드해 설치하고, 이후 JS 변경은 `npm start`로 바로 반영된다
- **영향 범위**: 새 레포만. `mood-app`은 바꾸지 않는다

---

## Context

관련 파일 (`mood-app` origin/main):
- `tailwind.config.ts` — 색 토큰 8개
- `capacitor.config.ts` — 앱 식별자

### 지금 옮기는 이유

기획이 바뀌어 화면을 새로 만드는 시점이다. 지금 옮기는 편이 새 화면을 만든 뒤 다시 옮기는 것보다 공수가 덜 든다.

### dev build를 쓰는 이유

- 카카오 로그인 앱 연동(FEAT-044)은 앱 주소 `com.moodfit.app://login-callback` 확인이 필요하고, Expo Go에서는 확인할 수 없다
- SAIRO(`sairo-app`)는 카카오맵 SDK 때문에 Expo Go로 실행할 수 없다. 두 앱의 실행 방식을 맞춘다

### 탭 구성

2026-12-15 회의에서 정한 5개다. 피드는 `mood-app`의 홈 화면이다. 챗봇은 에린 담당의 후속 작업이라 자리와 빈 화면만 둔다.

화면 기준은 Figma [12/15 회의](https://www.figma.com/design/hA6PRiCUjwwL5d6oHuujH0/?node-id=89-45) 섹션이다. 시안의 하단 메뉴(홈 · 피드 · 업로드 · 나의 공간)는 예전 구성이라 따르지 않는다.

### 웹 레포의 역할

AI 검색 · 사진 태깅 API와 관리자 화면은 `mood-app`에 남는다. Capacitor 앱은 API를 상대 경로로 불러 호출이 실패한다(BUG-013). 새 앱은 서버 주소를 붙여 부르며, 연결은 후속 티켓에서 한다.

### 팀 영향

- Android: Android Studio가 있어야 실행된다. 폰만으로는 실행할 수 없다
- 아이폰: Expo Go로 화면을 볼 수 없다. Xcode(로컬) 또는 EAS Build(클라우드) 중 하나가 정해질 때까지 아이폰 확인이 멈춘다

---

## 도식

```
┌──────────────────────┐
│ 홈 (제목만)            │
│                      │
├──────────────────────┤
│ 홈 | 피드 | ○ | 옷장 | 마이 │  챗봇은 아이콘만
└──────────────────────┘
```

---

## 결정

- Expo SDK 58을 쓴다. `sairo-rn`(SDK 57)과 같은 구성(expo-router · NativeWind 4.2.7)이 58에서도 동작한다
- NativeWind 4.2.7 + Tailwind 3.4. `mood-app`도 Tailwind 3이라 토큰을 옮기기 쉽다
- Android를 먼저 출시한다
- `android/` · `ios/`는 빌드 때 생성되고 커밋하지 않는다. 네이티브 설정은 `app.json`과 config plugin으로 한다
- 앱 식별자와 `scheme`은 Capacitor 앱과 같게 둔다. FEAT-044의 복귀 주소를 이어 쓴다

---

## Scope

### 포함

1. Expo 프로젝트 생성 (TypeScript, expo-router), `.prettierrc` · `eslint.config.js`
2. `src/app/(tabs)/` — `_layout` · `index`(홈) · `feed` · `chat` · `closet` · `my`. 제목만 있는 빈 화면. 탭 아이콘은 `@expo/vector-icons`
3. NativeWind — `tailwind.config.js` · `babel.config.js` · `metro.config.js` · `src/global.css` · 타입 선언. 색은 `mood-app`의 토큰 8개를 이름 · 값 그대로 옮긴다
4. `app.json`(앱 이름 `무드핏`, `com.moodfit.app`, 밝은 화면 고정) · `.env.example`(값 없음) · `README.md`
5. Expo SDK 58
6. 저장소 이름 `moodfit-app`
7. dev build — `expo-dev-client`, `android` · `ios` 스크립트를 `expo run:*`로, README 실행 방법

### 제외

- Supabase 연결 · `lib` 복사, 폰트 — 후속 티켓
- 챗봇 기능 — 후속 티켓(에린). 출시 때까지 완성되지 않으면 탭에서 숨긴다
- iOS 시뮬레이터, 아이폰 실기기 설치(Xcode · EAS Build), `eas init`, 스토어 빌드 설정

---

## 이전 번호 → Step → 커밋

새 번호는 모두 `RN-CHORE-001`이다.

| 이전 번호 | Step | 커밋 |
|---|---|---|
| CHORE-001 | 1 | `21b68c2` |
| CHORE-001 | 2 | `d5ccc0c` |
| CHORE-001 | 3 | `985e1e8` |
| CHORE-001 | 4 | `20b1983` |
| CHORE-001 | 5 | `5d97b9e` |
| CHORE-001 | 6 | `24f64b1` |
| CHORE-003 | 7 | `b302dc1` |
| CHORE-001 | 문서 | `0d49522` · `5c63ef4` · `6f41e54` |

---

## Acceptance Criteria

- [x] Android 에뮬레이터에서 홈이 먼저 뜨고 탭 5개가 전환된다 — Verification 2
- [x] `className`으로 배경 `paper`(#FAFAF8), 글자 `ink`(#1A1A1A)가 적용된다 — Verification 2
- [x] 키 값이 커밋에 없다 — Verification 3
- [x] `npm run android`로 에뮬레이터에 무드핏 앱이 설치되어 홈과 탭 5개가 뜬다 — Verification 4
- [x] 앱을 연 상태에서 JS를 고치면 다시 빌드하지 않고 반영된다 — Verification 5
- [x] `npx tsc --noEmit` · `npm run lint` · `npx expo-doctor` 통과 — Verification 1
- [ ] 환경변수 없이 README대로 팀원 환경에서도 실행된다 (대기 — 웹 실행은 SDK 57에서 확인, SDK 58과 dev build는 아직) — Verification 7 · 8

---

## Verification

1. `npx tsc --noEmit` · `npm run lint` · `npx expo-doctor`(20/20) — 통과
2. Android 에뮬레이터(API 35) 탭 전환 · 색 — 통과
3. 커밋 diff에서 키 값 확인 — 키 값 없음
4. Android 에뮬레이터 `npm run android` — 통과. 첫 빌드 8분 10초
5. 홈 문구 수정 — 통과. 다시 빌드하거나 앱을 재시작하지 않고 반영
6. 아이폰 Expo Go 탭 표시 — 통과 (dev build 전환 전, SDK 58)
7. 팀원 환경 웹 실행 — 통과. PR #1 댓글(stacy-yein-kim, 2026-12-18), `5c63ef4`까지(SDK 57). 탭 5개 표시, tsc · lint · expo-doctor(21/21)
8. 팀원 환경 dev build(`npm run android`, SDK 58) 실행 — (대기)

---

## 확인 대기

| 항목 | 상태 |
|---|---|
| 열려 있는 PR #1 | `Chore/RN-CHORE-001_expo-setup` → `main`. 이 PR을 이어서 쓴다 |
| 팀원 환경 dev build 실행 | 에린 확인 대기 |
