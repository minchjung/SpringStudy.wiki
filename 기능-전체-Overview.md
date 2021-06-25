## 1. 페이지 조회 기능 [GET Method]
*  **Controller**   
Request GET 방식의 Page 요청 시, Controller mapping 정보에 따라  
ProgramViewService pageBy 함수를 호출한다.   
이때, ProgramViewDto 객체의 Data 내용을   
Page 리스트 형태로 최종 Response 하게 된다.   
Response 처리는 Spring에서 제공하는 ResponseEntity를 활용하며,   
이는 HttpResponse 객체를 상속받아 응답 요청을 수행해 준다.   
Page 리스트 타입으로 DTO(ProgramViewDto)를 설정하게 되면,   
해당 내용이 ResponseEntity body 내용으로 전달돼 반영된다.    

*  **ProgramViewService**   
ProgramRepository로부터 Program 정보를 조회하는 기능을 호출하여,   
ProgramViewDto를 생성하고, 이를 Pageable의 타입 형태로 return 한다.  

*  **ProgramRepository**   
Repository는 JPQLQuery 와 querydsl를 함께 사용해   
DB 조회를 하는데, QuerydslRepositorySupport 와 JpaRepository를   
각각 상속, 구현해 기능을 수행한다.   
이는 ProgramCustomRepositoryImpl 구현체에서 다음과 같이 구체화 되있다.  
ProgramViewDto 객체를 Projection.constructor를 통해 생성하고, Controller 에서부터   
Page 요청사항이 담긴 내용 (없을 시, Default) + 전체 데이터 수를   
Page Contents로 구성해 준다.   
조회문은 Select 로서 Program의 id 와 name을 가져오고  
이 내용을 Dto 데이터로 전달해 최종 Page 컬렉션을 return 한다.  

## 2. 단건 조회 기능 [GET Method]
* **Controller**  
Request GET 방식에서, parameter 값으로 id가 넘어오면,   
Controller에서 ProgramViewService의 getBy() 함수를 호출해   
id에 해당하는 Program의 세부 사항을 얻는다.  
이때, 그 세부 항목들의 Data를 ProgramViewDetailDto 객체로 넘겨 받고,  
넘어온 ProgramViewDetailDto의 내용이 ResponseEntity에 반영되어   
최종 Response 되게 된다.   
그러나, id 가 존재하지 않으면 notFound Error를 Response 하게 된다.  

* **ProgramViewService**   
서비스에서 ProgramRepository의 findById 함수를 호출해,   
해당 프로그램의 내용을 ProgramViewDetailDto로 전달해 return 해준다.   
그와 동시에 ProgramRepository에 요청 Program 객체를 저장한다.  

* **ProgramRepository**   
JpaRepository를 상속받아 findById라는 내장 함수를 호출하면  
DB 와 동기화된 Repository를 조회해 해당 Program을 반환한다.

## 3. 저장 기능 [Request POST Method]
* **Controller**   
Request Post 방식으로, Json 데이터가 넘어오게 되면,  
ProgramSaveDto에 Json mapping field값들의 유효성을 Check를 하고,   
Null 값이 존재하게 되면 NotValidException의 error를 build해 Response 한다.  
유효성 통과 시 ProgramSaveService의 saveProgram을 통해 Program 정보를 저장하고,  
SimpleResponse 객체를 통해 성공 값을 Response 해준다.  

* **ProgramSaveService**   
유효성 통과 시, ProgramSaveDto에 Json 데이터 값들이 설정되며,  
이 값을 불러와, 새로운 Program 객체를 생성한다.   

* **ThemeService**  
Program 저장 요청 시 ProgramSaveService 내에서  
getOrSaveTheme 함수로 그 기능이 수행된다.  
ThemeRepository에서 Theme의 이름을 조회해, 이미 존재하면   
해당 theme 객체를 받아오고, 존재하지 않는다면 새로운 theme을 저장한다.   

* **ProgramRepository**, **ThemeRepository**   
JpaRepository의 내장 함수 save()를 활용해 해당 Repository에 저장한다.   
또한, Entity mapping 된 Program 과 Theme을 각각의 Table에 insert 한다.   
이때, 이미 존재하는 객체인지 새로운 객체인지 id로 구분하고,   
해당 데이터를 동기화 하며 관리한다.  


## 4. 수정 기능 [PUT Method]

* **Controller**   
Request PUT 요청 시, ProgramSaveDto에서   
저장 기능과 동일하게 유효성을 검증한다.   
통과시, ProgramSaveService에서 원하는 Program 정보를 찾아 수정한다.  
이때, 요청한 Program을 찾지 못하게 되면 NotFound error를 Respond한다.  
유효성 및 Program 조회 모두 성공하게 되면  
program 객체의 속성값을 수정하고 SimpleResponse 객체를 통해  
성공 값을 Response 해준다.  

* **ProgramSaveService**   
유효성 통과 시, ProgramSaveDto에 Json 데이터 값들이 설정되며,   
이 값을 불러와, 기존의 값을 Program 객체 내부 함수인  
updateProgram를 통해 수정한다.   
이때, theme 역시 themeService를 통해 저장 기능과 동일하게   
조회 (or 없다면 생성) 하여 Program 속성값으로 넘겨준다.    
ProgramRepository에서 Program을 id로 조회하게 되는데   
존재하지 않는 id 라면 NotFound error를 생성해 전달해 준다.  

* **ThemeService**   
Program 저장 요청 과 유사하게, ProgramSaveService 내의   
getOrSaveTheme 함수로 그 기능이 수행된다.   
ThemeRepository에서 Theme의 이름을 조회해  
이미 존재하면 해당 theme 객체를 받아오고  
존재하지 않는다면 새로운 theme을 저장한다. 
