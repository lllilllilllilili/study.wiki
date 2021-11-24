으아아아 

## JPA
JPA를 왜 쓸까? 기존에 Jdbc 썼을 때는 코드 양이 엄청 많았다. 그래서 JdbcTemplate를 사용하였다. 그럼에도 불구하고 Query는 직접 짜야했다. Jpa는 스스로 알아서 한다. 😱

이 말은 개발생산성을 높히는데 일조할 수 있다. 

SQL과 데이터 중심의 설계에서 객체중심의 설계로 패러다임을 전환할 수 있다. 시야를 바꿀 수 있다로 정리해볼 수 있겠다. 

JPA는 인터페이스고 사실 구현체는 Hibernate 같은것들이 있다. ORM 기술인데 매핑 역할을 수행한다. 
```java 
package hello.hellospring.domain;

import javax.persistence.Entity;

@Entity //이제 이 Member class는 JPA가 관리한다. 
public class Member {
    private Long id;
    private String name;

    public Long getId() {
        return id;
    }

    public void setId(Long id) {
        this.id = id;
    }

    public String getName() {
        return name;
    }

    public void setName(String name) {
        this.name = name;
    }
}

```

## EntityManager  
EntityManager를 통해 테이블과 매핑된 엔티티를 실제로 사용하게 됩니다. ( CRUD ), JPA를 쓸려면 EntityManger 를 주입받아서 써야 한다. 
```java
private final EntityManager em;
```

조회, 업데이트, 딜리트는 굳이 안짜도 된다. 자동으로 된다. jpasql 이런것도 있다. JPA를 불러다 쓰는 Service 레이어에서 @Transactional 이 필요하다. JPA는 모든 데이터 변경이 트랜잭션 안에서 실행되어야 함 

Hibernate 구현체가 사용됨 아래 예처럼
```java
Hibernate: select member0_.id as id1_0_, member0_.name as name2_0_ from member member0_ where member0_.name=?
memberRepository
Hibernate: insert into member (id, name) values (null, ?)
```

특히, test 코드에서 @Transactional 쓰고 @Commit 같이 쓰면 해당 데이터가 인입되어 저장되는것 까지 확인할 수 있다. 