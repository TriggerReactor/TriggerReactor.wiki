트리거 리액터에서는 2가지 반복문을 사용하실 수 있습니다. : WHILE문과 FOR문

## WHILE문
WHILE문은 기본적으로 WHILE과 ENDWHILE안의 코드를 실행합니다.
기본 구조는 이러합니다.
```
WHILE <boolean>  
    <your codes to repeat>  
ENDWHILE  
```
예를 들어,
```
WHILE true  
    #BROADCAST "Hi everyone"  
ENDWHILE  
```
서버가 중단될 때까지(또는 서버가 종료될 때까지 영구적으로 실행) 무한정 실행되기 때문에 좋은 아이디어는 아닙니다.
그래서 WHILE문을 사용할 때는 주의를 기울여야 합니다. 
WHILE문의 루프를 끊으려면 루프 내부에서 벗어날 수 있는 조건을 설정해주는 것이 중요합니다.