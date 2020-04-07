# Redis란?
NoSQL의 일종으로서 비 관계형 데이터베이스입니다. 즉 키-벨류 스토리지 형태로 띄어 있으며 데이터를 효율적으로 빨리 처리합니다.

### Redis의 성능
* In-Memory Data Structure Store 형태 때문에 RDBMS보다 몇 십배, 많게는 몇 백배 빠르다고 합니다.
	* 데이터의 분산처리나, 빠른 쓰기 및 데이터의 안정성이 필요할 때 사용됩니다.
* Memcached와 달리, 메모리 및 **Disk**에도 저장 되기 때문에 서버 장애가 일어나 데이터가 유실 되도 백업이 가능한 구조로 되어있어 데이터 복구가 가능합니다.
* 저장소 메모리 재사용이 없고, 명시적으로만 데이터 제거가 가능합니다.
* 따로 쿼리문을 작성할 필요가 없고, String, Set, Sorted Set, Hashes, List 데이터 타입을 지원합니다.

### Redis가 주목받고 있는 이유
1. 데이터 저장소로 가장 입/출력 속도가 빠른 메모리를 채택했습니다.
2. 단순한 구조의 데이터 모델인 Key-Value 방식을 통해 빠른 속도를 보방합니다.
3. 캐시 및 데이터 스토어에 유리합니다.
4. 다양한 API를 지원합니다.

### Redis Disk 저장 방식
* Sanpshotting 방식
	* 순간적으로 메모리에 있는걸 디스크에 옯겨 담는 방식
	* SAVE
		* blocking 방식으로 redis의 모든 동작을 멈추고 snapshot을 디스크에 저장합니다.
	* BSAVE
		* non-blocking 방식으로 별도의 process를 띄운 후 디스크에 저장합니다. 이때 별도로 프로세스를 띄었기 때문에 redis는 실행 되고 있습니다.
* AOF 방식
	* log파일에 기록하는 형태입니다.
	* 항상 현재 시점까지의 로그를 기록할 수 있습니다.
	* log write 속도가 빠르며 서버가 꺼지더라도 데이터 유실이 발생하지 않습니다.
	* 모든 log에 대해서 남기기 때문에 데이터 양이 RDB 방식에 비해 과대하게 크고 복구시 write/update 작업을 해야하기 때문에 재실행 속도가 느립니다.

### Redis를 사용하는 경우
1. session 관리 할때
	* 이유는?
		* 일반 HttpSession으로 다중 모듈화의 인증/인가를 처리하려면 설정이 복잡해 집니다. -> 즉 WAS 설정이 어렵습니다.
		* Redis를 사용하면 모든 모듈들이 Redis 스토리지만 바라보고 있기 때문에 의존도가 낮아집니다.
		* 또한 실수도 줄어들고 디버깅 및 테스트도 가능하기 때문에 여러가지 장점이 있습니다.
		* 다른 어플리케이션끼리도 session을 공유할 경우 이점이 많을 수 있다.

### Redis를 사용할 때 주의할점
* 보통 Redis는 한대만 두지 않고 여러대로 두어 이중화로 서비스를 진행합니다.
	* 한대만 두었을 경우 그 한대가 죽으면 서비스 전체가 멈추는 상황이 발생할겁니다.
	* 따라서 Redis Clustering을 통해 노드들을 여러대 배치하여 이런 상황을 막으면 좋을 것 같습니다.

### Redis와 Spring Boot 간단한 연결
* gradle에 의존 라이브러리 추가

```
    implementation 'org.springframework.boot:spring-boot-starter-data-redis'
    implementation 'org.springframework.session:spring-session-data-redis'
```

* application.yml 에 redis 기본 환경 세팅 설정

```
spring:
		redis:
			host: localhost
			port: 6379
		session:
			store-type: redis // http session 데이터를 위한 저장소를 redis로 하겠다는 의미.
```

3. Redis 설정 클래스 생성

```java
@Configuration
public class RedisConfig {

    @Value("${spring.redis.host}")
    private String redisHost;

    @Value("${spring.redis.port}")
    private int redisPort;

   // 간단히 작동만 할 수 있게 설정만 해놓은 RedisConnectionFactory 빈입니다. 추후 적절히 설정값을 넣어 튜닝이 필요합니다.
    @Bean
    public RedisConnectionFactory redisConnectionFactory() {
        RedisStandaloneConfiguration redisStandaloneConfiguration = new RedisStandaloneConfiguration();
        redisStandaloneConfiguration.setHostName(redisHost);
        redisStandaloneConfiguration.setPort(redisPort);

        return new LettuceConnectionFactory(redisStandaloneConfiguration);
    }
}
```

4. Redis에 세션 키가 들어왔는지 확인
	* spring boot에서는 session expired가 30분이 기본 세팅
# Redis란?
NoSQL의 일종으로서 비 관계형 데이터베이스입니다. 즉 키-벨류 스토리지 형태로 띄어 있으며 데이터를 효율적으로 빨리 처리합니다.

