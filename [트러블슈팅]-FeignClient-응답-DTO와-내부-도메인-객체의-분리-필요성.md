## 🛠 트러블슈팅: FeignClient 응답 DTO와 내부 도메인 객체의 분리 필요성

### ❗ 문제 상황

우리 팀은 MSA 환경에서 `FeignClient`를 통해 다른 서비스의 API를 호출하고 있었고,  
외부 서비스에서 응답받은 데이터를 내부 도메인 객체(Entity 또는 내부 DTO)와 동일한 구조로 처리하고 있었다.

초기에는 별문제가 없어 보였지만, 점점 다음과 같은 **문제점이 드러나기 시작**했다:

- 외부 API의 응답 필드가 변경되자, 내부 도메인까지 수정해야 하는 상황 발생
- 내부 비즈니스 로직에 사용되지 않는 외부 필드까지 그대로 끌고 오게 되어 코드가 복잡해짐
- 외부 API와 우리 도메인 간의 **불필요한 강결합**이 생김
- 유지보수가 점점 어려워지고, 팀원들이 데이터 흐름을 추적하는 데 어려움을 겪음

---

### 🔍 원인 분석

- `FeignClient`로 받은 외부 API 응답을 별도 처리 없이 바로 내부 도메인 객체로 매핑
- 외부 서비스와 내부 서비스 간의 **계층 구분이 없이** DTO를 공유하거나 혼용

이로 인해 **외부 API 변경 사항이 내부 시스템에 직접적인 영향을 주는 구조**가 되어버림

---

### ✅ 해결 방법

튜터님의 조언을 바탕으로, 우리는 다음과 같은 방식으로 구조를 개선함:

#### 1. **FeignClient 응답은 반드시 별도의 외부 전용 DTO(`ExternalUserResponseDto`, `ExternalOrderResponse` 등)로 받기**

```java
@FeignClient(name = "user-service")
public interface UserClient {
    @GetMapping("/users/{id}")
    ApiResponseDto<ExternalUserResponseDto> getUser(@PathVariable Long userId);
}
```

#### 2. **내부 서비스에서 사용하는 DTO는 별도로 설계하여, 외부 응답 DTO와 분리**

```java
public class InternalUserDto {
    private Long id;
    private String slackId;
    // 내부 요구사항에 맞게 필드 정의
}
```

#### 3. **Mapper 클래스 도입 → 외부 응답 DTO → 내부 DTO 변환 로직 처리**

```java
public class UserMapper {
    public static InternalUserDto toDto(ExternalUserResponseDto external) {
        return new InternalUserDto(external.getId(), external.getSlackId());
    }
}
```

---

### 📌 실제 적용 결과

- 외부 API 변경이 내부 로직에 **직접적인 영향을 주지 않게 됨**
- 내부 도메인은 **우리의 비즈니스 요구사항에만 집중** 가능해짐
- 각 계층(DTO, Entity)의 책임이 명확해져 **코드 가독성과 유지보수성 향상**
- 팀원들이 **Feign 응답 문제를 빠르게 디버깅하고 해결할 수 있게 됨**

---

### 🎯 교훈 및 배운 점

- 외부 API와 내부 도메인은 반드시 **명확히 분리**해야 한다
- 단기적으로는 간단해 보여도, DTO 공유는 **장기적으로 리스크가 매우 크다**
- Mapper를 도입하면, 변경 대응이 유연해지고 서비스 간 결합도를 줄일 수 있다

---

### 🔥 요약

| 구분 | 적용 전 | 적용 후 |
|------|---------|----------|
| 외부 API 응답 처리 | 내부 Entity/DTO에 직접 매핑 | 외부 전용 DTO → 내부 DTO로 변환 |
| 구조적 문제 | 강결합, 유지보수 어려움 | 계층 분리, 유연한 구조 |
| 대응 방식 | 외부 변경 시 전체 영향 | Mapper를 통한 부분 대응 가능 |
