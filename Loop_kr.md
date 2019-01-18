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

먼저 여러분은 5가 저장된 count라는 새로운 변수를 만드셔야합니다.
```
count = 5
```
그리고 WHILE문으로 와서, 조건문을 count라는 변수가 0보다 클때로 설정을 해줍니다.
그러면 우리는 count값을 5를 줬기 때문에 조건이 만족하므로 루프는 돌아 갈 것입니다.
```
WHILE count > 0
```
루프 내부에서는, count의 값을 하나 빼줍니다.
다시말해서, count - 1을 해줌으로써, 변수에 다시 4로 할당을 하려고 하는겁니다.
(기존 변수가 새 값으로 대체된다는 점을 기억해주세요!)
```
count = count -1
```