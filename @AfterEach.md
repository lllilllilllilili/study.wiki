## @AfterEach
@AfterEach는 사용되고 난 후 종료되어야할 리소스를 처리하는 부분으로 사용될 가능성이 높다. 테스트 코드 작성 중에서 예제를 살펴보면 아래와 같다.
```java
 @AfterEach
    public void afterEach(){
        repository.clearStore();
    }
```