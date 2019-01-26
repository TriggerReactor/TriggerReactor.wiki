**Thread(스레드): 프로그램에서 독립적으로 처리하는 하나의 작업 단위**

현재의 트리거 코드 디자인 방식은 서버에서 처리하는 스레드에 포함된 것이 아닌 트리거 리엑터만의 독립된 스레드에서 실행합니다. 즉, 서버에서 처리하는 스레드에 들어가 있지 않기 때문에, **실질적으로 서버에서 일어나는 이벤트를 취소할 수가 없습니다.** 이를 해결하기 위해서, 그리고 그 외 다른 기능을 활용하기 위해서, **Sync Mode** 기능이 트리거에 추가되었습니다.

**Sync Mode** 로 설정되어 있는 구문은 TR만의 독립된 스레드가 아닌 서버 자체 스레드에서 실행되므로, 이벤트를 취소하는 것이 가능하게 됩니다.

다르게 말해서, 서버 스레드를 사용하기 때문에, 구문을 신중하게 작성하셔야 합나다. **잘못 작성하면 서버 스레드를 모조리 빨아먹어 서버에 지연(렉, 백섭등)이 발생할 수 있습니다!**

**Named Trigger을 제외한** 나머지 종류의 모든 트리거들은 기본적으로 Async로 실행됩니다. 즉 이벤트를 취소하고 싶다면 **사용자가 직접적으로 Sync Mode로 번경** 해줘야 Sync Mode를 실행할 수 있습니다. 이벤트를 취소하는 것 외에도 Bukkit API에 직접 접근하는 등의 행동을 할때도 Sync Mode가 필요한 경우가 있어 Sync모드 실행법은 꼭 숙지해야 할 것중 하나입니다.

**Sync Mode의 반댓말은 Async Mode입니다. 즉 Async Mode는 TR만의 독립된 스레드에서 실행되는 것 입니다.**

## Sync / Async Mode 설정하기 (켜기/끄기)

구문 자체에서 Sync Mode를 켜고, 끄는 것은 몇몇의 트리거만 가능합니다.

### Area Trigger에서 Sync Mode로 전환하기

    /trg a MyArea sync

**위 명령은 "MyArea" 라는 이름을 가진 Area Trigger을 Sync Mode로 전환합니다.**

### Custom Trigger에서 Sync Mode로 전환하기

    /trg sync MyCustomTrigger

**위 명령은 "MyCustomTrigger" 라는 이름을 가진 Custom Trigger을 Sync Mode로 전환합니다.**

###Named Trigger에서 "Async" Mode 로 전환하기

    #CALL "MyNamedTrigger" false

이 구문은 처음 들어보실 수 있습니다. 분명 #CALL은 뒤에 Named Trigger 이름 하나만 오는것이 정상인데, **왜 false라는게 붙었을까요?**
사실 #CALL 뒤에는 <boolean> 값으로 하나가 더 올 수 있습니다. 앞에서 언급했다시피, **Named Trigger** 은 기본적으로 Sync Mode로 실행됩니다. **즉 Async Mode 로 바꿔주기 위해서는 우리가 다른 트리거에서 Sync Mode로 바꿔주듯이 수동적으로 바꿔주어야 합니다.** 그 방법이 바로 **#CALL 에서 Named Trigger 이름 뒤에 boolean 값을 하나 더 붙이는 것** 입니다. 그 boolean값이 의미하는 것은 Sync Mode의 적용 여부입니다. 즉, **true는 Sync를 적용한다는 것이고, false는 Sync를 미적용, 즉 Async로 돌아간다는 것 입니다.** 이때 기본값은 true이기 때문에 true는 생략해도 되는 것 입니다.
즉, 위 구문은 "MyNamedTrigger" 이라는 이름을 가진 네임드 트리거를 Async Mode로 불러옵니다.

## #CANCELEVENT Executor

 `#CANCELEVENT Executor` 는 Sync Mode에서만 사용할 수 있습니다.

    #CANCELEVENT

위 간단한 구문은 그 구문과 관련된 이벤트를 취소시킵니다.

