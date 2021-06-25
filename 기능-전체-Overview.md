
## 04. 수정 기능 [PUT Method]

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
