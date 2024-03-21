# Gradle 핵심 개념
![image](https://github.com/Yeriimii/be-was-neon/assets/87357932/fb88b9e1-7d4d-4708-93c4-741e8d37f2df)
- 프로젝트
  - gradle 프로젝트는 애플리케이션 또는 라이브러리 등을 구축할 수 있는 소프트웨어다.
  - 단일 프로젝트 또는 다중 프로젝트(여러 단일 프로젝트를 포함함)로 시작할 수 있다.
- 스크립트 구축
  - 프로젝트를 빌드하기 위한 빌드 스크립트를 제공한다.
- 종속성 관리
  - 프로젝트에 필요한 외부 리소스들을 자동화한다.
- 작업
  - 코드를 컴파일하거나, 테스트 실행을 할 수 있다.
  - 빌드 스크립트나 플러그인에 정의된 작업을 수행할 수 있다.
- 플러그인
  - Gradle 기능을 확장해주는 플러그인들을 사용할 수 있다.

## Gragle 시작하기
### Gradle 프로젝트 구조
```text
project
├── gradle                              1️⃣
│   ├── libs.versions.toml              2️⃣
│   └── wrapper
│       ├── gradle-wrapper.jar
│       └── gradle-wrapper.properties
├── gradlew                             3️⃣
├── gradlew.bat                         3️⃣
├── settings.gradle(.kts)               4️⃣
├── subproject-a
│   ├── build.gradle(.kts)              5️⃣
│   └── src                             6️⃣
└── subproject-b
    ├── build.gradle(.kts)              5️⃣
    └── src                             6️⃣
```
1️⃣ 래퍼 파일 등을 저장하는 gradle 디렉터리
2️⃣ 종속성 관리를 위한 Gradle 버전 카탈로그
3️⃣ Gradle 래퍼 스크립트
4️⃣ 루트 프로젝트 이름과 하위 프로젝트를 정의하는 Gradle 설정 파일
5️⃣ 두 하위 프로젝트의 Gradle 빌드 스크립트
6️⃣ 프로젝트의 소스 코드 및/또는 추가 파일

- IDE(IntelliJ)에는 Gradle이 내장되어 있다.
- IDE에서 사용하는 Gradle은 별도로 설치한 Gradle 버전을 사용하지 않고 내장된 버전을 사용한다.

## Gradle command line

## Gradle 
