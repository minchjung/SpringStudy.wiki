
## 기능1 : Program 페이지 조회 [GET Method, Request parameter None ]  
</br>  
</br>  

### 기능1 Overview 
Request GET 방식으로 요청이 들어올때, parameter 값 설정 없이 들어 오게 된다면,   
Controller 에서 ProgramViewService 의 Program 을 Paging하는 기능을 호출한다.    
이때, ProgramViewDto 객체로 부터 데이터를 전달 받아 Response 하게 된다.   

ProgramViewService 는 해당 Repository로 부터  
Program 정보를 조회 하는 기능을 호출하여,  
ProgramViewDto를 Page객체 와 함께 return 하는 기능을 수행한다.  

Repository 는 QuerydslRepositorySupport를 활용해 DB 쿼리를 작성하는데,  
이는 ProgramCustomRepositoryImpl 에 구현되어 있다.   
구현체에서 ProgramViewDto 객체를 Projection.constructor를 통해 생성하고,  
Controller 에서부터 넘어오는 Page 객체의 타입형태로 설정해 최종 return 한다.   
결국, Repository 에서 return 되는 Page 객체가 Service로 연결되어 Controller 에서 최종 Response 된다.
</br>  


### Program Controller - pageBy(pageable) 
```java

@RestController //Request Controller Bean
@RequestMapping(value = "/api/programs") //Request Mapping
@RequiredArgsConstructor // final fields Constructor Injection 
public class ProgramController {
    // 생성자 DI 
    private final ProgramViewService programViewService;
    private final ProgramSaveService programSaveService;

    @GetMapping //api/programs Request
    public ResponseEntity<Page<ProgramViewDto>> pageBy( //1. page default 속성 설정 
            @PageableDefault(sort = "id", direction = Sort.Direction.DESC)
                    Pageable pageable) {
        return ResponseEntity.ok(this.programViewService.pageBy(pageable)); 
        //2. viewService pageBy -> 3. Repository DB 조회 -> ProgramViewDto 설정 
        //4. return Page 
    }
```
1. Page 객체의 page default 속성값 설정 (parameter)
2. ProgramViewService 의  pageBy 호출
3. Repository 에서 DB 조회 후 -> ProgramViewDto 설정
4. Page[ProgramViewDto] 객체 형태로 최종 Response  
  
</br>  

### ProgramViewService - pageBy(pageable) 
```java
@Service // Service Bean 
@RequiredArgsConstructor //final field Constructor Injection 
@Transactional(readOnly = true) // DB Read Only 
public class ProgramViewService {
    // 생성자 DI
    private final ProgramRepository programRepository;
        ...
        ...
    // Controller 로 부터 실행 
    public Page<ProgramViewDto> pageBy(Pageable pageable) {
        return programRepository.findBy(pageable); 
        // 1. ProgramRepository.findBy(pageable) 실행   
        // 2. Page[ProgramViewDto] return   
    }
```
1. ProgramRepository.findBy(pageable) 수행   
2. Page[ProgramViewDto] return   
  
</br>  


### ProgramRepository - findBy(pageable) 
```java
import static com.github.homework.program.domain.QProgram.program;
import static com.github.homework.theme.domain.QTheme.theme;

public class ProgramCustomRepositoryImpl extends QuerydslRepositorySupport implements ProgramCustomRepository {

    //상속받은 QuerydslRepositorySupport 와 JpaRepository 를 활용한 DB Query 
    public ProgramCustomRepositoryImpl() {
        super(Program.class); // 해당 Entity domain Class 설정 
    }

    @Override
    public Page<ProgramViewDto> findBy(Pageable pageable) {
        // 1. DB조회 ->
        JPQLQuery<ProgramViewDto> query = Objects.requireNonNull(getQuerydsl()) 
                .applyPagination(pageable, from(program) // import static class Program 으로 부터  
                        .innerJoin(program.theme, theme) // import static class Theme 과 Join
                ).select(Projections.constructor(ProgramViewDto.class, 
                        program.id, // ProgramViewDto DI
                        program.name
                ));
                // -> ProgramViewDto 생성 

        return PageableExecutionUtils.getPage(query.fetch(), pageable, query::fetchCount); // query fetch -> page 생성 -> return 
    // 2. return Page[ProgramViewDto] <- ServiceView return 값과 연결  
    }
}
```
1. DB조회 후 ProgramViewDto 생성해, Page 객체로 설정  
2. return Page[ProgramViewDto] <- ServiceView return 값과 연결  
</br>  
</br>  


 
______________________________

