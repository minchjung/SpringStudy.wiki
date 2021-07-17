## 자동, 수동 빈의 올바른 실무 기준 
### 자동 기능 
>*  편리함 
>*  계층구조 annotation 지원 
>*  `SOLID`의 `OCP` 와 `DIP` 준수 가능 
>*  많은 task 와 유사한 패턴 존재시 활용도 높음
### 수동 기능 
>* APP의 구성, 동작 부분 명확히 구분 가능
>* easy to go over 
>* BUT, Too much work for many beans 
>* 적은 task 와 공통 처리 가능시 활용도 높음
### 자동 Tip
>* 사용 : Business Logic  
>* package 하위로 자동 등록 vs 수동 등록 <- 고민 필요       
>* Spring DataSource는 의도한 대로 자동 권장 
### 수동 Tip 
>* 사용 : Technical support 
>* 설정 정보에 수동으로 빈 등록시
>* 유지 보수에 굉장한 도움

  
## 빈 생명주기 콜백 
### 생성 vs 초기화 
>* `생성`: 필수 정보를 받아 메모리 할당 
>* `초기화`: 생성된 값 활용해 무거운 동작 수행 
### Bean Event Life Cycle 
>* 컨테이너 생성 ➡️ 빈 생성 ➡️ 의존관계 주입 ➡️ 초기화 콜백 ➡️ 사용 ➡️ 소멸전 콜백 ➡️ 스프링 종료  
### Support for Life Cycle Callback
>* ~~Interface(InitializingBean, DisposableBean)~~
>* 설정 정보 ➡️  초기화, 종료 메서드 지정
>* `@PostConstruct`,  `@PreDestory` 
### `@PostConstruct`,  `@PreDestory`
> * Spring 종속이 아닌 java 표준  
> * Bean Life Cycle을 Spring 컨테이너와 별개로 지정해야 할때 가장 많이 사용  
### Bean Scope 
>* **Single tone**
>* **Prototype** : 초기화 까지 관리
>* **Web** 
>* * `request`: HTTP 요청 마다 생성 관리
>* * `session`: HTTP Session 동일
>* * `application` : `SuvletContext` 와 동일 
>* * `websocket`: 웹 소켓과 동일   

### Single Tone & Prototype Scope Bean 함께 사용 
>* 싱글톤 ➡️  prototype 의존 관계
>* Dependency Lookup (DL) : `ObjectFactory`, `ObjectProvider`
>* `JSR-330 Provider` : 자바 표준 DL
>* `@Look up`
### Scope 관리 실무 tip1 
>* Spring Container 벗어 나지 않는한, 자바 표준 보다 Spring 제공 api를 활용 하자 
>* `request` 의 para를 `Service` 계층까지 연결 시키지 말자.
>* Logger 와 같은 객체를 두어 `Bean scope=request` 로 대체 가능 
### Scope 관리 실무 tip2
>* **빈 지연생성** : 
>* ` ObjectProvider ` 
>*  proxy mode
>* *  `@Scope(value = "request", proxyMode = ScopedProxyMode.TARGET_CLASS)` 
>* * proxy 객체는 `request` 오면 그때 진짜 빈을 요청
>* * `requset scope` 과 무관 하며 싱글톤처럼 동작 
>* 최소 사용을 권장