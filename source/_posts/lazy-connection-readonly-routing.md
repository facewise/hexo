---
title: 'readOnly 트랜잭션이 전부 writer DB로 가고 있었다'
date: 2026-10-23 14:27:15
updated: 2026-10-23 14:27:15
category:
  - Java
  - Spring
---

# 사건의 발단

`@Transactional(readOnly = true)`를 붙이면 reader DB로, 아니면 writer DB로 보내는 구성은 많은 프로젝트에서 사용하고 있습니다. 제가 담당하는 프로젝트도 그렇게 되어 있었고, 당연히 잘 동작하는 줄 알았습니다.

그런데 로컬에서 애플리케이션 워밍업 효과를 측정하다가 이상한 점을 발견했습니다. 조회 API를 50번 호출하고 커넥션 풀 지표를 확인해보니 결과가 이랬습니다.

| 커넥션 풀 | 커넥션을 가져간 횟수 |
|---|---|
| writer | **+50** |
| reader | 0 |

분명히 `readOnly = true`가 붙어있는 조회 API인데 **전부 writer로 가고 있었습니다.** 에러도 없고, 라우팅을 검증하는 테스트도 전부 통과하고 있는데 말입니다.

> Spring Boot 4.0.5, Spring Framework 7.0, datasource-micrometer 2.2.1 버전을 기준으로 작성했습니다.


# DB 라우팅 구성

먼저 어떤 구성이었는지 알아보겠습니다. 스프링에서 제공하는 `AbstractRoutingDataSource`를 상속해서, 현재 트랜잭션이 `readOnly`인지 보고 어느 DB의 커넥션을 가져올지 정합니다.

```kotlin
class RoutingDataSource : AbstractRoutingDataSource() {
    override fun determineCurrentLookupKey(): Any {
        val readOnly = TransactionSynchronizationManager
            .isCurrentTransactionReadOnly()
        return if (readOnly) "reader" else "writer"
    }
}
```

하지만 이것만으로는 동작하지 않습니다. 스프링이 트랜잭션을 시작하는 코드를 보면 이유를 알 수 있습니다.