### Redis의 성능
* In-Memory Data Structure Store 형태 때문에 RDBMS보다 몇 십배, 많게는 몇 백배 빠르다고 합니다.
	* 데이터의 분산처리나, 빠른 쓰기 및 데이터의 안정성이 필요할 때 사용됩니다.
* Memcached와 달리, 메모리 및 **Disk**에도 저장 되기 때문에 서버 장애가 일어나 데이터가 유실 되도 백업이 가능한 구조로 되어있어 데이터 복구가 가능합니다.
* 저장소 메모리 재사용이 없고, 명시적으로만 데이터 제거가 가능합니다.
* 따로 쿼리문을 작성할 필요가 없고, String, Set, Sorted Set, Hashes, List 데이터 타입을 지원합니다.

### Redis가 주목받고 있는 이유
1. 데이터 저장소로 가장 입/출력 속도가 빠른 메모리를 채택했습니다.
2. 단순한 구조의 데이터 모델인 Key-Value 방식을 통해 빠른 속도를 보방합니다.
3. 캐시 및 데이터 스토어에 유리합니다.
4. 다양한 API를 지원합니다.

### Redis Disk 저장 방식
* Sanpshotting 방식
	* 순간적으로 메모리에 있는걸 디스크에 옯겨 담는 방식
	* SAVE
		* blocking 방식으로 redis의 모든 동작을 멈추고 snapshot을 디스크에 저장합니다.
	* BSAVE
		* non-blocking 방식으로 별도의 process를 띄운 후 디스크에 저장합니다. 이때 별도로 프로세스를 띄었기 때문에 redis는 실행 되고 있습니다.
* AOF 방식
	* log파일에 기록하는 형태입니다.
	* 항상 현재 시점까지의 로그를 기록할 수 있습니다.
	* log write 속도가 빠르며 서버가 꺼지더라도 데이터 유실이 발생하지 않습니다.
	* 모든 log에 대해서 남기기 때문에 데이터 양이 RDB 방식에 비해 과대하게 크고 복구시 write/update 작업을 해야하기 때문에 재실행 속도가 느립니다.

### Redis를 사용하는 경우
1. session 관리 할때
	* 이유는?
		* 일반 HttpSession으로 다중 모듈화의 인증/인가를 처리하려면 설정이 복잡해 집니다. -> 즉 WAS 설정이 어렵습니다.
		* Redis를 사용하면 모든 모듈들이 Redis 스토리지만 바라보고 있기 때문에 의존도가 낮아집니다.
		* 또한 실수도 줄어들고 디버깅 및 테스트도 가능하기 때문에 여러가지 장점이 있습니다.
		* 다른 어플리케이션끼리도 session을 공유할 경우 이점이 많을 수 있다.

### Redis를 사용할 때 주의할점
* 보통 Redis는 한대만 두지 않고 여러대로 두어 이중화로 서비스를 진행합니다.
	* 한대만 두었을 경우 그 한대가 죽으면 서비스 전체가 멈추는 상황이 발생할겁니다.
	* 따라서 Redis Clustering을 통해 노드들을 여러대 배치하여 이런 상황을 막으면 좋을 것 같습니다.

### Redis와 Spring Boot 간단한 연결
* gradle에 의존 라이브러리 추가

```
    implementation 'org.springframework.boot:spring-boot-starter-data-redis'
    implementation 'org.springframework.session:spring-session-data-redis'
```

* application.yml 에 redis 기본 환경 세팅 설정

```
spring:
		redis:
			host: localhost
			port: 6379
		session:
			store-type: redis // http session 데이터를 위한 저장소를 redis로 하겠다는 의미.
```

3. Redis 설정 클래스 생성

```java
@Configuration
public class RedisConfig {

    @Value("${spring.redis.host}")
    private String redisHost;

    @Value("${spring.redis.port}")
    private int redisPort;

   // 간단히 작동만 할 수 있게 설정만 해놓은 RedisConnectionFactory 빈입니다. 추후 적절히 설정값을 넣어 튜닝이 필요합니다.
    @Bean
    public RedisConnectionFactory redisConnectionFactory() {
        RedisStandaloneConfiguration redisStandaloneConfiguration = new RedisStandaloneConfiguration();
        redisStandaloneConfiguration.setHostName(redisHost);
        redisStandaloneConfiguration.setPort(redisPort);

        return new LettuceConnectionFactory(redisStandaloneConfiguration);
    }
}
```

4. Redis에 세션 키가 들어왔는지 확인
	* spring boot에서는 session expired 디폴트 30분
```
127.0.0.1:6379> keys*
(error) ERR unknown command `keys*`, with args beginning with: 
127.0.0.1:6379> keys *
1) "spring:session:sessions:expires:ec6c67fa-4554-4591-8c7e-5573dd8caca9"
2) "spring:session:expirations:1586274060000"
3) "spring:session:sessions:ec6c67fa-4554-4591-8c7e-5573dd8caca9"
```

5. docker로 따로 redis를 띄어 관리(해도 되고 안해도 되고)

5. docker로 따로 redis를 띄어 관리(해도 되고 안해도 되고)