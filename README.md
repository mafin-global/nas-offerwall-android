# NAS 오퍼월 Android SDK
NAS 오퍼월 Android용 SDK 및 예제 프로그램을 제공합니다.

![](/docs/img/popup_offerwall.png) ![](/docs/img/example_app.png)

## 🔗 다른 플렛폼 SDK
- [iOS SDK](https://github.com/mafin-global/nas-offerwall-ios)
- [React Native SDK](https://github.com/mafin-global/nas-offerwall-react-native)
- [Unity SDK](https://github.com/mafin-global/nas-offerwall-unity)

## 📝 업데이트
- `v2.0.9`
  - 연락처 권한(READ_CONTACTS)을 사용하지 않도록 수정되었습니다.

- `v2.0.8`
  - 특정 환경 지원을 위해 수정되었습니다. (일반적인 환경은 업데이트 불필요)

- `v2.0.7`
  - 일부 환경에서 SDK 초기화 시 비정상적으로 종료되는 문제가 수정되었습니다.

- `v2.0.6`
  - 난독화된 클래스명이 다른 라이브러리와 충돌하지 않도록 수정되었습니다.

- `v2.0.5`
  - C++ 기반 프로젝트 지원을 위해 Gradle Prefabs 설정이 추가되었습니다.

- `v2.0.4`
  - 16KB 페이지 크기를 지원합니다.

- `v2.0.3`
  - 최소 지원 SDK (minSdk) 버전이 22에서 21로 변경되었습니다.

- `v2.0.2`
  - 팝업 오퍼월에서 특정 광고 참여 시 동작이 없이 참여가 되지 않는 문제가 수정되었습니다.

- `v2.0.1`
  - 버그가 수정되었습니다.

- `v2.0.0`
  - Major 버전 업데이트로 인해 연동 방식의 대대적인 변경이 있습니다.
  - Kotlin 기반의 코드로 변경되었습니다.
  - Kotlin Compose 기반의 새로운 예제 프로그램이 제공됩니다.
  - 오퍼월 UI가 새롭게 변경되었습니다.
  - 변경된 자세한 연동 방법은 개발 가이드 문서를 참고해주세요.

 
- [전체 업데이트 목록 보기](docs/Update.md)

## 📖 문서
- [내장 UI 개발 가이드](docs/Guide.Embed.md) : 미리 만들어진 UI를 사용하는 방식으로, 별도의 UI 개발 없이 쉽게 연동할 수 있습니다.
- [개발자 정의 UI 개발 가이드](docs/Guide.Custom.md) : 개발자가 UI를 직접 만들어서 연동할 수 있는 방식으로, 개발자 앱의 UI에 맞게 자유롭게 구성할 수 있습니다.
