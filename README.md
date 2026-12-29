# 신한서 | Mobile App Developer

**개인 프로젝트 6개와 팀 프로젝트 1개로 총 7개의 모바일 앱을 개발하고 출시했습니다.**

<p>
  <img src="./profile/badges/released-apps.svg?v=7" alt="Released Apps 7" />
  <a href="https://apps.apple.com/kr/developer/hanseo-shin/id1879662595"><img src="./profile/badges/app-store.svg?v=6" alt="App Store 6" /></a>
  <img src="./profile/badges/google-play.svg" alt="Google Play 4" />
</p>

Kotlin과 Jetpack Compose로 Android 앱을 만듭니다. 사용자 리뷰를 읽을 때는 어떤 순간에 불편했는지부터 살펴봅니다. 출발했곰에서도 처음엔 알림 시각만 바꾸려 했지만, 리뷰를 다시 읽고 여러 번 알림을 받고 싶다는 요청을 파악해 5개 시점 중 원하는 만큼 고를 수 있도록 바꿨습니다.

## Android

### noti.　·　중요한 알림을 골라 이유까지 알려주는 앱

`Kotlin` `Jetpack Compose` `Room` `ONNX Runtime`

- **분류 방식**　규칙만으로 판단할 수 있는 알림을 먼저 걸러내고, 애매한 경우에만 기기에서 AI 모델을 실행합니다.
- **모델 선택**　AI 모델 후보 7개를 비교했습니다. 오탐이 조금 늘더라도 중요한 알림을 덜 놓치는 쪽에 무게를 두고, 모델 크기까지 고려해 KoEn-E5-Tiny INT8을 선택했습니다.
- **검증**　실제 알림 145개를 활용한 개발 단계 평가에서 중요 알림 재현율은 92.3%, 모델 크기는 36.5 MiB였습니다. 중요도 판단 로직은 JUnit으로 테스트했습니다.

