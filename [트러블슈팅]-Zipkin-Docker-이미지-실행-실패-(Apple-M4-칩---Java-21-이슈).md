### 💡 문제 요약

Zipkin Docker 이미지가 Apple M4 칩(Macbook 등 ARM64 기반)에서 실행되지 않고 **바로 종료되거나 SIGILL(Illegal Instruction) 오류**가 발생함.

### 📌 원인

- 최신 Zipkin 이미지(`2.24.4 이상` 또는 `3.x 버전`)는 **Java 21 기반**으로 빌드되어 있음.
- Java 21의 JVM은 **ARM64 기반 CPU에서 SVE(Scalable Vector Extension)** 기능을 자동으로 사용하려고 시도함.
- 하지만 **Apple M4 칩은 일부 SVE 명령어를 지원하지 않거나 호환성이 부족**하여,  
  JVM 실행 중 `SIGILL (Illegal Instruction)` 오류가 발생함.

> 🔗 관련 이슈: [openzipkin/zipkin#3786](https://github.com/openzipkin/zipkin/issues/3786)

---

### ✅ 해결 방법

`docker-compose.yml`에서 `JAVA_OPTS` 환경 변수를 설정해  
**JVM이 SVE 기능을 사용하지 않도록 비활성화**하면 문제를 해결할 수 있습니다.

```yaml
zipkin:
  image: openzipkin/zipkin:latest
  container_name: zipkin
  restart: unless-stopped
  ports:
    - "9411:9411"
  networks:
    - logistics-network
  environment:
    - JAVA_OPTS=-XX:UseSVE=0
```

📌 `-XX:UseSVE=0` 옵션은 JVM에게 SVE 명령어를 사용하지 말라고 지시합니다.

---

### 🔄 정리

| 항목 | 설명 |
|------|------|
| 문제 발생 환경 | Apple M4 칩 + Java 21 + 최신 Zipkin 이미지 |
| 오류 유형 | SIGILL (Illegal Instruction), 컨테이너 실행 즉시 종료 |
| 원인 | JVM이 SVE 명령어를 사용하려 시도, M4 칩과 호환 불가 |
| 해결 | `JAVA_OPTS=-XX:UseSVE=0` 설정으로 SVE 비활성화 |