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
