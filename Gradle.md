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

---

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
- 1️⃣ 래퍼 파일 등을 저장하는 gradle 디렉터리
- 2️⃣ 종속성 관리를 위한 Gradle 버전 카탈로그
- 3️⃣ Gradle 래퍼 스크립트
- 4️⃣ 루트 프로젝트 이름과 하위 프로젝트를 정의하는 Gradle 설정 파일
- 5️⃣ 두 하위 프로젝트의 Gradle 빌드 스크립트
- 6️⃣ 프로젝트의 소스 코드 및/또는 추가 파일

- IDE(IntelliJ)에는 Gradle이 내장되어 있다.
- IDE에서 사용하는 Gradle은 별도로 설치한 Gradle 버전을 사용하지 않고 내장된 버전을 사용한다.
- CLI 환경에서 gradle init 커맨드로 생성하는 프로젝트와, IDE에서 생성하는 프로젝트 구조 사이에는 약간의 차이가 존재한다. gradle init 으로 직접 생성하는 경우, src 디렉토리와 build.gradle 파일은 app/ 경로 하위에 생성된다. 

```zsh
├── app
│   ├── build.gradle
│   └── src
│       ├── main
│       │   ├── java
│       │   │   └── App.java
│       │   └── resources
│       └── test
│           ├── java
│           │   └── AppTest.java
│           └── resources
├── gradle
│   └── wrapper
│       ├── gradle-wrapper.jar
│       └── gradle-wrapper.properties
├── gradlew
├── gradlew.bat
└── settings.gradle
```

---

## Gradle Wrapper 사용하기
- 일반적인 사용법
```bash
gradle build
```
- Linux or OSX
```zsh
./gradlew build
```
- Windows PowerShell
```
./gradlew.bat build
`
``
- 명령어들은 wrapper가 있는 디렉토리에서 실행됨. 다른 디렉토리에서 실행하려면 상대 경로를 입력해야 한다.
```zsh
../gradlew build
```

---

## Gradle Command Line Interface
- 단일 작업 실행
```zsh
./gradlew [taskName...] [--option-name...]
```

- 다중 작업 실행
```zsh
./gradlew [taskName1 taskName2...] [--option-name...]
```

- 반대되는 작업에는 `--no-` 를 옵션의 앞부분에 붙인다.
```zsh
./gradlew [...] --build-cache
./gradlew [...] --no-build-cache
```

### 작업 실행
- 루트 프로젝트에서 `taskName`을 실행하기 -> 종속된 항목들 모두 실행
```zsh
./gradlew :taskName
```
- 작업에 옵션 지정하기
```zsh
./gradlew taskName --exampleOption=exampleValue
```

---

## 설정 파일(setting.gradle) 기본 사항
- settings.gradle 설정 파일은 모든 Gradle 프로젝트의 엔트리 포인트다.
- 설정 파일의 주요 목적은 빌드에 하위 프로젝트를 추가하기 위함 이다.
- settings.gradle 예시
  ```kotlin
  rootProject.name = 'root-project'   

  include('sub-project-a')            
  include('sub-project-b')
  include('sub-project-c')
  ```
  - `rootProject.name = root-project`: 프로젝트 이름을 정의한다.
  - `include('sub-project-a')`: 하위 프로젝트들을 정의한다.

---

## 스크립트 빌드 (build.gradle)
```kotlin
plugins {
    id("application")               
}

application {
    mainClass = "com.example.Main"  
}
```
- `plugins`: 플러그인은 Gradle의 기능을 확장하고, 프로젝트 작업에 기여할 수 있다. 빌드에 플러그인을 추가함으로써 추가 기능을 사용할 수 있게된다.
- `application(=convention properties)`: 예시에 있는 application 으로 시작하는 부분이 플러그인에 추가한 `convention properties`이다. `application` 같이 애플리케이션을 패키징하고 배포하는 `run` 같은 태스크를 정의한다.

```kotlin
application {
    mainClass = "com.example.Main"  
}
```
- 여기서 `application` 이라고 정의한 플러그인은 코드를 실행하는데 필요한 Java 애플리케이션의 메인 클래스(프로그램이 실행되는 엔트리 포인트)를 지정한다.

---

## 종속성 관리 기본 사항
- Gradle의 종속성 관리는 프로젝트 빌드에 필요한 외부 종속성(JAR, 플러그인, 라이브러리, 소스 코드 등)을 자동으로 해결한다.

