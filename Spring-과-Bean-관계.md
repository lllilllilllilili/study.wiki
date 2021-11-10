Spring Container가 Bean을 관리하는것 까지는 이해가 되는데 어떻게 관리하고 있을까? 어디에 명시를 해두고 있는것일까? 

```java
private final MemberService memberService = new MemberService(); //이렇게 쓰지 말고 
```

Bean으로 등록해서 쓰자. 

가장 먼저 하는것은 @AutoWired 를 사용한다. 그러면 Spring Container 에서 들고와서 사용한다. 그렇게 만들어주기 위해서는 Spring이 알아먹게끔 유도해야 한다. 표시를 해둬야 한다. @Service 를 달아준다. or @Repository (목적에 맞게 달아준다.)
정리해보면 Spring이 Controller든 Service든 생성할 때 해당 클래스를 컨테이너에 등록하면서 생성자를 호출하는데 @Autowired가 존재하면 필요한 객체를 Spring Container에 찾아서 넣어주게 됩니다. 이런걸 `Component-Scan` 이라고 한다.

Spring이 올라올 때 Spring과 관련된 Annotaion이 있으면 Spring Container에 등록을 해두게 된다. @Autowired는 연결관계를 표현한다. Component 걸려 있는것을 DI로 주입해서 서로 연결관계에 있는것끼리 호출하여 편리하게 사용할 수 있게 됩니다 ~_~ 

@Component 가 적용되는 범위는 어디까지인가?
SpringApplication.java 파일이 존재할텐데 이 패키지를 포함하고 있는것은 전부 스캔해서 Spring Container에 모두 등록해준다. 설정해주면 가능하지만, 기본적으로 Component-Scan의 범위는 해당되지 않는다. 또, 스프링은 스프링 컨테이너에 스프링 빈을 등록할 때 싱글톤으로 등록한다. 

Java Code로 Bean 짜는 방법도 있다
SpringConfig 파일을 생성해서 @Bean을 등록해서 만들 수 있다. 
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
```