*[AbstractPlatformTransactionManager.java](https://github.com/spring-projects/spring-framework/blob/v7.0.10/spring-tx/src/main/java/org/springframework/transaction/support/AbstractPlatformTransactionManager.java)*
```java
private TransactionStatus startTransaction(...) {
    // ..
    doBegin(transaction, definition);           // 1. 트랜잭션 시작
    // ..
    prepareSynchronization(status, definition); // 2. readOnly 플래그 설정
    // ..
}
```

`isCurrentTransactionReadOnly()`가 읽는 플래그는 `prepareSynchronization()`에서 설정됩니다. 만약 `doBegin()` 안에서 커넥션을 가져온다면 아직 플래그가 없기 때문에 항상 writer가 선택됩니다.

그래서 보통 `LazyConnectionDataSourceProxy`로 한 번 감쌉니다.

```kotlin
@Bean
fun dataSource(routingDataSource: DataSource) =
    LazyConnectionDataSourceProxy(routingDataSource)
```

이 프록시는 `getConnection()`을 호출하면 진짜 커넥션 대신 **가짜 커넥션**을 돌려주고, SQL을 실행하려고 할 때가 되어서야 진짜 커넥션을 가져옵니다. 그때는 이미 플래그가 설정되어 있으므로 reader로 갈 수 있습니다.

여기까지는 많이 알려진 내용이고 우리 프로젝트도 이렇게 되어 있었습니다. 그렇다면 왜 writer로 가고 있었을까요?


# 디버깅

## 누가 커넥션을 가져가는가

설정에는 문제가 없어 보였기 때문에, 진짜 커넥션을 가져가는 순간의 스택을 직접 확인해보기로 했습니다.

JDK 25부터는 JFR에 [메소드 트레이싱](https://openjdk.org/jeps/520) 기능이 추가되어서, 코드를 수정하지 않고도 특정 메소드가 호출될 때의 스택을 기록할 수 있습니다. 진짜 커넥션은 결국 HikariCP에서 나오므로 `HikariDataSource`의 `getConnection()`을 지정했습니다.

```shell
java "-XX:StartFlightRecording:\
method-trace=com.zaxxer.hikari.HikariDataSource::getConnection,\
filename=trace.jfr" -jar app.jar

jfr print --events jdk.MethodTrace --stack-depth 90 trace.jfr
```

조회 API를 3번 호출하니 `getConnection()`도 3번 기록되었습니다. 리플렉션과 프록시 호출을 걷어내고 중요한 부분만 남기면 아래와 같습니다. 위쪽이 나중에 호출된 메소드입니다.

```
AbstractRoutingDataSource.getConnection()                  line: 209
LazyConnectionInvocationHandler.getTargetConnection()      line: 481
LazyConnectionInvocationHandler.invoke()                   line: 438
  ...
DefaultJdbcConnectionInfoExtractor.retrieveUrl()           line: 60
DefaultJdbcConnectionInfoExtractor.extract()               line: 39
DataSourceObservationListener.populateFromConnection()     line: 474
DataSourceObservationListener.handleGetConnectionAfter()   line: 318
  ...
DataSourceConnectionProvider.getConnection()               line: 137
LogicalConnectionManagedImpl.getPhysicalConnection()       line: 126
HibernateJpaDialect.beginTransaction()                     line: 135
JpaTransactionManager.doBegin()                            line: 411
AbstractPlatformTransactionManager.startTransaction()      line: 532
```

SQL을 실행하는 코드는 어디에도 없습니다. **`doBegin()`이 끝나기도 전에 진짜 커넥션을 가져오고 있었습니다.**

이제 이 스택을 아래에서부터 하나씩 따라가보겠습니다.

## 1. HibernateJpaDialect

먼저 `doBegin()`에서 커넥션을 요청하는 부분입니다.

*[HibernateJpaDialect.java](https://github.com/spring-projects/spring-framework/blob/v7.0.10/spring-orm/src/main/java/org/springframework/orm/jpa/vendor/HibernateJpaDialect.java)*
```java
if (isolationLevelNeeded || definition.isReadOnly()) {
    // ..
    preparedCon = session.getJdbcCoordinator()
        .getLogicalConnection().getPhysicalConnection();
    previousIsolationLevel = DataSourceUtils
        .prepareConnectionForTransaction(preparedCon, definition);
}
```

트랜잭션이 `readOnly`이면 커넥션에 `setReadOnly(true)`를 호출하기 위해 커넥션을 미리 가져옵니다. 공교롭게도 **reader로 가야 하는 트랜잭션이 바로 이 조건에 걸립니다.**

하지만 이것만으로는 문제가 되지 않습니다. 이름은 `getPhysicalConnection()`이지만 여기서 받는 것은 `LazyConnectionDataSourceProxy`가 준 가짜 커넥션이고, 가짜 커넥션은 `setReadOnly()`의 값을 기억만 해두기 때문입니다.

## 2. DataSourceObservationListener

문제는 그 다음입니다. 스택에 [datasource-micrometer](https://github.com/jdbc-observations/datasource-micrometer)가 등장합니다.

`DataSource`를 프록시로 감싸서 SQL 실행 정보를 트레이싱에 남겨주는 라이브러리로, 몇 달 전에 쿼리를 추적하기 위해 추가했었습니다. 이 라이브러리의 자동 설정이 `LazyConnectionDataSourceProxy`의 바깥쪽을 한 번 더 감싸고 있었습니다.

{% asset_img layers.png %}
*실제로 DataSource가 감싸진 순서*

이 라이브러리는 `getConnection()`이 끝날 때마다 `handleGetConnectionAfter()`를 실행합니다. 여기서 어떤 DB에 접속했는지 기록하려고 접속 정보를 읽습니다.

*[DefaultJdbcConnectionInfoExtractor.java](https://github.com/jdbc-observations/datasource-micrometer/blob/v2.2.1/datasource-micrometer/src/main/java/net/ttddyy/observation/tracing/DefaultJdbcConnectionInfoExtractor.java)*
```java
public JdbcConnectionInfo extract(Connection connection) {
    String jdbcUrl = retrieveUrl(connection);
    // ..
    return this.cache.computeIfAbsent(jdbcUrl, key -> { /* .. */ });
}

protected String retrieveUrl(Connection connection) {
    // ..
    return connection.getMetaData().getURL();
}
```

캐시가 있지만 도움이 되지 않습니다. 캐시의 키가 URL이라서 **캐시를 조회하려면 먼저 커넥션에 URL을 물어봐야 하기 때문입니다.** 즉, 커넥션을 가져올 때마다 `getMetaData()`가 호출됩니다.

## 3. LazyConnectionInvocationHandler

그렇다면 가짜 커넥션은 `getMetaData()`가 호출되면 어떻게 할까요?

*[LazyConnectionDataSourceProxy.java](https://github.com/spring-projects/spring-framework/blob/v7.0.10/spring-jdbc/src/main/java/org/springframework/jdbc/datasource/LazyConnectionDataSourceProxy.java)*
```java
if (!hasTargetConnection()) {
    switch (method.getName()) {
        // ..
        case "setReadOnly" -> {
            this.readOnly = (Boolean) args[0];
            return null;    // 값만 기억하고 끝낸다
        }
        case "setAutoCommit" -> { /* .. */ }
        case "commit", "rollback" -> { /* .. */ }
        // ..
    }
}
// ..
Connection conToUse = getTargetConnection(method); // 진짜 커넥션 획득
return method.invoke(conToUse, args);
```

진짜 커넥션 없이 대답할 수 있는 메소드들이 `switch` 문에 나열되어 있고, **여기에 없는 메소드는 전부 진짜 커넥션을 가져와서 실행합니다.** `getMetaData()`는 이 목록에 없습니다.

가짜 커넥션은 어느 DB로 갈지 아직 정해지지 않은 상태이니 URL을 대답할 수 없는 것이 당연합니다.

> `LazyConnectionDataSourceProxy`의 로그 레벨을 `TRACE`로 설정하면 진짜 커넥션을 가져올 때 `Connecting to database for operation 'getMetaData'`처럼 어떤 메소드 때문이었는지 로그가 남습니다. JDK 25 미만이라면 이 방법으로 확인해볼 수 있습니다.

## 정리

결국 세 가지가 겹쳐서 생긴 문제였습니다.

1. `readOnly` 트랜잭션은 `doBegin()`에서 (가짜) 커넥션을 미리 요청하고
2. datasource-micrometer가 그 커넥션에 바로 `getMetaData()`를 호출하고
3. 가짜 커넥션은 대답을 하기 위해 진짜 커넥션을 가져옵니다.

{% asset_img routing.png %}
*진짜 커넥션을 가져오는 시점이 앞당겨진다*

이 시점은 `readOnly` 플래그가 설정되기 전이므로 항상 writer가 선택됩니다. **관측하려고 넣은 라이브러리가 관측 대상의 동작을 바꿔버린 것입니다.**


# 왜 아무도 몰랐을까

writer는 읽기도 할 수 있기 때문입니다. 조회 결과는 정확하고 에러도 없습니다. 오히려 복제 지연이 없으니 항상 최신 데이터를 읽고 있었을 것입니다.

라우팅을 검증하는 테스트도 있었습니다. 하지만 그 테스트는 `RoutingDataSource`와 `LazyConnectionDataSourceProxy`를 직접 조립해서 검증하고 있었습니다. 실제로는 그 바깥을 감싸는 프록시가 하나 더 있었는데 테스트에는 없었던 것입니다.


# 해결

처음에는 datasource-micrometer의 프록시를 `LazyConnectionDataSourceProxy` 안쪽으로 옮기는 방법을 생각했습니다. 그러면 진짜 커넥션을 가져올 때만 URL을 읽게 되니 순서 문제가 사라집니다.

하지만 프록시의 위치가 바뀌면 커넥션 span이 시작되는 시점과 부모 관계까지 다시 검증해야 했습니다. 코드를 보면 커넥션을 직접 건드리는 곳은 `extract()`를 호출하는 한 군데뿐이었고, 마침 `JdbcConnectionInfoExtractor`는 빈으로 등록하면 교체할 수 있게 되어 있어서 이쪽을 선택했습니다.

## 첫 번째 시도

가짜 커넥션은 `ConnectionProxy` 인터페이스를 구현하고 있습니다. 그래서 타입을 확인해서 가짜 커넥션이면 건드리지 않도록 했습니다.

```kotlin
if (connection is ConnectionProxy) {
    return JdbcConnectionInfoExtractor.EMPTY_RESULT
}
```

그런데 테스트를 돌려보니 **여전히 writer에서 커넥션을 가져오고 있었습니다.**

스택을 다시 보면 이유를 알 수 있습니다. `extract()`에 전달되는 커넥션은 가짜 커넥션 그 자체가 아니라 datasource-micrometer가 내부적으로 사용하는 datasource-proxy가 **한 번 더 감싼 커넥션**이었습니다. 바깥쪽 프록시는 `ConnectionProxy`가 아니기 때문에 `is`로는 항상 `false`가 됩니다.

## 두 번째 시도

JDBC에는 이런 상황을 위한 표준 메소드인 `isWrapperFor()`가 있습니다. datasource-proxy는 이 호출을 안쪽 커넥션으로 그대로 전달합니다. 그리고 `LazyConnectionInvocationHandler`의 코드를 다시 보면 `isWrapperFor()`는 진짜 커넥션 없이 대답할 수 있는 메소드입니다.

```java
case "isWrapperFor" -> {
    if (((Class<?>) args[0]).isInstance(proxy)) {
        return true;
    }
}
```

최종적으로 아래와 같이 작성했습니다.

```kotlin
@Component
class LazyConnectionSafeInfoExtractor : JdbcConnectionInfoExtractor {
    private val delegate = DefaultJdbcConnectionInfoExtractor()

    override fun extract(connection: Connection): JdbcConnectionInfo =
        if (connection.isWrapperFor(ConnectionProxy::class.java)) {
            JdbcConnectionInfoExtractor.EMPTY_RESULT
        } else {
            delegate.extract(connection)
        }
}
```

대신 트레이싱에서 DB의 주소 정보는 빠지게 됩니다. 쿼리와 실행 시간은 그대로 남기 때문에 감수하기로 했습니다.

> datasource-micrometer 2.3.0부터는 `extract()`가 `DataSource`도 함께 받도록 변경되었으니 버전을 확인해야 합니다.

## 테스트

이번에는 프록시를 직접 조립하지 않고, 실제와 똑같이 자동 설정이 감싸도록 두고 테스트를 작성했습니다.

```kotlin
it("readOnly 트랜잭션은 reader에서 커넥션을 가져온다") {
    inTransaction(readOnly = true) { executeQuery() }

    reader.acquired shouldBe 1
    writer.acquired shouldBe 0
}
```

기본 extractor를 사용하면 writer에서 커넥션을 가져온다는 것도 테스트로 남겨서 문제가 재현되는 것을 확인했습니다. 첫 번째 시도가 틀렸다는 것을 바로 알 수 있었던 것도 이 테스트 덕분이었습니다.


# 결과

커넥션을 가져온 횟수를 비교해보았습니다.

| | writer | reader |
|---|---|---|
| 수정 전 (로컬) | 1,285 | 5 |
| 수정 후 (개발 환경) | 23 | 1,759 |

측정한 환경과 요청이 달라서 횟수 자체를 비교하는 것은 의미가 없지만, 어느 쪽으로 가는지는 확실하게 뒤집힌 것을 확인할 수 있습니다.

## 주의사항

라우팅만 고치고 바로 배포하면 안 됩니다. **그동안 전부 writer로 갔다는 것은 복제 지연을 겪어보지 않은 코드가 있다는 뜻입니다.**

예를 들어 데이터를 저장하고 바로 다시 조회하는 코드가 reader로 가게 되면 방금 저장한 데이터가 없을 수 있습니다. 그 결과를 캐시에 넣는 코드라면 복제가 끝난 뒤에도 옛날 값이 계속 남게 됩니다.

그래서 토큰이나 권한 확인, 결제 직후의 재조회, 캐시를 다시 채우는 조회처럼 지연에 민감한 읽기는 찾아서 writer를 보도록 고정했습니다. 라우팅을 고치는 것은 클래스 하나로 끝났지만, 이 작업까지 합치니 수정한 파일이 37개가 되었습니다.


# 소견

`getMetaData().getURL()`은 아무리 봐도 문제가 없어 보이는 한 줄입니다. datasource-micrometer도, `LazyConnectionDataSourceProxy`도 각자의 코드만 보면 잘못한 것이 없습니다. 둘을 같이 사용했을 때만 문제가 생기기 때문에 설정 파일만 봐서는 찾기 어려웠을 것 같습니다.

로그나 트레이싱을 추가하는 라이브러리는 기존 동작에 영향을 주지 않을 것이라고 생각하기 쉽습니다. 하지만 `DataSource`처럼 여러 겹으로 감싸진 객체에서는 값을 읽기만 하는 호출도 동작을 바꿀 수 있다는 것을 알게 되었습니다.

reader를 분리해서 사용하고 있다면 `DataSource`를 감싸는 라이브러리를 추가한 뒤에 reader의 커넥션이 실제로 사용되고 있는지 한 번쯤 확인해보는 것이 좋을 것 같습니다.
