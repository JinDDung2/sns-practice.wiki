🙇 스프링 시큐리티 적용과 원리 이해 과정

[Spring Security 동작 원리 (1)](https://velog.io/@wlsgur1533/Spring-Security-%EB%8F%99%EC%9E%91-%EC%9B%90%EB%A6%AC1)

[Spring Security 동작 원리 (2)](https://velog.io/@wlsgur1533/Spring-Security-%EB%8F%99%EC%9E%91-%EC%9B%90%EB%A6%AC-2)

[Spring Security + jwt 로그인 기능 (1)](https://velog.io/@wlsgur1533/Spring-Security-jwt-%EB%A1%9C%EA%B7%B8%EC%9D%B8-%EA%B8%B0%EB%8A%A5-1)

[Spring Security + jwt 로그인 기능 (2) - Redis 활용](https://velog.io/@wlsgur1533/Spring-Security-jwt-%EB%A1%9C%EA%B7%B8%EC%9D%B8-%EA%B8%B0%EB%8A%A5-2-Redis-%ED%99%9C%EC%9A%A9)

[@AuthenticationPrincipal에 null이 들어온다?](https://velog.io/@wlsgur1533/AuthenticationPrincipal%EC%97%90-null%EC%9D%B4-%EB%93%A4%EC%96%B4%EC%98%A8%EB%8B%A4)

***

⚒ 세션 스토리지로 Redis 채택 이유

인메모리 데이터베이스 종류는 다양한데 구글에 검색해보면 Redis와 Memcached가 거의 대부분입니다. Redis와 Memcached를 사람들이 유독 선호하는 이유는 무엇일까?

NoSQL은 데이터를 저장하는 방식에 따라 분류 되는데 Redis와 Memcached는 key-value를 저장하는 방식입니다. 즉, Key로 인한 데이터에 빠른 접근 뿐만 아니라, 쓰기 또한 빠릅니다. 특히, 저장할 세션 데이터는 웹 어플리케이션의 매 기능마다 사용되는데도 주로 단순한 연산만 필요로 하기 때문에 다른 데이터베이스에 비하여 오버헤드가 적은 Key-Value Store가 세션 스토리지로 많이 사용되는 것입니다.

Memcached는 문자열만 지원하지만, Redis는 문자열 뿐만 아니라 List, Set 등 다양한 데이터를 지원합니다. 차후에 캐싱도 적용할 예정이기에, 같은 NoSQL을 사용하여 학습에 대한 시간을 줄일려고 하였습니다. 또한, Redis는 디스크에 데이터를 저장하여 데이터를 지속적으로 보존할 수 있다는 점에서 장애 발생시 피해를 최소화 할수도 있습니다.

***

✅ 결과

스프링 시큐리티를 적용하였고, JWT토큰을 통해 AccessToken과 RefreshToken을 발급받아 redis에 저장하였습니다.

[Redis와 MemCacahed](https://velog.io/@wlsgur1533/Redis%EC%99%80-MemCacahed)
