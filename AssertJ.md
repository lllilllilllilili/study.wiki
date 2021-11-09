## AssertJ
- 메서드 체이닝을 통해 직관적인 테스트 흐름을 작성할 수  있는 오픈소스 라이브러리

## Use
```java
import static org.assertj.core.api.Assertions.assertThat; 
...
assertThat(result).isEqualTo(member1);
```

하지만, 위 코드 처럼 쓰면 `assertThat()` 이 실패하면 테스트 자체가 중단된다고 합니다. `Soft assertions` 을 사용하면 assetions 실행 후 실패 내역을 확인할 수 있다고 한다.

⇢ URL : https://steady-coding.tistory.com/351 

Q. 체이닝이 걸려 있으면 어떻게 할까? 즉 여러개 검증하고 싶을 땐 블로그에서 참조한 유즈케이스에서 확인해 볼 수 있다. 
```java
@Data
public class User {
  private String name;
  private int age;
  private RoleType roleType;
  
  @Getter
  public enum RoleType {
      ADMIN, USER
  }
}

List<User> users = getUsers();

// field or property
assertThat(users)
    .extracting("name")
    .contains("andrew", "betty", "sam");

// 람다 표현식 가능
assertThat(users)
    .extracting(User::getName)
    .contains("andrew", "betty", "sam");

// map으로 변환해서 가능
assertThat(users)
    .map(User::getName)
    .contains("andrew", "betty", "sam");

// 2번째 파라미터로 강력하게 타입을 지정해서 > 이렇게 할거면 람다표현식이 나은듯
assertThat(users)
    .extracting("name", String.class)
    .contains("andrew", "betty", "sam");
```

⇢ URL : https://umanking.github.io/2021/06/26/assertj-iteration/