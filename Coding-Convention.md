## 개발 방법론 
- 개발을 할 때 이 페이지에 와서 내 코드가 정책에 맞는지 예, 이 디렉토리에 클래스 만드는게 맞는지, 이름은 제대로 작성했는지 확인하고 할 수 있게끔 작성되어야함 

### 시나리오 작성 
### 프로젝트 구조 - Product
```
src/main/java/...
├── domain/
│   ├── challenge/
│   │   ├── controller/
│   │   ├── dto/
│   │   ├── entity/
│   │   ├── exception/
│   │   ├── repository/
│   │   └── service/
│   ├── common/
│   │   ├── BaseEntity.java
│   │   └── ...
│   ├── product/
│   │   └── ...
│   └── ...
│
├── global/
│   ├── config/
│   │   ├── WebConfig.java
│   │   └── ...
│   ├── error/
│   │   ├── GlobalExceptionHandler.java
│   │   ├── ErrorResponse.java
│   │   └── ...
│   └── util/
│       ├── DateUtils.java
│       └── ...
│
└── infra/
    ├── storage/
    │   ├── S3Client.java
    │   ├── S3Config.java
    │   └── ...
    ├── mail/
    │   ├── EmailSender.java
    │   └── ...
    └── security/
        ├── JwtProvider.java
        ├── SecurityConfig.java
        └── ...
```

### 프로젝트 구조 - Test
```
src/test/
├── unit/
│   ├── challenge/
│   ├── product/
│   └── ...
├── integration/
│   └── ...
└── acceptance/
    └── ...
```

## Code Convention

> 캠퍼스 핵데이 Java 코딩 컨벤션 ➡️ [링크](https://naver.github.io/hackday-conventions-java/)

선택한 이유1. Asciidoc 으로 매우 잘 정리되어 있음.
선택한 이유2. 컨벤션 XML이 제공됨.

[intelli J 네이버 코딩 컨벤션 설정](https://naver.github.io/hackday-conventions-java/#_intellij)
* 여기서 컨벤션 설정하기
* 목차를 보면 check style로 코드 컨벤션에 대해 지켰는지 체크할 수 있다.
  * 제외되는 케이스도 있으니 꼼꼼히 읽어보기

> 객체지향 생활체조 원칙을 지키기

1. 한 메서드에 오직 한 단계의 들여쓰기(indent)만 한다.
  * 여러개의 들여쓰기가 많다면, 여러 책임을 가지고 있는지 의심해봐요.
  * private method가 많다면, 하나의 책임을 가지는 객체가 아닌지도 의심해봐요.
2. else 예약어를 쓰지 않는다.
  * if 로 표현이 되지 않는다면 하나의 메서드가 여러 책임을 가지고 있는지 의심해봐요.
  * switch도 마찬가지입니다.
3. 모든 원시 값과 문자열을 포장한다.
  * 비즈니스 로직에 따라 VO로 적용합니다.  
~~4. 일급 컬렉션을 쓴다.~~
  * Entity to Domain 이 아니므로 적용하지 않습니다.
5. 한 줄에 점을 하나만 찍는다.
  * Method Chaining이 발생할 경우, 가독성을 위해 한줄에 점을 하나만 !
  * 한줄로 표현 했을 때, 메소드 길이를 많이 초과하지 않는다면 한줄로 표현합니다.
6. 줄여 쓰지 않는다.
  * 의도가 명확하도록 네이밍 컨벤션에도 강조 되어 있습니다! 
7. 모든 엔티티를 작게 유지한다.  
  * 객체는 객체의 역할을 서비스는 객체를 이용한 작업을 하도록 합시다!  
~~8. 3개 이상의 인스턴스 변수를 가진 클래스를 쓰지 않는다.~~
  * Entity to Domain 이 아니므로 적용하지 않습니다.
9. getter/setter/프로퍼티 참조를 사용하지 않는다.
  * 캡슐화를 지키면서 객체가 의미있는 역할을 하도록 합니다.
  * 단순 setter -> updateUserName("nickname");
  * 외부에서 비즈니스 처리를 위해 getter가 필요하다면, 객체의 책임이 아닌지 의심해봐요!

## 예외

API 스펙이 정해져야 할듯.

## 트랜잭션

## 로그 정책 

> 기본 옵션

```
%d{yyyy-MM-dd HH:mm:ss.SSS} - 날짜와 시간을 밀리초까지 표시 (문제 발생 시점 정확히 파악)
[%thread] - 로그를 생성한 스레드 이름 (멀티스레드 환경에서 병렬 실행 추적)
%-5level - 로그 레벨 (INFO, ERROR 등, 5자리로 정렬)
%logger{36} - 로거 이름 (최대 36자, 패키지 이름 축약)
[%class][%method][%line] - 클래스명, 메서드명, 라인번호 (정확한 코드 위치 추적)
%msg%n - 실제 로그 메시지와 줄바꿈
```

> 추후 서비스가 확장되면서 추가될 수 있는 옵션

```
[${server-name}] - 로그를 생성한 서버 이름 (다중 서버 환경에서 출처 식별)
[%X{traceId:-}] - 분산 추적 ID (마이크로서비스 간 요청 흐름 추적, '-'는 ID가 없을 때의 기본값)
```

## swagger
- [Swagger 가이드라인 페이지 연결](https://plain-silverfish-c4f.notion.site/Swagger-1fd93f8afe5e80c29682dd7772dd1821?pvs=4)

## api 명세
- 큰 가이드 라인 현정님 잡고 -> 아래에 각 모듈별 담당자 작성 
- 표 넣기 번거로우면 링크도 상관없음

## Test 

테스트는 기본적으로 BDD 형식을 지킨다.
```
void test() {
    // given
    // when
    // then
}
```

상황에 따라 적절히 구성해도 된다.
```
void test() {
   // when
   // then
   // when & then
}
```

테스트 명은 BDD의 의도가 명확히 드러나야한다.
```
void givenExistingUserIdWhenExistsCheckingThenReturnTrue() {
    // given
    Long userId = 1L;

    // when
    boolean result = userValidator.exsitsUserId(1L);

    // then
    Assertions.assertThat(result).isTrue();
}
```

테스트 명은 의도만 명확히 들어난다면, 한글로 해도 상관 없다.
```
void 존재하는_userId로_존재하는지_검증하면_true를_반환한다() {}
```

테스트 명이 영어 일 경우 @DisplayName을 통해 번역의 어려움을 덜어준다.
```
@DisplayName("존재하는 userId로 존재하는지 검증하면 true를 반환한다.")
void given...() {}
```

## 모니터링