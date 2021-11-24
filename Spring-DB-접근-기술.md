## H2의 경우
```java
$ chmod 755 h2.sh
$ ./h2.sh
$ home/[user-name]/test.mv.db 확인<<
```

## JDBC Connection
`build.gradle`에 JDBC Driver를 구성해서 DB를 연결할 수 있도록 라이브러리를 추가한다. 그리고 `spring.properties` 에 h2 접근정보를 추가한다. 

JDBC의 경우 Spring이랑 같이 쓸 경우 `DataSourceUtils.getConnection(dataSource)에` DataSource를 주입받게된다. 주입 받은 후 DB와 커넥션을 연결시켜줄때 소켓이 열리는데 DataSource에서 연결정보를 얻어오게 된다. 

JDBC를 쓸때는 `prepareStatement`를 사용한다. 

- 아래와 같이 Connection을 유지하는것이 좋다. 이유는 여러가진데, 트랜잭션이 걸리게 되면 한방향에서 연결지점이 생겨야 하는데 여러 지점에서 연결지점이 생기면 Error 가 뜰 수도있다. 
```java
private Connection getConnection() {

        return DataSourceUtils.getConnection(dataSource);
    }
```

물론 열었으면 마찬가지로 닫아야 한다. 아래와 같이 닫는다.
```java
private void close(Connection conn) throws SQLException {
        DataSourceUtils.releaseConnection(conn, dataSource);
    }
```