만약에 `#CANCELEVENT Executor` 가 AreaTrigger의 ENTER 내부에 위치해 있다면, 그 구역은 나갈수는 있지만 들어갈 수는 없습니다. ENTER에서 `#CANCELEVENT` 를 실행하면 플레이어가 움직이는 이벤트 그 자체를 취소시키기 때문에 계속 한자리에 머물게 되고, 이는 그 구역 안으로 들어갈 수 없게 만듭니다.

## 조금 더 쉽게 생각해봅시다.

우리도 압니다. 지금 여기서 설명하고 있는 Sync/Async, Multi-Threading 모두 외계어처럼 들리죠? 그렇습니다. 이 개념은 너무 어려운 부분입니다. 너무 어렵다면, 이렇게 생각해보는건 어떨까요?

### 만약 당신이 만든 트리거가 어떤것도 수정하지 않을 때

(추후 수정)For example, if you hook PlayerTeleportEvent and want to cancel this event, you are clearly modifying the natural behavior of the game. So anything that does not change the natural behavior of game, and you think **your trigger only read** data, then you should set **sync mode to false.**

### 만약 당신이 만든 트리거가 한번이라도 수정을 할 때

(추후 수정)For example, if you spawn a new Entity to the world, because it's not a natural spawn, it's modifying the natural behavior. Just like that, if you want to cancel movement of player by using #CANCELEVENT in the trigger, you are clearly **modifying the natural behavior of the game**. In these cases, you should set **sync mode to true.**

## SYNC/ASYNC 선언구문

SYNC/ASYNC 선언 구문은 Sync Mode와 Async Mode를 사용자가 작성하는 트리거 구문에서 좀 더 자유롭게 조정할 수 있도록 하기 위해서 추가되었습니다. 이 방법에 한가지 단점이 있다면, `#STOP` , `#WAIT` , `#CANCELEVENT` 와 같은 Sync, Async에 각각 기본적으로 배정되어 있는 Executor들은 플러그인 구문 형태 특성상 사용하지 못한다는 것 입니다.  만약 해당 Executor들을 사용하고 싶다면, **NamedTrigger** 사용을 고려해보세요.

### SYNC 선언구문

일반적으로, SYNC 선언구문은 `SYNC` 그 자체와 `ENDSYNC` 사이에 있는 구문을 서버 스레드에서 실행(Sync Mode로써 실행)합니다. 만약 이 구문이 이미 Sync Mode로 설정된 트리거 구문에서 사용될 경우, 똑같이 Sync Mode로써 실행되서 실질적으로 선언의 의미가 없습니다.
참고로 Sync모드에서는 서버 스레드의 특성에 따라 **모든 구문이 동시 실행** 됩니다.
다음 예문을 봐주세요.

**예문:**

    SYNC
        #MESSAGE "1"
        #MESSAGE "2"
        #MESSAGE "3"
    ENDSYNC

위 예문은 1, 2, 3을 **동시에** 채팅창에 출력합니다.

### ASYNC 선언구문

일반적으로, ASYNC 선언구문은 `ASYNC` 그 자체와 `ENDASYNC` 사이에 있는 구문을 TR만의 독립된 스레드에서 실행(Async Mode로써 실행)합니다. 만약 이 구문이 이미 Sync Mode로 설정된 트리거 구문에서 사용될 경우, 똑같이 Async Mode로써 실행되서 실질적으로 선언의 의미가 없습니다.
참고로 Async모드에서는 TR만의 스레드 특성에 따라 모든 구문이 차례대로 실행됩니다.
다음 예문을 봐주세요.

**예문:**

    ASYNC
        FOR x = 0:10
            #MESSAGE x
        ENDFOR
    ENDASYNC

위 구문은 0부터 9까지 메시지를 차례대로 출력합니다.

**결과적으로는 Async와 Sync 모두 채팅에 구문에서 입력한대로 출력하지만 주목할 점은 `동시성` 입니다. Sync모드는 그 특성에 따라 모든 메시지가 마치 한 장문처럼 말그대로 ** _딴!_ **출력됩니다. 그에 반해서 Async는 동시성이 없기 때문에, 메시지가 한번에 출력되지 않고, 말그대로** _주루룩_ **출력됩니다.**