### Dependencies 선언하기
- 프로젝트의 종속성을 추가하려면 `build.gradle` 파일의 종속성 블록에 선언하면 된다.
- 예시
```kotlin
plugins {
   alias(libs.plugins.android.application)  1️⃣
}

dependencies {
    // Dependency on a remote binary to compile and run the code
    implementation(libs.google.material)    2️⃣

    // Dependency on a remote binary to compile and run the test code
    testImplementation(libs.mockito.core)   3️⃣
}
```
- 1️⃣ Android 앱 빌드와 관련된 여러 기능을 추가하는 Android Gradle 플러그인을 이 프로젝트에 적용
- 2️⃣ 프로젝트에 Material 종속성을 추가
- 3️⃣ 프로젝트에 Mockito 종속성을 추가

```groovy
repositories {
    mavenCentral() // 메이븐 중앙 저장소 추가
    maven {
        allowInsecureProtocol(true)
        url 'https://repo.company.com/repository/maven-repository/' // 사내 maven repository에서 라이브러리 가져오기
    }
}
```

#### dependencies 옵션들
- implementation: 의존 라이브러리 수정시 본 모듈까지만 재빌드한다.
- api: 의존 라이브러리 수정시 본 모듈을 의존하는 모듈들을 전부 재빌드한다.
- compileOnly: compile 시에만 빌드하고 빌드 결과물에는 포함하지 않는다.
- testImplementation: 테스트 코드를 수행할 때만 적용
- annotationProcessor: annotation processor 명시 (ex. annotationProcessor 'org.projectlombok:lombok')

---

## 작업(task) 기본 사항
- 작업(task)은 빌드, 테스트, 배포 등의 단계를 수행하는 작업 단위를 말한다.
- `build` 명령어나 프로젝트 디렉토리에서 `./gradlew` 래퍼를 호출해서 작업을 실행한다.
```zsh
./gradlew build
```

### task 작성하기
- `task` 작성 구조
  ```groovy
  task 태스크이름 {
      ... 작업들
  }
  ```
  ```groovy
  task sayHello {
      println 'Hello world'
  }
  ```
- 태스크 실행 순서 지정
  ```groovy
  task greeting {
      doFirst {
          println 'hello'
      }

      doLast {
          println 'bye'
      }
  }
  ```

### 사용가능한 작업(task)
- 프로젝트에서 실행할 수 있는 모든 작업은 Gradle 플러그인과 빌드 스크립트(build.gradle)에서 제공된다.
- 터미널에서 다음 명령을 실행하면 `프로젝트에서 사용가능한 모든 작업`을 나열한다.
  ```zsh
  ./gradlew tasks
  ```

### 작업 실행
- 작업은 `run` 명령어를 통해 실행한다.
  ```zsh
  $ ./gradlew run

  > Task :app:compileJava
  > Task :app:processResources NO-SOURCE
  > Task :app:classes

  > Task :app:run
  Hello World!

  BUILD SUCCESSFUL in 904ms
  2 actionable tasks: 2 executed
  ```
- 작업을 실행하기 위해 다른 작업을 먼저 실행해야 할 수 있다.
  예를 들면 `build` 작업을 수행하기 위해 `complieJava` 작업이 먼저 실행된다.

---

## 플러그인
- Java 코드 컴파일 기능 같은 대부분의 기능은 플러그인에 의해 추가된다.
- Gradle 플러그인은 빌드 스크립트에 새로운 태스크를 추가하거나 기존 태스크의 동작을 변경한다.
- 플러그인을 등록하면 해당 플러그인에 포함된 수많은 Task들이 Gradle 파일로 들어온다.
- 예를 들면
  - Spring Boot Gradle 플러그인은 org.springframework.bootSpring Boot 지원을 제공합니다.
  - Google 서비스 Gradle 플러그인은 com.google.gms:google-servicesAndroid 애플리케이션에서 Google API 및 Firebase 서비스를 활성화합니다.
- 플러그인 사용 예시
```groovy
plugins {
    id 'org.springframework.boot' version '2.5.1'
    id 'io.spring.dependency-management' version '1.0.11.RELEASE'
    id "com.ewerk.gradle.plugins.querydsl" version "1.0.10"
    id "org.asciidoctor.convert" version "1.5.9.2"
    id 'java'
}
```

### 핵심 플러그인
- `java` 같은 플러그인은 Gradle 핵심 플러그인 중 하나다.
```kotlin
plugins {
    id("java")
}
```
- `java` 플러그인은 테스트 및 번들링 기능과 함께 Java 컴파일을 프로젝트에 추가한다.

### 커뮤니티 플러그인
- Spring Boot Gradle 같은 플러그인은 커뮤니티 플러그인에 해당한다.
```kotlin
plugins {
    id("org.springframework.boot") version "3.1.5"
}
```
- Spring Boot 플러그인은 Gradle 에서 Spring Boot를 지원한다.

---

## 실행용 JAR 배포
```groovy
jar {
    manifest {
        attributes 'Main-Class': 'gradle_test.App'
    }
}
```
- `Main-Class` 속성: 프로그램 실행의 엔트리 포인트가 되는 Main 클래스의 경로
