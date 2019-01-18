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
서버가 중단될 때까지(또는 서버가 종료될 때까지 영구적으로 실행) 무한정 실행되기 때문에 썩 좋은 아이디어는 아닙니다.  
그래서 WHILE문을 사용할 때는 무한 루프를 꼭 확인해주셔야 합니다!  
그래서, WHILE문의 루프를 끊으려면 루프 내부에서 벗어날 수 있는 조건을 설정해 주셔야합니다.  
  
어떻게 하냐고요?  
  
아래 샘플을 봅시다!
```
loc = player.getLocation()
x = loc.getBlockX()
y = loc.getBlockY()
z = loc.getBlockZ()

#MESSAGE "Do not move!"
count = 5
    
WHILE count > 0
    #WAIT 1
    #MESSAGE count
    count = count - 1

    loc2 = player.getLocation()
    x2 = loc2.getBlockX()
    y2 = loc2.getBlockY()
    z2 = loc2.getBlockZ()

    IF x != x2 || y != y2 || z != z2
        #MESSAGE "Teleport cancelled."
        #STOP
    ENDIF
ENDWHILE
#CMDOP spawn
```
아마 복잡하게 느껴지실텐데, 사실 그렇게 어렵지 않습니다.  
  
먼저 여러분은 5라는 숫자가 저장된 count라는 새로운 변수를 만듭니다.
```
count = 5
```
그리고 WHILE문으로 와서, 조건문을 count라는 **변수가 0보다 클때로** 설정을 해줍니다.  
자, 그러면 우리는 count값을 5를 줬기 때문에 방금 설정한 조건에 만족하므로 루프는 돌아 갈 것입니다.  
```
WHILE count > 0
```
루프 내부에서는, count의 값을 하나 빼줍니다.  
다시말해서, count - 1을 해줌으로써, 변수에 다시 4로 할당을 하는겁니다.  
(기존 변수가 새 값으로 대체된다는 점을 기억해주세요!)
```
count = count -1
```
그런 다음 나머지 코드가 실행되며, 마지막으로 ENDWHILE이 명시된 지점에 도달합니다. 
여기서 TriggerReactor는 처음에 시작한 WHILE 문로 돌아가서 상태를 다시 확인합니다. 
우리가 아까 뭘했죠? 카운트 1을 뺐기 때문에 지금 count 안에 뭐가 있을까요?
4입니다. 쉽죠?

다시 한 번, WHILE 문 내부의 코드가 실행되며, count에서 다시 1을 빼고 실행됩니다. 
그런 다음 카운트 내의 값은 3이 되며, 이 값은 조건 수가 0 미만이 될 때까지 계속됩니다. 
이 조건은 count 변수가 0 미만으로 내려가는 경우 루프가 멈출꺼라는걸 쉽게 생각하실 수 있습니다.
이 경우 WHILE 루프 내의 모든 항목이 무시되고 다음 코드가 실행됩니다.

## FOR문
FOR문은 기본적으로 FOR와 ENDFOR사이의 구문을 실행시킵니다.  

기본 구조는 이러합니다.
```
FOR <variable> = <iterator>
    <your codes>
ENDFOR
```
예를 들어, 
```
FOR i = 0:10
    #BROADCAST "Hi everyone "+i
ENDFOR
```