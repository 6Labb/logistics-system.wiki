### MSA 공통 모듈 설정 및 관리 방법 (Spring Boot)

멀티 모듈 기반 MSA 프로젝트에서 공통 모듈을 효과적으로 관리하는 방법에 대해 알아보겠습니다.

---

### 1. 프로젝트 구조
프로젝트는 다음과 같은 구조를 가지고 있습니다.

```
logistics-system
├── common
├── infra
│   ├── config-server
│   ├── eureka-server
│   └── gateway-server
└── services
    ├── company-service
    ├── delivery-service
    ├── hub-service
    ├── order-service
    ├── product-service
    ├── slack-ai-service
    └── user-service
```

---

### 2. 공통 모듈 설정

공통 모듈(`common`)은 여러 서비스가 공유할 수 있는 DTO, 유틸리티 클래스, 예외처리 등을 담고 있습니다. 이 모듈은 단독으로 실행되지 않고, 다른 서비스에 라이브러리 형태로 포함됩니다.

#### build.gradle 설정 (`common` 모듈)
```groovy
project(':common') {
    bootJar { enabled = false }
    jar { enabled = true }
}
```

`bootJar`를 비활성화하고 `jar`만 활성화하여 라이브러리 형태로 빌드합니다.

---

### 3. 공통 버전 관리 (`root build.gradle`)

공통으로 사용하는 Spring Boot, Dependency Management 등의 버전은 root 프로젝트의 `build.gradle`에서 관리합니다. 이를 통해 하위 서비스 모듈들이 일관된 버전을 유지할 수 있습니다.

예시:
```groovy
ext {
    springBootVersion = '3.4.3'
    // 기타 공통 라이브러리 버전 정의
}

subprojects {
    apply plugin: 'java'
    apply plugin: 'org.springframework.boot'
    apply plugin: 'io.spring.dependency-management'

    dependencies {
        implementation platform("org.springframework.boot:spring-boot-dependencies:${springBootVersion}")
        implementation project(':common')
    }

    tasks.register("prepareKotlinBuildScriptModel") {}
}
```

---

### 4. 개별 서비스 설정 (`build.gradle`)

각 서비스 모듈의 `build.gradle` 파일에 공통 모듈 의존성을 추가합니다.
```groovy
dependencies {
    implementation project(':common')
}

// Kotlin을 사용하는 경우 필수
 tasks.register("prepareKotlinBuildScriptModel") {}
```

이 설정을 하지 않으면 Kotlin 기반 모듈에서는 빌드 시 오류가 발생할 수 있습니다.

---

### 5. 설정 파일 통합

각 서비스에서 개별적으로 존재하는 `settings.gradle` 파일은 삭제하고, 최상위(root) 프로젝트의 `settings.gradle` 파일에서 모든 서브 프로젝트를 관리하도록 합니다.

예시 (`root settings.gradle`):
```groovy
rootProject.name = 'logistics-system'
include 'common',
        'services:company-service',
        'services:delivery-service',
        'services:hub-service',
        'services:order-service',
        'services:product-service',
        'services:slack-ai-service',
        'services:user-service'
```

**서버 인프라 서비스(config-server, eureka-server, gateway-server)는 별도로 관리하는 것이 권장됩니다.**

---

### 6. 공통 모듈 작동 방식

공통 모듈을 서비스에서 사용하는 방식은 Gradle의 `project()` 의존성 추가 방식으로 이루어집니다.

- 공통 모듈(`common`)은 라이브러리(Jar) 형태로 빌드됩니다.
- 서비스 모듈 빌드 시 Gradle이 공통 모듈의 Jar를 클래스패스에 추가합니다.
- 서비스 모듈은 일반적인 외부 라이브러리처럼 공통 모듈 내 클래스들을 import 하여 사용할 수 있게 됩니다.

이러한 방법으로 공통 모듈을 구성하면 유지보수가 쉬워지고, 서비스 간의 코드 중복을 줄이며, 일관된 버전 관리를 유지할 수 있습니다.