## 기능2 : Program 단건 조회 [GET Method, Request (parameter id)  ]  
</br>  
</br>  


### 기능2 Overview 
Request GET 방식에서, parameter 값으로 id가 들어 오게 된다면,   
Controller 에서 ProgramViewService 의 getBy() 함수를 호출하여  
id에 해당하는 Program의 세부 사항을 얻는다. 이때, 그 세부 항목들의 Data를       
ProgramViewDetailDto 객체로 넘겨 받게 되고,  
넘어온 ProgramViewDetailDto가 최종 Response 되게 된다.     
그러나, id 가 존재 하지 않으면 notfound 설정된 Error를 Response 하게 된다.   

DB와 동기화된 Repository 에서 findeById() 함수를 호출해, 해당 Id를 가지는 Program을 return 받는다.  
return 받은 Program 의 모든 field 항목들을 getter 로 불러와 ProgramViewDetailDto 객체를 생성하고,  
호출한 ProgramViewService로 return 하게된다.  
결국, ProgramViewService의 기능 수행 결과는 Repository에서 찾은 program의 정보를  
ProgramViewDetailDto 객체로 넘겨 받게되며, Controller 에서 이를 최종 Response 하게 된다.  
</br>  

### Program Controller - getBy(id) 
```java
    @GetMapping("/{id}") //api/programs/id Request
    public ResponseEntity<ProgramViewDetailDto> getBy(@PathVariable Long id) {
        Optional<ProgramViewDetailDto> programViewDto = this.programViewService.getBy(id); //1. programViewService getBy(id)호출
        return programViewDto.map(ResponseEntity::ok).orElseGet(() -> ResponseEntity.notFound().build());
    }//2. OK -> return Response [ProgramViewDetailDto] 
    //3. id 없을시 Error -> notFound 수행 

```
1. ProgramViewService 의  getBy(id) 호출
2. Repository 에서 DB 조회 후 -> ProgramViewDto 설정
3. Page[ProgramViewDto] 객체 형태로 최종 Response  
  
</br>  

### ProgramViewService - getBy(id) 

```java
// Repository [JPARepository]객체의 내장 함수 findBy-- 중 findById(pk) 실행 
// id 없으면 Error 설정값 return  
    public Optional<ProgramViewDetailDto> getBy(Long id) {
// id 찾으면 domain 객체인 Program 값 return 
        return programRepository.findById(id).map(program -> new ProgramViewDetailDto( 
                program.getId(), // program getter로 ProgramViewDetailDto 객체 생성 
                program.getName(),
                program.getIntroduction(),
                program.getIntroductionDetail(),
                program.getRegion()));
    }

```
### ProgramRepository - findByID(id) 
```java
// JpaRepository와 ProgramCustomRepository를 상속 받는다. 
// ProgramCustomRepository는 QuerydslRepositorySupport를 상속받는 구현체와 연결 되있다.  
public interface ProgramRepository extends JpaRepository<Program, Long>, ProgramCustomRepository {
}
```
1. ProgramViewService getBy (id) 수행
2. Repository findById (id) 호출 <- 상속 받은 JpaRepository 내장 함수
3. Repository 에서 id가 없다면 설정한 notFound Error return 
4. id가 있어 찾았다면 -> 해당 program 객체 return 
5. program 객체 getter로 ProgramViewDetialDto 생성 
6. 생성한 ProgramViewDetailDto return   
</br>  

