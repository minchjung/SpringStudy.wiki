## Overview  
Program 을 이름으로 조회하여 가져 오는 기능을 추가 한다.   
1. `Controller` : `GetMapping`을 추가해 `Request`로 부터  조회 할 이름을 mapping  
2. `Service` : 이에 맞는 기능을 구현해 줄 함수를 추가  
3. `Repository` : 이름으로 DB를 조회 하기 위한 쿼리문 추가    
## Controller 

```java
    @GetMapping("/{name}")
    public ResponseEntity<List<ProgramViewDetailDto>> getByName(@PathVariable String name) throws ProgramNotFoundException {
        return ResponseEntity.ok(this.programViewService.getByName(name));
    }

```
`Program` 을 `name`으로 조회하기 위해   
`@GetMapping` `@PathVariable` 형태로 mapping 하여 `name`을 받아오고,     
서비스에 새로운 조회 기능인 `getByName`을 추가 해주었다.    

문제점은 `name`으로 program을 찾지 못하는     
예외 케이스가 `try` `catch`로 묶여지지 않아    
`throw exception` 으로 처리 되었다.   
해당 프로그램이 존재 할때와 않을때의 2가지 case에서만 발생하는     
예외가 아니기 때문에 다른 error 나 예외 발생시 문제점이 발생 할 수 있다.   
   

## Service 
```java
@Service
@RequiredArgsConstructor
@Transactional(readOnly = true)
public class ProgramViewService {

    private final ProgramRepository programRepository;
         ..
         ..
         .. 

    public List<ProgramViewDetailDto> getByName(String name) {
        return programRepository.findByName(name);
    }
}
```
`Controller` 에서 Mapping된 결과로 `Service` 호출 시,    
해당 기능을 구현하기 위해 `getByName` 함수를 추가 해주었고,  
`Repository`에서 `findByName`을 실행 해주도록 설정하였다.  

중복 이름이 여러개 있을 수 있기 때문에 (Unique 설정이 아니기 때문에)   
List 형태로 return 타입을 설정하고, id 조회와 유사하게   
`ProgramViewDetailDto` 객체로 부터 Data를 전달 받도록 했다.  

### Repository  
```java 
public class ProgramCustomRepositoryImpl extends QuerydslRepositorySupport implements ProgramCustomRepository {

    private final JPAQueryFactory jpaQueryFactory;

    public ProgramCustomRepositoryImpl(JPAQueryFactory jpaQueryFactory) {
        super(Program.class);
        this.jpaQueryFactory = jpaQueryFactory;
    }
     ..
     .. 
     ..

    @Override
    public List<ProgramViewDetailDto> findByName(String name) {
        return jpaQueryFactory
                    .select(new QProgramViewDetailDto(
                            program.id,
                            program.name,
                            program.introduction,
                            program.introductionDetail,
                            program.region,
                            program.theme.name
                    ))
                    .from(program)
                    .join(program.theme, theme)
                    .where(program.name.eq(name))
                    .fetch();
        }
}

``` 
`JPAQueryFactory` 를 활용해 `이름(name)`으로 DB를 조회하는 쿼리문을 작성 하였다.  
이때, `Configuration`에서 `@Bean`등록되 있는 `JPAQueryFactory`를   
생성자 Dependency-Inejection 으로 설정 하고,     
select 이하 쿼리문을 작성해 주었다 (<- `Querydsl` )     
Querydsl의 Q객체로 `DTO`를 `new` 하기 위하여 아래와 같이 `@QueryProjection`을 추가 해주었다.   
```java
@QueryProjection
public ProgramViewDetailDto(Long id, String name, String...){ 

```
