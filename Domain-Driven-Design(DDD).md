<h1><strong>DDD 도입 배경과 팀 개발 규칙</strong></h1>
<h2><strong>우리가 DDD를 도입한 이유</strong></h2>
<p>우리 팀은 다음 목적을 위해 DDD 방식을 채택한다.</p>
<ul>
<li>
<p>비즈니스 규칙을 명확하게 분리하여 도메인 중심 설계를 실현하기 위해</p>
</li>
<li>
<p>유스케이스 기반의 흐름을 정립하고 계층별 책임을 명확하게 하기 위해</p>
</li>
<li>
<p>패키지 구조를 도메인 단위로 분리하여 확장성과 유지보수성을 확보하기 위해</p>
</li>
<li>
<p>팀 전체가 동일한 <strong>도메인 용어</strong>로 의사소통하고 코드에 반영하기 위해</p>
</li>
</ul>
<hr>
<h1><strong>DDD 개발 규칙</strong></h1>
<ul>
<li>
<p>도메인 규칙은 Domain Layer에 위치한다.</p>
</li>
<li>
<p>유스케이스 흐름은 Application Layer에서 정의한다.</p>
</li>
<li>
<p>패키지 구조는 레이어가 아니라 <strong>도메인 단위</strong>로 나눈다.</p>
</li>
<li>
<p>트랜잭션은 Application Layer에서만 관리한다.</p>
</li>
<li>
<p>값 유효성·도메인 규칙·유스케이스 규칙을 계층별로 분리하여 검증한다.</p>
</li>
<li>
<p>컨트롤러는 API 역할만 수행하며 비즈니스 로직을 갖지 않는다.</p>
</li>
<li>
<p>코드와 문서에서 사용하는 용어는 공통의 <strong>도메인 용어</strong>를 따른다.</p>
</li>
</ul>
<hr>
<h1><strong>규칙들이 실제로 어떻게 적용되는가 — 단일 예시로 보는 구조</strong></h1>
<p>아래는 <code inline="">User</code> 도메인의 “회원가입” 기능을 기준으로<br>
위 규칙들이 실제 코드 구조에 어떻게 적용되는지 한눈에 보여주는 예시이다.</p>
<hr>
<h2><strong>1) 도메인 규칙은 Domain Layer에 위치한다</strong></h2>
<p>예시 도메인 규칙:</p>
<ul>
<li>
<p>이메일은 유효한 형식이어야 한다 → <code inline="">Email</code> Value Object</p>
</li>
<li>
<p>생성 시 초기 상태는 <code inline="">ACTIVE</code> → <code inline="">User</code> Entity</p>
</li>
<li>
<p>동일 이메일 중복 생성 불가 → Domain Policy</p>
</li>
</ul>
<pre><code class="language-java">// domain/User.java
public class User {

    private final UserId id;
    private final Email email;
    private Status status;

    public User(UserId id, Email email) {
        this.id = id;
        this.email = email;
        this.status = Status.ACTIVE;
    }

    public boolean canActivate() {
        return this.status == Status.PENDING;
    }

    // getter 생략
}
</code></pre>
<pre><code class="language-java">// domain/Email.java
public class Email {

    private final String value;

    public Email(String value) {
        if (!value.matches("^[A-Za-z0-9+_.-]+@[A-Za-z0-9.-]+$")) {
            throw new InvalidEmailException();
        }
        this.value = value;
    }

    // getter 생략
}
</code></pre>
<hr>
<h2><strong>2) 유스케이스 흐름은 Application Layer에서 정의한다</strong></h2>
<p>애플리케이션 서비스는 비즈니스 시나리오를 조립하는 역할만 한다.</p>
<pre><code class="language-java">// application/UserService.java
@Service
public class UserService {

    private final UserRepository userRepository;

    @Transactional
    public UserInfo register(RegisterUserCommand command) {

        Email email = new Email(command.getEmail());

        if (userRepository.existsByEmail(email)) {
            throw new DuplicateUserException();
        }

        User user = new User(UserId.create(), email);
        userRepository.save(user);

        return UserInfo.from(user);
    }
}
</code></pre>
<hr>
<h2><strong>3) 패키지 구조는 도메인 단위로 분리한다</strong></h2>
<pre><code>/user
  ├── domain
  │     ├── User.java
  │     ├── Email.java
  │     ├── UserPolicy.java
  │     └── UserRepository.java
  ├── application
  │     ├── UserService.java
  │     └── dto
  ├── interfaces
  │     ├── UserController.java
  │     └── request/response
  └── infrastructure
        └── UserRepositoryImpl.java
</code></pre>
<hr>
<h2><strong>4) 트랜잭션은 Application Layer에서만 관리한다</strong></h2>
<p>트랜잭션 경계는 유스케이스 단에서만 정의한다.<br>
도메인은 기술적 어노테이션을 가지지 않는다.</p>
<pre><code class="language-java">@Transactional
public UserInfo register(RegisterUserCommand command) { ... }
</code></pre>
<hr>
<h2><strong>5) 검증은 계층에 따라 책임이 구분된다</strong></h2>

검증 종류 | 위치 | 예시
-- | -- | --
값 유효성 | Value Object | 이메일 형식 검증
엔티티 상태 규칙 | Entity | 상태 전환 가능 여부
도메인 규칙 | Domain Policy | 정책 위반 처리
유스케이스 규칙 | Application | 저장 전 중복 확인
기술 검증 | Infrastructure | DB 제약 조건 충돌


<hr>
<h2><strong>6) 컨트롤러는 API 역할만 한다</strong></h2>
<p>컨트롤러는 DTO 변환 + 서비스 호출만 책임진다.</p>
<pre><code class="language-java">// interfaces/UserController.java
@RestController
@RequestMapping("/users")
public class UserController {

    private final UserService userService;

    @PostMapping
    public UserResponse register(@RequestBody RegisterUserRequest request) {
        UserInfo result = userService.register(request.toCommand());
        return UserResponse.from(result);
    }
}
</code></pre>
<hr>
<h2><strong>7) 팀은 공통의 ‘도메인 용어’를 사용한다</strong></h2>
<p>도메인에서 정의된 단어는<br>
코드, 문서, 예외명, 상태명, API 명세에서 모두 동일하게 사용한다.</p>
<p>예시:</p>
<ul>
<li>
<p><code inline="">ACTIVE</code>, <code inline="">DEACTIVATED</code></p>
</li>
<li>
<p><code inline="">DuplicateUserException</code></p>
</li>
<li>
<p><code inline="">RegisterUserCommand</code></p>
</li>
<li>
<p><code inline="">LoginSession</code></p>
</li>
<li>
<p><code inline="">RotateThenRevokeToken</code></p>
</li>
</ul>
<p>이렇게 용어를 통일하면<br>
기능 이해도가 높아지고 신규 인원이 바로 도메인 맥락을 따라올 수 있다.</p>
<hr>