## @AfterEach
@AfterEach는 사용되고 난 후 종료되어야할 리소스를 처리하는 부분으로 사용될 가능성이 높다. 테스트 코드 작성 중에서 예제를 살펴보면 아래와 같다.
```java
 @AfterEach
    public void afterEach(){
        repository.clearStore();
    }
```

다른 메소드에는 무엇이 있을까? 

@Disabled 어노테이션은 특정 메소드가 @Deprecated 되었거나 테스트에 확실히 passed되는 경우가 아닐때 실행되지 않도록 처리하는 부분이다. 에러를 수정하거나 테스트를 제거하는 등 확실한 처리가 더 중요하지 @Disabled를 그대로 두는 것은 좋지 않다고 한다.

@BeforeAll, @AfterAll 어노테이션은 이름만 봐도 알겠듯이 클래스에 존재하는 모든 메소드를 실행한다고 할때, 메소드 시작하기전, 끝난 후에 실행되는 단위들이다. 
⇢ https://sas-study.tistory.com/314 

## @Transactional
- @Transactional을 메소드, 클래스, 인터페이스 위에 추가하여 사용하는 방식이 일반적이다. 이 방식을 선언적 트랜잭션이라 부르며, 적용된 범위에서는 트랜잭션 기능이 포함된 프록시 객체가 생성되어 자동으로 commit 혹은 rollback을 진행
-- Feature
- isolation : 트랜잭션에서 일관성없는 데이터 허용 수준을 설정 
- propagation : 트랜잭션 동작 도중 다른 트랜잭션을 호출할 때, 어떻게 할 것인지 지정하는 옵션
- noRollbackFor : 특정 예외 발생 시 rollback하지 않는다.
더 있긴 한데 하나씩 사용해볼 때마다 내용을 리스트업 해보려고 한다. 

