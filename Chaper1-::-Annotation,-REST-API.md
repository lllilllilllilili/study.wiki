## Annotation
1. @Builder 
- 오브젝트 생성을 위한 디자인 패턴 중 하나이다. 생성자를 이용한 것과 비교해 장점이 있다면 생성자 매개변수의 순서를 기억할 필요가 없다. 
- Builder 클래스를 따로 개발하지 않고도 Builder 패턴을 사용해 오브젝트를 생성할 수 있다. 
2. @NoArgsConstructor
- 매개변수가 없는 생성자를 구현하는것과 같다.
아래와 같다. 
```java
public TodoEntity(){

}
```
3. @AllArgsConstructor
- @AllArgsConstructor 어노테이션은 클래스의 모든 멤버 변수를 매개변수로 받는 생성자를 구현해 준다. AllArgsConstructor을 사용하는 것은 아래와 같다.
```java
public TodoEntity(String id, String userId, String title, boolean done){
   super(); 
   this.id = id;
   this.userId = userId; 

   this.title = title;
   this.done = done;
}
```
4. @Data
- @Data 어노테이션은 클래스 멤버 변수의 Getter/Setter 메서드를 구현해준다. 

## REST API
- 제약조건에 대해 알아보자
### 클라이언트 서버
- 리소스를 관리하는 서버가 존재하고 다수의 클라이언트가 리소스를 소비하려고 네트워크를 통해 서버에 접근하는 구조
- 대표적으로 Todo앱도 클라이언트-서버 구조이다. 
### 상태가 없다.(stateless)
- 클라이언트가 서버에 요청을 보낼 때 이전 요청의 영향을 받지 않음이다.
- /page로 리소스를 불러올 때 이전 요청에서 login한 사실을 서버가 알고 있어야 한다면 상태가 있는(stateufl) 아키텍처를 의미한다. 
- HTTP는 기본적으로 상태가 없는 프로토콜이다. HTTP를 사용하는 웹 애플리케이션은 기본적으로 상태가 없는 구조를 따른다. 
- HTTP에서 cache-control이라는 헤더에 리소스 캐시 여부를 명시가능
### 일관적인 인터페이스
- 시스템 혹은 애플리케이션 리소스에 접근할 때 인터페이스가 일관적이어야함
- URL의 일관성을 의미
- 서버가 응답하는 리턴에는 해당 리소스 수정할 수 있는 정보가 있어야 함
### 레이어 시스템
- 클라이언트가 서버에 요청 할때 여러 개의 레이어로 된 서버를 거치게 됨
- 각 레이어들은 요청과 응답에 어떤 영향을 미치지 않으며 클라이언트는 서버의 레이어 존재 유무를 알지 못한다. 
### 코드-온-디맨드
- 클라이언트는 서버에 코드를 요청할 수 있고 서버가 리턴한 코드를 실행할 수 있다.
- REST는 아키텍처고 HTTP는 REST 아키텍처를 구현할 때 사용하면 쉬운 프로토콜 이다. 

@GetMapping과 비슷한 어노테이션으로 @PostMapping, @PutMapping, @DeleteMapping 이 있고 각각 HTTP 메서드가 POST, PUT, DELETE 가 있다. (스프링 4.3부터 지원) 이전에는 @RequestMapping(value="/경로", method=RequestMethod.GET) 이런식으로 사용했다. 하나의 어노테이션에 HTTP 메서드를 매개변수로 주는 형태로 컨트롤러 메서드를 연결했다. 

매개변수 넘길때는 @PathVariable로 넘기게 된다. @RequestParam을 이용하면 ?id={id}와 같이 요청 매개변수로 넘어오는 값을 변수로 받을 수 있다. 

@RequestBody를 사용할 때는 보통 반환하고자 하는 리소스가 복잡할 때 단순히 String, int가 아니라 오브젝트처럼 복잡한 자료형을 보내고 싶을 때 사용한다. 

ResponseEntity를 이용하면 헤더와 HTTP Status를 조작할 수 있다. 아래와 같이 쓴다.
```java
@GetMapping("/testResponseEntity")
    public ResponseEntity<?> testControllerResponseEntity(){
        List<String> list = new ArrayList<>();
        list.add("Hello World! I'm ResponseEntity. And you got 400!");
        ResponseDTO<String> response = ResponseDTO.<String>builder().data(list).build();
        //http status를 400으로 설정
        return ResponseEntity.badRequest().body(response);
    }
```

## 데이터베이스 연결
데이터베이스 테이블을 자바 내에서 사용하려면 엔티티마다 작업을 해줘야 한다. 그래서 이러한 ORM을 사용하기 위해 DAO(Data Access Object) 클래스를 작성해야 한다. 이렇게 검색, 수정, 삭제 오퍼레이션들을 엔티티마다 작성해줘야 하는데 여간 불편한것이 아니다. 그래서 반복 작업을 줄이기 위해 Hibernate 같은 ORM 프레임워크가 등장했고 나아가 JPA나 스프링 데이터 JPA 같은 도구들이 개발되었다. 

JPA는 스펙이다. 스펙은 JPA의 구현을 이런 기능을 작성해라 의미이고, 이 스펙을 구현하는 구현자를 JPA Provider 라고 한다. 그 JPA Provider 중 대표적인 것이 Hibernate 이다. 

스프링 데이터는 JPA를 추상화 한것이다. 보통의 경우 JpaRepository를 사용한다. 

퍼시스턴스 -> 서비스 -> 컨트롤러 순으로 진행된다. 
