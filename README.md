# 신한서 | Mobile App Developer

**개인 프로젝트 6개와 팀 프로젝트 1개로 총 7개의 모바일 앱을 개발하고 출시했습니다.**

Kotlin과 Jetpack Compose로 Android 앱을 개발합니다.
React Native와 Flutter로 Android와 iOS를 모두 지원하는 앱도 만들었습니다.
알림, 위치, 카메라, 실시간 채팅 등 모바일 환경의 기능을 사용자 흐름에 맞게 구현해왔습니다.

<p>
  <img src="./profile/badges/released-apps.svg?v=7.1" alt="Released Apps 7" />
  <img src="./profile/badges/app-store.svg?v=6.1" alt="App Store 6" />
  <img src="./profile/badges/google-play.svg?v=5" alt="Google Play 5" />
</p>

---

## Selected Work

개인 프로젝트의 기획·UI/UX 디자인·클라이언트 개발을 담당했으며,
서버가 필요한 서비스는 백엔드까지 구현했습니다.

### DearShot | 장면에 맞는 인물 사진 구도 추천

카메라로 비춘 장면에 어울리는 구도를 추천하고,
**화면 위에 인물의 위치와 크기를 표시해 촬영을 돕는 앱**입니다.

- Android에서 CameraX로 카메라 미리보기와 촬영 기능을 구현했습니다.
- Android 기기에서 장소와 객체를 인식하고, 장면이 안정되면 서버에 구도 추천을 요청하도록 했습니다.
- YOLOX가 분석한 정사각형 이미지와 카메라 화면의 비율이 달라 물체의 위치가 어긋나게 표시됐습니다. CameraX 미리보기의 확대 비율과 잘린 영역을 반영해 탐지 좌표를 보정했습니다.
- 예시 사진의 포즈를 촬영 화면에 겹쳐 보여주고, 드래그와 핀치로 가이드의 위치와 크기를 조절할 수 있게 했습니다.
- Amplitude로 구도 변경, 템플릿 적용, 가이드 촬영 완료 이벤트를 기록해 촬영 전환율을 분석할 수 있게 했습니다.

`Kotlin` `Jetpack Compose` `CameraX` `ONNX Runtime` `TypeScript` `Amplitude`