[![Android Repo](https://img.shields.io/badge/Android_Repo-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/shinhanseo/noti) [![Model Report](https://img.shields.io/badge/Model_Report-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/shinhanseo/noti/blob/main/ml/reports/compact_mobile_onnx_validation_v2.md) [![Google Play](https://img.shields.io/badge/Google_Play-414141?style=flat-square&logo=googleplay&logoColor=white)](https://play.google.com/store/apps/details?id=com.hanseo.noti) [![Velog Series](https://img.shields.io/badge/Velog_Series-20C997?style=flat-square&logo=velog&logoColor=white)](https://velog.io/@imkara/series/noti.)

---

### DearShot　·　카메라 화면에 인물 사진 구도를 안내하는 앱

`Kotlin` `Jetpack Compose` `CameraX` `YOLOX` `Amplitude`

- **위치 보정**　모델이 분석한 정사각형 이미지와 카메라 미리보기의 화면 비율이 달라 인식한 물체와 표시 위치가 어긋났습니다. 미리보기에서 확대되거나 잘린 영역을 반영해 화면 좌표를 다시 계산했습니다.
- **촬영 가이드**　장면이 안정되면 서버에 구도를 요청하고, 사용자가 예시 사진 속 인물의 위치와 크기를 화면에서 직접 조절할 수 있게 했습니다.
- **사용자 행동 분석**　구도 변경부터 촬영 완료까지의 행동을 기록했습니다. 셔터를 눌러도 저장에 실패할 수 있어 파일 저장이 끝났을 때 촬영 완료로 집계했습니다.

[![Android Repo](https://img.shields.io/badge/Android_Repo-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/shinhanseo/dearshot) [![iOS Repo](https://img.shields.io/badge/iOS_Repo-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/shinhanseo/dearshot-ios) [![App Store](https://img.shields.io/badge/App_Store-0D96F6?style=flat-square&logo=appstore&logoColor=white)](https://apps.apple.com/kr/app/dearshot/id6844153915) [![Velog Series](https://img.shields.io/badge/Velog_Series-20C997?style=flat-square&logo=velog&logoColor=white)](https://velog.io/@imkara/series/DearShot)

## 크로스 플랫폼

### 출발했곰　·　약속에 맞춰 출발할 시간을 알려주는 앱

`React Native` `TypeScript` `Expo` `Node.js`

- **리뷰 반영**　출발 인증이 끝난 뒤에도 알림이 온다는 리뷰를 확인했습니다. 출발 시각에서 5분이 지나 인증이 마감되면 남은 알림도 취소하도록 수정했습니다.
- **알람 처리**　Android의 AlarmManager와 iOS의 AlarmKit을 연동했습니다. 알람 권한이 없으면 일반 알림으로 전환합니다.
- **약속 입력**　날짜와 시간을 고를 때마다 다른 화면으로 이동하던 흐름을 바텀시트로 바꾸고 ‘오늘’과 ‘내일’ 버튼을 추가했습니다.

[![Frontend Repo](https://img.shields.io/badge/Frontend_Repo-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/shinhanseo/meet_alarm) [![Backend Repo](https://img.shields.io/badge/Backend_Repo-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/shinhanseo/meet_alarm_backend) [![App Store](https://img.shields.io/badge/App_Store-0D96F6?style=flat-square&logo=appstore&logoColor=white)](https://apps.apple.com/kr/app/id6759585246) [![Google Play](https://img.shields.io/badge/Google_Play-414141?style=flat-square&logo=googleplay&logoColor=white)](https://play.google.com/store/apps/details?id=com.imkara1.meetalarm) [![Velog Series](https://img.shields.io/badge/Velog_Series-20C997?style=flat-square&logo=velog&logoColor=white)](https://velog.io/@imkara/series/%EC%A7%80%EA%B8%88%EC%9D%B4%EB%8B%88)

---

### 모행　·　제주 여행 동행 매칭

`Flutter`

제주 여행 동행을 찾고 일정을 조율하는 앱입니다. Socket.IO 실시간 채팅, Drift 메시지 저장, FCM 푸시를 구현했습니다.

[![Repository](https://img.shields.io/badge/Repository-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/shinhanseo/trip_mate) [![App Store](https://img.shields.io/badge/App_Store-0D96F6?style=flat-square&logo=appstore&logoColor=white)](https://apps.apple.com/kr/app/id6771613106) [![Google Play](https://img.shields.io/badge/Google_Play-414141?style=flat-square&logo=googleplay&logoColor=white)](https://play.google.com/store/apps/details?id=com.hanseo.mohaeng) [![Velog Series](https://img.shields.io/badge/Velog_Series-20C997?style=flat-square&logo=velog&logoColor=white)](https://velog.io/@imkara/series/%EB%AA%A8%ED%96%89)

---

### 머문　·　장소에 남기는 감정 기록

`React Native`

사진과 감정을 장소에 남기는 앱입니다. 지도에서 기록을 찾고 월별 통계로 감정의 변화를 돌아볼 수 있게 했습니다.

[![Repository](https://img.shields.io/badge/Repository-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/shinhanseo/meomun) [![App Store](https://img.shields.io/badge/App_Store-0D96F6?style=flat-square&logo=appstore&logoColor=white)](https://apps.apple.com/kr/app/id6787008881) [![Google Play](https://img.shields.io/badge/Google_Play-414141?style=flat-square&logo=googleplay&logoColor=white)](https://play.google.com/store/apps/details?id=com.hanseo.meomun&hl=ko) [![Velog Series](https://img.shields.io/badge/Velog_Series-20C997?style=flat-square&logo=velog&logoColor=white)](https://velog.io/@imkara/series/%EB%A8%B8%EB%AC%B8)

---

### 모금　·　사진으로 남기는 한 잔 기록

`React Native`

사진으로 마신 술을 기록하고 취향에 맞는 메뉴를 추천받는 앱입니다. SOPT 파일럿 트랙에서 Codex와 Claude Code로 기획부터 구현까지 진행하고 직접 테스트하며 긴 노트를 편집할 때 화면이 흔들리는 문제를 해결했습니다.

[![Repository](https://img.shields.io/badge/Repository-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/shinhanseo/mogeum) [![App Store](https://img.shields.io/badge/App_Store-0D96F6?style=flat-square&logo=appstore&logoColor=white)](https://apps.apple.com/kr/app/id6829393325)

## 팀 프로젝트

### 닮 (DALM)　·　닮은 사진을 찍은 사람과 나누는 익명 엽서

**가천대학교 P-프로젝트 최우수상 (1위)**

Flutter로 홈, 매칭, 엽서 기능을 개발하고 마이페이지 상세 화면 개편과 iOS 배포를 담당했습니다. 매칭 결과를 보여줄 때 애니메이션이 깜빡이거나 중복 재생되는 문제를 해결했습니다.

[![Pull Request](https://img.shields.io/badge/Pull_Request-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/Team-HandBridge/frontend/pull/91) [![App Store](https://img.shields.io/badge/App_Store-0D96F6?style=flat-square&logo=appstore&logoColor=white)](https://apps.apple.com/kr/app/id6845113881)

---

### 부끄부끄　·　SOPT 솝커톤

의류 사진의 배경을 지우는 외부 API에 무료 호출 제한이 있었습니다. Android에서 ML Kit으로 직접 배경을 제거하는 방식을 제안하고 구현해, 외부 API 호출 없이 핵심 기능을 시연할 수 있었습니다.

[![Android Repo](https://img.shields.io/badge/Android_Repo-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/SOPT-all/39-SOPKATHON-ANDROID-ANDROID2)

---

### PAUZE　·　감각에 민감한 사용자를 위한 휴식 앱

4인 Android 팀에서 Jetpack Compose로 큐레이션과 시각 안정 기능을 개발했습니다. 팀 공통 컴포넌트를 적용하고 PR 단위로 코드를 리뷰했습니다.

[![Android Repo](https://img.shields.io/badge/Android_Repo-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/UMC-PAUZE/PAUZE-Android) [![Pull Request](https://img.shields.io/badge/Pull_Request-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/UMC-PAUZE/PAUZE-Android/pull/137)

## 활동 및 자격

**SOPT** 39기 Android 파트　·　**UMC** 10기 Android 파트　·　**정보처리기사**
