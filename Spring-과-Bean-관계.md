spring-boot-start를 통해서 spring-boot / spring core / logging 다 땡겨진다. 

Spring Container가 Bean을 관리하는것 까지는 이해가 되는데 어떻게 관리하고 있을까? 어디에 명시를 해두고 있는것일까? 

```java
private final MemberService memberService = new MemberService(); //이렇게 쓰지 말고 
```

Bean으로 등록해서 쓰자. 문제가 뭐였냐면, 앞에서 보면 실제 Repository 코드와 Test에서 작성된 코드가 각각 새로운 객체로 쓰고 있었는데 하나로 쓰자!! new ~~~ 이런식 

가장 먼저 하는것은 `@AutoWired` 를 사용한다. 그러면 Spring Container 에서 들고와서 해당 객체를 주입해준다. 그렇게 만들어주기 위해서는 Spring이 알아먹게끔 유도해야 한다. 표시를 해둬야 한다. @Service 를 달아준다. or @Repository (목적에 맞게 달아준다.)

정리해보면 Spring이 Controller든 Service든 생성할 때 해당 클래스를 컨테이너에 등록하면서 생성자를 호출하는데 @Autowired가 존재하면 필요한 객체를 Spring Container에 찾아서 넣어주게 됩니다. 찾아주는건 `Component-Scan` 이라고 한다. 넣어주는건 DI 라고 한다. 

