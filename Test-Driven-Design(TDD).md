# 🧪 Test-Driven Development(TDD) 가이드

이 문서는 우리 프로젝트에서 테스트를 어떻게 작성하고 운영할지에 대한 공식 기준입니다.
TDD는 단순한 테스트 기법이 아니라 **개발 흐름을 정의하는 방식**이며,
도메인 중심 개발과 안정적 품질을 위한 핵심 철학입니다.

---

## TDD의 목적

* **테스트 자동화로 반복 검증 비용을 최소화하고 안정적인 품질 확보**
* **테스트를 먼저 작성해 유즈케이스를 명확하게 이해하고 설계**
* **최소 구현만 수행해 오버엔지니어링 방지**
* **도메인 규칙과 비즈니스 로직의 일관성 유지**
* **테스트 기반 개발로 회귀 테스트 및 문서화 품질 향상**

---

## TDD의 기본 사이클 (Red → Green → Refactor)

**Red**: 실패하는 테스트를 먼저 작성
**Green**: 필요한 최소한의 코드로 테스트를 통과
**Refactor**: 테스트가 보호하는 상태에서 구조 개선

핵심 철학:

> 테스트가 개발을 이끈다.
> 테스트가 없으면 개발도 없다.

---

## 테스트 계층 구조

테스트는 “무엇을 검증하는가” 기준으로 네 가지 레이어로 구분한다.
각 레이어는 목적과 역할이 분명히 다르다.

### 도메인 테스트 (Domain Test)

* 관점: **규칙(Rules)**
* 목적: 도메인 규칙·검증 로직이 항상 올바르게 동작함을 보증
* 특징:

    * Spring 사용 없음
    * 순수 자바 기반
    * validation, invariant, 상태 전이 규칙 검증
    * **가장 많이 작성하는 테스트**

---

### 서비스 테스트 (Service Test)

* 관점: **흐름(Flow)**
* 목적: 도메인 규칙들이 올바른 순서·조건으로 조립된 유즈케이스 흐름 검증
* 특징:

    * Repository, Encoder, Event 등 I/O 의존성은 Mock
    * 저장 없이 흐름만 검증
    * **유즈케이스의 조립 품질을 보증**

---

### API 테스트 (Controller + REST Docs)

* 관점: **계약(Contract)**
* 목적: HTTP Request/Response 스펙 검증 + API 문서 자동 생성
* 특징:

    * MockMvc 기반 API 검증
    * Request/Response 구조, Validation, 오류 포맷 검증
    * REST Docs 스니펫 생성 → 공식 문서화

---

### 통합 테스트 (Integration Test)

* 관점: **전체 시스템(System)**
* 목적: 실제 환경과 유사한 구성에서 유즈케이스 전체가 문제 없이 실행되는지 보증
* 특징:

    * Spring Context + 실제 DB(H2/Testcontainers) + 트랜잭션
    * 비용이 크므로 **핵심 유즈케이스에 한해 선택적으로 작성**

**통합 테스트가 필요한 경우**

* 핵심 유즈케이스 (회원가입, 로그인, 결제 등)
* 복잡한 JPA 쿼리
* DB + Redis + 메시징 등 인프라 조합
* 트랜잭션/롤백이 중요한 흐름

---

## 테스트 작성 기준 & 원칙

### 테스트 네이밍

* 테스트 메서드명은 camelCase 로 작성하고, DisplayName 을 통해 상황, 결과가 포함되어 테스트 의도가 명확히 드러나도록 작성한다.

  예시

```
@DisplayName("회원가입: 정상 입력 시 회원이 생성된다.")
void signUpSuccess() {
    // given

    // when

    // then
}
```

### Given–When–Then 패턴

* 테스트는 아래 구조를 기본으로 한다.

    * Given: 준비
    * When: 실행
    * Then: 검증
* 테스트 흐름을 명확하게 하고 읽기 쉽게 만든다.

### 테스트 대상 기준

* 반드시 테스트해야 하는 것

    * 도메인 규칙
    * 유즈케이스 흐름
    * API 계약(Request/Response 규격)
* 테스트하지 않는 것

    * private 메서드
    * 외부 라이브러리 내부 동작
    * 의미 없는 중복 테스트

### Mock 사용 기준

* 도메인 테스트: Mock ❌
* 서비스 테스트: I/O 의존성만 Mock
* API 테스트: 필요 시 사용
* 통합 테스트: 실제 Bean 중심

### 실패/예외 테스트 원칙

* 성공 + 대표 실패 케이스를 모두 작성
* Validation 규칙이 있다면 실패 케이스도 포함
* 어떤 조건에서 어떤 예외가 발생하는지 명확히 표현

---

## TDD 운영 원칙

* 모든 PR은 **테스트가 Green 상태**여야 한다.
* 테스트가 깨진 상태에서는 기능 개발 또는 머지를 하지 않는다.
* 새로운 기능 추가 시 **테스트(도메인 → 서비스 → API)를 먼저 작성**한다.
* API 문서는 반드시 API 테스트를 통해 자동 생성한다.

---

## 참고 자료 (Links)

* TDD by Example – Kent Beck
  [https://www.informit.com/store/test-driven-development-by-example-9780321146533](https://www.informit.com/store/test-driven-development-by-example-9780321146533)
* Growing Object-Oriented Software, Guided by Tests
  [https://www.growing-object-oriented-software.com/](https://www.growing-object-oriented-software.com)
* Spring REST Docs 공식 문서
  [https://docs.spring.io/spring-restdocs/docs/current/reference/html5/](https://docs.spring.io/spring-restdocs/docs/current/reference/html5/)
* JUnit 5 User Guide
  [https://junit.org/junit5/docs/current/user-guide/](https://junit.org/junit5/docs/current/user-guide/)
* Effective Unit Testing
  [https://www.oreilly.com/library/view/effective-unit-testing/9781935182573/](https://www.oreilly.com/library/view/effective-unit-testing/9781935182573/)
