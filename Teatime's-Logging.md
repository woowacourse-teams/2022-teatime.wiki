### 로그 메시지 포멧 
[시간][쓰레드][로그 레벨][로거 이름][메시지]
![image](https://user-images.githubusercontent.com/63579113/182129667-dfd6c1da-5f96-4ced-891c-09cd5cc6a905.png)

### 로그를 남기는 방법 
1. ControllerAdvice안에서는 메서드에 직접 로그 로직 삽입해 로깅
2. AOP를 활용해 클래스 이름, 메서드 이름, 실행 시간을 로깅 -> 이를 통해 예러가 났을 떄 어느 클래스의 어느 메서드에서 발생하는 지 추적가능 

### 로깅 정책 (INFO, WARN, ERROR)
INFO : 예상한 흐름, 클래스 이름, 메서드 이름, 메서드 실행 시간 (정상 요청 / 응답, 400 응답이 내려가는 경우)  
WARN : 500 응답이 내려가는 경우(핸들링하지 않은 에러)  
ERROR : 현재 ERROR 레벨의 로그를 직접 찍지는 않음  
       > 외부 라이브러리를 사용하는 경우 추가될 것 으로 예상 

### 개선 및 고민해 볼 사항
1. 현재 스프링의 Default 로깅으로 400응답에 대한 로그를 warn으로 한 번 더 찍고 있음   
   -> 문제가 되진 않은나 개선해 볼 필요성이 있다고 보임 -> `spring.mvc.log-resolved-exception: off `를 yml 파일에 추가하면 해결됨 
2. MDC.get("correlationId")
`String correlationId = (String) MDC.get("correlationId");`
-> 현재는 로그에 찍고 있지는 않으나 치명적 예러에 대해서 추적하는 역할을 하는 것으로 보인다. 따라서 추후 개선 사항으로 보인다. 
3. 요청, 응답에 대한 로깅도 남겨야 하나? 
4. SQL문에 대한 로깅도 남겨야 하나? 


로그에 대해 잘 모른다면: https://www.notion.so/22e3e785099140b3a19fa4b82432915a 