![](https://github.com/lllilllilllilili/self-study/blob/master/Utils/Image/%E1%84%89%E1%85%B3%E1%84%8F%E1%85%B3%E1%84%85%E1%85%B5%E1%86%AB%E1%84%89%E1%85%A3%E1%86%BA%202021-11-25%20%E1%84%8B%E1%85%A9%E1%84%8C%E1%85%A5%E1%86%AB%2012.59.09.png)

Spring이 올라올 때 Spring과 관련된 Annotaion이 있으면 Spring Container에 등록을 해두게 된다. @Autowired는 연결관계를 표현한다. Component 걸려 있는것을 DI로 주입해서 서로 연결관계에 있는것끼리 호출하여 편리하게 사용할 수 있게 됩니다 ~_~ 

@Component 가 적용되는 범위는 어디까지인가?
SpringApplication.java 파일이 존재할텐데 이 패키지를 포함하고 있는것은 전부 스캔해서 Spring Container에 모두 등록해준다. 설정해주면 가능하지만, 기본적으로 Component-Scan의 범위는 해당되지 않는다. 또, 스프링은 스프링 컨테이너에 스프링 빈을 등록할 때 싱글톤으로 등록한다. Spring Bean으로 등록하고 Autowired 처리 한다. 

스프링은 스프링 컨테이너에 스프링 빈을 등록할 때, 기본으로 싱글톤으로 등록한다(유일하게 하나만 등록해서 공유한다) 따라서 같은 스프링 빈이면 모두 같은 인스턴스다. 설정으로 싱글톤이 아니게 설정할 수 있지만, 특별한 경우를 제외하면 대부분 싱글톤을 사용한다.

Java Code로 Bean 짜는 방법도 있다
SpringConfig 파일을 생성해서 @Bean을 등록해서 만들 수 있다. 

![](https://github.com/lllilllilllilili/self-study/blob/master/Utils/Image/%E1%84%89%E1%85%B3%E1%84%8F%E1%85%B3%E1%84%85%E1%85%B5%E1%86%AB%E1%84%89%E1%85%A3%E1%86%BA%202021-11-25%20%E1%84%8B%E1%85%A9%E1%84%8C%E1%85%A5%E1%86%AB%201.09.48.png)
```java
@Configuration
public class SpringConfig {

    @Bean
    //>-Bean을 등록할거야
    public MemberService memberService(){
        return new MemberService(memberRepository());
    }

    @Bean
    public MemberRepository memberRepository(){
        return new MemoryMemberRepository();
    }
}
```

```java
//Controller Annotaion을 살려두면 @Autowired 할 때 SpringConfig에서 보게 된다. (물론, MemberService나 MemberRepository에는 @Service 나 @Repository가 존재하지 않는 상태이다. ! 

@Controller
public class MemberController {
    private final MemberService memberService;

    @Autowired
    public MemberController(MemberService memberService){
        this.memberService = memberService;
    }
}

```

## 장단점
DI에도 생성자 주입, setter 주입, 필드 주입이 존재합니다. spring 생성 시점에 조립되는 과정을 보면 생성자 주입을 쓰는것이 좋다. setter, 필드 주입 모두 처음 셋팅 될때 뿐만 아니라 이후에도 셋팅될 여지가 있기 때문에 좋지 않다. 과연???? (???!?!?) 그리고 setter의 경우 Public하게 열려 있어서 호출될 수가 있다. 개발은 최대한 변경이 이루어지면 안된다. 호출을 최소화 한다!! 

그리고 정형화 된 거면 모르겠지만 (정형화 된경우 컨트롤러, 서비스, 레포지토리 사용) 그렇지 않으면 상황에 따라 구현 클래스를 변경해야 하며 설정을 통해 스프링 빈으로 등록하게 된다.
```java
//생성자 주입, 생성하는 시점에 쓰고 더 이상 변경이 이루어지지 않도록 한다. 
@Autowired
public MemberService(MemberRepository memberRepository) {
        //di
        this.memberRepository = memberRepository;
    }

//필드 주입
@Autowired private MemberService memberService; ⇢ 필드주입은 잘 사용하지 않는데, WHY??? -> 기본 구성을 쉽게 바꿀 수 없기 떄문에

//setter 주입
setter는 나중에 호출되서 DI 된다. 

```

---

component가 등록된 곳에서만 @Autowired가 수행된다. 

## 다형성
다형성, 인터페이스 갈아끼워 쓸 수 있다. 스프링만의 매력이다 라고 볼 수 있다. 이것을 Spring Container 가 지원해주고 있다. 이런것이 가능해진 이유는 Dependency Injection이 가능하기 때문이다. 어노테이션이든 SpringConfig 이든..! 
이런 장점 때문에 실제 Application 코드는 수정할 필요없다.! `과제3(MemberRepository를 JDBC Repository로 변경)` 했던 내용은 개방-폐쇄 법칙(OCP) - 확장에는 열려있고 수정에는 닫혀있다. 라는것이 여기에 해당되는 말이다. 객체지향에서 다형성을 잘 활용하게 되면 기능을 변경하더라도 애플리케이션 전체를 수정하지 않아도 실제 기능 동작에 문제가 없다. ⭐️⭐️⭐️ 

또 여기서, DI를 활용한 스프링 설정 파일에서 기존 코드 변경 없이 기능을 잘 작동하도록 도와준다. 객체지향의 장점은 인터페이스에 구현체를 바꾸더라도 기존코드를 바꾸지 않고 변경할 수 있다는것이 가장 큰 장점이다.

<img src="https://github.com/lllilllilllilili/self-study/blob/master/Utils/Image/%E1%84%89%E1%85%B3%E1%84%8F%E1%85%B3%E1%84%85%E1%85%B5%E1%86%AB%E1%84%89%E1%85%A3%E1%86%BA%202021-11-11%20%E1%84%8B%E1%85%A9%E1%84%92%E1%85%AE%205.35.14.png" width="400" height="400"/>

---

@ResponseBody가 있으면 HttpMessageConverter가 메시지면 StringConverter 를 이용해서 보내주고 그렇지 않으면 객체인 경우 JsonConverter를 이용해서 JSON 객체형태로 내보낸다. 

---

TDD : 테스트 주도 코드, 테스트 부터 만들고 실제 코드를 검증한다. 

---

값을 포함하는 데이터에 NULL이 출력될거 같으면 Optional로 감싸서 보여준다. 

---

cmd + shift + t = 테스트 코드 작성 JUnit5 로 테스트 코드를 작성할 수 있다. test code 짜는 팁, given(주어진 상황에) when(어떨때) then(어떤결과) 보여지는지 

---

assertThat - 가독성, Failure Message, Type 안정성, Custom Matchers 같은 기능을 제공한다. 

---

Test 코드는 예외 코드가 더 중요하다. fail() 쓰면 테스트 예외가 발생해야 한다. 
```java
Optional<Member> result = memberRepository.findByName(member.getName());
result.ifPresent(m -> {
   throw new IllegalStateException("이미 존재하는 회원입니다."); 
}); //이런식으로 ifnull이 아니라 ifPresent로 보여준다. 
```

---

test 코드 작성 시 하기와 같이 예상 예외 코드가 발생되어야 하는데 아래와 같이 쓸 수 있다. 
(expected)
```java
assertThrows(IllegalSpringException.class, ()-> memberService.join(member2)); 
```

---

같은 인스턴스를 쓰도록 바꿀려면 `Constructor`를 이용해서 바꾸면 된다. 외부에서 넣어주도록 바꾼다. 
서비스 레이어에서 new 객체로 생성된것과 test코드에서 생성한 Repository를 서로 연결하기 위해서는 DI 방법을 사용한다. 
1) before
```java
MemberService memberService = new MemberService();
MemoryMemberRepository memberRepository = new MemoryMemberRepository();
```
2) after
```java
@BeforeEach
public void beforeEach(){
   memberRepository = new MemoryMemberRepository();
   memberService = new MemberService(memberRepository); //di 
}
```