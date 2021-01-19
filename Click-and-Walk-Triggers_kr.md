Click 과 walk 트리거는 TR에서 가장 기본적으로 쓰이는 트리거 입니다. 

* click 트리거는 보이지 않는 버튼 역할을 합니다. 정해둔 블록을 클릭 할 때 트리거가 작동됩니다. 
* walk 트리거는 보이지않는 감압판 같은 역할을 합니다. 정해둔 블록 위로 지나가면 트리거가 작동됩니다.

## 생성

click 이나 walk 중에 원하는 :

    /trg click <스크립트>
    /trg walk <스크립트>

예제:

    /trg click #MESSAGE "Hi"

위의 명령어가 실행되면 TR이 어느 블록에 해당 트리거를 설정 할 지 물어보게 됩니다. 설정할 블록을 이때 클릭 하시면 됩니다.

설정이 정상적으로 되었다면 아래와 같은 메시지가 뜰것입니다:

    - - - - - - - - - -
    Trigger: Click
    Block Type: ?
    Location: ?@?,?,?
    
    Script:
        #MESSAGE "HI"
    - - - - - - - - - -

## 수정

수정시에는 두가지 방법으로 해당 트리거의 스크립트를 수정 할 수 있습니다 

첫번째 방법은 *뼈* 를 들고 **시프트-우클릭** 하는 방법 입니다. 

두번째 방법은 ClickTrigger 나 WalkTrigger 폴더 안의 트리거 파일을 직접 수정하는 법 입니다. 복잡한 스크립트라면 이 방법을 이용해서 수정하는것을 추천 합니다.

### 도구

아래의 도구들로 click/walk 트리거를 관리 할 수 있습니다

|도구|좌클릭|우클릭|
|:------|:------|:------|
|뼈|트리거 삭제|간략한 트리거 정보 출력|
|가위|잘라내기 한 트리거 붙여넣기|트리거 잘라내기|
|종이|복사 한 트리거 붙여넣기|트리거 복사하기|


## 내부 변수

아래의 표는 해당 트리거에서 사용 가능한 내부 변수 목록 입니다. 또한 [Third Party Internal Variables](https://github.com/wysohn/TriggerReactor/wiki/Third-Party-Internal-Variables) 에 있는 내부 변수들 또한 사용 가능 합니다.

### Click 트리거

아래의 목록은 click 트리거에서만 사용 가능한 내부 변수 목록 입니다. 변수 가 뭔지 모른다면 [변수](https://github.com/wysohn/TriggerReactor/wiki/Variables_kr)

|변수|타입|설명|
|:------|:------|:------|
|event|[PlayerInteractEvent](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/event/player/PlayerInteractEvent.html)|해당 트리거를 작동시킨 버킷 이벤트 입니다. 이 변수에서 좌/우 클릭 등을 알아 낼 수 있습니다.
|player|[Player](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/entity/Player.html)|이 트리거를 작동시킨 플레이어
|block|[Block](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/block/Block.html)|이 트리거와 연관된 블록|
|item|[ItemStack](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/inventory/ItemStack.html)|현재 플레이어가 손에 들고있는 아이템. player.getItemOnHand() 와 같습니다.|
|click|String|클릭의 종류를 검사합니다. 왼손으로 클릭 한 경우 "left" 오른손인경우 "right" 그리고 알수없는 문제의 경우 "unknown"|

#### 예제
* `item.getDurability()` - 손에 들고있는 아이템의 현재 내구도 입니다. 0 인 경우 완전히 수리된 것 입니다.
* `item.getItemMeta().getDisplayName()` - 들고있는 아이템의 이름 입니다.
* `block.getRelative("EAST", 2).getType().name()` - 클릭한 블록의 동쪽으로 2칸 에 있는 블록 입니다.
* `event.getAction().name()` - 어떤 클릭인지 확인합니다. ("LEFT_CLICK_BLOCK", "RIGHT_CLICK_BLOCK")






### Walk 트리거

walk 트리거에서만 사용 가능한 내부 변수 목록입니다.

|변수|타입|설명|
|:------|:------|:------:|
|event|[PlayerBlockLocationEvent](https://triggerreactor.github.io/io/github/wysohn/triggerreactor/bukkit/manager/event/PlayerBlockLocationEvent.html)|walk 트리거를 작동시킨 동작 이벤트 입니다.
|player|[Player](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/entity/Player.html)|트리거를 작동시킨 플레이어
|from|[SimpleLocation](https://triggerreactor.github.io/io/github/wysohn/triggerreactor/core/manager/location/SimpleLocation.html)|출발 위치. Location 이 아니고 SimpleLocation 입니다|
|to|[SimpleLocation](https://triggerreactor.github.io/io/github/wysohn/triggerreactor/core/manager/location/SimpleLocation.html)|도착 위치. Location 이 아니고 SimpleLocation 입니다|