[![iOS Repo](https://img.shields.io/badge/iOS_Repo-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/shinhanseo/dearshot-ios)
[![Android & Backend Repo](https://img.shields.io/badge/Android_%26_Backend_Repo-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/shinhanseo/dearshot)
[![App Store](https://img.shields.io/badge/App_Store-0D96F6?style=flat-square&logo=appstore&logoColor=white)](https://apps.apple.com/kr/app/dearshot/id6844153915)
[![Velog Series](https://img.shields.io/badge/Velog_Series-20C997?style=flat-square&logo=velog&logoColor=white)](https://velog.io/@imkara/series/DearShot)

---

### noti. | 온디바이스 AI 알림 관리

쌓이는 알림에서 중요한 알림을 선별하고,
**판단 이유를 함께 보여주는 Android 앱**입니다.

- **판단 방식:** 설명 가능한 규칙으로 먼저 판단하고, 애매한 구간에만 온디바이스 모델을 적용했습니다.
- **모델 선택:** 모델 크기와 중요 알림 누락을 함께 비교해 KoEn-E5-Tiny INT8을 채택했습니다. 실제 알림 145개를 사용한 개발 평가에서 중요 알림 Recall 92.3%, ONNX 모델 크기 36.5 MiB를 확인했습니다. 최종 블라인드 평가 수치는 아닙니다. ([비교 보고서](https://github.com/shinhanseo/noti/blob/main/ml/reports/compact_mobile_onnx_validation_v2.md))
- **알림 처리:** `NotificationListenerService`로 알림을 수집하고 `Room`에 저장했습니다.
- **검증:** 중요도 판단 로직을 JUnit으로 테스트했습니다.

`Kotlin` `Jetpack Compose` `Room` `Hilt` `ONNX Runtime`

[![Repository](https://img.shields.io/badge/Repository-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/shinhanseo/noti)
[![Google Play](https://img.shields.io/badge/Google_Play-414141?style=flat-square&logo=googleplay&logoColor=white)](https://play.google.com/store/apps/details?id=com.hanseo.noti)
[![Velog Series](https://img.shields.io/badge/Velog_Series-20C997?style=flat-square&logo=velog&logoColor=white)](https://velog.io/@imkara/series/noti.)

---

### 출발했곰 | 약속 시간에 맞춘 출발 지원

경로에 따라 출발 시각을 계산하고,
**알림과 신발 사진 인증으로 실제 출발까지 이어지도록 만든 앱**입니다.

- 출발 전에 알림을 여러 번 받고 싶다는 리뷰를 반영해, 출발 60·30·15·10·5분 전 중 원하는 시점을 모두 선택할 수 있게 했습니다.
- 인증이 마감돼도 알림이 온다는 리뷰를 확인하고, 출발 예정 시각에서 5분이 지나 인증이 마감되면 남은 알림도 취소하도록 수정했습니다.
- 약속 입력 중 화면을 오가지 않도록 날짜·시간 선택을 바텀시트로 통일하고 ‘오늘’·‘내일’ 버튼을 추가했습니다.
- React Native에 Android AlarmManager와 iOS AlarmKit을 연동해 출발 시각에 울리는 네이티브 알람을 구현했습니다.
- 신발 사진 판별 결과와 촬영 위치·시간을 함께 확인해 출발을 인증했습니다.

`React Native` `Expo` `TypeScript` `Zustand` `Node.js`

[![Frontend Repo](https://img.shields.io/badge/Frontend_Repo-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/shinhanseo/meet_alarm)
[![Backend Repo](https://img.shields.io/badge/Backend_Repo-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/shinhanseo/meet_alarm_backend)
[![App Store](https://img.shields.io/badge/App_Store-0D96F6?style=flat-square&logo=appstore&logoColor=white)](https://apps.apple.com/kr/app/id6759585246)
[![Google Play](https://img.shields.io/badge/Google_Play-414141?style=flat-square&logo=googleplay&logoColor=white)](https://play.google.com/store/apps/details?id=com.imkara1.meetalarm)
[![Velog Series](https://img.shields.io/badge/Velog_Series-20C997?style=flat-square&logo=velog&logoColor=white)](https://velog.io/@imkara/series/%EC%A7%80%EA%B8%88%EC%9D%B4%EB%8B%88)

---

### 모행 | 제주 여행 동행 매칭

조건에 맞는 동행을 모집하고 참여한 뒤,
실시간 채팅으로 일정을 조율하는 여행 커뮤니티 앱입니다.

- 홈에서 날씨 정보를 한 줄로 줄이고 제주 8개 지역별 동행 모집 현황을 상단에 배치했습니다.
- 동행 목록에서 시간과 모집 인원의 위치를 통일하고, 지도에서는 활동별로 다른 귤 핀을 사용했습니다.
- Socket.IO 실시간 채팅과 Drift 기반 로컬 메시지 관리를 구현했습니다.
- JWT 인증·FCM 푸시·S3 이미지 업로드를 포함한 백엔드를 개발했습니다.
- EULA·신고·차단·사용자 숨김 기능을 구현하고 iOS·Android에 배포했습니다.

`Flutter` `Dart` `Node.js` `Socket.IO` `Drift` `PostgreSQL` `FCM`

[![Repository](https://img.shields.io/badge/Repository-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/shinhanseo/trip_mate)
[![App Store](https://img.shields.io/badge/App_Store-0D96F6?style=flat-square&logo=appstore&logoColor=white)](https://apps.apple.com/kr/app/id6771613106)
[![Google Play](https://img.shields.io/badge/Google_Play-414141?style=flat-square&logo=googleplay&logoColor=white)](https://play.google.com/store/apps/details?id=com.hanseo.mohaeng)
[![Velog Series](https://img.shields.io/badge/Velog_Series-20C997?style=flat-square&logo=velog&logoColor=white)](https://velog.io/@imkara/series/%EB%AA%A8%ED%96%89)

---

### 머문 | 장소에 남기는 감정 기록

장소·사진·감정을 함께 기록하고,
지도와 통계로 감정의 흐름을 돌아보는 앱입니다.

- 네이버 지도 기반 감정 지도와 월별·감정별·장소별 보관함을 구현했습니다.
- TanStack Query로 서버 상태를, Zustand로 클라이언트 상태를 분리했습니다.
- 카카오·Apple 로그인과 JWT 인증을 구현하고 iOS·Android에 배포했습니다.

`React Native` `Expo` `TypeScript` `TanStack Query` `Zustand` `PostgreSQL`

[![Repository](https://img.shields.io/badge/Repository-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/shinhanseo/meomun)
[![App Store](https://img.shields.io/badge/App_Store-0D96F6?style=flat-square&logo=appstore&logoColor=white)](https://apps.apple.com/kr/app/id6787008881)
[![Google Play](https://img.shields.io/badge/Google_Play-414141?style=flat-square&logo=googleplay&logoColor=white)](https://play.google.com/store/apps/details?id=com.hanseo.meomun&hl=ko)
[![Velog Series](https://img.shields.io/badge/Velog_Series-20C997?style=flat-square&logo=velog&logoColor=white)](https://velog.io/@imkara/series/%EB%A8%B8%EB%AC%B8)

---

### 모금 | 사진으로 남기는 한 잔 기록

마신 술을 사진과 함께 기록하고,
**내 취향에 맞는 술을 메뉴판에서 추천받는 앱**입니다.

- 사진만으로 간단히 기록하거나 질문에 답하며 테이스팅 노트를 작성할 수 있도록 구현했습니다.
- 기기에서 메뉴판 사진의 글자를 인식하고, 이전에 남긴 기록과 비교해 술을 추천하도록 구현했습니다.
- 긴 노트에 한글을 입력할 때 편집 화면이 흔들리는 문제를 해결했습니다.

`React Native` `Expo` `TypeScript` `Supabase`

[![Repository](https://img.shields.io/badge/Repository-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/shinhanseo/mogeum)
[![App Store](https://img.shields.io/badge/App_Store-0D96F6?style=flat-square&logo=appstore&logoColor=white)](https://apps.apple.com/kr/app/id6829393325)

---

## Team Experience

### DALM (닮) | 닮은 사진으로 시작하는 익명 엽서

하루 한 장 올린 사진과 닮은 장면을 AI가 최대 7일 동안 찾고, 두 사진이 연결되면 촬영한 사람끼리 익명으로 엽서를 주고받는 앱입니다.

<strong>가천대학교 P-프로젝트 최우수상(1위)</strong>을 수상했습니다. 팀과 함께 **App Store와 Google Play에 정식 출시**했습니다.

팀에서 Flutter로 **홈 화면과 매칭·엽서 기능**을 개발하고, **마이페이지 상세 화면 개편**과 iOS 배포를 담당했습니다.

- 매칭 상세 화면에서 다각형 애니메이션이 깜빡이거나 중복 재생되는 문제를 수정했습니다. ([PR #91](https://github.com/Team-HandBridge/frontend/pull/91))
- 월별 요약 카드에 상세 화면으로 이어지는 화살표를 추가하고, 첫 달에는 이전 기록이 없는 상태를 별도 카드로 표시했습니다. ([PR #92](https://github.com/Team-HandBridge/frontend/pull/92))

`Flutter` `Dart`

[![App Store](https://img.shields.io/badge/App_Store-0D96F6?style=flat-square&logo=appstore&logoColor=white)](https://apps.apple.com/kr/app/id6845113881)
[![Google Play](https://img.shields.io/badge/Google_Play-414141?style=flat-square&logo=googleplay&logoColor=white)](https://play.google.com/store/apps/details?id=com.goodshot.dalm&hl=ko)
[![Team Repository](https://img.shields.io/badge/Team_Repository-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/Team-HandBridge/frontend)

---

### 부끄부끄 | 동료의 코디를 함께 고르는 사내 서비스

SOPT 솝커톤에서 **의류 사진의 배경을 제거하는 Android 기능**을 담당했습니다.

- 외부 API의 무료 호출 횟수에 제한이 있어 기기에서 직접 배경을 제거하는 방식을 제안했습니다.
- Android ML Kit으로 사진에서 옷을 분리해 외부 API 호출 없이 코디에 사용할 수 있도록 구현했습니다.

`Kotlin` `ML Kit`

[![Team Repository](https://img.shields.io/badge/Team_Repository-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/SOPT-all/39-SOPKATHON-ANDROID-ANDROID2)

---

### PAUZE | HSP를 위한 감정 안정 서비스

4인 Android 팀에서 **큐레이션(발견)과 시각 안정 기능**을 담당했습니다.

- Jetpack Compose로 담당 화면을 구현하고, 큐레이션 카테고리 칩을 팀 공통 컴포넌트로 교체했습니다. ([PR #137](https://github.com/UMC-PAUZE/PAUZE-Android/pull/137))
- 보관함 검색은 API 제공 전 클라이언트 필터링으로 구현한 뒤, 서버의 `keyword` 파라미터 추가에 맞춰 검색과 페이지네이션을 연동했습니다. ([PR #142](https://github.com/UMC-PAUZE/PAUZE-Android/pull/142), [PR #162](https://github.com/UMC-PAUZE/PAUZE-Android/pull/162))
- Issue 단위로 작업을 분리하고 기능별 브랜치에서 개발했습니다.
- PR 코드 리뷰와 Squash & Merge 방식으로 협업했습니다.

`Kotlin` `Jetpack Compose` `MVVM` `Hilt` `Retrofit`

[![Team Repository](https://img.shields.io/badge/Team_Repository-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/UMC-PAUZE/PAUZE-Android)

---

## Writing

앱을 개발하며 마주친 문제와 기술적 선택을 기록합니다.

[![Velog](https://img.shields.io/badge/Velog-개발_기록-20C997?style=flat-square&logo=velog&logoColor=white)](https://velog.io/@imkara/posts)
